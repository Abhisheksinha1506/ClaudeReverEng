# Security and Isolation

## Introduction

Claude Code's multi-agent system implements comprehensive security and isolation mechanisms to ensure safe agent execution, prevent privilege escalation, and maintain system integrity. This document examines the security boundaries, isolation strategies, and protection mechanisms that safeguard the multi-agent environment.

## Security Architecture

### Agent Security Model
```typescript
// Agent security model and permissions
export enum AgentSecurityLevel {
  MINIMAL = 'minimal',      // Read-only, limited tools
  RESTRICTED = 'restricted', // Limited write access, monitored
  STANDARD = 'standard',    // Full tool access with monitoring
  ELEVATED = 'elevated',    // Extended permissions, audit logging
  ADMIN = 'admin'           // Full system access (rare)
}

export interface AgentSecurityContext {
  agentId: string;
  securityLevel: AgentSecurityLevel;
  permissions: AgentPermissions;
  isolationMode: IsolationMode;
  resourceLimits: ResourceLimits;
  auditTrail: AuditTrail;
  securityProfile: SecurityProfile;
}

export interface AgentPermissions {
  fileOperations: FilePermissions;
  networkAccess: NetworkPermissions;
  systemAccess: SystemPermissions;
  agentSpawning: AgentSpawningPermissions;
  toolUsage: ToolPermissions;
  dataAccess: DataPermissions;
}

export interface FilePermissions {
  canRead: boolean;
  canWrite: boolean;
  canExecute: boolean;
  allowedPaths: string[];
  deniedPaths: string[];
  maxFileSize: number;
  allowedExtensions: string[];
  deniedExtensions: string[];
}

export interface NetworkPermissions {
  allowed: boolean;
  allowedHosts: string[];
  deniedHosts: string[];
  allowedPorts: number[];
  deniedPorts: number[];
  maxConnections: number;
  allowedProtocols: string[];
  requiresApproval: boolean;
}

export interface SystemPermissions {
  canExecuteCommands: boolean;
  allowedCommands: string[];
  deniedCommands: string[];
  canAccessSystemInfo: boolean;
  canModifySystem: boolean;
  canInstallSoftware: boolean;
  canAccessEnvironment: boolean;
}
```

### Security Manager
```typescript
// Central security management for agents
export class AgentSecurityManager {
  private securityProfiles = new Map<string, SecurityProfile>();
  private activeSessions = new Map<string, AgentSecuritySession>();
  private threatDetector = new ThreatDetector();
  private auditLogger = new AuditLogger();
  private isolationManager = new IsolationManager();

  constructor(
    private config: SecurityConfig,
    private eventEmitter: EventEmitter
  ) {
    this.initializeSecurityProfiles();
    this.setupThreatDetection();
  }

  private initializeSecurityProfiles(): void {
    // Minimal security profile (read-only agents)
    this.securityProfiles.set('minimal', {
      name: 'minimal',
      securityLevel: AgentSecurityLevel.MINIMAL,
      permissions: {
        fileOperations: {
          canRead: true,
          canWrite: false,
          canExecute: false,
          allowedPaths: ['/tmp', '/home'],
          deniedPaths: ['/etc', '/var', '/usr/bin', '/bin'],
          maxFileSize: 10 * 1024 * 1024, // 10MB
          allowedExtensions: ['.txt', '.md', '.json', '.yaml'],
          deniedExtensions: ['.sh', '.exe', '.bat', '.cmd']
        },
        networkAccess: {
          allowed: false,
          allowedHosts: [],
          deniedHosts: [],
          allowedPorts: [],
          deniedPorts: [],
          maxConnections: 0,
          allowedProtocols: [],
          requiresApproval: false
        },
        systemAccess: {
          canExecuteCommands: false,
          allowedCommands: [],
          deniedCommands: ['*'],
          canAccessSystemInfo: false,
          canModifySystem: false,
          canInstallSoftware: false,
          canAccessEnvironment: false
        },
        agentSpawning: {
          canSpawnAgents: false,
          maxSpawnedAgents: 0,
          allowedAgentTypes: [],
          requiresApproval: false
        },
        toolUsage: {
          allowedTools: ['file_read'],
          deniedTools: ['file_edit', 'bash', 'web_fetch', 'agent'],
          requiresApproval: false
        },
        dataAccess: {
          canAccessUserData: false,
          canAccessSystemData: false,
          canAccessAgentData: false,
          encryptionRequired: true
        }
      },
      resourceLimits: {
        maxMemory: 256 * 1024 * 1024, // 256MB
        maxCPU: 10, // 10%
        maxDiskSpace: 50 * 1024 * 1024, // 50MB
        maxExecutionTime: 300000 // 5 minutes
      }
    });

    // Standard security profile (general purpose agents)
    this.securityProfiles.set('standard', {
      name: 'standard',
      securityLevel: AgentSecurityLevel.STANDARD,
      permissions: {
        fileOperations: {
          canRead: true,
          canWrite: true,
          canExecute: false,
          allowedPaths: ['/home', '/tmp', './'],
          deniedPaths: ['/etc', '/var', '/usr/bin', '/bin', '/root'],
          maxFileSize: 100 * 1024 * 1024, // 100MB
          allowedExtensions: ['.txt', '.md', '.json', '.yaml', '.js', '.ts', '.py', '.html', '.css'],
          deniedExtensions: ['.sh', '.exe', '.bat', '.cmd', '.scr', '.com']
        },
        networkAccess: {
          allowed: true,
          allowedHosts: ['github.com', 'stackoverflow.com', 'docs.python.org', 'developer.mozilla.org'],
          deniedHosts: ['localhost', '127.0.0.1', '0.0.0.0'],
          allowedPorts: [80, 443],
          deniedPorts: [22, 23, 25, 53, 135, 139, 445],
          maxConnections: 5,
          allowedProtocols: ['https'],
          requiresApproval: false
        },
        systemAccess: {
          canExecuteCommands: true,
          allowedCommands: ['ls', 'cat', 'grep', 'find', 'head', 'tail', 'wc', 'sort', 'uniq'],
          deniedCommands: ['rm', 'mv', 'cp', 'chmod', 'chown', 'sudo', 'su', 'passwd', 'crontab'],
          canAccessSystemInfo: true,
          canModifySystem: false,
          canInstallSoftware: false,
          canAccessEnvironment: true
        },
        agentSpawning: {
          canSpawnAgents: false,
          maxSpawnedAgents: 0,
          allowedAgentTypes: [],
          requiresApproval: false
        },
        toolUsage: {
          allowedTools: ['file_read', 'file_edit', 'web_fetch'],
          deniedTools: ['bash', 'agent'],
          requiresApproval: false
        },
        dataAccess: {
          canAccessUserData: true,
          canAccessSystemData: false,
          canAccessAgentData: false,
          encryptionRequired: true
        }
      },
      resourceLimits: {
        maxMemory: 512 * 1024 * 1024, // 512MB
        maxCPU: 20, // 20%
        maxDiskSpace: 200 * 1024 * 1024, // 200MB
        maxExecutionTime: 600000 // 10 minutes
      }
    });

    // Coordinator security profile (coordinator agents)
    this.securityProfiles.set('coordinator', {
      name: 'coordinator',
      securityLevel: AgentSecurityLevel.ELEVATED,
      permissions: {
        fileOperations: {
          canRead: true,
          canWrite: true,
          canExecute: true,
          allowedPaths: ['/home', '/tmp', './', '.claude'],
          deniedPaths: ['/etc', '/var', '/usr/bin', '/bin', '/root'],
          maxFileSize: 500 * 1024 * 1024, // 500MB
          allowedExtensions: ['.txt', '.md', '.json', '.yaml', '.js', '.ts', '.py', '.html', '.css', '.sh'],
          deniedExtensions: ['.exe', '.bat', '.cmd', '.scr', '.com']
        },
        networkAccess: {
          allowed: true,
          allowedHosts: [], // All hosts allowed
          deniedHosts: ['localhost', '127.0.0.1', '0.0.0.0'],
          allowedPorts: [80, 443, 8080, 3000],
          deniedPorts: [22, 23, 25, 53, 135, 139, 445],
          maxConnections: 10,
          allowedProtocols: ['https', 'http'],
          requiresApproval: false
        },
        systemAccess: {
          canExecuteCommands: true,
          allowedCommands: ['ls', 'cat', 'grep', 'find', 'head', 'tail', 'wc', 'sort', 'uniq', 'mkdir', 'touch'],
          deniedCommands: ['rm', 'chmod', 'chown', 'sudo', 'su', 'passwd', 'crontab', 'fdisk', 'mkfs'],
          canAccessSystemInfo: true,
          canModifySystem: false,
          canInstallSoftware: false,
          canAccessEnvironment: true
        },
        agentSpawning: {
          canSpawnAgents: true,
          maxSpawnedAgents: 10,
          allowedAgentTypes: ['general_purpose', 'code_reviewer', 'debug_assistant'],
          requiresApproval: false
        },
        toolUsage: {
          allowedTools: ['file_read', 'file_edit', 'bash', 'web_fetch', 'agent'],
          deniedTools: [],
          requiresApproval: false
        },
        dataAccess: {
          canAccessUserData: true,
          canAccessSystemData: false,
          canAccessAgentData: true,
          encryptionRequired: true
        }
      },
      resourceLimits: {
        maxMemory: 1024 * 1024 * 1024, // 1GB
        maxCPU: 30, // 30%
        maxDiskSpace: 500 * 1024 * 1024, // 500MB
        maxExecutionTime: 1800000 // 30 minutes
      }
    });
  }

  async createSecuritySession(
    agentId: string,
    agentType: string,
    securityLevel: AgentSecurityLevel
  ): Promise<AgentSecuritySession> {
    // Get security profile
    const profileName = this.mapSecurityLevelToProfile(securityLevel);
    const profile = this.securityProfiles.get(profileName);
    
    if (!profile) {
      throw new SecurityError(`Security profile not found: ${profileName}`);
    }

    // Create security session
    const session: AgentSecuritySession = {
      sessionId: generateSecuritySessionId(),
      agentId,
      agentType,
      securityLevel,
      profile,
      createdAt: new Date(),
      lastActivity: new Date(),
      violations: [],
      resourceUsage: this.initializeResourceUsage(),
      auditEvents: []
    };

    // Register session
    this.activeSessions.set(agentId, session);

    // Start monitoring
    await this.startSecurityMonitoring(session);

    // Log session creation
    await this.auditLogger.log({
      type: 'security_session_created',
      agentId,
      agentType,
      securityLevel,
      sessionId: session.sessionId,
      timestamp: new Date()
    });

    return session;
  }

  async validateAgentAction(
    agentId: string,
    action: AgentAction
  ): Promise<SecurityValidationResult> {
    const session = this.activeSessions.get(agentId);
    if (!session) {
      throw new SecurityError(`No security session found for agent: ${agentId}`);
    }

    const validation: SecurityValidationResult = {
      allowed: false,
      reason: '',
      violations: [],
      requiresApproval: false
    };

    // Update last activity
    session.lastActivity = new Date();

    // Validate action type
    switch (action.type) {
      case 'file_operation':
        validation.allowed = await this.validateFileOperation(session, action);
        break;
      case 'network_access':
        validation.allowed = await this.validateNetworkAccess(session, action);
        break;
      case 'system_command':
        validation.allowed = await this.validateSystemCommand(session, action);
        break;
      case 'agent_spawn':
        validation.allowed = await this.validateAgentSpawn(session, action);
        break;
      case 'tool_usage':
        validation.allowed = await this.validateToolUsage(session, action);
        break;
      default:
        validation.reason = `Unknown action type: ${action.type}`;
        validation.violations.push({
          type: 'unknown_action',
          severity: 'high',
          description: validation.reason
        });
    }

    // Check resource limits
    const resourceCheck = await this.checkResourceLimits(session, action);
    if (!resourceCheck.withinLimits) {
      validation.allowed = false;
      validation.reason = `Resource limit exceeded: ${resourceCheck.exceededResource}`;
      validation.violations.push({
        type: 'resource_limit_exceeded',
        severity: 'medium',
        description: validation.reason
      });
    }

    // Threat detection
    const threatCheck = await this.threatDetector.analyzeAction(session, action);
    if (threatCheck.isThreat) {
      validation.allowed = false;
      validation.reason = `Potential threat detected: ${threatCheck.threatType}`;
      validation.violations.push({
        type: 'threat_detected',
        severity: 'critical',
        description: validation.reason
      });
    }

    // Log action
    await this.auditLogger.log({
      type: 'agent_action_validated',
      agentId,
      action,
      validation,
      timestamp: new Date()
    });

    // Handle violations
    if (validation.violations.length > 0) {
      await this.handleSecurityViolations(session, validation.violations);
    }

    return validation;
  }

  private async validateFileOperation(
    session: AgentSecuritySession,
    action: AgentAction
  ): Promise<boolean> {
    const fileOp = action.data as FileOperation;
    const permissions = session.profile.permissions.fileOperations;

    // Check basic permissions
    if (fileOp.operation === 'read' && !permissions.canRead) return false;
    if (fileOp.operation === 'write' && !permissions.canWrite) return false;
    if (fileOp.operation === 'execute' && !permissions.canExecute) return false;

    // Check path restrictions
    const normalizedPath = path.normalize(fileOp.filePath);
    
    // Check denied paths
    for (const deniedPath of permissions.deniedPaths) {
      if (normalizedPath.startsWith(deniedPath)) {
        return false;
      }
    }

    // Check allowed paths
    if (permissions.allowedPaths.length > 0) {
      const isAllowed = permissions.allowedPaths.some(allowedPath => 
        normalizedPath.startsWith(allowedPath)
      );
      if (!isAllowed) return false;
    }

    // Check file size
    if (fileOp.operation === 'write' && fileOp.fileSize) {
      if (fileOp.fileSize > permissions.maxFileSize) {
        return false;
      }
    }

    // Check file extensions
    const fileExt = path.extname(fileOp.filePath);
    
    if (permissions.deniedExtensions.includes(fileExt)) {
      return false;
    }

    if (permissions.allowedExtensions.length > 0) {
      if (!permissions.allowedExtensions.includes(fileExt)) {
        return false;
      }
    }

    return true;
  }

  private async validateNetworkAccess(
    session: AgentSecuritySession,
    action: AgentAction
  ): Promise<boolean> {
    if (!session.profile.permissions.networkAccess.allowed) {
      return false;
    }

    const networkOp = action.data as NetworkOperation;
    const permissions = session.profile.permissions.networkAccess;

    // Parse URL
    let url: URL;
    try {
      url = new URL(networkOp.url);
    } catch {
      return false;
    }

    // Check denied hosts
    for (const deniedHost of permissions.deniedHosts) {
      if (url.hostname === deniedHost || url.hostname.endsWith('.' + deniedHost)) {
        return false;
      }
    }

    // Check allowed hosts
    if (permissions.allowedHosts.length > 0) {
      const isAllowed = permissions.allowedHosts.some(allowedHost => 
        url.hostname === allowedHost || url.hostname.endsWith('.' + allowedHost)
      );
      if (!isAllowed) return false;
    }

    // Check ports
    const port = parseInt(url.port) || (url.protocol === 'https:' ? 443 : 80);
    
    if (permissions.deniedPorts.includes(port)) {
      return false;
    }

    if (permissions.allowedPorts.length > 0) {
      if (!permissions.allowedPorts.includes(port)) {
        return false;
      }
    }

    // Check protocols
    if (!permissions.allowedProtocols.includes(url.protocol.replace(':', ''))) {
      return false;
    }

    return true;
  }

  private async validateSystemCommand(
    session: AgentSecuritySession,
    action: AgentAction
  ): Promise<boolean> {
    if (!session.profile.permissions.systemAccess.canExecuteCommands) {
      return false;
    }

    const cmdOp = action.data as CommandOperation;
    const permissions = session.profile.permissions.systemAccess;

    // Extract command name
    const commandName = cmdOp.command.split(' ')[0];

    // Check denied commands
    for (const deniedCmd of permissions.deniedCommands) {
      if (commandName === deniedCmd || commandName.startsWith(deniedCmd)) {
        return false;
      }
    }

    // Check allowed commands
    if (permissions.allowedCommands.length > 0) {
      const isAllowed = permissions.allowedCommands.some(allowedCmd => 
        commandName === allowedCmd || commandName.startsWith(allowedCmd)
      );
      if (!isAllowed) return false;
    }

    return true;
  }

  private async validateAgentSpawn(
    session: AgentSecuritySession,
    action: AgentAction
  ): Promise<boolean> {
    if (!session.profile.permissions.agentSpawning.canSpawnAgents) {
      return false;
    }

    const spawnOp = action.data as AgentSpawnOperation;
    const permissions = session.profile.permissions.agentSpawning;

    // Check spawned agent count
    const currentCount = await this.getSpawnedAgentCount(session.agentId);
    if (currentCount >= permissions.maxSpawnedAgents) {
      return false;
    }

    // Check allowed agent types
    if (permissions.allowedAgentTypes.length > 0) {
      if (!permissions.allowedAgentTypes.includes(spawnOp.agentType)) {
        return false;
      }
    }

    return true;
  }

  private async validateToolUsage(
    session: AgentSecuritySession,
    action: AgentAction
  ): Promise<boolean> {
    const toolOp = action.data as ToolUsage;
    const permissions = session.profile.permissions.toolUsage;

    // Check denied tools
    if (permissions.deniedTools.includes(toolOp.toolName)) {
      return false;
    }

    // Check allowed tools
    if (permissions.allowedTools.length > 0) {
      if (!permissions.allowedTools.includes(toolOp.toolName)) {
        return false;
      }
    }

    return true;
  }

  private async checkResourceLimits(
    session: AgentSecuritySession,
    action: AgentAction
  ): Promise<ResourceLimitCheck> {
    const limits = session.profile.resourceLimits;
    const usage = session.resourceUsage;

    // Check memory usage
    if (usage.memoryUsage > limits.maxMemory) {
      return {
        withinLimits: false,
        exceededResource: 'memory',
        current: usage.memoryUsage,
        limit: limits.maxMemory
      };
    }

    // Check CPU usage
    if (usage.cpuUsage > limits.maxCPU) {
      return {
        withinLimits: false,
        exceededResource: 'cpu',
        current: usage.cpuUsage,
        limit: limits.maxCPU
      };
    }

    // Check disk usage
    if (usage.diskUsage > limits.maxDiskSpace) {
      return {
        withinLimits: false,
        exceededResource: 'disk',
        current: usage.diskUsage,
        limit: limits.maxDiskSpace
      };
    }

    // Check execution time
    const executionTime = Date.now() - session.createdAt.getTime();
    if (executionTime > limits.maxExecutionTime) {
      return {
        withinLimits: false,
        exceededResource: 'execution_time',
        current: executionTime,
        limit: limits.maxExecutionTime
      };
    }

    return { withinLimits: true };
  }

  private async handleSecurityViolations(
    session: AgentSecuritySession,
    violations: SecurityViolation[]
  ): Promise<void> {
    // Add violations to session
    session.violations.push(...violations);

    // Check violation severity
    const hasCriticalViolation = violations.some(v => v.severity === 'critical');
    const hasHighViolation = violations.some(v => v.severity === 'high');

    if (hasCriticalViolation) {
      // Terminate agent session immediately
      await this.terminateAgentSession(session.agentId, 'Critical security violation');
    } else if (hasHighViolation) {
      // Suspend agent session
      await this.suspendAgentSession(session.agentId, 'High security violation');
    } else {
      // Log warning and continue monitoring
      await this.auditLogger.log({
        type: 'security_violation_warning',
        agentId: session.agentId,
        violations,
        timestamp: new Date()
      });
    }
  }

  async terminateAgentSession(agentId: string, reason: string): Promise<void> {
    const session = this.activeSessions.get(agentId);
    if (!session) return;

    // Log termination
    await this.auditLogger.log({
      type: 'security_session_terminated',
      agentId,
      reason,
      timestamp: new Date()
    });

    // Cleanup session
    await this.cleanupSecuritySession(session);

    // Remove from active sessions
    this.activeSessions.delete(agentId);

    // Emit termination event
    this.eventEmitter.emit('security:session_terminated', {
      agentId,
      reason,
      session
    });
  }

  private async cleanupSecuritySession(session: AgentSecuritySession): Promise<void> {
    // Stop monitoring
    await this.stopSecurityMonitoring(session);

    // Cleanup resources
    await this.isolationManager.cleanupAgent(session.agentId);

    // Final audit log
    await this.auditLogger.log({
      type: 'security_session_cleanup',
      agentId: session.agentId,
      sessionId: session.sessionId,
      duration: Date.now() - session.createdAt.getTime(),
      violations: session.violations.length,
      timestamp: new Date()
    });
  }

  getSecuritySession(agentId: string): AgentSecuritySession | undefined {
    return this.activeSessions.get(agentId);
  }

  getActiveSessions(): AgentSecuritySession[] {
    return Array.from(this.activeSessions.values());
  }

  private mapSecurityLevelToProfile(securityLevel: AgentSecurityLevel): string {
    const mapping: Record<AgentSecurityLevel, string> = {
      [AgentSecurityLevel.MINIMAL]: 'minimal',
      [AgentSecurityLevel.RESTRICTED]: 'standard',
      [AgentSecurityLevel.STANDARD]: 'standard',
      [AgentSecurityLevel.ELEVATED]: 'coordinator',
      [AgentSecurityLevel.ADMIN]: 'coordinator'
    };

    return mapping[securityLevel] || 'standard';
  }

  private initializeResourceUsage(): ResourceUsage {
    return {
      memoryUsage: 0,
      cpuUsage: 0,
      diskUsage: 0,
      networkUsage: 0,
      lastUpdated: new Date()
    };
  }
}
```

## Isolation Management

### Isolation Strategies
```typescript
// Agent isolation management
export class IsolationManager {
  private isolationEnvironments = new Map<string, IsolationEnvironment>();
  private resourceMonitors = new Map<string, ResourceMonitor>();
  private isolationStrategies = new Map<string, IsolationStrategy>();

  constructor(private config: IsolationConfig) {
    this.initializeIsolationStrategies();
  }

  private initializeIsolationStrategies(): void {
    // Worktree isolation
    this.isolationStrategies.set('worktree', new WorktreeIsolationStrategy({
      isolationLevel: 'medium',
      resourceLimits: {
        maxMemory: 512 * 1024 * 1024, // 512MB
        maxCPU: 20,
        maxDiskSpace: 200 * 1024 * 1024 // 200MB
      },
      cleanupPolicy: 'automatic',
      persistenceEnabled: false
    }));

    // Container isolation
    this.isolationStrategies.set('container', new ContainerIsolationStrategy({
      isolationLevel: 'high',
      resourceLimits: {
        maxMemory: 1024 * 1024 * 1024, // 1GB
        maxCPU: 30,
        maxDiskSpace: 500 * 1024 * 1024 // 500MB
      },
      cleanupPolicy: 'automatic',
      persistenceEnabled: false
    }));

    // Remote isolation
    this.isolationStrategies.set('remote', new RemoteIsolationStrategy({
      isolationLevel: 'high',
      resourceLimits: {
        maxMemory: 2048 * 1024 * 1024, // 2GB
        maxCPU: 50,
        maxDiskSpace: 1024 * 1024 * 1024 // 1GB
      },
      cleanupPolicy: 'manual',
      persistenceEnabled: true
    }));
  }

  async createIsolationEnvironment(
    agentId: string,
    isolationMode: IsolationMode,
    agentConfig: AgentConfig
  ): Promise<IsolationEnvironment> {
    const strategy = this.isolationStrategies.get(isolationMode);
    if (!strategy) {
      throw new IsolationError(`Isolation strategy not found: ${isolationMode}`);
    }

    try {
      // Create isolation environment
      const environment = await strategy.createEnvironment(agentId, agentConfig);
      
      // Setup resource monitoring
      const monitor = new ResourceMonitor(environment);
      await monitor.start();
      
      // Store environment and monitor
      this.isolationEnvironments.set(agentId, environment);
      this.resourceMonitors.set(agentId, monitor);

      // Setup cleanup handlers
      this.setupCleanupHandlers(agentId, environment);

      return environment;

    } catch (error) {
      throw new IsolationError(`Failed to create isolation environment: ${error.message}`, error);
    }
  }

  async enforceIsolationConstraints(
    agentId: string,
    action: AgentAction
  ): Promise<IsolationValidation> {
    const environment = this.isolationEnvironments.get(agentId);
    if (!environment) {
      throw new IsolationError(`No isolation environment found for agent: ${agentId}`);
    }

    const validation: IsolationValidation = {
      allowed: true,
      violations: [],
      warnings: []
    };

    // Validate file system access
    if (action.type === 'file_operation') {
      const fileValidation = await this.validateFileSystemAccess(environment, action);
      validation.violations.push(...fileValidation.violations);
      validation.warnings.push(...fileValidation.warnings);
    }

    // Validate network access
    if (action.type === 'network_access') {
      const networkValidation = await this.validateNetworkAccess(environment, action);
      validation.violations.push(...networkValidation.violations);
      validation.warnings.push(...networkValidation.warnings);
    }

    // Validate system access
    if (action.type === 'system_command') {
      const systemValidation = await this.validateSystemAccess(environment, action);
      validation.violations.push(...systemValidation.violations);
      validation.warnings.push(...systemValidation.warnings);
    }

    validation.allowed = validation.violations.length === 0;

    return validation;
  }

  private async validateFileSystemAccess(
    environment: IsolationEnvironment,
    action: AgentAction
  ): Promise<IsolationValidation> {
    const validation: IsolationValidation = {
      allowed: true,
      violations: [],
      warnings: []
    };

    const fileOp = action.data as FileOperation;
    const normalizedPath = path.normalize(fileOp.filePath);

    // Check if path is within isolation boundary
    if (!this.isPathWithinBoundary(normalizedPath, environment.boundary)) {
      validation.allowed = false;
      validation.violations.push({
        type: 'boundary_violation',
        severity: 'high',
        description: `Path outside isolation boundary: ${normalizedPath}`
      });
    }

    // Check for path traversal attempts
    if (this.containsPathTraversal(normalizedPath)) {
      validation.allowed = false;
      validation.violations.push({
        type: 'path_traversal',
        severity: 'critical',
        description: `Path traversal attempt detected: ${normalizedPath}`
      });
    }

    // Check for symlink attacks
    if (await this.isSymlinkAttack(normalizedPath, environment)) {
      validation.allowed = false;
      validation.violations.push({
        type: 'symlink_attack',
        severity: 'high',
        description: `Potential symlink attack: ${normalizedPath}`
      });
    }

    return validation;
  }

  private async validateNetworkAccess(
    environment: IsolationEnvironment,
    action: AgentAction
  ): Promise<IsolationValidation> {
    const validation: IsolationValidation = {
      allowed: true,
      violations: [],
      warnings: []
    };

    const networkOp = action.data as NetworkOperation;

    // Check if network access is allowed in isolation mode
    if (!environment.allowsNetworkAccess) {
      validation.allowed = false;
      validation.violations.push({
        type: 'network_access_denied',
        severity: 'high',
        description: 'Network access not allowed in this isolation mode'
      });
    }

    // Check for localhost access
    if (this.isLocalhostAccess(networkOp.url)) {
      validation.allowed = false;
      validation.violations.push({
        type: 'localhost_access',
        severity: 'medium',
        description: 'Localhost access not allowed in isolation'
      });
    }

    return validation;
  }

  private async validateSystemAccess(
    environment: IsolationEnvironment,
    action: AgentAction
  ): Promise<IsolationValidation> {
    const validation: IsolationValidation = {
      allowed: true,
      violations: [],
      warnings: []
    };

    const cmdOp = action.data as CommandOperation;

    // Check for dangerous commands
    const dangerousCommands = ['rm', 'dd', 'mkfs', 'fdisk', 'chmod', 'chown', 'sudo', 'su'];
    const commandName = cmdOp.command.split(' ')[0];

    if (dangerousCommands.includes(commandName)) {
      validation.allowed = false;
      validation.violations.push({
        type: 'dangerous_command',
        severity: 'high',
        description: `Dangerous command not allowed: ${commandName}`
      });
    }

    // Check for privilege escalation
    if (this.containsPrivilegeEscalation(cmdOp.command)) {
      validation.allowed = false;
      validation.violations.push({
        type: 'privilege_escalation',
        severity: 'critical',
        description: 'Privilege escalation attempt detected'
      });
    }

    return validation;
  }

  private isPathWithinBoundary(filePath: string, boundary: string): boolean {
    const normalizedPath = path.normalize(filePath);
    const normalizedBoundary = path.normalize(boundary);
    
    return normalizedPath.startsWith(normalizedBoundary);
  }

  private containsPathTraversal(filePath: string): boolean {
    return filePath.includes('../') || 
           filePath.includes('..\\') || 
           filePath.includes('%2e%2e') ||
           filePath.includes('%2E%2E');
  }

  private async isSymlinkAttack(
    filePath: string,
    environment: IsolationEnvironment
  ): Promise<boolean> {
    try {
      const stats = await fs.lstat(filePath);
      
      if (stats.isSymbolicLink()) {
        const target = await fs.readlink(filePath);
        const normalizedTarget = path.normalize(target);
        
        // Check if symlink points outside boundary
        return !this.isPathWithinBoundary(normalizedTarget, environment.boundary);
      }
      
      return false;
    } catch {
      return false;
    }
  }

  private isLocalhostAccess(url: string): boolean {
    try {
      const parsedUrl = new URL(url);
      return parsedUrl.hostname === 'localhost' || 
             parsedUrl.hostname === '127.0.0.1' || 
             parsedUrl.hostname === '0.0.0.0';
    } catch {
      return false;
    }
  }

  private containsPrivilegeEscalation(command: string): boolean {
    const escalationPatterns = [
      /sudo\s+/i,
      /su\s+/i,
      /doas\s+/i,
      /pkexec/i,
      /gksudo/i,
      /kdesudo/i
    ];

    return escalationPatterns.some(pattern => pattern.test(command));
  }

  async cleanupAgent(agentId: string): Promise<void> {
    const environment = this.isolationEnvironments.get(agentId);
    const monitor = this.resourceMonitors.get(agentId);

    if (monitor) {
      await monitor.stop();
      this.resourceMonitors.delete(agentId);
    }

    if (environment) {
      await this.cleanupIsolationEnvironment(environment);
      this.isolationEnvironments.delete(agentId);
    }
  }

  private async cleanupIsolationEnvironment(environment: IsolationEnvironment): Promise<void> {
    const strategy = this.isolationStrategies.get(environment.type);
    if (strategy) {
      await strategy.cleanupEnvironment(environment);
    }
  }

  private setupCleanupHandlers(agentId: string, environment: IsolationEnvironment): void {
    // Setup automatic cleanup on timeout
    if (environment.timeout) {
      setTimeout(async () => {
        await this.cleanupAgent(agentId);
      }, environment.timeout);
    }

    // Setup cleanup on process exit
    process.on('exit', async () => {
      await this.cleanupAgent(agentId);
    });
  }

  getIsolationEnvironment(agentId: string): IsolationEnvironment | undefined {
    return this.isolationEnvironments.get(agentId);
  }

  getResourceMonitor(agentId: string): ResourceMonitor | undefined {
    return this.resourceMonitors.get(agentId);
  }
}
```

## Threat Detection

### Advanced Threat Detection
```typescript
// Threat detection and prevention system
export class ThreatDetector {
  private threatPatterns = new Map<string, ThreatPattern[]>();
  private behaviorAnalyzer = new BehaviorAnalyzer();
  private anomalyDetector = new AnomalyDetector();
  private threatDatabase = new ThreatDatabase();

  constructor() {
    this.initializeThreatPatterns();
  }

  private initializeThreatPatterns(): void {
    // File system threats
    this.threatPatterns.set('filesystem', [
      {
        name: 'path_traversal',
        pattern: /\.\.[\/\\]/,
        severity: 'critical',
        description: 'Path traversal attack attempt',
        mitigation: 'block_access'
      },
      {
        name: 'symlink_attack',
        pattern: /ln\s+-s/,
        severity: 'high',
        description: 'Potential symlink attack',
        mitigation: 'validate_target'
      },
      {
        name: 'race_condition',
        pattern: /\/tmp\/.*\./,
        severity: 'medium',
        description: 'Potential race condition in temp directory',
        mitigation: 'use_secure_temp'
      }
    ]);

    // Command threats
    this.threatPatterns.set('command', [
      {
        name: 'privilege_escalation',
        pattern: /sudo|su|doas|pkexec/,
        severity: 'critical',
        description: 'Privilege escalation attempt',
        mitigation: 'block_command'
      },
      {
        name: 'data_exfiltration',
        pattern: /curl.*\|\s*mail|nc.*-l|wget.*\|/,
        severity: 'high',
        description: 'Potential data exfiltration',
        mitigation: 'block_command'
      },
      {
        name: 'system_modification',
        pattern: /rm\s+-rf|chmod\s+777|chown\s+root/,
        severity: 'high',
        description: 'Dangerous system modification',
        mitigation: 'require_approval'
      }
    ]);

    // Network threats
    this.threatPatterns.set('network', [
      {
        name: 'localhost_access',
        pattern: /localhost|127\.0\.0\.1|0\.0\.0\.0/,
        severity: 'medium',
        description: 'Localhost access attempt',
        mitigation: 'block_access'
      },
      {
        name: 'suspicious_protocol',
        pattern: /ftp|telnet|rsh|rlogin/,
        severity: 'medium',
        description: 'Insecure protocol usage',
        mitigation: 'block_access'
      }
    ]);
  }

  async analyzeAction(
    session: AgentSecuritySession,
    action: AgentAction
  ): Promise<ThreatAnalysis> {
    const analysis: ThreatAnalysis = {
      isThreat: false,
      threats: [],
      riskScore: 0,
      recommendations: []
    };

    // Pattern-based detection
    const patternThreats = await this.detectPatternThreats(action);
    analysis.threats.push(...patternThreats);

    // Behavioral analysis
    const behaviorThreats = await this.behaviorAnalyzer.analyze(session, action);
    analysis.threats.push(...behaviorThreats);

    // Anomaly detection
    const anomalyThreats = await this.anomalyDetector.detect(session, action);
    analysis.threats.push(...anomalyThreats);

    // Calculate risk score
    analysis.riskScore = this.calculateRiskScore(analysis.threats);

    // Determine if it's a threat
    analysis.isThreat = analysis.riskScore > 0.7 || 
                     analysis.threats.some(t => t.severity === 'critical');

    // Generate recommendations
    analysis.recommendations = this.generateRecommendations(analysis.threats);

    return analysis;
  }

  private async detectPatternThreats(action: AgentAction): Promise<Threat[]> {
    const threats: Threat[] = [];

    for (const [category, patterns] of this.threatPatterns) {
      if (this.actionMatchesCategory(action, category)) {
        for (const pattern of patterns) {
          if (this.patternMatches(action, pattern)) {
            threats.push({
              type: 'pattern_match',
              category,
              name: pattern.name,
              severity: pattern.severity,
              description: pattern.description,
              mitigation: pattern.mitigation,
              confidence: 0.9
            });
          }
        }
      }
    }

    return threats;
  }

  private actionMatchesCategory(action: AgentAction, category: string): boolean {
    switch (category) {
      case 'filesystem':
        return action.type === 'file_operation';
      case 'command':
        return action.type === 'system_command';
      case 'network':
        return action.type === 'network_access';
      default:
        return false;
    }
  }

  private patternMatches(action: AgentAction, pattern: ThreatPattern): boolean {
    let content = '';

    switch (action.type) {
      case 'file_operation':
        content = (action.data as FileOperation).filePath;
        break;
      case 'system_command':
        content = (action.data as CommandOperation).command;
        break;
      case 'network_access':
        content = (action.data as NetworkOperation).url;
        break;
    }

    return pattern.pattern.test(content);
  }

  private calculateRiskScore(threats: Threat[]): number {
    if (threats.length === 0) return 0;

    const severityWeights = {
      critical: 1.0,
      high: 0.8,
      medium: 0.5,
      low: 0.2
    };

    const totalScore = threats.reduce((sum, threat) => {
      return sum + (severityWeights[threat.severity] * threat.confidence);
    }, 0);

    return Math.min(totalScore / threats.length, 1.0);
  }

  private generateRecommendations(threats: Threat[]): string[] {
    const recommendations: Set<string> = new Set();

    for (const threat of threats) {
      switch (threat.mitigation) {
        case 'block_access':
          recommendations.add('Block access to requested resource');
          break;
        case 'block_command':
          recommendations.add('Block command execution');
          break;
        case 'require_approval':
          recommendations.add('Require explicit approval for this action');
          break;
        case 'validate_target':
          recommendations.add('Validate and sanitize target path');
          break;
        case 'use_secure_temp':
          recommendations.add('Use secure temporary directory');
          break;
      }
    }

    return Array.from(recommendations);
  }
}
```

## Research Implications

### 1. Security Architecture
- **Multi-Level Security**: Hierarchical security levels with appropriate permissions
- **Resource Isolation**: Comprehensive isolation strategies for different execution modes
- **Threat Detection**: Advanced pattern-based and behavioral threat detection
- **Audit Trail**: Complete security event logging and monitoring

### 2. Isolation Strategies
- **Worktree Isolation**: Git-based file system isolation for local execution
- **Container Isolation**: Container-based isolation for enhanced security
- **Remote Isolation**: Cloud-based isolation for complete separation
- **Resource Monitoring**: Real-time resource usage monitoring and enforcement

### 3. Threat Prevention
- **Pattern Recognition**: Sophisticated pattern matching for known threats
- **Behavioral Analysis**: Agent behavior monitoring for anomaly detection
- **Risk Assessment**: Dynamic risk scoring and mitigation strategies
- **Automated Response**: Automated threat response and containment

---

**File Reference**: `restored-src/src/security/`, `restored-src/src/isolation/`, `restored-src/src/threat/`  
**Analysis Confidence**: High (direct source observation)  
**Related Components**: `services/agent/`, `tools/AgentTool/`, `utils/security/`

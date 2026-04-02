# System Architecture

## Introduction

Claude Code represents a sophisticated AI-powered coding assistant built with a modern, modular architecture designed for extensibility, performance, and maintainability. This document provides a comprehensive overview of the system architecture, component interactions, and design principles that enable Claude Code to deliver intelligent coding assistance.

## High-Level Architecture

### System Overview
```mermaid
graph TB
    subgraph "User Interface Layer"
        UI[Terminal UI]
        Ink[Ink.js Framework]
        Components[React Components]
    end
    
    subgraph "Application Layer"
        App[Main Application]
        QueryEngine[Query Engine]
        EventSystem[Event System]
    end
    
    subgraph "Agent System"
        Coordinator[Coordinator Mode]
        AgentTool[Agent Tool]
        MultiAgent[Multi-Agent System]
    end
    
    subgraph "Tool System"
        ToolRegistry[Tool Registry]
        FileTools[File Tools]
        ExecutionTools[Execution Tools]
        CommunicationTools[Communication Tools]
    end
    
    subgraph "Permission System"
        PermissionEngine[Permission Engine]
        SecurityValidation[Security Validation]
        RiskAssessment[Risk Assessment]
    end
    
    subgraph "Integration Layer"
        MCP[MCP Integration]
        Transport[Transport Layer]
        Authentication[Authentication]
    end
    
    subgraph "Core Infrastructure"
        Config[Configuration]
        Logging[Logging System]
        Metrics[Performance Metrics]
    end
    
    UI --> App
    App --> QueryEngine
    QueryEngine --> AgentSystem
    AgentSystem --> ToolSystem
    ToolSystem --> PermissionSystem
    PermissionSystem --> IntegrationLayer
    IntegrationLayer --> CoreInfrastructure
```

### Architectural Principles

#### 1. Modular Design
Claude Code follows a strict modular architecture where each component has a well-defined responsibility and minimal dependencies. This enables:

- **Independent Development**: Teams can work on different modules simultaneously
- **Easy Testing**: Each module can be tested in isolation
- **Flexible Configuration**: Modules can be enabled/disabled based on needs
- **Scalable Maintenance**: Changes to one module don't affect others

#### 2. Event-Driven Architecture
The system uses an event-driven architecture for loose coupling and real-time responsiveness:

```typescript
// Event-driven communication pattern
export class EventDrivenArchitecture {
  private eventBus = new EventBus();
  private eventHandlers = new Map<string, EventHandler[]>();

  // Components communicate through events
  async emitEvent<T extends EventType>(type: T, data: EventData[T]): Promise<void> {
    await this.eventBus.emit(type, data);
  }

  // Components subscribe to events they care about
  subscribeToEvent<T extends EventType>(type: T, handler: EventHandler): void {
    const handlers = this.eventHandlers.get(type) || [];
    handlers.push(handler);
    this.eventHandlers.set(type, handlers);
  }
}
```

#### 3. Plugin Architecture
Claude Code supports a plugin architecture for extensibility:

```typescript
// Plugin system for extensibility
export interface Plugin {
  name: string;
  version: string;
  dependencies?: string[];
  initialize(context: PluginContext): Promise<void>;
  destroy(): Promise<void>;
}

export class PluginManager {
  private plugins = new Map<string, Plugin>();
  private pluginRegistry = new PluginRegistry();

  async loadPlugin(pluginName: string): Promise<void> {
    const plugin = await this.pluginRegistry.getPlugin(pluginName);
    await plugin.initialize(this.createPluginContext());
    this.plugins.set(pluginName, plugin);
  }
}
```

## Component Architecture

### Core Components

#### 1. Query Engine
The Query Engine serves as the central orchestrator for all AI interactions:

```typescript
export class QueryEngine {
  private outerLoop: OuterLoopOrchestrator;
  private innerLoop: InnerLoopExecutor;
  private contextManager: ContextManager;
  private toolRegistry: ToolRegistry;
  private permissionEngine: PermissionEngine;

  async query(input: string, context: QueryContext): Promise<QueryResult> {
    // Outer loop handles session management and orchestration
    const session = await this.outerLoop.createSession(context);
    
    // Inner loop handles actual AI execution
    const result = await this.innerLoop.execute(input, session);
    
    // Context management ensures optimal token usage
    await this.contextManager.updateContext(session, result);
    
    return result;
  }
}
```

#### 2. Tool System
The Tool System provides a unified interface for all external interactions:

```typescript
export class ToolSystem {
  private tools = new Map<string, Tool>();
  private toolValidator = new ToolValidator();
  private securityFramework = new SecurityFramework();

  async executeTool(toolName: string, input: ToolInput): Promise<ToolResult> {
    // Validate tool input
    await this.toolValidator.validateInput(toolName, input);
    
    // Check permissions
    await this.securityFramework.checkPermissions(toolName, input);
    
    // Execute tool
    const tool = this.tools.get(toolName);
    return await tool.execute(input);
  }
}
```

#### 3. Permission System
The Permission System ensures safe and controlled tool execution:

```typescript
export class PermissionEngine {
  private permissionRules = new Map<string, PermissionRule[]>();
  private riskAssessor = new RiskAssessor();
  private userInterface = new UserInterface();

  async checkPermissions(toolName: string, input: ToolInput): Promise<PermissionResult> {
    // Assess risk level
    const riskLevel = await this.riskAssessor.assessRisk(toolName, input);
    
    // Apply permission rules
    const rules = this.permissionRules.get(toolName) || [];
    const result = await this.applyRules(rules, input, riskLevel);
    
    // Request user approval if needed
    if (result.requiresApproval) {
      const userDecision = await this.userInterface.requestApproval(result);
      result.approved = userDecision.approved;
    }
    
    return result;
  }
}
```

### Data Flow Architecture

#### Query Processing Flow
```mermaid
sequenceDiagram
    participant User
    participant UI
    participant QueryEngine
    participant OuterLoop
    participant InnerLoop
    participant ToolSystem
    participant PermissionSystem
    participant AI

    User->>UI: Input query
    UI->>QueryEngine: Process query
    QueryEngine->>OuterLoop: Create session
    OuterLoop->>InnerLoop: Execute query
    InnerLoop->>ToolSystem: Use tools
    ToolSystem->>PermissionSystem: Check permissions
    PermissionSystem-->>ToolSystem: Permission granted
    ToolSystem-->>InnerLoop: Tool result
    InnerLoop->>AI: Get AI response
    AI-->>InnerLoop: AI response
    InnerLoop-->>OuterLoop: Query result
    OuterLoop-->>QueryEngine: Session result
    QueryEngine-->>UI: Final result
    UI-->>User: Display response
```

#### Tool Execution Flow
```mermaid
sequenceDiagram
    participant AI
    participant ToolSystem
    participant ToolValidator
    participant PermissionEngine
    participant Tool
    participant FileSystem

    AI->>ToolSystem: Execute tool
    ToolSystem->>ToolValidator: Validate input
    ToolValidator-->>ToolSystem: Valid input
    ToolSystem->>PermissionEngine: Check permissions
    PermissionEngine-->>ToolSystem: Permission granted
    ToolSystem->>Tool: Execute
    Tool->>FileSystem: Perform operation
    FileSystem-->>Tool: Operation result
    Tool-->>ToolSystem: Tool result
    ToolSystem-->>AI: Final result
```

## Integration Architecture

### Model Context Protocol (MCP) Integration
Claude Code integrates with MCP for external service connectivity:

```typescript
export class MCPIntegration {
  private transports = new Map<string, Transport>();
  private authentication = new AuthenticationManager();
  private connectionManager = new ConnectionManager();

  async connectToServer(config: MCPServerConfig): Promise<MCPConnection> {
    // Create transport
    const transport = this.createTransport(config.transport);
    
    // Authenticate
    const authResult = await this.authentication.authenticate(config.auth);
    
    // Establish connection
    const connection = await this.connectionManager.connect(transport, authResult);
    
    return connection;
  }

  private createTransport(type: TransportType): Transport {
    switch (type) {
      case 'stdio':
        return new StdioTransport();
      case 'sse':
        return new SSETransport();
      case 'http':
        return new HTTPTransport();
      default:
        throw new Error(`Unknown transport type: ${type}`);
    }
  }
}
```

### Multi-Agent System Integration
The multi-agent system enables complex task decomposition and parallel execution:

```typescript
export class MultiAgentSystem {
  private coordinator = new CoordinatorManager();
  private agentRegistry = new AgentRegistry();
  private communicationManager = new CommunicationManager();

  async executeTask(task: ComplexTask): Promise<TaskResult> {
    // Check if coordinator mode is enabled
    if (this.coordinator.isEnabled()) {
      return await this.coordinator.executeTask(task);
    }

    // Execute with single agent
    const agent = await this.agentRegistry.getAgent(task.agentType);
    return await agent.execute(task);
  }
}
```

## Security Architecture

### Multi-Layer Security Model
Claude Code implements a comprehensive security model with multiple layers:

```typescript
export class SecurityArchitecture {
  private inputSanitizer = new InputSanitizer();
  private semanticAnalyzer = new SemanticAnalyzer();
  private patternMatcher = new PatternMatcher();
  private resourceValidator = new ResourceValidator();
  private behavioralAnalyzer = new BehavioralAnalyzer();

  async validateAction(action: AgentAction): Promise<SecurityValidation> {
    // Layer 1: Input sanitization
    const sanitized = await this.inputSanitizer.sanitize(action);
    
    // Layer 2: Semantic analysis
    const semanticResult = await this.semanticAnalyzer.analyze(sanitized);
    
    // Layer 3: Pattern matching
    const patternResult = await this.patternMatcher.match(sanitized);
    
    // Layer 4: Resource validation
    const resourceResult = await this.resourceValidator.validate(sanitized);
    
    // Layer 5: Behavioral analysis
    const behaviorResult = await this.behavioralAnalyzer.analyze(sanitized);
    
    return this.combineResults([semanticResult, patternResult, resourceResult, behaviorResult]);
  }
}
```

### Isolation Architecture
Claude Code provides multiple isolation levels for agent execution:

```typescript
export class IsolationArchitecture {
  private worktreeIsolation = new WorktreeIsolationManager();
  private containerIsolation = new ContainerIsolationManager();
  private remoteIsolation = new RemoteIsolationManager();

  async createIsolationEnvironment(
    agentId: string,
    isolationMode: IsolationMode
  ): Promise<IsolationEnvironment> {
    switch (isolationMode) {
      case 'worktree':
        return await this.worktreeIsolation.create(agentId);
      case 'container':
        return await this.containerIsolation.create(agentId);
      case 'remote':
        return await this.remoteIsolation.create(agentId);
      default:
        throw new Error(`Unknown isolation mode: ${isolationMode}`);
    }
  }
}
```

## Performance Architecture

### Caching Strategy
Claude Code implements a multi-level caching strategy for optimal performance:

```typescript
export class CachingArchitecture {
  private l1Cache = new MemoryCache(); // Fast, small
  private l2Cache = new DiskCache();   // Slower, large
  private l3Cache = new NetworkCache(); // Slowest, distributed

  async get(key: string): Promise<any> {
    // Try L1 cache first
    let result = await this.l1Cache.get(key);
    if (result) return result;

    // Try L2 cache
    result = await this.l2Cache.get(key);
    if (result) {
      await this.l1Cache.set(key, result); // Promote to L1
      return result;
    }

    // Try L3 cache
    result = await this.l3Cache.get(key);
    if (result) {
      await this.l2Cache.set(key, result); // Promote to L2
      await this.l1Cache.set(key, result); // Promote to L1
      return result;
    }

    return null;
  }
}
```

### Resource Management
Claude Code implements sophisticated resource management for optimal performance:

```typescript
export class ResourceArchitecture {
  private resourcePools = new Map<string, ResourcePool>();
  private resourceScheduler = new ResourceScheduler();
  private resourceMonitor = new ResourceMonitor();

  async allocateResources(
    agentId: string,
    requirements: ResourceRequirements
  ): Promise<ResourceAllocation> {
    // Check resource availability
    const availability = await this.checkAvailability(requirements);
    
    if (!availability.available) {
      throw new Error('Insufficient resources');
    }

    // Schedule resource allocation
    const allocation = await this.resourceScheduler.schedule(agentId, requirements);
    
    // Start monitoring
    await this.resourceMonitor.startMonitoring(allocation);
    
    return allocation;
  }
}
```

## Configuration Architecture

### Configuration Management
Claude Code uses a hierarchical configuration system:

```typescript
export class ConfigurationArchitecture {
  private defaultConfig = new DefaultConfig();
  private userConfig = new UserConfig();
  private environmentConfig = new EnvironmentConfig();
  private runtimeConfig = new RuntimeConfig();

  getConfig(path: string): any {
    // Priority order: Runtime > Environment > User > Default
    const value = 
      this.runtimeConfig.get(path) ||
      this.environmentConfig.get(path) ||
      this.userConfig.get(path) ||
      this.defaultConfig.get(path);
    
    return value;
  }

  setConfig(path: string, value: any, scope: ConfigScope = 'runtime'): void {
    switch (scope) {
      case 'runtime':
        this.runtimeConfig.set(path, value);
        break;
      case 'user':
        this.userConfig.set(path, value);
        break;
      case 'environment':
        this.environmentConfig.set(path, value);
        break;
    }
  }
}
```

### Feature Flag System
Claude Code implements a feature flag system for gradual rollouts:

```typescript
export class FeatureFlagArchitecture {
  private flags = new Map<string, FeatureFlag>();
  private flagEvaluator = new FlagEvaluator();

  isEnabled(featureName: string, context?: FeatureContext): boolean {
    const flag = this.flags.get(featureName);
    if (!flag) return false;

    return this.flagEvaluator.evaluate(flag, context);
  }

  async updateFlags(): Promise<void> {
    // Update flags from remote configuration
    const remoteFlags = await this.fetchRemoteFlags();
    
    for (const flag of remoteFlags) {
      this.flags.set(flag.name, flag);
    }
  }
}
```

## Monitoring Architecture

### Observability Stack
Claude Code implements a comprehensive observability stack:

```typescript
export class MonitoringArchitecture {
  private metricsCollector = new MetricsCollector();
  private loggingSystem = new LoggingSystem();
  private tracingSystem = new TracingSystem();
  private alertingSystem = new AlertingSystem();

  recordMetric(name: string, value: number, tags?: Record<string, string>): void {
    this.metricsCollector.record(name, value, tags);
  }

  log(level: LogLevel, message: string, context?: any): void {
    this.loggingSystem.log(level, message, context);
  }

  startTrace(operationName: string): Trace {
    return this.tracingSystem.startTrace(operationName);
  }

  checkAlerts(): void {
    const alerts = this.metricsCollector.checkAlerts();
    for (const alert of alerts) {
      this.alertingSystem.sendAlert(alert);
    }
  }
}
```

## Research Implications

### 1. Architectural Patterns
- **Modular Design**: Clear separation of concerns with well-defined interfaces
- **Event-Driven Architecture**: Loose coupling through event-based communication
- **Plugin System**: Extensible architecture supporting third-party extensions
- **Multi-Layer Security**: Comprehensive security model with multiple validation layers

### 2. Integration Patterns
- **MCP Integration**: Standardized protocol for external service connectivity
- **Multi-Agent System**: Complex task decomposition and parallel execution
- **Tool System**: Unified interface for diverse tool interactions
- **Permission System**: Fine-grained access control with user approval

### 3. Performance Engineering
- **Multi-Level Caching**: Hierarchical caching for optimal performance
- **Resource Management**: Sophisticated resource allocation and monitoring
- **Configuration Management**: Hierarchical configuration with feature flags
- **Observability Stack**: Comprehensive monitoring and alerting system

---

**File Reference**: `restored-src/src/`, `restored-src/src/App.tsx`, `restored-src/src/QueryEngine.ts`  
**Analysis Confidence**: High (direct source observation)  
**Related Components**: All system components and their interactions

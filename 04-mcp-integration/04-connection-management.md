# Connection Management

## Introduction

Claude Code implements sophisticated connection management for MCP servers, including lifecycle management, pooling, health monitoring, and automatic recovery. This ensures reliable and efficient communication with multiple MCP servers.

## Connection Lifecycle

### Connection States
```typescript
// MCP connection state management
export enum ConnectionState {
  DISCONNECTED = 'disconnected',
  CONNECTING = 'connecting',
  CONNECTED = 'connected',
  AUTHENTICATING = 'authenticating',
  READY = 'ready',
  ERROR = 'error',
  RECONNECTING = 'reconnecting',
  CLOSING = 'closing'
}

export interface MCPConnection {
  id: string;
  config: McpServerConfig;
  transport: Transport;
  client: Client;
  state: ConnectionState;
  capabilities: ServerCapabilities;
  serverInfo?: ServerInfo;
  lastActivity: Date;
  lastError?: Error;
  metrics: ConnectionMetrics;
  createdAt: Date;
  connectedAt?: Date;
}

interface ConnectionMetrics {
  messagesSent: number;
  messagesReceived: number;
  bytesTransferred: number;
  errors: number;
  reconnections: number;
  uptime: number;
  averageLatency: number;
}
```

### Connection Manager
```typescript
// Central connection management
export class MCPConnectionManager {
  private connections = new Map<string, MCPConnection>();
  private connectionStates = new Map<string, ConnectionState>();
  private healthMonitors = new Map<string, HealthMonitor>();
  private reconnectionStrategies = new Map<string, ReconnectionStrategy>();

  constructor(
    private config: ConnectionManagerConfig,
    private eventEmitter: EventEmitter
  ) {
    this.initializeReconnectionStrategies();
  }

  async createConnection(config: McpServerConfig): Promise<MCPConnection> {
    const connectionId = generateConnectionId();
    
    try {
      // Create connection object
      const connection: MCPConnection = {
        id: connectionId,
        config,
        transport: null!,
        client: null!,
        state: ConnectionState.DISCONNECTED,
        capabilities: {},
        lastActivity: new Date(),
        createdAt: new Date(),
        metrics: this.initializeMetrics()
      };

      this.connections.set(connectionId, connection);
      this.connectionStates.set(connectionId, ConnectionState.DISCONNECTED);

      // Initialize connection
      await this.initializeConnection(connection);

      // Setup health monitoring
      this.setupHealthMonitoring(connection);

      // Emit connection created event
      this.eventEmitter.emit('connection:created', connection);

      return connection;

    } catch (error) {
      this.connections.delete(connectionId);
      this.connectionStates.delete(connectionId);
      throw new ConnectionError(`Failed to create connection: ${error.message}`, error);
    }
  }

  private async initializeConnection(connection: MCPConnection): Promise<void> {
    this.updateConnectionState(connection, ConnectionState.CONNECTING);

    try {
      // 1. Create transport
      connection.transport = await TransportFactory.create(connection.config);
      
      // 2. Create client
      connection.client = new Client({
        name: 'claude-code',
        version: '2.1.88'
      }, {
        capabilities: CLIENT_CAPABILITIES
      });

      // 3. Setup transport event handlers
      this.setupTransportHandlers(connection);

      // 4. Connect transport
      await connection.transport.start();
      
      // 5. Connect client
      await connection.client.connect(connection.transport);

      this.updateConnectionState(connection, ConnectionState.CONNECTED);
      connection.connectedAt = new Date();

      // 6. Initialize and negotiate capabilities
      await this.initializeClient(connection);

      this.updateConnectionState(connection, ConnectionState.READY);

    } catch (error) {
      this.updateConnectionState(connection, ConnectionState.ERROR);
      connection.lastError = error as Error;
      throw error;
    }
  }

  private async initializeClient(connection: MCPConnection): Promise<void> {
    this.updateConnectionState(connection, ConnectionState.AUTHENTICATING);

    // Initialize connection
    const initResult = await connection.client.initialize({
      protocolVersion: '2024-11-05',
      capabilities: CLIENT_CAPABILITIES,
      clientInfo: {
        name: 'claude-code',
        version: '2.1.88'
      }
    });

    // Store server capabilities and info
    connection.capabilities = initResult.capabilities || {};
    connection.serverInfo = initResult.serverInfo;

    // Log successful initialization
    logMCPEvent(`Connection initialized: ${connection.config.name}`, {
      connectionId: connection.id,
      serverInfo: connection.serverInfo,
      capabilities: connection.capabilities
    });
  }

  private setupTransportHandlers(connection: MCPConnection): void {
    connection.transport.onmessage = (message) => {
      this.handleMessage(connection, message);
    };

    connection.transport.onclose = () => {
      this.handleTransportClose(connection);
    };

    connection.transport.onerror = (error) => {
      this.handleTransportError(connection, error);
    };
  }

  private handleTransportClose(connection: MCPConnection): void {
    logMCPEvent(`Transport closed: ${connection.config.name}`, {
      connectionId: connection.id,
      state: connection.state
    });

    if (connection.state === ConnectionState.READY) {
      // Unexpected close - attempt reconnection
      this.attemptReconnection(connection);
    } else {
      this.updateConnectionState(connection, ConnectionState.DISCONNECTED);
    }
  }

  private handleTransportError(connection: MCPConnection, error: Error): void {
    logMCPError(`Transport error: ${connection.config.name}`, error);
    
    connection.lastError = error;
    connection.metrics.errors++;
    
    this.updateConnectionState(connection, ConnectionState.ERROR);
    this.attemptReconnection(connection);
  }
}
```

## Health Monitoring

### Health Monitor
```typescript
// Connection health monitoring
export class HealthMonitor {
  private healthChecks = new Map<string, HealthCheck>();
  private checkInterval: NodeJS.Timeout;
  private lastCheck = new Map<string, Date>();

  constructor(
    private connection: MCPConnection,
    private config: HealthMonitorConfig
  ) {
    this.initializeHealthChecks();
    this.startMonitoring();
  }

  private initializeHealthChecks(): void {
    // Connection health check
    this.healthChecks.set('connection', {
      name: 'connection',
      check: async () => this.checkConnectionHealth(),
      interval: 30000, // 30 seconds
      timeout: 5000
    });

    // Latency health check
    this.healthChecks.set('latency', {
      name: 'latency',
      check: async () => this.checkLatency(),
      interval: 60000, // 1 minute
      timeout: 3000
    });

    // Capability health check
    this.healthChecks.set('capabilities', {
      name: 'capabilities',
      check: async () => this.checkCapabilities(),
      interval: 300000, // 5 minutes
      timeout: 10000
    });

    // Resource health check
    this.healthChecks.set('resources', {
      name: 'resources',
      check: async () => this.checkResources(),
      interval: 120000, // 2 minutes
      timeout: 15000
    });
  }

  private startMonitoring(): void {
    this.checkInterval = setInterval(async () => {
      await this.performHealthChecks();
    }, 10000); // Check every 10 seconds
  }

  private async performHealthChecks(): Promise<void> {
    const now = new Date();
    
    for (const [checkName, healthCheck] of this.healthChecks) {
      const lastCheck = this.lastCheck.get(checkName);
      
      // Check if it's time to run this check
      if (!lastCheck || (now.getTime() - lastCheck.getTime()) >= healthCheck.interval) {
        try {
          await this.runHealthCheck(checkName, healthCheck);
          this.lastCheck.set(checkName, now);
        } catch (error) {
          logMCPError(`Health check failed: ${checkName}`, error);
        }
      }
    }
  }

  private async runHealthCheck(
    checkName: string,
    healthCheck: HealthCheck
  ): Promise<HealthCheckResult> {
    const startTime = Date.now();
    
    try {
      // Run check with timeout
      const result = await Promise.race([
        healthCheck.check(),
        this.timeoutAfter(healthCheck.timeout)
      ]);

      const latency = Date.now() - startTime;
      
      const healthResult: HealthCheckResult = {
        name: checkName,
        status: 'healthy',
        latency,
        timestamp: new Date(),
        details: result
      };

      // Handle unhealthy results
      if (!result.healthy) {
        healthResult.status = 'unhealthy';
        await this.handleUnhealthyCheck(checkName, healthResult);
      }

      return healthResult;

    } catch (error) {
      const latency = Date.now() - startTime;
      
      return {
        name: checkName,
        status: 'error',
        latency,
        timestamp: new Date(),
        error: error as Error
      };
    }
  }

  private async checkConnectionHealth(): Promise<HealthCheckData> {
    const transport = this.connection.transport;
    
    return {
      healthy: transport && this.connection.state === ConnectionState.READY,
      details: {
        state: this.connection.state,
        transportType: this.connection.config.type,
        lastActivity: this.connection.lastActivity
      }
    };
  }

  private async checkLatency(): Promise<HealthCheckData> {
    const startTime = Date.now();
    
    try {
      // Send ping request
      await this.connection.client.ping();
      const latency = Date.now() - startTime;
      
      const healthy = latency < 1000; // 1 second threshold
      const averageLatency = this.calculateAverageLatency(latency);
      
      return {
        healthy: healthy && averageLatency < 500,
        details: {
          currentLatency: latency,
          averageLatency,
          latencyHistory: this.getLatencyHistory()
        }
      };
      
    } catch (error) {
      return {
        healthy: false,
        error: error as Error
      };
    }
  }

  private async checkCapabilities(): Promise<HealthCheckData> {
    try {
      // Verify capabilities are still valid
      const currentCapabilities = this.connection.capabilities;
      
      return {
        healthy: currentCapabilities && Object.keys(currentCapabilities).length > 0,
        details: {
          capabilities: currentCapabilities,
          capabilityCount: Object.keys(currentCapabilities).length
        }
      };
      
    } catch (error) {
      return {
        healthy: false,
        error: error as Error
      };
    }
  }

  private async checkResources(): Promise<HealthCheckData> {
    try {
      // Check if resources are accessible
      if (this.connection.capabilities.resources) {
        const resources = await this.connection.client.listResources();
        
        return {
          healthy: true,
          details: {
            resourceCount: resources.resources.length,
            resourceTypes: this.getResourceTypes(resources.resources)
          }
        };
      }
      
      return { healthy: true };
      
    } catch (error) {
      return {
        healthy: false,
        error: error as Error
      };
    }
  }

  private async handleUnhealthyCheck(
    checkName: string,
    result: HealthCheckResult
  ): Promise<void> {
    logMCPEvent(`Unhealthy health check: ${checkName}`, {
      connectionId: this.connection.id,
      status: result.status,
      latency: result.latency,
      error: result.error
    });

    // Attempt recovery based on check type
    switch (checkName) {
      case 'connection':
        await this.handleConnectionUnhealthy();
        break;
      case 'latency':
        await this.handleLatencyUnhealthy(result);
        break;
      case 'capabilities':
        await this.handleCapabilitiesUnhealthy();
        break;
      case 'resources':
        await this.handleResourcesUnhealthy();
        break;
    }
  }

  private async handleConnectionUnhealthy(): Promise<void> {
    // Connection is unhealthy - attempt reconnection
    await this.connectionManager.attemptReconnection(this.connection);
  }

  private async handleLatencyUnhealthy(result: HealthCheckResult): Promise<void> {
    // High latency - log warning
    if (result.latency > 5000) { // 5 seconds
      logMCPWarning(`High latency detected: ${result.latency}ms`, {
        connectionId: this.connection.id
      });
    }
  }

  private async handleCapabilitiesUnhealthy(): Promise<void> {
    // Capabilities issue - try to refresh
    try {
      await this.connectionManager.refreshCapabilities(this.connection);
    } catch (error) {
      logMCPError('Failed to refresh capabilities', error);
    }
  }

  private async handleResourcesUnhealthy(): Promise<void> {
    // Resources issue - log warning
    logMCPWarning('Resource access issues detected', {
      connectionId: this.connection.id
    });
  }

  stop(): void {
    if (this.checkInterval) {
      clearInterval(this.checkInterval);
      this.checkInterval = null;
    }
  }
}
```

## Reconnection Strategy

### Reconnection Manager
```typescript
// Reconnection strategy management
export class ReconnectionManager {
  private strategies = new Map<string, ReconnectionStrategy>();
  private reconnectionAttempts = new Map<string, number>();
  private lastReconnection = new Map<string, Date>();

  constructor() {
    this.initializeStrategies();
  }

  private initializeStrategies(): void {
    // Exponential backoff strategy
    this.strategies.set('exponential_backoff', {
      name: 'exponential_backoff',
      calculateDelay: (attempt) => {
        const baseDelay = 1000; // 1 second
        const maxDelay = 60000; // 1 minute
        const delay = Math.min(baseDelay * Math.pow(2, attempt), maxDelay);
        return delay + Math.random() * 1000; // Add jitter
      },
      maxAttempts: 10,
      resetAfter: 300000 // 5 minutes
    });

    // Linear backoff strategy
    this.strategies.set('linear_backoff', {
      name: 'linear_backoff',
      calculateDelay: (attempt) => {
        const baseDelay = 2000; // 2 seconds
        const maxDelay = 30000; // 30 seconds
        return Math.min(baseDelay * attempt, maxDelay);
      },
      maxAttempts: 15,
      resetAfter: 600000 // 10 minutes
    });

    // Fixed delay strategy
    this.strategies.set('fixed_delay', {
      name: 'fixed_delay',
      calculateDelay: () => 5000, // 5 seconds
      maxAttempts: 20,
      resetAfter: 900000 // 15 minutes
    });

    // Immediate reconnection strategy
    this.strategies.set('immediate', {
      name: 'immediate',
      calculateDelay: () => 0,
      maxAttempts: 3,
      resetAfter: 60000 // 1 minute
    });
  }

  async attemptReconnection(
    connection: MCPConnection,
    strategy: ReconnectionStrategy = this.strategies.get('exponential_backoff')!
  ): Promise<boolean> {
    const connectionId = connection.id;
    const attempts = this.reconnectionAttempts.get(connectionId) || 0;
    
    // Check if we should reset attempts
    const lastReconnection = this.lastReconnection.get(connectionId);
    if (lastReconnection && 
        Date.now() - lastReconnection.getTime() > strategy.resetAfter) {
      this.reconnectionAttempts.set(connectionId, 0);
    }

    // Check max attempts
    if (attempts >= strategy.maxAttempts) {
      logMCPError(`Max reconnection attempts exceeded: ${connection.config.name}`, {
        connectionId,
        attempts,
        maxAttempts: strategy.maxAttempts
      });
      return false;
    }

    // Calculate delay
    const delay = strategy.calculateDelay(attempts);
    
    logMCPEvent(`Attempting reconnection: ${connection.config.name}`, {
      connectionId,
      attempt: attempts + 1,
      delay,
      strategy: strategy.name
    });

    // Wait before reconnection
    if (delay > 0) {
      await this.sleep(delay);
    }

    try {
      // Attempt reconnection
      await this.performReconnection(connection);
      
      // Success - reset attempts
      this.reconnectionAttempts.set(connectionId, 0);
      this.lastReconnection.delete(connectionId);
      
      logMCPEvent(`Reconnection successful: ${connection.config.name}`, {
        connectionId,
        attempts: attempts + 1
      });
      
      return true;

    } catch (error) {
      // Failure - increment attempts
      this.reconnectionAttempts.set(connectionId, attempts + 1);
      this.lastReconnection.set(connectionId, new Date());
      
      logMCPError(`Reconnection failed: ${connection.config.name}`, error);
      
      // Schedule next attempt
      setTimeout(() => {
        this.attemptReconnection(connection, strategy);
      }, delay);
      
      return false;
    }
  }

  private async performReconnection(connection: MCPConnection): Promise<void> {
    // Close existing connection
    if (connection.transport) {
      await connection.transport.close();
    }

    // Reset connection state
    connection.state = ConnectionState.RECONNECTING;
    connection.lastError = undefined;

    // Reinitialize connection
    await this.connectionManager.initializeConnection(connection);
  }

  private sleep(ms: number): Promise<void> {
    return new Promise(resolve => setTimeout(resolve, ms));
  }

  getStrategy(name: string): ReconnectionStrategy | undefined {
    return this.strategies.get(name);
  }

  resetAttempts(connectionId: string): void {
    this.reconnectionAttempts.delete(connectionId);
    this.lastReconnection.delete(connectionId);
  }
}
```

## Connection Pooling

### Connection Pool
```typescript
// Connection pooling for efficiency
export class MCPConnectionPool {
  private pools = new Map<string, Pool>();
  private maxPoolSize = 10;
  private idleTimeout = 300000; // 5 minutes

  constructor(private connectionManager: MCPConnectionManager) {}

  async getConnection(config: McpServerConfig): Promise<MCPConnection> {
    const poolKey = this.getPoolKey(config);
    
    if (!this.pools.has(poolKey)) {
      this.pools.set(poolKey, new Pool(poolKey, this.maxPoolSize, this.idleTimeout));
    }

    const pool = this.pools.get(poolKey)!;
    return pool.getConnection(config, this.connectionManager);
  }

  releaseConnection(connection: MCPConnection): void {
    const poolKey = this.getPoolKey(connection.config);
    const pool = this.pools.get(poolKey);
    
    if (pool) {
      pool.releaseConnection(connection);
    }
  }

  private getPoolKey(config: McpServerConfig): string {
    return `${config.type}:${config.url || 'local'}:${config.name}`;
  }

  async closeAll(): Promise<void> {
    const closePromises = Array.from(this.pools.values()).map(pool => pool.close());
    await Promise.all(closePromises);
    this.pools.clear();
  }
}

class Pool {
  private available: MCPConnection[] = [];
  private active = new Set<MCPConnection>();
  private lastUsed = new Map<string, Date>();

  constructor(
    private poolKey: string,
    private maxSize: number,
    private idleTimeout: number
  ) {}

  async getConnection(
    config: McpServerConfig,
    connectionManager: MCPConnectionManager
  ): Promise<MCPConnection> {
    // Try to reuse existing connection
    if (this.available.length > 0) {
      const connection = this.available.pop()!;
      
      // Check if connection is still healthy
      if (await this.isConnectionHealthy(connection)) {
        this.active.add(connection);
        this.lastUsed.set(connection.id, new Date());
        return connection;
      } else {
        // Connection is unhealthy - close it
        await this.closeConnection(connection);
      }
    }

    // Create new connection if pool not full
    if (this.active.size < this.maxSize) {
      const connection = await connectionManager.createConnection(config);
      this.active.add(connection);
      this.lastUsed.set(connection.id, new Date());
      return connection;
    }

    // Wait for available connection
    return new Promise((resolve, reject) => {
      const checkInterval = setInterval(() => {
        if (this.available.length > 0) {
          clearInterval(checkInterval);
          const connection = this.available.pop()!;
          this.active.add(connection);
          this.lastUsed.set(connection.id, new Date());
          resolve(connection);
        }
      }, 100);

      // Timeout after 30 seconds
      setTimeout(() => {
        clearInterval(checkInterval);
        reject(new Error('Pool timeout'));
      }, 30000);
    });
  }

  releaseConnection(connection: MCPConnection): void {
    if (this.active.has(connection)) {
      this.active.delete(connection);
      this.available.push(connection);
      this.lastUsed.set(connection.id, new Date());
    }
  }

  async close(): Promise<void> {
    // Close all connections
    const allConnections = [...this.available, ...Array.from(this.active)];
    
    const closePromises = allConnections.map(async (connection) => {
      await this.closeConnection(connection);
    });

    await Promise.all(closePromises);
    
    this.available.length = 0;
    this.active.clear();
    this.lastUsed.clear();
  }

  private async isConnectionHealthy(connection: MCPConnection): Promise<boolean> {
    return connection.state === ConnectionState.READY &&
           Date.now() - connection.lastActivity.getTime() < this.idleTimeout;
  }

  private async closeConnection(connection: MCPConnection): Promise<void> {
    if (connection.transport) {
      await connection.transport.close();
    }
  }
}
```

## Research Implications

### 1. Connection Lifecycle
- **State Management**: Comprehensive connection state tracking
- **Health Monitoring**: Proactive health checks and monitoring
- **Graceful Shutdown**: Proper connection cleanup and resource management
- **Event-Driven**: Reactive connection event handling

### 2. Reliability Engineering
- **Reconnection Strategies**: Multiple reconnection algorithms
- **Connection Pooling**: Efficient resource utilization
- **Error Recovery**: Robust error handling and recovery
- **Performance Optimization**: Latency monitoring and optimization

### 3. Scalability Architecture
- **Resource Management**: Efficient connection resource utilization
- **Load Balancing**: Connection distribution and load management
- **Monitoring Integration**: Comprehensive metrics and monitoring
- **Adaptive Behavior**: Dynamic adjustment based on conditions

---

**File Reference**: `restored-src/src/services/mcp/connection/`  
**Analysis Confidence**: High (direct source observation)  
**Related Components**: `services/mcp/client.ts`, `utils/mcp/`

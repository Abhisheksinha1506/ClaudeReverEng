# Transport Implementations

## Introduction

Claude Code implements multiple MCP transport mechanisms to support different deployment scenarios and communication patterns. Each transport is optimized for specific use cases while maintaining a consistent interface.

## Transport Layer Architecture

### Transport Interface
```typescript
// Base transport interface
export interface Transport {
  start(): Promise<void>;
  close(): Promise<void>;
  send(message: JSONRPCMessage): Promise<void>;
  onmessage?: (message: JSONRPCMessage) => void;
  onclose?: () => void;
 .onerror?: (error: Error) => void;
}

// Transport factory
export class TransportFactory {
  static async create(config: McpServerConfig): Promise<Transport> {
    switch (config.type) {
      case 'stdio':
        return new StdioClientTransport(config);
      case 'sse':
        return new SSEClientTransport(config);
      case 'http':
        return new StreamableHTTPClientTransport(config);
      case 'ws':
        return new WebSocketTransport(config);
      case 'ide-stdio':
        return new IDEStdioTransport(config);
      case 'ide-ws':
        return new IDEWebSocketTransport(config);
      default:
        throw new Error(`Unsupported transport type: ${config.type}`);
    }
  }
}
```

## 1. Stdio Transport (Local Process Execution)

### Configuration
```typescript
// Stdio transport configuration
export const McpStdioServerConfigSchema = z.object({
  type: z.literal('stdio').optional(),
  command: z.string().min(1, 'Command cannot be empty'),
  args: z.array(z.string()).default([]),
  env: z.record(z.string(), z.string()).optional(),
  cwd: z.string().optional(),
  timeout: z.number().default(30000),
  retries: z.number().default(3)
});
```

### Implementation
```typescript
// Stdio client transport for local process execution
export class StdioClientTransport extends Transport {
  private serverProcess: ChildProcess;
  private reader: Readable;
  private writer: Writable;
  private pendingRequests = new Map<string, PendingRequest>();
  private messageId = 0;

  constructor(private config: McpStdioServerConfig) {
    super();
  }

  async start(): Promise<void> {
    // Spawn server process
    this.serverProcess = spawn(this.config.command, this.config.args, {
      env: { ...process.env, ...this.config.env },
      cwd: this.config.cwd || process.cwd(),
      stdio: ['pipe', 'pipe', 'pipe']
    });

    // Setup communication channels
    this.reader = this.serverProcess.stdout!;
    this.writer = this.serverProcess.stdin!;

    // Start message handling
    this.startMessageHandling();
    this.setupProcessMonitoring();
  }

  private startMessageHandling(): void {
    let buffer = '';
    
    this.reader.on('data', (data) => {
      buffer += data.toString();
      
      // Process complete messages
      const lines = buffer.split('\n');
      buffer = lines.pop() || '';
      
      for (const line of lines) {
        if (line.trim()) {
          try {
            const message = JSON.parse(line);
            this.handleMessage(message);
          } catch (error) {
            this.onerror?.(new Error(`Invalid JSON: ${line}`));
          }
        }
      }
    });
  }

  private setupProcessMonitoring(): void {
    this.serverProcess.on('error', (error) => {
      this.onerror?.(error);
    });

    this.serverProcess.on('close', (code, signal) => {
      this.onclose?.();
    });

    // Handle process timeout
    if (this.config.timeout) {
      setTimeout(() => {
        if (!this.serverProcess.killed) {
          this.serverProcess.kill('SIGTERM');
        }
      }, this.config.timeout);
    }
  }

  async send(message: JSONRPCMessage): Promise<void> {
    const jsonMessage = JSON.stringify(message) + '\n';
    this.writer.write(jsonMessage);
  }

  private handleMessage(message: JSONRPCMessage): void {
    if (this.onmessage) {
      this.onmessage(message);
    }
  }

  async close(): Promise<void> {
    if (this.serverProcess && !this.serverProcess.killed) {
      this.serverProcess.kill('SIGTERM');
      
      // Wait for graceful shutdown
      await new Promise<void>((resolve) => {
        this.serverProcess.on('close', () => resolve());
        setTimeout(() => resolve(), 5000); // Force close after 5s
      });
    }
  }
}
```

### Use Cases
- **Local tool servers**: High-performance local execution
- **Development environment**: Direct process communication
- **Secure isolated execution**: Process-level isolation
- **Resource-intensive operations**: Native performance

## 2. SSE Transport (Server-Sent Events)

### Configuration
```typescript
// SSE transport configuration
export const McpSSEServerConfigSchema = z.object({
  type: z.literal('sse'),
  url: z.string().url(),
  headers: z.record(z.string(), z.string()).optional(),
  timeout: z.number().default(30000),
  retries: z.number().default(3),
  reconnectInterval: z.number().default(5000)
});
```

### Implementation
```typescript
// SSE client transport for server-sent events
export class SSEClientTransport extends Transport {
  private eventSource: EventSource | null = null;
  private pendingRequests = new Map<string, PendingRequest>();
  private messageId = 0;
  private reconnectTimer: NodeJS.Timeout | null = null;

  constructor(private config: McpSSEServerConfig) {
    super();
  }

  async start(): Promise<void> {
    await this.connect();
  }

  private async connect(): Promise<void> {
    try {
      // Create EventSource with headers
      this.eventSource = new EventSource(this.config.url, {
        withCredentials: false
      });

      // Setup event handlers
      this.eventSource.onopen = () => {
        this.onconnected?.();
      };

      this.eventSource.onmessage = (event) => {
        try {
          const message = JSON.parse(event.data);
          this.handleMessage(message);
        } catch (error) {
          this.onerror?.(new Error(`Invalid SSE message: ${event.data}`));
        }
      };

      this.eventSource.onerror = (error) => {
        this.onerror?.(new Error('SSE connection error'));
        this.scheduleReconnect();
      };

    } catch (error) {
      this.onerror?.(error as Error);
      this.scheduleReconnect();
    }
  }

  async send(message: JSONRPCMessage): Promise<void> {
    if (!this.eventSource || this.eventSource.readyState !== EventSource.OPEN) {
      throw new Error('SSE connection not ready');
    }

    // For SSE, we need to use HTTP POST for sending messages
    await this.sendViaHTTP(message);
  }

  private async sendViaHTTP(message: JSONRPCMessage): Promise<void> {
    try {
      const response = await fetch(this.config.url, {
        method: 'POST',
        headers: {
          'Content-Type': 'application/json',
          ...this.config.headers
        },
        body: JSON.stringify(message)
      });

      if (!response.ok) {
        throw new Error(`HTTP ${response.status}: ${response.statusText}`);
      }

    } catch (error) {
      this.onerror?.(error as Error);
      throw error;
    }
  }

  private scheduleReconnect(): void {
    if (this.reconnectTimer) return;

    this.reconnectTimer = setTimeout(() => {
      this.reconnectTimer = null;
      this.connect();
    }, this.config.reconnectInterval);
  }

  private handleMessage(message: JSONRPCMessage): void {
    if (this.onmessage) {
      this.onmessage(message);
    }
  }

  async close(): Promise<void> {
    if (this.reconnectTimer) {
      clearTimeout(this.reconnectTimer);
      this.reconnectTimer = null;
    }

    if (this.eventSource) {
      this.eventSource.close();
      this.eventSource = null;
    }
  }
}
```

### Use Cases
- **Remote MCP servers**: Web-based server communication
- **Cloud services**: Scalable serverless deployments
- **Real-time updates**: Continuous data streaming
- **Web applications**: Browser-compatible communication

## 3. HTTP Transport (REST API)

### Configuration
```typescript
// HTTP transport configuration
export const McpHTTPServerConfigSchema = z.object({
  type: z.literal('http'),
  url: z.string().url(),
  headers: z.record(z.string(), z.string()).optional(),
  timeout: z.number().default(30000),
  retries: z.number().default(3),
  pollingInterval: z.number().default(1000)
});
```

### Implementation
```typescript
// HTTP client transport for REST API communication
export class StreamableHTTPClientTransport extends Transport {
  private baseUrl: string;
  private headers: Record<string, string>;
  private pollingTimer: NodeJS.Timeout | null = null;
  private messageId = 0;
  private pendingRequests = new Map<string, PendingRequest>();

  constructor(private config: McpHTTPServerConfig) {
    super();
    this.baseUrl = config.url;
    this.headers = {
      'Content-Type': 'application/json',
      ...config.headers
    };
  }

  async start(): Promise<void> {
    // Start polling for messages
    this.startPolling();
  }

  private startPolling(): void {
    const poll = async () => {
      try {
        const response = await fetch(`${this.baseUrl}/messages`, {
          method: 'GET',
          headers: this.headers
        });

        if (response.ok) {
          const messages = await response.json();
          for (const message of messages) {
            this.handleMessage(message);
          }
        }
      } catch (error) {
        this.onerror?.(error as Error);
      }

      // Schedule next poll
      this.pollingTimer = setTimeout(poll, this.config.pollingInterval);
    };

    poll();
  }

  async send(message: JSONRPCMessage): Promise<void> {
    try {
      const response = await fetch(`${this.baseUrl}/message`, {
        method: 'POST',
        headers: this.headers,
        body: JSON.stringify(message)
      });

      if (!response.ok) {
        throw new Error(`HTTP ${response.status}: ${response.statusText}`);
      }

    } catch (error) {
      this.onerror?.(error as Error);
      throw error;
    }
  }

  private handleMessage(message: JSONRPCMessage): void {
    if (this.onmessage) {
      this.onmessage(message);
    }
  }

  async close(): Promise<void> {
    if (this.pollingTimer) {
      clearTimeout(this.pollingTimer);
      this.pollingTimer = null;
    }
  }
}
```

### Use Cases
- **RESTful APIs**: Standard HTTP communication
- **Firewall-friendly**: HTTP/HTTPS port compatibility
- **Simple deployment**: Easy server setup
- **Request-response**: Traditional client-server model

## 4. WebSocket Transport

### Configuration
```typescript
// WebSocket transport configuration
export const McpWebSocketServerConfigSchema = z.object({
  type: z.literal('ws'),
  url: z.string().url(),
  headers: z.record(z.string(), z.string()).optional(),
  timeout: z.number().default(30000),
  retries: z.number().default(3),
  pingInterval: z.number().default(30000)
});
```

### Implementation
```typescript
// WebSocket transport for real-time communication
export class WebSocketTransport extends Transport {
  private ws: WebSocket | null = null;
  private pingTimer: NodeJS.Timeout | null = null;
  private reconnectTimer: NodeJS.Timeout | null = null;
  private messageId = 0;
  private pendingRequests = new Map<string, PendingRequest>();

  constructor(private config: McpWebSocketServerConfig) {
    super();
  }

  async start(): Promise<void> {
    await this.connect();
  }

  private async connect(): Promise<void> {
    try {
      this.ws = new WebSocket(this.config.url, [], {
        headers: this.config.headers
      });

      this.ws.onopen = () => {
        this.onconnected?.();
        this.startPing();
      };

      this.ws.onmessage = (event) => {
        try {
          const message = JSON.parse(event.data.toString());
          this.handleMessage(message);
        } catch (error) {
          this.onerror?.(new Error(`Invalid WebSocket message: ${event.data}`));
        }
      };

      this.ws.onerror = (error) => {
        this.onerror?.(new Error('WebSocket connection error'));
        this.scheduleReconnect();
      };

      this.ws.onclose = () => {
        this.onclose?.();
        this.scheduleReconnect();
      };

    } catch (error) {
      this.onerror?.(error as Error);
      this.scheduleReconnect();
    }
  }

  async send(message: JSONRPCMessage): Promise<void> {
    if (!this.ws || this.ws.readyState !== WebSocket.OPEN) {
      throw new Error('WebSocket connection not ready');
    }

    try {
      this.ws.send(JSON.stringify(message));
    } catch (error) {
      this.onerror?.(error as Error);
      throw error;
    }
  }

  private startPing(): void {
    if (this.pingTimer) return;

    this.pingTimer = setInterval(() => {
      if (this.ws && this.ws.readyState === WebSocket.OPEN) {
        this.ws.ping();
      }
    }, this.config.pingInterval);
  }

  private scheduleReconnect(): void {
    if (this.reconnectTimer) return;

    this.reconnectTimer = setTimeout(() => {
      this.reconnectTimer = null;
      this.connect();
    }, 5000);
  }

  private handleMessage(message: JSONRPCMessage): void {
    if (this.onmessage) {
      this.onmessage(message);
    }
  }

  async close(): Promise<void> {
    if (this.pingTimer) {
      clearInterval(this.pingTimer);
      this.pingTimer = null;
    }

    if (this.reconnectTimer) {
      clearTimeout(this.reconnectTimer);
      this.reconnectTimer = null;
    }

    if (this.ws) {
      this.ws.close();
      this.ws = null;
    }
  }
}
```

### Use Cases
- **Real-time communication**: Low-latency bidirectional messaging
- **Interactive applications**: Immediate response requirements
- **Collaborative tools**: Multi-user synchronization
- **Live updates**: Continuous data streaming

## 5. IDE Integration Transports

### IDE Stdio Transport
```typescript
// IDE stdio transport for extension integration
export class IDEStdioTransport extends StdioClientTransport {
  constructor(config: McpSSEIDEServerConfig) {
    super({
      type: 'stdio',
      command: config.command,
      args: config.args,
      env: config.env,
      cwd: config.cwd
    });
  }

  // IDE-specific enhancements
  protected override setupProcessMonitoring(): void {
    super.setupProcessMonitoring();
    
    // Additional IDE-specific monitoring
    this.serverProcess.on('message', (message) => {
      // Handle IDE-specific messages
      this.handleIDEMessage(message);
    });
  }

  private handleIDEMessage(message: any): void {
    // Process IDE-specific communication
    if (message.type === 'ide_notification') {
      // Handle IDE notifications
    }
  }
}
```

### IDE WebSocket Transport
```typescript
// IDE WebSocket transport for extension integration
export class IDEWebSocketTransport extends WebSocketTransport {
  constructor(config: McpWebSocketIDEServerConfig) {
    super({
      type: 'ws',
      url: config.url,
      headers: {
        ...config.headers,
        'X-IDE-Extension': 'claude-code'
      }
    });
  }

  // IDE-specific WebSocket handling
  protected override handleMessage(message: JSONRPCMessage): void {
    // Handle IDE-specific message types
    if (this.isIDEMessage(message)) {
      this.handleIDEMessage(message);
    } else {
      super.handleMessage(message);
    }
  }

  private isIDEMessage(message: JSONRPCMessage): boolean {
    return message.method?.startsWith('ide.');
  }

  private handleIDEMessage(message: JSONRPCMessage): void {
    // Process IDE-specific messages
    switch (message.method) {
      case 'ide.fileChanged':
        this.handleFileChanged(message.params);
        break;
      case 'ide.selectionChanged':
        this.handleSelectionChanged(message.params);
        break;
    }
  }
}
```

## Transport Selection and Optimization

### Transport Selection Logic
```typescript
// Intelligent transport selection
export class TransportSelector {
  static selectOptimalTransport(
    availableConfigs: McpServerConfig[],
    requirements: TransportRequirements
  ): McpServerConfig {
    // Score each transport based on requirements
    const scoredConfigs = availableConfigs.map(config => ({
      config,
      score: this.calculateTransportScore(config, requirements)
    }));

    // Sort by score and return best match
    scoredConfigs.sort((a, b) => b.score - a.score);
    return scoredConfigs[0].config;
  }

  private static calculateTransportScore(
    config: McpServerConfig,
    requirements: TransportRequirements
  ): number {
    let score = 0;

    // Latency requirements
    if (requirements.lowLatency && config.type === 'ws') {
      score += 30;
    } else if (requirements.lowLatency && config.type === 'sse') {
      score += 20;
    }

    // Reliability requirements
    if (requirements.highReliability && config.type === 'http') {
      score += 25;
    } else if (requirements.highReliability && config.type === 'ws') {
      score += 20;
    }

    // Security requirements
    if (requirements.secure && (config.type === 'http' || config.type === 'ws')) {
      score += 20;
    }

    // Performance requirements
    if (requirements.highPerformance && config.type === 'stdio') {
      score += 25;
    }

    // Deployment requirements
    if (requirements.cloudDeployment && config.type !== 'stdio') {
      score += 15;
    }

    return score;
  }
}
```

### Performance Optimization
```typescript
// Transport performance optimization
export class TransportOptimizer {
  private connectionPools = new Map<string, TransportPool>();

  async getOptimizedTransport(
    config: McpServerConfig
  ): Promise<Transport> {
    const poolKey = this.getPoolKey(config);
    
    if (!this.connectionPools.has(poolKey)) {
      this.connectionPools.set(poolKey, new TransportPool(config));
    }

    const pool = this.connectionPools.get(poolKey)!;
    return pool.getTransport();
  }

  private getPoolKey(config: McpServerConfig): string {
    return `${config.type}:${config.url || 'local'}`;
  }
}

class TransportPool {
  private availableTransports: Transport[] = [];
  private activeTransports = new Set<Transport>();
  private maxPoolSize = 5;

  constructor(private config: McpServerConfig) {}

  async getTransport(): Promise<Transport> {
    // Try to reuse existing transport
    if (this.availableTransports.length > 0) {
      const transport = this.availableTransports.pop()!;
      this.activeTransports.add(transport);
      return transport;
    }

    // Create new transport if pool not full
    if (this.activeTransports.size < this.maxPoolSize) {
      const transport = await TransportFactory.create(this.config);
      await transport.start();
      this.activeTransports.add(transport);
      return transport;
    }

    // Wait for available transport
    return new Promise((resolve) => {
      const checkInterval = setInterval(() => {
        if (this.availableTransports.length > 0) {
          clearInterval(checkInterval);
          const transport = this.availableTransports.pop()!;
          this.activeTransports.add(transport);
          resolve(transport);
        }
      }, 100);
    });
  }

  releaseTransport(transport: Transport): Promise<void> {
    if (this.activeTransports.has(transport)) {
      this.activeTransports.delete(transport);
      this.availableTransports.push(transport);
    }
  }
}
```

## Research Implications

### 1. Transport Architecture
- **Unified Interface**: Consistent API across all transport types
- **Optimization Strategies**: Connection pooling and reuse
- **Error Resilience**: Robust error handling and recovery
- **Performance Tuning**: Transport-specific optimizations

### 2. Communication Patterns
- **Bidirectional Support**: Full duplex communication capabilities
- **Real-time Updates**: Low-latency message delivery
- **Scalability**: Connection pooling and resource management
- **Security**: Transport-specific security considerations

### 3. Integration Flexibility
- **Multiple Deployment Models**: Support for various deployment scenarios
- **IDE Integration**: Specialized transports for development environments
- **Cloud Compatibility**: Web-friendly transport options
- **Local Performance**: High-performance local execution

---

**File Reference**: `restored-src/src/services/mcp/transports/`  
**Analysis Confidence**: High (direct source observation)  
**Related Components**: `services/mcp/client.ts`, `utils/mcp/`

# MCP Architecture Overview

## Introduction

Claude Code implements comprehensive Model Context Protocol (MCP) integration, enabling dynamic tool discovery, resource management, and server orchestration. This document examines the core MCP architecture and its integration patterns within Claude Code.

## MCP Core Components

### Configuration Types
```typescript
// MCP Server Configuration Types
export type McpServerConfig = 
  | McpStdioServerConfig      // Local process execution
  | McpSSEServerConfig        // Server-Sent Events
  | McpHTTPServerConfig       // HTTP/HTTPS communication
  | McpWebSocketServerConfig  // WebSocket communication
  | McpSSEIDEServerConfig     // IDE extension integration
  | McpWebSocketIDEServerConfig; // IDE WebSocket integration

// Configuration scopes
export type ConfigScope = 
  | 'local'      // Current directory
  | 'user'       // User global settings
  | 'project'    // Project-wide settings
  | 'dynamic'    // Runtime configuration
  | 'enterprise' // Organizational settings
  | 'claudeai'   // Claude AI service
  | 'managed';   // Managed environment
```

### Transport Layer Architecture

```mermaid
graph TB
    Client[Claude Code Client] --> TransportLayer[Transport Layer]
    
    TransportLayer --> Stdio[stdio Transport<br/>Local Process]
    TransportLayer --> SSE[SSE Transport<br/>Server-Sent Events]
    TransportLayer --> HTTP[HTTP Transport<br/>REST API]
    TransportLayer --> WS[WebSocket Transport<br/>Real-time Communication]
    TransportLayer --> IDE[IDE Transport<br/>Extension Integration]
    
    Stdio --> LocalServer[Local MCP Server]
    SSE --> RemoteServer[Remote MCP Server]
    HTTP --> HTTPServer[HTTP MCP Server]
    WS --> WSServer[WebSocket MCP Server]
    IDE --> IDEServer[IDE Extension Server]
    
    LocalServer --> Tools[Tool Discovery]
    RemoteServer --> Tools
    HTTPServer --> Tools
    WSServer --> Tools
    IDEServer --> Tools
    
    Tools --> Resources[Resource Management]
    Tools --> Prompts[Prompt Templates]
    Tools --> Capabilities[Capability Negotiation]
```

## Core MCP Client Architecture

### MCP Client Implementation
```typescript
// Core MCP client from services/mcp/client.ts
export class MCPClient {
  private connections = new Map<string, MCPConnection>();
  private serverConfigs = new Map<string, McpServerConfig>();
  
  async initializeServers(configs: McpServerConfig[]): Promise<void> {
    for (const config of configs) {
      try {
        await this.connectToServer(config);
      } catch (error) {
        logMCPError('Failed to initialize MCP server', error);
      }
    }
  }
  
  private async connectToServer(config: McpServerConfig): Promise<void> {
    const transport = await this.createTransport(config);
    const client = new Client({
      name: 'claude-code',
      version: '2.1.88'
    }, {
      capabilities: {
        tools: {},
        resources: {},
        prompts: {}
      }
    });
    
    await client.connect(transport);
    
    // Store connection
    const connection: MCPConnection = {
      id: generateConnectionId(),
      client,
      config,
      transport,
      capabilities: await this.discoverCapabilities(client),
      status: 'connected',
      lastActivity: new Date()
    };
    
    this.connections.set(config.name, connection);
    this.serverConfigs.set(config.name, config);
  }
}
```

### Server Configuration Management
```typescript
// MCP server configuration from services/mcp/types.ts
export const McpServerConfigSchema = z.object({
  name: z.string().min(1, 'Server name cannot be empty'),
  type: z.enum(['stdio', 'sse', 'http', 'ws', 'ide-stdio', 'ide-ws']),
  
  // Stdio configuration
  command: z.string().optional(),
  args: z.array(z.string()).optional(),
  env: z.record(z.string(), z.string()).optional(),
  
  // SSE/HTTP/WebSocket configuration
  url: z.string().url().optional(),
  headers: z.record(z.string(), z.string()).optional(),
  
  // Authentication configuration
  auth: McpAuthConfigSchema.optional(),
  
  // Connection settings
  timeout: z.number().default(30000),
  retries: z.number().default(3),
  
  // Feature flags
  features: z.object({
    tools: z.boolean().default(true),
    resources: z.boolean().default(true),
    prompts: z.boolean().default(false)
  }).optional()
});
```

## MCP Integration Points

### 1. Tool Discovery and Registration
```typescript
// Dynamic tool discovery and registration
export class MCPToolRegistry {
  async discoverAndRegisterMCPTools(
    connections: MCPConnection[]
  ): Promise<Tools> {
    const mcpTools: Tools = {};
    
    for (const connection of connections) {
      try {
        // List available tools
        const toolsResult = await connection.client.listTools();
        
        for (const toolDef of toolsResult.tools) {
          const mcpTool = new MCPTool(toolDef, connection.client, connection.config);
          mcpTools[toolDef.name] = mcpTool;
          
          // Register tool in global registry
          registerTool(toolDef.name, mcpTool);
        }
        
        // List available resources
        const resourcesResult = await connection.client.listResources();
        for (const resource of resourcesResult.resources) {
          registerResource(resource.uri, resource, connection);
        }
        
      } catch (error) {
        logMCPError(`Failed to discover tools for ${connection.config.name}`, error);
      }
    }
    
    return mcpTools;
  }
}
```

### 2. Resource Management
```typescript
// MCP resource management
export class MCPResourceManager {
  private resources = new Map<string, MCPResource>();
  
  async listResources(connection: MCPConnection): Promise<ResourceInfo[]> {
    try {
      const result = await connection.client.listResources();
      return result.resources.map(resource => ({
        uri: resource.uri,
        name: resource.name,
        description: resource.description,
        mimeType: resource.mimeType
      }));
    } catch (error) {
      logMCPError('Failed to list resources', error);
      return [];
    }
  }
  
  async readResource(
    connection: MCPConnection,
    uri: string
  ): Promise<ResourceContent> {
    try {
      const result = await connection.client.readResource({ uri });
      return {
        contents: result.contents,
        mimeType: result.mimeType
      };
    } catch (error) {
      logMCPError(`Failed to read resource: ${uri}`, error);
      throw error;
    }
  }
}
```

### 3. Prompt Template Integration
```typescript
// MCP prompt template integration
export class MCPPromptManager {
  async listPrompts(connection: MCPConnection): Promise<PromptInfo[]> {
    try {
      const result = await connection.client.listPrompts();
      return result.prompts.map(prompt => ({
        name: prompt.name,
        description: prompt.description,
        arguments: prompt.arguments
      }));
    } catch (error) {
      logMCPError('Failed to list prompts', error);
      return [];
    }
  }
  
  async getPrompt(
    connection: MCPConnection,
    name: string,
    arguments?: Record<string, unknown>
  ): Promise<PromptResult> {
    try {
      const result = await connection.client.getPrompt({ name, arguments });
      return {
        description: result.description,
        messages: result.messages
      };
    } catch (error) {
      logMCPError(`Failed to get prompt: ${name}`, error);
      throw error;
    }
  }
}
```

## Capability Negotiation

### Client Capabilities
```typescript
// Claude Code MCP client capabilities
export const CLIENT_CAPABILITIES = {
  tools: {
    listChanged: true  // Support for dynamic tool list updates
  },
  resources: {
    subscribe: true,   // Support for resource subscriptions
    listChanged: true
  },
  prompts: {
    listChanged: true
  },
  logging: {
    level: 'info'      // Logging level support
  }
};
```

### Server Capability Discovery
```typescript
// Server capability discovery
export class CapabilityNegotiator {
  async negotiateCapabilities(
    connection: MCPConnection
  ): Promise<ServerCapabilities> {
    try {
      // Initialize connection to get server capabilities
      const initResult = await connection.client.initialize({
        protocolVersion: '2024-11-05',
        capabilities: CLIENT_CAPABILITIES,
        clientInfo: {
          name: 'claude-code',
          version: '2.1.88'
        }
      });
      
      return {
        tools: initResult.capabilities.tools || {},
        resources: initResult.capabilities.resources || {},
        prompts: initResult.capabilities.prompts || {},
        logging: initResult.capabilities.logging || {}
      };
      
    } catch (error) {
      logMCPError('Capability negotiation failed', error);
      throw error;
    }
  }
}
```

## MCP Connection Lifecycle

### Connection Management
```typescript
// MCP connection lifecycle management
export class MCPConnectionManager {
  private connections = new Map<string, MCPConnection>();
  private connectionStates = new Map<string, ConnectionState>();
  
  async createConnection(config: McpServerConfig): Promise<MCPConnection> {
    const connectionId = generateConnectionId();
    
    try {
      // Create transport
      const transport = await this.createTransport(config);
      
      // Create client
      const client = new Client({
        name: 'claude-code',
        version: '2.1.88'
      }, {
        capabilities: CLIENT_CAPABILITIES
      });
      
      // Establish connection
      await client.connect(transport);
      
      // Initialize and negotiate capabilities
      const initResult = await client.initialize({
        protocolVersion: '2024-11-05',
        capabilities: CLIENT_CAPABILITIES,
        clientInfo: {
          name: 'claude-code',
          version: '2.1.88'
        }
      });
      
      const connection: MCPConnection = {
        id: connectionId,
        client,
        config,
        transport,
        capabilities: initResult.capabilities,
        status: 'connected',
        lastActivity: new Date(),
        serverInfo: initResult.serverInfo
      };
      
      this.connections.set(connectionId, connection);
      this.connectionStates.set(connectionId, 'connected');
      
      // Setup monitoring
      this.setupConnectionMonitoring(connection);
      
      return connection;
      
    } catch (error) {
      this.connectionStates.set(connectionId, 'failed');
      throw error;
    }
  }
  
  async closeConnection(connectionId: string): Promise<void> {
    const connection = this.connections.get(connectionId);
    if (!connection) return;
    
    try {
      await connection.client.close();
      await connection.transport.close();
    } catch (error) {
      logMCPError('Error closing connection', error);
    } finally {
      this.connections.delete(connectionId);
      this.connectionStates.delete(connectionId);
    }
  }
}
```

## Error Handling and Recovery

### MCP Error Management
```typescript
// MCP-specific error handling
export class MCPErrorHandler {
  async handleConnectionError(
    connection: MCPConnection,
    error: Error
  ): Promise<void> {
    // Log error
    logMCPError(`MCP connection error: ${connection.config.name}`, error);
    
    // Update connection state
    connection.status = 'error';
    connection.lastError = error;
    
    // Attempt recovery based on error type
    if (this.isRecoverableError(error)) {
      await this.attemptRecovery(connection);
    } else {
      await this.markConnectionFailed(connection);
    }
  }
  
  private isRecoverableError(error: Error): boolean {
    // Network errors are recoverable
    if (error.name === 'NetworkError' || error.name === 'TimeoutError') {
      return true;
    }
    
    // Authentication errors might be recoverable
    if (error.message.includes('401') || error.message.includes('403')) {
      return true;
    }
    
    // Server errors might be recoverable
    if (error.message.includes('500') || error.message.includes('503')) {
      return true;
    }
    
    return false;
  }
  
  private async attemptRecovery(connection: MCPConnection): Promise<void> {
    const maxRetries = connection.config.retries || 3;
    let retryCount = 0;
    
    while (retryCount < maxRetries) {
      try {
        // Wait before retry
        await this.sleep(Math.pow(2, retryCount) * 1000);
        
        // Attempt to reconnect
        await connection.transport.close();
        const newTransport = await this.createTransport(connection.config);
        await connection.client.connect(newTransport);
        
        connection.status = 'connected';
        connection.lastError = undefined;
        
        logMCPEvent(`Connection recovered: ${connection.config.name}`);
        return;
        
      } catch (error) {
        retryCount++;
        if (retryCount >= maxRetries) {
          break;
        }
      }
    }
    
    // Recovery failed
    await this.markConnectionFailed(connection);
  }
}
```

## Research Implications

### 1. Protocol Architecture
- **Transport Abstraction**: Multiple transport implementations with unified interface
- **Capability Negotiation**: Dynamic feature discovery and negotiation
- **Lifecycle Management**: Comprehensive connection lifecycle handling
- **Error Resilience**: Robust error handling and recovery mechanisms

### 2. Integration Patterns
- **Dynamic Discovery**: Runtime tool and resource discovery
- **Resource Management**: Efficient resource access and caching
- **Prompt Integration**: Template-based prompt management
- **Event-Driven**: Reactive updates and notifications

### 3. Extensibility Design
- **Plugin Architecture**: Easy addition of new transport types
- **Feature Flags**: Conditional capability support
- **Configuration Flexibility**: Multiple configuration scopes and sources
- **Monitoring Integration**: Built-in health monitoring and metrics

---

**File Reference**: `restored-src/src/services/mcp/client.ts`, `restored-src/src/services/mcp/types.ts`  
**Analysis Confidence**: High (direct source observation)  
**Related Components**: `tools/`, `utils/mcp/`, `services/mcp/`

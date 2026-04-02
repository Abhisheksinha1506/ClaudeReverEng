# Advanced Tools

## Introduction

Claude Code includes a sophisticated set of advanced tools that extend the agent's capabilities beyond basic file and command operations. These tools enable AI agent management, notebook editing, task control, and specialized operations.

## AgentTool - Multi-Agent Management

### Core Agent Architecture
```typescript
// AgentTool implementation (233KB file)
export class AgentTool implements Tool<AgentInput, AgentResult> {
  name = 'agent';
  description = 'Spawn and manage AI agents for specialized tasks';
  
  inputSchema = {
    type: 'object',
    properties: {
      description: {
        type: 'string',
        description: 'Short description of the task (3-5 words)'
      },
      prompt: {
        type: 'string',
        description: 'Detailed task for the agent to perform'
      },
      subagent_type: {
        type: 'string',
        description: 'Type of specialized agent to use'
      },
      model: {
        type: 'string',
        enum: ['sonnet', 'opus', 'haiku'],
        description: 'Model override for this agent'
      },
      run_in_background: {
        type: 'boolean',
        description: 'Run agent in background',
        default: false
      },
      name: {
        type: 'string',
        description: 'Name for the spawned agent'
      },
      team_name: {
        type: 'string',
        description: 'Team name for spawning'
      },
      mode: {
        type: 'string',
        description: 'Permission mode for spawned agent'
      },
      isolation: {
        type: 'string',
        enum: ['worktree', 'remote'],
        description: 'Isolation mode'
      },
      cwd: {
        type: 'string',
        description: 'Working directory override'
      }
    },
    required: ['description', 'prompt']
  };
  
  async execute(input: AgentInput, context: ToolUseContext): Promise<AgentResult> {
    // 1. Validate agent configuration
    const agentConfig = await this.validateAgentConfig(input, context);
    
    // 2. Check permissions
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
}
```

### Agent Types and Specialization
```typescript
// Built-in agent definitions
export const BUILTIN_AGENTS: Record<string, AgentDefinition> = {
  general_purpose: {
    name: 'general_purpose',
    description: 'General purpose coding assistant',
    model: 'sonnet',
    capabilities: ['file_edit', 'bash', 'web_fetch', 'read'],
    systemPrompt: 'You are a helpful AI assistant for coding tasks.',
    permissionMode: 'default',
    isolationMode: 'worktree'
  },
  
  code_reviewer: {
    name: 'code_reviewer',
    description: 'Specialized code review agent',
    model: 'sonnet',
    capabilities: ['file_read', 'bash', 'web_fetch'],
    systemPrompt: 'You are a code reviewer focused on code quality, security, and best practices.',
    permissionMode: 'read_only',
    isolationMode: 'worktree'
  },
  
  documentation_writer: {
    name: 'documentation_writer',
    description: 'Documentation and technical writing specialist',
    model: 'sonnet',
    capabilities: ['file_edit', 'file_read', 'web_fetch'],
    systemPrompt: 'You are a technical writer specializing in clear, comprehensive documentation.',
    permissionMode: 'default',
    isolationMode: 'worktree'
  },
  
  debug_assistant: {
    name: 'debug_assistant',
    description: 'Debugging and troubleshooting specialist',
    model: 'sonnet',
    capabilities: ['file_read', 'bash', 'web_fetch'],
    systemPrompt: 'You are a debugging specialist focused on identifying and resolving issues.',
    permissionMode: 'read_only',
    isolationMode: 'worktree'
  },
  
  security_analyzer: {
    name: 'security_analyzer',
    description: 'Security analysis and vulnerability assessment',
    model: 'opus',
    capabilities: ['file_read', 'bash', 'web_fetch'],
    systemPrompt: 'You are a security expert focused on identifying vulnerabilities and security issues.',
    permissionMode: 'read_only',
    isolationMode: 'worktree'
  }
};

// Agent capability definitions
export interface AgentCapability {
  name: string;
  description: string;
  requiredTools: string[];
  permissionMode: PermissionMode;
  maxExecutionTime: number;
}

export const AGENT_CAPABILITIES: Record<string, AgentCapability> = {
  file_edit: {
    name: 'file_edit',
    description: 'Can edit files',
    requiredTools: ['file_edit', 'file_read'],
    permissionMode: 'default',
    maxExecutionTime: 300000 // 5 minutes
  },
  
  bash: {
    name: 'bash',
    description: 'Can execute bash commands',
    requiredTools: ['bash'],
    permissionMode: 'default',
    maxExecutionTime: 600000 // 10 minutes
  },
  
  web_fetch: {
    name: 'web_fetch',
    description: 'Can fetch web content',
    requiredTools: ['web_fetch'],
    permissionMode: 'default',
    maxExecutionTime: 120000 // 2 minutes
  },
  
  read: {
    name: 'read',
    description: 'Can read files',
    requiredTools: ['file_read'],
    permissionMode: 'read_only',
    maxExecutionTime: 60000 // 1 minute
  }
};
```

### Agent Execution Modes

#### Worktree Isolation
```typescript
// Git worktree-based isolation for agents
export class WorktreeIsolationManager {
  async createAgentWorktree(
    baseRepoPath: string,
    agentId: string
  ): Promise<WorktreeEnvironment> {
    // Create isolated git worktree
    const worktreePath = path.join(baseRepoPath, '.claude', 'agents', agentId);
    
    try {
      // Create worktree
      await exec(`git worktree add ${worktreePath} HEAD`);
      
      // Initialize agent environment
      await this.initializeWorktreeEnvironment(worktreePath, agentId);
      
      // Setup file system isolation
      await this.setupFileSystemIsolation(worktreePath);
      
      return {
        worktreePath,
        gitDir: path.join(worktreePath, '.git'),
        originalRepo: baseRepoPath,
        agentId
      };
      
    } catch (error) {
      // Cleanup on failure
      await this.cleanupWorktree(worktreePath);
      throw new Error(`Failed to create agent worktree: ${error.message}`);
    }
  }
  
  async cleanupAgentWorktree(worktreePath: string): Promise<void> {
    try {
      // Check if worktree has changes
      const hasChanges = await this.hasWorktreeChanges(worktreePath);
      
      if (hasChanges) {
        // Stash changes before cleanup
        await exec(`cd ${worktreePath} && git stash push -m "Agent worktree cleanup"`);
      }
      
      // Remove worktree
      await exec(`git worktree remove ${worktreePath}`);
      
    } catch (error) {
      // Force removal if normal cleanup fails
      await fs.rm(worktreePath, { recursive: true, force: true });
    }
  }
  
  private async initializeWorktreeEnvironment(
    worktreePath: string,
    agentId: string
  ): Promise<void> {
    // Create agent-specific directories
    const agentDirs = ['.claude', 'temp', 'logs'];
    for (const dir of agentDirs) {
      await fs.mkdir(path.join(worktreePath, dir), { recursive: true });
    }
    
    // Create agent configuration
    const agentConfig = {
      agentId,
      worktreePath,
      createdAt: new Date().toISOString(),
      isolation: 'worktree'
    };
    
    await fs.writeFile(
      path.join(worktreePath, '.claude', 'agent-config.json'),
      JSON.stringify(agentConfig, null, 2)
    );
  }
}
```

#### Remote Execution
```typescript
// Remote agent execution via cloud services
export class RemoteAgentExecutor {
  async executeRemoteAgent(
    agentConfig: AgentConfig,
    context: ToolUseContext
  ): Promise<RemoteAgentResult> {
    // Check eligibility for remote execution
    const eligibility = await this.checkRemoteEligibility();
    if (!eligibility.allowed) {
      throw new Error(formatPreconditionError(eligibility.reason));
    }
    
    // Register remote task
    const taskSession = await this.registerRemoteTask(agentConfig);
    
    // Monitor execution
    const result = await this.monitorRemoteExecution(taskSession);
    
    return result;
  }
  
  private async checkRemoteEligibility(): Promise<RemoteEligibility> {
    const checks = await Promise.all([
      this.checkConnectivity(),
      this.checkAuthentication(),
      this.checkQuota(),
      this.checkPermissions()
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
  
  private async registerRemoteTask(
    agentConfig: AgentConfig
  ): Promise<RemoteTaskSession> {
    const taskRequest = {
      type: 'agent_execution',
      config: agentConfig,
      sessionId: getSessionId(),
      timestamp: new Date().toISOString()
    };
    
    const response = await this.remoteApiClient.post('/tasks', taskRequest);
    return response.data;
  }
  
  private async monitorRemoteExecution(
    taskSession: RemoteTaskSession
  ): Promise<RemoteAgentResult> {
    const maxWaitTime = 30 * 60 * 1000; // 30 minutes
    const startTime = Date.now();
    
    while (Date.now() - startTime < maxWaitTime) {
      const status = await this.getTaskStatus(taskSession.taskId);
      
      switch (status.state) {
        case 'completed':
          return await this.getTaskResult(taskSession.taskId);
          
        case 'failed':
          throw new Error(`Remote task failed: ${status.error}`);
          
        case 'running':
          await this.sleep(5000); // Wait 5 seconds
          continue;
          
        default:
          throw new Error(`Unknown task state: ${status.state}`);
      }
    }
    
    throw new Error('Remote task timeout');
  }
}
```

### Agent Communication and Coordination
```typescript
// Agent-to-agent communication system
export class AgentCommunicationManager {
  private activeAgents = new Map<string, ActiveAgent>();
  private messageQueue = new Map<string, AgentMessage[]>();
  
  async registerAgent(agent: ActiveAgent): Promise<void> {
    this.activeAgents.set(agent.id, agent);
    this.messageQueue.set(agent.id, []);
  }
  
  async sendMessage(
    fromAgentId: string,
    toAgentId: string,
    message: AgentMessage
  ): Promise<void> {
    const toAgent = this.activeAgents.get(toAgentId);
    if (!toAgent) {
      throw new Error(`Target agent not found: ${toAgentId}`);
    }
    
    // Validate message
    await this.validateMessage(message, fromAgentId, toAgentId);
    
    // Queue message
    const queue = this.messageQueue.get(toAgentId);
    queue?.push(message);
    
    // Notify recipient
    await this.notifyAgent(toAgentId, message);
  }
  
  async broadcastMessage(
    fromAgentId: string,
    teamName: string,
    message: AgentMessage
  ): Promise<void> {
    const teamAgents = Array.from(this.activeAgents.values())
      .filter(agent => agent.teamName === teamName && agent.id !== fromAgentId);
    
    const promises = teamAgents.map(agent =>
      this.sendMessage(fromAgentId, agent.id, message)
    );
    
    await Promise.all(promises);
  }
  
  async getMessages(agentId: string): Promise<AgentMessage[]> {
    const queue = this.messageQueue.get(agentId);
    if (!queue) return [];
    
    const messages = [...queue];
    queue.length = 0; // Clear queue
    
    return messages;
  }
  
  private async validateMessage(
    message: AgentMessage,
    fromAgentId: string,
    toAgentId: string
  ): Promise<void> {
    // Check sender exists
    const fromAgent = this.activeAgents.get(fromAgentId);
    if (!fromAgent) {
      throw new Error(`Sender agent not found: ${fromAgentId}`);
    }
    
    // Check recipient exists
    const toAgent = this.activeAgents.get(toAgentId);
    if (!toAgent) {
      throw new Error(`Recipient agent not found: ${toAgentId}`);
    }
    
    // Check team membership if required
    if (message.requiresTeamMembership) {
      if (fromAgent.teamName !== toAgent.teamName) {
        throw new Error('Agents must be in the same team for this message type');
      }
    }
    
    // Check message size
    if (JSON.stringify(message.content).length > this.getMaxMessageSize()) {
      throw new Error('Message too large');
    }
  }
}
```

## NotebookEditTool - Jupyter Integration

### Notebook Editing Architecture
```typescript
// Jupyter notebook editing tool
export class NotebookEditTool implements Tool<NotebookEditInput, NotebookEditResult> {
  name = 'notebook_edit';
  description = 'Edit Jupyter notebook cells with validation';
  
  inputSchema = {
    type: 'object',
    properties: {
      notebook_path: {
        type: 'string',
        description: 'Path to the Jupyter notebook file'
      },
      cell_number: {
        type: 'number',
        description: 'Cell number to edit (0-based index)'
      },
      new_source: {
        type: 'string',
        description: 'New source code for the cell'
      },
      edit_mode: {
        type: 'string',
        enum: ['replace', 'insert'],
        description: 'Edit mode',
        default: 'replace'
      },
      cell_type: {
        type: 'string',
        enum: ['code', 'markdown'],
        description: 'Cell type (for insert mode)'
      }
    },
    required: ['notebook_path', 'cell_number', 'new_source']
  };
  
  async execute(input: NotebookEditInput, context: ToolUseContext): Promise<NotebookEditResult> {
    // 1. Validate notebook file
    await this.validateNotebookFile(input.notebook_path, context);
    
    // 2. Load notebook
    const notebook = await this.loadNotebook(input.notebook_path);
    
    // 3. Validate cell operation
    await this.validateCellOperation(notebook, input);
    
    // 4. Perform edit
    const updatedNotebook = await this.performCellEdit(notebook, input);
    
    // 5. Validate notebook structure
    await this.validateNotebookStructure(updatedNotebook);
    
    // 6. Save notebook
    await this.saveNotebook(input.notebook_path, updatedNotebook);
    
    return {
      success: true,
      notebook_path: input.notebook_path,
      cell_number: input.cell_number,
      edit_mode: input.edit_mode,
      cells_affected: this.getAffectedCells(input, notebook),
      total_cells: updatedNotebook.cells.length
    };
  }
  
  private async loadNotebook(notebookPath: string): Promise<JupyterNotebook> {
    try {
      const content = await fs.readFile(notebookPath, 'utf-8');
      return JSON.parse(content) as JupyterNotebook;
    } catch (error) {
      throw new Error(`Failed to load notebook: ${error.message}`);
    }
  }
  
  private async performCellEdit(
    notebook: JupyterNotebook,
    input: NotebookEditInput
  ): Promise<JupyterNotebook> {
    const updatedNotebook = { ...notebook };
    const cells = [...updatedNotebook.cells];
    
    if (input.edit_mode === 'replace') {
      // Replace existing cell
      if (input.cell_number >= cells.length) {
        throw new Error(`Cell number ${input.cell_number} out of range (0-${cells.length - 1})`);
      }
      
      cells[input.cell_number] = {
        ...cells[input.cell_number],
        source: input.new_source,
        metadata: {
          ...cells[input.cell_number].metadata,
          edited: true,
          edited_at: new Date().toISOString()
        }
      };
    } else {
      // Insert new cell
      const newCell: NotebookCell = {
        cell_type: input.cell_type || 'code',
        source: input.new_source,
        metadata: {
          created: true,
          created_at: new Date().toISOString()
        },
        execution_count: null
      };
      
      cells.splice(input.cell_number, 0, newCell);
    }
    
    updatedNotebook.cells = cells;
    return updatedNotebook;
  }
}
```

### Notebook Validation and Security
```typescript
// Notebook validation framework
class NotebookValidator {
  async validateNotebookStructure(notebook: JupyterNotebook): Promise<ValidationResult> {
    const result: ValidationResult = {
      isValid: true,
      errors: [],
      warnings: []
    };
    
    // Check required fields
    if (!notebook.cells || !Array.isArray(notebook.cells)) {
      result.errors.push('Notebook must have a cells array');
      result.isValid = false;
    }
    
    if (!notebook.metadata) {
      result.warnings.push('Notebook missing metadata field');
    }
    
    // Validate each cell
    notebook.cells.forEach((cell, index) => {
      const cellValidation = this.validateCell(cell, index);
      result.errors.push(...cellValidation.errors);
      result.warnings.push(...cellValidation.warnings);
    });
    
    // Check for notebook format version
    if (notebook.nbformat && notebook.nbformat < 4) {
      result.warnings.push('Notebook format version is older than 4');
    }
    
    result.isValid = result.errors.length === 0;
    return result;
  }
  
  private validateCell(cell: NotebookCell, index: number): ValidationResult {
    const result: ValidationResult = {
      isValid: true,
      errors: [],
      warnings: []
    };
    
    // Check cell type
    if (!cell.cell_type || !['code', 'markdown'].includes(cell.cell_type)) {
      result.errors.push(`Cell ${index}: Invalid cell type`);
      result.isValid = false;
    }
    
    // Check source
    if (!cell.source) {
      result.errors.push(`Cell ${index}: Cell missing source`);
      result.isValid = false;
    }
    
    // Validate code cells
    if (cell.cell_type === 'code') {
      const codeValidation = this.validateCodeCell(cell, index);
      result.errors.push(...codeValidation.errors);
      result.warnings.push(...codeValidation.warnings);
    }
    
    // Validate markdown cells
    if (cell.cell_type === 'markdown') {
      const markdownValidation = this.validateMarkdownCell(cell, index);
      result.errors.push(...markdownValidation.errors);
      result.warnings.push(...markdownValidation.warnings);
    }
    
    return result;
  }
  
  private validateCodeCell(cell: NotebookCell, index: number): ValidationResult {
    const result: ValidationResult = {
      isValid: true,
      errors: [],
      warnings: []
    };
    
    const source = typeof cell.source === 'string' ? cell.source : cell.source.join('');
    
    // Check for potentially dangerous code
    const dangerousPatterns = [
      /rm\s+-rf/i,
      /sudo\s+rm/i,
      /exec\s*\(/i,
      /eval\s*\(/i,
      /system\s*\(/i,
      /subprocess\.call/i,
      /os\.system/i
    ];
    
    for (const pattern of dangerousPatterns) {
      if (pattern.test(source)) {
        result.warnings.push(`Cell ${index}: Contains potentially dangerous code pattern`);
      }
    }
    
    // Check for very long code cells
    if (source.length > 10000) {
      result.warnings.push(`Cell ${index}: Very long code cell (${source.length} characters)`);
    }
    
    return result;
  }
}
```

## TaskStopTool - Task Management

### Task Control Framework
```typescript
// Task stopping and management tool
export class TaskStopTool implements Tool<TaskStopInput, TaskStopResult> {
  name = 'task_stop';
  description = 'Stop running background tasks and agents';
  
  inputSchema = {
    type: 'object',
    properties: {
      task_id: {
        type: 'string',
        description: 'ID of the task to stop'
      },
      force: {
        type: 'boolean',
        description: 'Force stop the task',
        default: false
      },
      cleanup: {
        type: 'boolean',
        description: 'Cleanup task resources',
        default: true
      }
    },
    required: ['task_id']
  };
  
  async execute(input: TaskStopInput, context: ToolUseContext): Promise<TaskStopResult> {
    // 1. Find task
    const task = await this.findTask(input.task_id);
    if (!task) {
      return {
        success: false,
        error: `Task not found: ${input.task_id}`,
        task_id: input.task_id
      };
    }
    
    // 2. Check permissions
    await this.checkStopPermissions(task, context);
    
    // 3. Attempt graceful stop
    const stopResult = await this.stopTask(task, input);
    
    // 4. Cleanup if requested
    if (input.cleanup) {
      await this.cleanupTask(task, stopResult);
    }
    
    return stopResult;
  }
  
  private async findTask(taskId: string): Promise<Task | null> {
    // Check local tasks
    const localTask = await this.findLocalTask(taskId);
    if (localTask) return localTask;
    
    // Check background tasks
    const backgroundTask = await this.findBackgroundTask(taskId);
    if (backgroundTask) return backgroundTask;
    
    // Check agent tasks
    const agentTask = await this.findAgentTask(taskId);
    if (agentTask) return agentTask;
    
    return null;
  }
  
  private async stopTask(
    task: Task,
    input: TaskStopInput
  ): Promise<TaskStopResult> {
    switch (task.type) {
      case 'background':
        return await this.stopBackgroundTask(task, input);
        
      case 'agent':
        return await this.stopAgentTask(task, input);
        
      case 'process':
        return await this.stopProcessTask(task, input);
        
      default:
        return {
          success: false,
          error: `Unknown task type: ${task.type}`,
          task_id: input.task_id
        };
    }
  }
  
  private async stopBackgroundTask(
    task: BackgroundTask,
    input: TaskStopInput
  ): Promise<TaskStopResult> {
    try {
      // Send stop signal
      if (task.process && task.process.kill) {
        if (input.force) {
          task.process.kill('SIGKILL');
        } else {
          task.process.kill('SIGTERM');
        }
      }
      
      // Wait for graceful shutdown
      const maxWait = input.force ? 1000 : 5000;
      const stopped = await this.waitForTaskStop(task.id, maxWait);
      
      return {
        success: stopped,
        task_id: task.id,
        task_type: 'background',
        stopped_at: new Date(),
        force_used: input.force
      };
      
    } catch (error) {
      return {
        success: false,
        error: error.message,
        task_id: task.id,
        task_type: 'background'
      };
    }
  }
  
  private async stopAgentTask(
    task: AgentTask,
    input: TaskStopInput
  ): Promise<TaskStopResult> {
    try {
      // Send abort signal to agent
      if (task.abortController) {
        task.abortController.abort();
      }
      
      // Wait for agent to stop
      const maxWait = input.force ? 2000 : 10000;
      const stopped = await this.waitForAgentStop(task.id, maxWait);
      
      return {
        success: stopped,
        task_id: task.id,
        task_type: 'agent',
        stopped_at: new Date(),
        force_used: input.force
      };
      
    } catch (error) {
      return {
        success: false,
        error: error.message,
        task_id: task.id,
        task_type: 'agent'
      };
    }
  }
}
```

## Research Implications

### 1. Multi-Agent Architecture
- **Agent Specialization**: Different agent types for specific tasks
- **Isolation Strategies**: Worktree and remote execution isolation
- **Communication Framework**: Agent-to-agent messaging and coordination
- **Lifecycle Management**: Complete agent lifecycle from spawn to cleanup

### 2. Notebook Integration
- **Jupyter Support**: Full notebook editing capabilities
- **Security Validation**: Code validation and dangerous pattern detection
- **Structure Integrity**: Comprehensive notebook structure validation
- **Cell Management**: Insert, replace, and modify notebook cells

### 3. Task Management
- **Background Tasks**: Long-running task execution and monitoring
- **Graceful Shutdown**: Proper task termination and cleanup
- **Resource Management**: Efficient resource cleanup and monitoring
- **Force Termination**: Emergency task stopping capabilities

---

**File Reference**: `restored-src/src/tools/AgentTool/`, `restored-src/src/tools/NotebookEditTool/`, `restored-src/src/tools/TaskStopTool/`  
**Analysis Confidence**: High (direct source observation)  
**Related Components**: `tasks/`, `utils/worktree.js`, `utils/agentContext.js`

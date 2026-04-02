# Tool Security Framework

## Introduction

Claude Code implements a comprehensive multi-layered security framework for tool execution. This system ensures that all tool operations are validated, monitored, and controlled to prevent security breaches while maintaining functionality.

## Security Architecture Overview

```mermaid
graph TB
    ToolRequest[Tool Request] --> Validation1[Input Validation]
    Validation1 --> Validation2[Permission Check]
    Validation2 --> Validation3[Security Analysis]
    Validation3 --> Validation4[Resource Validation]
    Validation4 --> Execution[Tool Execution]
    Execution --> Monitoring[Real-time Monitoring]
    Monitoring --> OutputValidation[Output Validation]
    OutputValidation --> AuditTrail[Audit Trail]
    
    Validation1 --> SecurityPolicy[Security Policy Engine]
    Validation2 --> SecurityPolicy
    Validation3 --> SecurityPolicy
    Validation4 --> SecurityPolicy
    
    SecurityPolicy --> ThreatDetection[Threat Detection]
    SecurityPolicy --> RiskAssessment[Risk Assessment]
    SecurityPolicy --> PolicyEnforcement[Policy Enforcement]
```

## Multi-Layered Security Validation

### Layer 1: Input Validation
```typescript
// Comprehensive input validation framework
export class InputValidator {
  async validateToolInput(
    toolName: string,
    input: unknown,
    schema: ToolInputJSONSchema
  ): Promise<ValidationResult> {
    const validation: ValidationResult = {
      isValid: true,
      errors: [],
      warnings: [],
      riskLevel: 'low'
    };
    
    // 1. Schema validation
    const schemaResult = await this.validateSchema(input, schema);
    validation.errors.push(...schemaResult.errors);
    validation.warnings.push(...schemaResult.warnings);
    
    // 2. Type safety validation
    const typeResult = await this.validateTypes(input, schema);
    validation.errors.push(...typeResult.errors);
    
    // 3. Content security validation
    const contentResult = await this.validateContentSecurity(input);
    validation.errors.push(...contentResult.errors);
    validation.warnings.push(...contentResult.warnings);
    validation.riskLevel = this.calculateRiskLevel(contentResult.risks);
    
    // 4. Size and complexity validation
    const sizeResult = await this.validateSizeAndComplexity(input);
    validation.errors.push(...sizeResult.errors);
    validation.warnings.push(...sizeResult.warnings);
    
    validation.isValid = validation.errors.length === 0;
    return validation;
  }
  
  private async validateSchema(
    input: unknown,
    schema: ToolInputJSONSchema
  ): Promise<ValidationResult> {
    const result: ValidationResult = { isValid: true, errors: [], warnings: [] };
    
    try {
      // Use Zod for schema validation
      const zodSchema = this.convertToZodSchema(schema);
      const validationResult = zodSchema.safeParse(input);
      
      if (!validationResult.success) {
        result.errors.push(...validationResult.error.errors.map(err => 
          `Schema validation error: ${err.message}`
        ));
        result.isValid = false;
      }
      
    } catch (error) {
      result.errors.push(`Schema validation failed: ${error.message}`);
      result.isValid = false;
    }
    
    return result;
  }
  
  private async validateContentSecurity(input: any): Promise<SecurityValidationResult> {
    const result: SecurityValidationResult = {
      isValid: true,
      errors: [],
      warnings: [],
      risks: []
    };
    
    const inputString = JSON.stringify(input);
    
    // Check for injection patterns
    const injectionPatterns = [
      /<script[^>]*>.*?<\/script>/gis,
      /javascript:/gi,
      /data:text\/html/gi,
      /\$\{.*?\}/g,  // Template injection
      /`.*?\$\{.*?\}.*?`/g  // Template literal injection
    ];
    
    for (const pattern of injectionPatterns) {
      if (pattern.test(inputString)) {
        result.risks.push({
          type: 'injection',
          severity: 'high',
          pattern: pattern.source,
          description: 'Potential injection pattern detected'
        });
      }
    }
    
    // Check for path traversal
    const pathTraversalPatterns = [
      /\.\.[\/\\]/g,
      /%2e%2e[\/\\]/gi,
      /\.\.\/\.\.\//g
    ];
    
    for (const pattern of pathTraversalPatterns) {
      if (pattern.test(inputString)) {
        result.risks.push({
          type: 'path_traversal',
          severity: 'high',
          pattern: pattern.source,
          description: 'Path traversal pattern detected'
        });
      }
    }
    
    // Check for command injection
    const commandPatterns = [
      /;\s*rm\s+/gi,
      /\|\s*rm\s+/gi,
      /&&\s*rm\s+/gi,
      /`.*rm.*`/gi,
      /\$\(.*)/gi
    ];
    
    for (const pattern of commandPatterns) {
      if (pattern.test(inputString)) {
        result.risks.push({
          type: 'command_injection',
          severity: 'critical',
          pattern: pattern.source,
          description: 'Command injection pattern detected'
        });
        result.isValid = false;
      }
    }
    
    return result;
  }
}
```

### Layer 2: Permission System Integration
```typescript
// Permission-based access control
export class PermissionValidator {
  async validateToolPermissions(
    toolName: string,
    input: unknown,
    context: ToolUseContext
  ): Promise<PermissionResult> {
    // 1. Check tool-level permissions
    const toolPermission = await this.checkToolPermission(toolName, context);
    if (!toolPermission.allowed) {
      return toolPermission;
    }
    
    // 2. Check input-specific permissions
    const inputPermission = await this.checkInputPermission(toolName, input, context);
    if (!inputPermission.allowed) {
      return inputPermission;
    }
    
    // 3. Check resource access permissions
    const resourcePermission = await this.checkResourcePermission(input, context);
    if (!resourcePermission.allowed) {
      return resourcePermission;
    }
    
    // 4. Check contextual permissions
    const contextPermission = await this.checkContextualPermission(toolName, input, context);
    return contextPermission;
  }
  
  private async checkToolPermission(
    toolName: string,
    context: ToolUseContext
  ): Promise<PermissionResult> {
    // Check global tool permissions
    const globalPermissions = await this.getGlobalToolPermissions();
    if (!globalPermissions.allowedTools.includes(toolName)) {
      return {
        allowed: false,
        reason: `Tool ${toolName} is not in allowed list`,
        requiresConfirmation: false
      };
    }
    
    // Check user-specific permissions
    const userPermissions = await this.getUserPermissions(context.userId);
    if (userPermissions.deniedTools.includes(toolName)) {
      return {
        allowed: false,
        reason: `Tool ${toolName} is explicitly denied for user`,
        requiresConfirmation: false
      };
    }
    
    // Check session-specific permissions
    const sessionPermissions = await this.getSessionPermissions(context.sessionId);
    if (sessionPermissions.toolRestrictions[toolName]) {
      const restriction = sessionPermissions.toolRestrictions[toolName];
      if (!restriction.allowed) {
        return {
          allowed: false,
          reason: restriction.reason || `Tool ${toolName} restricted in current session`,
          requiresConfirmation: restriction.requiresConfirmation || false
        };
      }
    }
    
    return { allowed: true };
  }
  
  private async checkResourcePermission(
    input: unknown,
    context: ToolUseContext
  ): Promise<PermissionResult> {
    const resourcePaths = this.extractResourcePaths(input);
    
    for (const path of resourcePaths) {
      const pathPermission = await this.checkPathPermission(path, context);
      if (!pathPermission.allowed) {
        return pathPermission;
      }
    }
    
    return { allowed: true };
  }
  
  private async checkPathPermission(
    path: string,
    context: ToolUseContext
  ): Promise<PermissionResult> {
    // Normalize path
    const normalizedPath = path.normalize(path);
    
    // Check against deny list
    const deniedPaths = await this.getDeniedPaths(context);
    for (const deniedPath of deniedPaths) {
      if (normalizedPath.startsWith(deniedPath)) {
        return {
          allowed: false,
          reason: `Access denied to path: ${deniedPath}`,
          requiresConfirmation: false
        };
      }
    }
    
    // Check against allow list
    const allowedPaths = await this.getAllowedPaths(context);
    if (allowedPaths.length > 0) {
      const isAllowed = allowedPaths.some(allowedPath =>
        normalizedPath.startsWith(allowedPath)
      );
      
      if (!isAllowed) {
        return {
          allowed: false,
          reason: `Path not in allow list: ${normalizedPath}`,
          requiresConfirmation: true
        };
      }
    }
    
    return { allowed: true };
  }
}
```

### Layer 3: Runtime Security Analysis
```typescript
// Runtime security analysis and threat detection
export class RuntimeSecurityAnalyzer {
  async analyzeToolExecution(
    toolName: string,
    input: unknown,
    context: ToolUseContext
  ): Promise<SecurityAnalysis> {
    const analysis: SecurityAnalysis = {
      toolName,
      inputHash: this.hashInput(input),
      riskLevel: 'low',
      threats: [],
      recommendations: [],
      monitoringRequired: false
    };
    
    // 1. Behavioral analysis
    const behaviorAnalysis = await this.analyzeBehavior(toolName, input);
    analysis.threats.push(...behaviorAnalysis.threats);
    analysis.recommendations.push(...behaviorAnalysis.recommendations);
    
    // 2. Contextual risk assessment
    const riskAssessment = await this.assessContextualRisk(toolName, input, context);
    analysis.riskLevel = riskAssessment.riskLevel;
    analysis.threats.push(...riskAssessment.threats);
    
    // 3. Historical pattern analysis
    const patternAnalysis = await this.analyzeHistoricalPatterns(toolName, input, context);
    analysis.threats.push(...patternAnalysis.threats);
    analysis.recommendations.push(...patternAnalysis.recommendations);
    
    // 4. Resource usage prediction
    const resourceAnalysis = await this.predictResourceUsage(toolName, input);
    analysis.recommendations.push(...resourceAnalysis.recommendations);
    analysis.monitoringRequired = resourceAnalysis.monitoringRequired;
    
    return analysis;
  }
  
  private async analyzeBehavior(
    toolName: string,
    input: unknown
  ): Promise<BehaviorAnalysis> {
    const analysis: BehaviorAnalysis = {
      threats: [],
      recommendations: []
    };
    
    // Analyze based on tool type
    switch (toolName) {
      case 'bash':
        analysis.threats.push(...await this.analyzeBashBehavior(input));
        break;
        
      case 'file_edit':
        analysis.threats.push(...await this.analyzeFileEditBehavior(input));
        break;
        
      case 'web_fetch':
        analysis.threats.push(...await this.analyzeWebFetchBehavior(input));
        break;
        
      case 'agent':
        analysis.threats.push(...await this.analyzeAgentBehavior(input));
        break;
    }
    
    return analysis;
  }
  
  private async analyzeBashBehavior(input: BashInput): Promise<SecurityThreat[]> {
    const threats: SecurityThreat[] = [];
    const command = input.command;
    
    // Parse command structure
    const parsedCommand = await this.parseCommand(command);
    
    // Check for dangerous commands
    const dangerousCommands = [
      'rm -rf',
      'sudo rm',
      'dd if=',
      'mkfs',
      'fdisk',
      'format'
    ];
    
    for (const dangerous of dangerousCommands) {
      if (command.includes(dangerous)) {
        threats.push({
          type: 'destructive_command',
          severity: 'high',
          description: `Command contains dangerous operation: ${dangerous}`,
          command: dangerous
        });
      }
    }
    
    // Check for network operations
    if (parsedCommand.networkAccess) {
      threats.push({
        type: 'network_access',
        severity: 'medium',
        description: 'Command performs network operations',
        details: parsedCommand.networkOperations
      });
    }
    
    // Check for file system modifications
    if (parsedCommand.fileSystemWrites) {
      threats.push({
        type: 'file_modification',
        severity: 'medium',
        description: 'Command modifies file system',
        details: parsedCommand.fileSystemOperations
      });
    }
    
    return threats;
  }
  
  private async analyzeFileEditBehavior(input: FileEditInput): Promise<SecurityThreat[]> {
    const threats: SecurityThreat[] = [];
    
    // Check for sensitive file paths
    const sensitivePaths = [
      '/etc/passwd',
      '/etc/shadow',
      '/etc/hosts',
      '~/.ssh/',
      '~/.aws/',
      '~/.config/'
    ];
    
    for (const sensitivePath of sensitivePaths) {
      if (input.file_path.includes(sensitivePath)) {
        threats.push({
          type: 'sensitive_file_access',
          severity: 'high',
          description: `Attempting to edit sensitive file: ${sensitivePath}`,
          filePath: input.file_path
        });
      }
    }
    
    // Check for dangerous content patterns
    const dangerousPatterns = [
      /eval\s*\(/gi,
      /exec\s*\(/gi,
      /system\s*\(/gi,
      /<script/i,
      /javascript:/i
    ];
    
    for (const pattern of dangerousPatterns) {
      if (pattern.test(input.new_string)) {
        threats.push({
          type: 'malicious_content',
          severity: 'high',
          description: 'Edit contains potentially malicious content',
          pattern: pattern.source
        });
      }
    }
    
    return threats;
  }
}
```

### Layer 4: Resource Validation
```typescript
// Resource usage validation and monitoring
export class ResourceValidator {
  async validateResourceUsage(
    toolName: string,
    input: unknown,
    context: ToolUseContext
  ): Promise<ResourceValidation> {
    const validation: ResourceValidation = {
      isValid: true,
      warnings: [],
      limits: {},
      estimatedUsage: {}
    };
    
    // 1. Check memory usage
    const memoryValidation = await this.validateMemoryUsage(toolName, input);
    validation.estimatedUsage.memory = memoryValidation.estimatedUsage;
    validation.limits.memory = memoryValidation.limits;
    validation.warnings.push(...memoryValidation.warnings);
    
    // 2. Check CPU usage
    const cpuValidation = await this.validateCPUUsage(toolName, input);
    validation.estimatedUsage.cpu = cpuValidation.estimatedUsage;
    validation.limits.cpu = cpuValidation.limits;
    validation.warnings.push(...cpuValidation.warnings);
    
    // 3. Check file system usage
    const fsValidation = await this.validateFileSystemUsage(toolName, input);
    validation.estimatedUsage.disk = fsValidation.estimatedUsage;
    validation.limits.disk = fsValidation.limits;
    validation.warnings.push(...fsValidation.warnings);
    
    // 4. Check network usage
    const networkValidation = await this.validateNetworkUsage(toolName, input);
    validation.estimatedUsage.network = networkValidation.estimatedUsage;
    validation.limits.network = networkValidation.limits;
    validation.warnings.push(...networkValidation.warnings);
    
    validation.isValid = validation.warnings.length === 0;
    return validation;
  }
  
  private async validateMemoryUsage(
    toolName: string,
    input: unknown
  ): Promise<ResourceValidationResult> {
    const result: ResourceValidationResult = {
      estimatedUsage: { memory: 0 },
      limits: { memory: this.getMaxMemoryUsage() },
      warnings: []
    };
    
    // Estimate memory usage based on tool and input
    const inputSize = JSON.stringify(input).length;
    let estimatedMemory = 0;
    
    switch (toolName) {
      case 'file_read':
        estimatedMemory = inputSize * 2; // Approximate
        break;
        
      case 'web_fetch':
        estimatedMemory = inputSize * 3; // Include response buffering
        break;
        
      case 'bash':
        estimatedMemory = inputSize * 1.5;
        break;
        
      default:
        estimatedMemory = inputSize;
    }
    
    result.estimatedUsage.memory = estimatedMemory;
    
    // Check against limits
    if (estimatedMemory > result.limits.memory) {
      result.warnings.push({
        type: 'memory_limit',
        message: `Estimated memory usage (${estimatedMemory}MB) exceeds limit (${result.limits.memory}MB)`,
        severity: 'high'
      });
    }
    
    return result;
  }
  
  private getMaxMemoryUsage(): number {
    // Get from configuration or use default
    return parseInt(process.env.MAX_TOOL_MEMORY || '512'); // MB
  }
}
```

## Real-time Security Monitoring

### Threat Detection System
```typescript
// Real-time threat detection during tool execution
export class ThreatDetectionSystem {
  private threatDetectors = new Map<string, ThreatDetector>();
  private alertThresholds = new Map<string, AlertThreshold>();
  
  constructor() {
    this.initializeDetectors();
  }
  
  async monitorToolExecution(
    toolName: string,
    input: unknown,
    context: ToolUseContext
  ): Promise<MonitoringSession> {
    const sessionId = generateMonitoringId();
    const session: MonitoringSession = {
      id: sessionId,
      toolName,
      startTime: Date.now(),
      threats: [],
      alerts: [],
      status: 'active'
    };
    
    // Start monitoring
    const monitoringPromise = this.startMonitoring(session, input, context);
    
    return {
      session,
      monitoring: monitoringPromise
    };
  }
  
  private async startMonitoring(
    session: MonitoringSession,
    input: unknown,
    context: ToolUseContext
  ): Promise<void> {
    // Monitor system resources
    const resourceMonitor = this.monitorSystemResources(session);
    
    // Monitor network activity
    const networkMonitor = this.monitorNetworkActivity(session);
    
    // Monitor file system changes
    const fsMonitor = this.monitorFileSystemChanges(session);
    
    // Monitor process behavior
    const processMonitor = this.monitorProcessBehavior(session);
    
    // Wait for monitoring completion or timeout
    await Promise.race([
      Promise.all([resourceMonitor, networkMonitor, fsMonitor, processMonitor]),
      this.waitForCompletion(session)
    ]);
  }
  
  private async monitorSystemResources(session: MonitoringSession): Promise<void> {
    const monitorInterval = setInterval(async () => {
      try {
        const usage = await this.getCurrentResourceUsage();
        
        // Check for anomalies
        const anomalies = this.detectResourceAnomalies(usage, session);
        for (const anomaly of anomalies) {
          await this.handleThreat(session, anomaly);
        }
        
      } catch (error) {
        console.error('Resource monitoring error:', error);
      }
    }, 1000); // Monitor every second
    
    // Cleanup on completion
    session.cleanupTasks.push(() => clearInterval(monitorInterval));
  }
  
  private detectResourceAnomalies(
    usage: ResourceUsage,
    session: MonitoringSession
  ): Promise<SecurityThreat[]> {
    const threats: SecurityThreat[] = [];
    
    // Check for excessive memory usage
    if (usage.memory > this.getMaxMemoryThreshold()) {
      threats.push({
        type: 'resource_exhaustion',
        severity: 'medium',
        description: `Excessive memory usage: ${usage.memory}MB`,
        resource: 'memory',
        value: usage.memory
      });
    }
    
    // Check for excessive CPU usage
    if (usage.cpu > this.getMaxCPUThreshold()) {
      threats.push({
        type: 'resource_exhaustion',
        severity: 'medium',
        description: `Excessive CPU usage: ${usage.cpu}%`,
        resource: 'cpu',
        value: usage.cpu
      });
    }
    
    // Check for unusual network activity
    if (usage.network > this.getMaxNetworkThreshold()) {
      threats.push({
        type: 'unusual_network_activity',
        severity: 'high',
        description: `Unusual network activity: ${usage.network}MB`,
        resource: 'network',
        value: usage.network
      });
    }
    
    return threats;
  }
}
```

### Security Event Logging
```typescript
// Comprehensive security event logging
export class SecurityEventLogger {
  private eventQueue: SecurityEvent[] = [];
  private loggers: SecurityLogger[] = [];
  
  constructor() {
    this.initializeLoggers();
  }
  
  async logSecurityEvent(event: SecurityEvent): Promise<void> {
    // Enrich event with metadata
    const enrichedEvent = await this.enrichEvent(event);
    
    // Add to queue
    this.eventQueue.push(enrichedEvent);
    
    // Process event
    await this.processEvent(enrichedEvent);
    
    // Check for alert conditions
    await this.checkAlertConditions(enrichedEvent);
  }
  
  private async enrichEvent(event: SecurityEvent): Promise<SecurityEvent> {
    return {
      ...event,
      timestamp: new Date(),
      sessionId: getCurrentSessionId(),
      userId: getCurrentUserId(),
      userAgent: process.platform,
      ipAddress: await this.getIPAddress(),
      context: await this.getExecutionContext()
    };
  }
  
  private async processEvent(event: SecurityEvent): Promise<void> {
    // Send to all configured loggers
    const promises = this.loggers.map(logger => logger.log(event));
    await Promise.allSettled(promises);
  }
  
  private async checkAlertConditions(event: SecurityEvent): Promise<void> {
    // Check for high-severity events
    if (event.severity === 'critical') {
      await this.sendImmediateAlert(event);
    }
    
    // Check for threat patterns
    const pattern = await this.detectThreatPattern(event);
    if (pattern) {
      await this.sendPatternAlert(event, pattern);
    }
    
    // Check for rate limiting violations
    const rateViolation = await this.checkRateLimitViolation(event);
    if (rateViolation) {
      await this.sendRateLimitAlert(event, rateViolation);
    }
  }
  
  private async sendImmediateAlert(event: SecurityEvent): Promise<void> {
    const alert: SecurityAlert = {
      id: generateAlertId(),
      type: 'immediate',
      severity: 'critical',
      event,
      message: `Critical security event: ${event.type}`,
      timestamp: new Date(),
      requiresAction: true
    };
    
    await this.dispatchAlert(alert);
  }
}
```

## Research Implications

### 1. Security Architecture
- **Multi-Layered Validation**: Comprehensive security checks at multiple levels
- **Real-time Monitoring**: Continuous threat detection during execution
- **Resource Protection**: Prevents resource exhaustion attacks
- **Audit Trail**: Complete logging of all security events

### 2. Threat Intelligence
- **Pattern Recognition**: AI-powered threat pattern detection
- **Behavioral Analysis**: Analysis of tool execution behavior
- **Anomaly Detection**: Identification of unusual activity patterns
- **Risk Assessment**: Dynamic risk calculation and mitigation

### 3. Policy Enforcement
- **Permission Integration**: Seamless integration with permission system
- **Resource Limits**: Configurable resource usage limits
- **Context-Aware Security**: Security decisions based on execution context
- **Adaptive Controls**: Dynamic security measure adjustment

---

**File Reference**: `restored-src/src/utils/permissions/`, `restored-src/src/utils/security/`  
**Analysis Confidence**: High (direct source observation)  
**Related Components**: `tools/BashTool/bashPermissions.ts`, `services/policyLimits/`

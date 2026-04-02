# Permission Architecture

## Introduction

Claude Code implements a sophisticated permission system that provides granular control over tool access, file operations, and system interactions. This architecture ensures security while maintaining flexibility for different use cases and user preferences.

## Permission System Overview

```mermaid
graph TB
    UserRequest[User Request] --> PermissionEngine[Permission Engine]
    PermissionEngine --> RuleEngine[Rule Engine]
    PermissionEngine --> ContextAnalyzer[Context Analyzer]
    PermissionEngine --> RiskAssessor[Risk Assessor]
    
    RuleEngine --> UserRules[User Rules]
    RuleEngine --> ProjectRules[Project Rules]
    RuleEngine --> GlobalRules[Global Rules]
    
    ContextAnalyzer --> SessionContext[Session Context]
    ContextAnalyzer --> ToolContext[Tool Context]
    ContextAnalyzer --> FileSystemContext[File System Context]
    
    RiskAssessor --> ThreatDetection[Threat Detection]
    RiskAssessor --> BehaviorAnalysis[Behavior Analysis]
    RiskAssessor --> HistoricalPattern[Historical Patterns]
    
    PermissionEngine --> Decision[Permission Decision]
    Decision --> Allow[Allow]
    Decision --> Deny[Deny]
    Decision --> Ask[Ask User]
    
    Decision --> AuditTrail[Audit Trail]
    Decision --> LearningSystem[Learning System]
```

## Core Permission Types

### Permission Modes
```typescript
// Permission mode definitions from types/permissions.ts
export enum PermissionMode {
  acceptEdits = 'accept_edits',        // Auto-accept file edits
  bypassPermissions = 'bypass_permissions', // Skip all permission checks
  default = 'default',                // Standard permission checking
  dontAsk = 'dont_ask',                // Auto-deny risky operations
  plan = 'plan',                      // Require plan approval
  auto = 'auto',                      // Auto-approve safe operations
  bubble = 'bubble'                   // Bubble up to higher level
}

export interface PermissionModeConfig {
  mode: PermissionMode;
  tools: string[];
  operations: string[];
  conditions: PermissionCondition[];
  overrides: PermissionOverride[];
}
```

### Permission Behaviors
```typescript
// Permission behavior definitions
export enum PermissionBehavior {
  allow = 'allow',                    // Explicitly allow
  deny = 'deny',                      // Explicitly deny
  ask = 'ask',                        // Ask user for confirmation
  conditional = 'conditional'          // Conditional approval
}

export interface PermissionRule {
  id: string;
  name: string;
  description: string;
  behavior: PermissionBehavior;
  conditions: PermissionCondition[];
  actions: string[];
  resources: string[];
  priority: number;
  enabled: boolean;
}
```

### Permission Rule Sources
```typescript
// Permission rule source hierarchy
export enum PermissionRuleSource {
  userSettings = 'user_settings',     // User-specific rules
  projectSettings = 'project_settings', // Project-specific rules
  cliArg = 'cli_arg',                 // Command line arguments
  environment = 'environment',         // Environment variables
  global = 'global',                  // Global defaults
  session = 'session',                // Session-specific rules
  learned = 'learned'                 // Learned from user behavior
}

export interface PermissionRuleValue {
  toolName: string;
  content?: string;
  pattern?: string;
  conditions?: PermissionCondition[];
  behavior: PermissionBehavior;
  source: PermissionRuleSource;
  timestamp: Date;
}
```

## Permission Engine Architecture

### Core Permission Engine
```typescript
// Main permission evaluation engine
export class PermissionEngine {
  private ruleEngine: RuleEngine;
  private contextAnalyzer: ContextAnalyzer;
  private riskAssessor: RiskAssessor;
  private learningSystem: LearningSystem;
  private auditLogger: AuditLogger;
  
  constructor() {
    this.ruleEngine = new RuleEngine();
    this.contextAnalyzer = new ContextAnalyzer();
    this.riskAssessor = new RiskAssessor();
    this.learningSystem = new LearningSystem();
    this.auditLogger = new AuditLogger();
  }
  
  async evaluatePermission(
    request: PermissionRequest
  ): Promise<PermissionResult> {
    // 1. Analyze request context
    const context = await this.contextAnalyzer.analyze(request);
    
    // 2. Assess risk level
    const riskAssessment = await this.riskAssessor.assess(request, context);
    
    // 3. Apply rule engine
    const ruleResult = await this.ruleEngine.evaluate(request, context);
    
    // 4. Consider learning system input
    const learningInput = await this.learningSystem.predict(request, context);
    
    // 5. Make final decision
    const decision = this.makeDecision(ruleResult, riskAssessment, learningInput);
    
    // 6. Log decision
    await this.auditLogger.log(request, decision, context);
    
    // 7. Update learning system
    await this.learningSystem.record(request, decision, context);
    
    return decision;
  }
  
  private makeDecision(
    ruleResult: RuleResult,
    riskAssessment: RiskAssessment,
    learningInput: LearningInput
  ): PermissionResult {
    // High-risk operations always require explicit approval
    if (riskAssessment.level === 'critical') {
      return {
        allowed: false,
        reason: 'Critical risk operation requires explicit approval',
        requiresConfirmation: true,
        riskLevel: 'critical'
      };
    }
    
    // Explicit deny rules take precedence
    if (ruleResult.behavior === PermissionBehavior.deny) {
      return {
        allowed: false,
        reason: ruleResult.reason || 'Explicitly denied by rule',
        requiresConfirmation: false,
        appliedRule: ruleResult.rule
      };
    }
    
    // Explicit allow rules
    if (ruleResult.behavior === PermissionBehavior.allow) {
      return {
        allowed: true,
        reason: ruleResult.reason || 'Explicitly allowed by rule',
        requiresConfirmation: false,
        appliedRule: ruleResult.rule
      };
    }
    
    // Conditional approval based on risk and learning
    if (riskAssessment.level === 'low' && learningInput.confidence > 0.8) {
      return {
        allowed: true,
        reason: 'Low risk with high confidence',
        requiresConfirmation: false,
        riskLevel: riskAssessment.level,
        confidence: learningInput.confidence
      };
    }
    
    // Default to asking user for medium-high risk
    return {
      allowed: false,
      reason: 'Requires user confirmation',
      requiresConfirmation: true,
      riskLevel: riskAssessment.level,
      suggestedAction: learningInput.suggestedAction
    };
  }
}
```

### Rule Engine Implementation
```typescript
// Rule evaluation engine
export class RuleEngine {
  private rules = new Map<string, PermissionRule>();
  private ruleHierarchy: PermissionRuleSource[] = [
    PermissionRuleSource.cliArg,
    PermissionRuleSource.userSettings,
    PermissionRuleSource.projectSettings,
    PermissionRuleSource.session,
    PermissionRuleSource.global
  ];
  
  async evaluate(
    request: PermissionRequest,
    context: PermissionContext
  ): Promise<RuleResult> {
    // Get applicable rules
    const applicableRules = this.getApplicableRules(request, context);
    
    // Sort by priority
    const sortedRules = applicableRules.sort((a, b) => b.priority - a.priority);
    
    // Evaluate rules in order
    for (const rule of sortedRules) {
      const evaluation = await this.evaluateRule(rule, request, context);
      
      if (evaluation.matches) {
        return {
          behavior: rule.behavior,
          rule,
          reason: evaluation.reason,
          matches: true
        };
      }
    }
    
    // No matching rules found
    return {
      behavior: PermissionBehavior.ask,
      rule: null,
      reason: 'No matching rules found',
      matches: false
    };
  }
  
  private getApplicableRules(
    request: PermissionRequest,
    context: PermissionContext
  ): PermissionRule[] {
    const applicable: PermissionRule[] = [];
    
    for (const rule of this.rules.values()) {
      if (!rule.enabled) continue;
      
      // Check tool applicability
      if (rule.actions.length > 0 && !rule.actions.includes(request.toolName)) {
        continue;
      }
      
      // Check resource applicability
      if (rule.resources.length > 0 && !this.matchesResources(rule.resources, request.resources)) {
        continue;
      }
      
      applicable.push(rule);
    }
    
    return applicable;
  }
  
  private async evaluateRule(
    rule: PermissionRule,
    request: PermissionRequest,
    context: PermissionContext
  ): Promise<RuleEvaluation> {
    // Evaluate all conditions
    const conditionResults = await Promise.all(
      rule.conditions.map(condition => this.evaluateCondition(condition, request, context))
    );
    
    // All conditions must match for rule to apply
    const allMatch = conditionResults.every(result => result.matches);
    
    return {
      matches: allMatch,
      reason: allMatch ? `Rule "${rule.name}" matched` : `Rule "${rule.name}" did not match`,
      conditionResults
    };
  }
  
  private async evaluateCondition(
    condition: PermissionCondition,
    request: PermissionRequest,
    context: PermissionContext
  ): Promise<ConditionEvaluation> {
    switch (condition.type) {
      case 'tool_name':
        return this.evaluateToolNameCondition(condition, request);
        
      case 'resource_path':
        return this.evaluateResourcePathCondition(condition, request);
        
      case 'user_role':
        return this.evaluateUserRoleCondition(condition, context);
        
      case 'time_of_day':
        return this.evaluateTimeOfDayCondition(condition, context);
        
      case 'risk_level':
        return this.evaluateRiskLevelCondition(condition, context);
        
      default:
        return { matches: false, reason: `Unknown condition type: ${condition.type}` };
    }
  }
}
```

## Context Analysis

### Permission Context Analyzer
```typescript
// Context analysis for permission decisions
export class ContextAnalyzer {
  async analyze(request: PermissionRequest): Promise<PermissionContext> {
    const context: PermissionContext = {
      sessionId: request.sessionId,
      userId: request.userId,
      toolName: request.toolName,
      operation: request.operation,
      resources: request.resources,
      timestamp: new Date(),
      environment: await this.analyzeEnvironment(request),
      session: await this.analyzeSession(request),
      user: await this.analyzeUser(request),
      project: await this.analyzeProject(request),
      filesystem: await this.analyzeFileSystem(request)
    };
    
    return context;
  }
  
  private async analyzeEnvironment(request: PermissionRequest): Promise<EnvironmentContext> {
    return {
      platform: process.platform,
      nodeVersion: process.version,
      cwd: process.cwd(),
      env: this.sanitizeEnvironment(process.env),
      shell: process.env.SHELL || process.env.COMSPEC,
      terminal: process.env.TERM || process.env.TERM_PROGRAM
    };
  }
  
  private async analyzeSession(request: PermissionRequest): Promise<SessionContext> {
    const session = await this.getSession(request.sessionId);
    
    return {
      id: request.sessionId,
      startTime: session.startTime,
      duration: Date.now() - session.startTime.getTime(),
      toolUsageCount: session.toolUsageCount.get(request.toolName) || 0,
      recentOperations: session.recentOperations.slice(-10),
      permissionMode: session.permissionMode,
      previousDecisions: session.previousDecisions.slice(-5)
    };
  }
  
  private async analyzeUser(request: PermissionRequest): Promise<UserContext> {
    const user = await this.getUser(request.userId);
    
    return {
      id: request.userId,
      role: user.role,
      experience: user.experience,
      trustLevel: user.trustLevel,
      preferences: user.preferences,
      history: user.history.slice(-20),
      learnedBehaviors: user.learnedBehaviors
    };
  }
  
  private async analyzeProject(request: PermissionRequest): Promise<ProjectContext> {
    const project = await this.getProject(request.projectId);
    
    return {
      id: request.projectId,
      name: project.name,
      type: project.type,
      sensitivity: project.sensitivity,
      team: project.team,
      rules: project.rules,
      trustedPaths: project.trustedPaths,
      restrictedPaths: project.restrictedPaths
    };
  }
  
  private async analyzeFileSystem(request: PermissionRequest): Promise<FileSystemContext> {
    const fileSystemContext: FileSystemContext = {
      currentDirectory: process.cwd(),
      accessiblePaths: [],
      restrictedPaths: [],
      fileTypes: new Map()
    };
    
    // Analyze resource paths
    for (const resource of request.resources) {
      if (resource.type === 'file_path') {
        const pathInfo = await this.analyzePath(resource.value);
        fileSystemContext.accessiblePaths.push(pathInfo);
        
        // Track file types
        const ext = path.extname(resource.value);
        const count = fileSystemContext.fileTypes.get(ext) || 0;
        fileSystemContext.fileTypes.set(ext, count + 1);
      }
    }
    
    return fileSystemContext;
  }
  
  private sanitizeEnvironment(env: Record<string, string>): Record<string, string> {
    const sanitized: Record<string, string> = {};
    
    // Include safe environment variables
    const safeVars = [
      'PATH', 'HOME', 'USER', 'SHELL', 'TERM', 'LANG', 'LC_ALL',
      'NODE_ENV', 'npm_config_prefix', 'EDITOR'
    ];
    
    for (const key of safeVars) {
      if (env[key]) {
        sanitized[key] = env[key];
      }
    }
    
    return sanitized;
  }
}
```

## Risk Assessment

### Risk Assessment Framework
```typescript
// Risk assessment for permission decisions
export class RiskAssessor {
  private riskFactors = new Map<string, RiskFactor>();
  private riskThresholds = new Map<string, number>();
  
  constructor() {
    this.initializeRiskFactors();
    this.initializeRiskThresholds();
  }
  
  async assess(
    request: PermissionRequest,
    context: PermissionContext
  ): Promise<RiskAssessment> {
    const factors = await this.calculateRiskFactors(request, context);
    const score = this.calculateRiskScore(factors);
    const level = this.determineRiskLevel(score);
    const mitigations = this.suggestMitigations(factors, level);
    
    return {
      score,
      level,
      factors,
      mitigations,
      confidence: this.calculateConfidence(factors)
    };
  }
  
  private async calculateRiskFactors(
    request: PermissionRequest,
    context: PermissionContext
  ): Promise<RiskFactor[]> {
    const factors: RiskFactor[] = [];
    
    // Tool-specific risk factors
    const toolRisk = await this.assessToolRisk(request.toolName, request.operation);
    factors.push(toolRisk);
    
    // Resource risk factors
    for (const resource of request.resources) {
      const resourceRisk = await this.assessResourceRisk(resource, context);
      factors.push(resourceRisk);
    }
    
    // Contextual risk factors
    const contextRisk = await this.assessContextRisk(context);
    factors.push(...contextRisk);
    
    // Behavioral risk factors
    const behaviorRisk = await this.assessBehaviorRisk(request, context);
    factors.push(behaviorRisk);
    
    return factors;
  }
  
  private async assessToolRisk(toolName: string, operation: string): Promise<RiskFactor> {
    const toolRisk = this.getToolRiskLevel(toolName);
    const operationRisk = this.getOperationRiskLevel(operation);
    
    return {
      type: 'tool',
      name: `${toolName}_${operation}`,
      score: Math.max(toolRisk, operationRisk),
      weight: 0.3,
      description: `Risk assessment for ${toolName} ${operation}`,
      details: {
        toolRisk,
        operationRisk
      }
    };
  }
  
  private async assessResourceRisk(
    resource: Resource,
    context: PermissionContext
  ): Promise<RiskFactor> {
    let riskScore = 0;
    let details: any = {};
    
    switch (resource.type) {
      case 'file_path':
        const pathRisk = await this.assessPathRisk(resource.value, context);
        riskScore = pathRisk.score;
        details = pathRisk.details;
        break;
        
      case 'url':
        const urlRisk = await this.assessUrlRisk(resource.value);
        riskScore = urlRisk.score;
        details = urlRisk.details;
        break;
        
      case 'command':
        const commandRisk = await this.assessCommandRisk(resource.value);
        riskScore = commandRisk.score;
        details = commandRisk.details;
        break;
    }
    
    return {
      type: 'resource',
      name: resource.type,
      score: riskScore,
      weight: 0.4,
      description: `Risk assessment for ${resource.type}`,
      details
    };
  }
  
  private async assessPathRisk(
    filePath: string,
    context: PermissionContext
  ): Promise<RiskAssessment> {
    let riskScore = 0;
    const details: any = {};
    
    // Check for sensitive paths
    const sensitivePaths = [
      '/etc/passwd', '/etc/shadow', '/etc/hosts',
      '~/.ssh/', '~/.aws/', '~/.config/',
      'C:\\Windows\\System32', 'C:\\Users'
    ];
    
    for (const sensitivePath of sensitivePaths) {
      if (filePath.includes(sensitivePath)) {
        riskScore += 0.8;
        details.sensitivePath = sensitivePath;
      }
    }
    
    // Check for system directories
    const systemDirs = ['/bin', '/sbin', '/usr/bin', '/usr/sbin'];
    for (const systemDir of systemDirs) {
      if (filePath.startsWith(systemDir)) {
        riskScore += 0.6;
        details.systemPath = systemDir;
      }
    }
    
    // Check file extension
    const ext = path.extname(filePath);
    const riskyExtensions = ['.sh', '.bat', '.cmd', '.exe', '.scr'];
    if (riskyExtensions.includes(ext)) {
      riskScore += 0.4;
      details.riskyExtension = ext;
    }
    
    return { score: Math.min(riskScore, 1), details };
  }
  
  private calculateRiskScore(factors: RiskFactor[]): number {
    let totalScore = 0;
    let totalWeight = 0;
    
    for (const factor of factors) {
      totalScore += factor.score * factor.weight;
      totalWeight += factor.weight;
    }
    
    return totalWeight > 0 ? totalScore / totalWeight : 0;
  }
  
  private determineRiskLevel(score: number): RiskLevel {
    if (score >= 0.8) return 'critical';
    if (score >= 0.6) return 'high';
    if (score >= 0.4) return 'medium';
    if (score >= 0.2) return 'low';
    return 'minimal';
  }
}
```

## Learning System Integration

### Permission Learning System
```typescript
// Learning system for permission decisions
export class LearningSystem {
  private decisionHistory: PermissionDecision[] = [];
  private userBehaviors = new Map<string, UserBehavior>();
  private patterns = new Map<string, PermissionPattern>();
  
  async predict(
    request: PermissionRequest,
    context: PermissionContext
  ): Promise<LearningInput> {
    // Find similar historical decisions
    const similarDecisions = this.findSimilarDecisions(request, context);
    
    // Analyze user behavior patterns
    const userBehavior = this.getUserBehavior(context.user.id);
    
    // Identify permission patterns
    const patterns = this.identifyPatterns(request, context);
    
    // Calculate prediction
    const prediction = this.calculatePrediction(similarDecisions, userBehavior, patterns);
    
    return {
      confidence: prediction.confidence,
      suggestedAction: prediction.action,
      reasoning: prediction.reasoning,
      similarCases: similarDecisions.slice(0, 3)
    };
  }
  
  async record(
    request: PermissionRequest,
    decision: PermissionResult,
    context: PermissionContext
  ): Promise<void> {
    const decisionRecord: PermissionDecision = {
      request,
      decision,
      context,
      timestamp: new Date()
    };
    
    this.decisionHistory.push(decisionRecord);
    
    // Update user behavior
    this.updateUserBehavior(context.user.id, decisionRecord);
    
    // Update patterns
    this.updatePatterns(decisionRecord);
    
    // Limit history size
    if (this.decisionHistory.length > 10000) {
      this.decisionHistory.splice(0, 1000);
    }
  }
  
  private findSimilarDecisions(
    request: PermissionRequest,
    context: PermissionContext
  ): PermissionDecision[] {
    const similar: PermissionDecision[] = [];
    
    for (const decision of this.decisionHistory) {
      const similarity = this.calculateSimilarity(request, context, decision);
      
      if (similarity > 0.7) {
        similar.push(decision);
      }
    }
    
    // Sort by similarity and recency
    return similar
      .sort((a, b) => {
        const similarityA = this.calculateSimilarity(request, context, a);
        const similarityB = this.calculateSimilarity(request, context, b);
        
        if (similarityA !== similarityB) {
          return similarityB - similarityA;
        }
        
        return b.timestamp.getTime() - a.timestamp.getTime();
      })
      .slice(0, 10);
  }
  
  private calculateSimilarity(
    request: PermissionRequest,
    context: PermissionContext,
    decision: PermissionDecision
  ): number {
    let similarity = 0;
    let factors = 0;
    
    // Tool name similarity
    if (request.toolName === decision.request.toolName) {
      similarity += 0.3;
    }
    factors++;
    
    // Operation similarity
    if (request.operation === decision.request.operation) {
      similarity += 0.2;
    }
    factors++;
    
    // Resource similarity
    const resourceSimilarity = this.calculateResourceSimilarity(
      request.resources,
      decision.request.resources
    );
    similarity += resourceSimilarity * 0.3;
    factors++;
    
    // Context similarity
    if (context.user.id === decision.context.user.id) {
      similarity += 0.1;
    }
    factors++;
    
    // Time similarity (within same hour)
    const timeDiff = Math.abs(
      context.timestamp.getTime() - decision.context.timestamp.getTime()
    );
    if (timeDiff < 60 * 60 * 1000) { // 1 hour
      similarity += 0.1;
    }
    factors++;
    
    return factors > 0 ? similarity / factors : 0;
  }
}
```

## Research Implications

### 1. Permission Architecture
- **Hierarchical Rules**: Multi-level permission rule system with precedence
- **Context-Aware Decisions**: Rich context analysis for informed decisions
- **Risk Assessment**: Sophisticated risk evaluation framework
- **Learning Integration**: Machine learning-based permission optimization

### 2. Security Engineering
- **Granular Control**: Fine-grained permission management
- **Dynamic Evaluation**: Real-time permission assessment
- **Audit Trail**: Comprehensive logging and monitoring
- **Adaptive Security**: Learning-based security improvements

### 3. User Experience
- **Intelligent Defaults**: Smart default permission behaviors
- **Progressive Trust**: Trust building over time
- **Contextual Prompts**: Relevant permission requests
- **Behavioral Learning**: Adaptation to user patterns

---

**File Reference**: `restored-src/src/types/permissions.ts`, `restored-src/src/utils/permissions/`  
**Analysis Confidence**: High (direct source observation)  
**Related Components**: `tools/BashTool/bashPermissions.ts`, `services/policyLimits/`

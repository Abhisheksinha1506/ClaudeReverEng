# Security Validation Layers

## Introduction

Claude Code implements a multi-layered security validation system that provides comprehensive protection against various attack vectors. Each layer focuses on specific security aspects while working together to create a robust defense-in-depth architecture.

## Validation Layer Architecture

```mermaid
graph TB
    Input[Tool Input] --> Layer1[Input Sanitization]
    Layer1 --> Layer2[Semantic Analysis]
    Layer2 --> Layer3[Pattern Matching]
    Layer3 --> Layer4[Resource Validation]
    Layer4 --> Layer5[Behavioral Analysis]
    Layer5 --> Layer6[Context Validation]
    Layer6 --> Output[Security Decision]
    
    Layer1 --> ThreatDB[Threat Database]
    Layer2 --> MLModel[ML Models]
    Layer3 --> RuleEngine[Rule Engine]
    Layer4 --> ResourceDB[Resource Database]
    Layer5 --> BehaviorDB[Behavior Database]
    Layer6 --> ContextDB[Context Database]
    
    ThreatDB --> AlertSystem[Alert System]
    MLModel --> AlertSystem
    RuleEngine --> AlertSystem
    ResourceDB --> AlertSystem
    BehaviorDB --> AlertSystem
    ContextDB --> AlertSystem
```

## Layer 1: Input Sanitization

### Sanitization Framework
```typescript
// Comprehensive input sanitization
export class InputSanitizer {
  private sanitizationRules = new Map<string, SanitizationRule[]>();
  private threatPatterns = new Map<string, ThreatPattern[]>();
  
  constructor() {
    this.initializeSanitizationRules();
    this.initializeThreatPatterns();
  }
  
  async sanitize(input: unknown, toolName: string): Promise<SanitizationResult> {
    const result: SanitizationResult = {
      isSafe: true,
      sanitizedInput: input,
      threats: [],
      warnings: [],
      transformations: []
    };
    
    // Convert to string for analysis
    const inputString = JSON.stringify(input);
    
    // 1. Remove null bytes and control characters
    const cleaned1 = this.removeControlCharacters(inputString);
    if (cleaned1 !== inputString) {
      result.transformations.push({
        type: 'control_chars_removed',
        description: 'Removed control characters'
      });
    }
    
    // 2. Normalize Unicode
    const cleaned2 = this.normalizeUnicode(cleaned1);
    if (cleaned2 !== cleaned1) {
      result.transformations.push({
        type: 'unicode_normalized',
        description: 'Normalized Unicode characters'
      });
    }
    
    // 3. Check for injection patterns
    const injectionThreats = this.detectInjectionPatterns(cleaned2);
    result.threats.push(...injectionThreats);
    
    // 4. Check for encoding attacks
    const encodingThreats = this.detectEncodingAttacks(cleaned2);
    result.threats.push(...encodingThreats);
    
    // 5. Apply tool-specific sanitization
    const toolSpecificResult = await this.applyToolSpecificSanitization(
      cleaned2, toolName
    );
    result.threats.push(...toolSpecificResult.threats);
    result.warnings.push(...toolSpecificResult.warnings);
    
    // 6. Reconstruct sanitized input
    try {
      result.sanitizedInput = JSON.parse(toolSpecificResult.sanitizedString);
    } catch (error) {
      result.isSafe = false;
      result.threats.push({
        type: 'invalid_json',
        severity: 'high',
        description: 'Sanitization resulted in invalid JSON',
        pattern: ''
      });
    }
    
    result.isSafe = result.threats.filter(t => t.severity === 'critical').length === 0;
    
    return result;
  }
  
  private removeControlCharacters(input: string): string {
    // Remove null bytes and other control characters except newlines and tabs
    return input.replace(/[\x00-\x08\x0B\x0C\x0E-\x1F\x7F]/g, '');
  }
  
  private normalizeUnicode(input: string): string {
    // Normalize Unicode to prevent homograph attacks
    return input.normalize('NFKC');
  }
  
  private detectInjectionPatterns(input: string): ThreatPattern[] {
    const threats: ThreatPattern[] = [];
    
    // SQL injection patterns
    const sqlPatterns = [
      /('|(\\')|(;|(\s)+(union|select|insert|update|delete|drop|create|alter))/gi,
      /(\s)*(exec|execute)(\s)+(\()/gi,
      /(\s)*(xp_|sp_)/gi
    ];
    
    for (const pattern of sqlPatterns) {
      if (pattern.test(input)) {
        threats.push({
          type: 'sql_injection',
          severity: 'critical',
          pattern: pattern.source,
          description: 'Potential SQL injection pattern detected'
        });
      }
    }
    
    // Command injection patterns
    const commandPatterns = [
      /(;|\||&|`|\$\(|\$\{)/gi,
      /(rm\s+-rf|sudo\s+|chmod\s+777)/gi,
      /(curl\s+|wget\s+|nc\s+)/gi
    ];
    
    for (const pattern of commandPatterns) {
      if (pattern.test(input)) {
        threats.push({
          type: 'command_injection',
          severity: 'high',
          pattern: pattern.source,
          description: 'Potential command injection pattern detected'
        });
      }
    }
    
    // XSS patterns
    const xssPatterns = [
      /<script[^>]*>.*?<\/script>/gi,
      /javascript:/gi,
      /on\w+\s*=/gi,
      /<iframe[^>]*>/gi
    ];
    
    for (const pattern of xssPatterns) {
      if (pattern.test(input)) {
        threats.push({
          type: 'xss',
          severity: 'high',
          pattern: pattern.source,
          description: 'Potential XSS pattern detected'
        });
      }
    }
    
    return threats;
  }
  
  private detectEncodingAttacks(input: string): ThreatPattern[] {
    const threats: ThreatPattern[] = [];
    
    // Multiple encoding layers
    const encodedLayers = this.countEncodingLayers(input);
    if (encodedLayers > 2) {
      threats.push({
        type: 'multiple_encoding',
        severity: 'medium',
        pattern: '',
        description: `Multiple encoding layers detected: ${encodedLayers}`
      });
    }
    
    // Suspicious URL encoding
    const urlEncodedPatterns = [
      /%2e%2e[\/\\]/gi,  // URL encoded path traversal
      /%3cscript%3e/gi,   // URL encoded script tag
      /%26%23/gi          // URL encoded HTML entities
    ];
    
    for (const pattern of urlEncodedPatterns) {
      if (pattern.test(input)) {
        threats.push({
          type: 'url_encoding_attack',
          severity: 'medium',
          pattern: pattern.source,
          description: 'Suspicious URL encoding detected'
        });
      }
    }
    
    return threats;
  }
  
  private countEncodingLayers(input: string): number {
    let layers = 0;
    let current = input;
    
    // Try to decode multiple times
    while (layers < 5) {
      try {
        const decoded = decodeURIComponent(current);
        if (decoded === current) break;
        current = decoded;
        layers++;
      } catch {
        break;
      }
    }
    
    return layers;
  }
}
```

## Layer 2: Semantic Analysis

### Semantic Security Analyzer
```typescript
// Semantic analysis for security threats
export class SemanticSecurityAnalyzer {
  private semanticPatterns = new Map<string, SemanticPattern>();
  private mlModels = new Map<string, MLModel>();
  
  constructor() {
    this.initializeSemanticPatterns();
    this.loadMLModels();
  }
  
  async analyzeSemantics(
    input: string,
    toolName: string,
    context: SecurityContext
  ): Promise<SemanticAnalysisResult> {
    const result: SemanticAnalysisResult = {
      isSafe: true,
      threats: [],
      riskLevel: 'low',
      confidence: 1.0,
      semanticFeatures: {}
    };
    
    // 1. Extract semantic features
    const features = await this.extractSemanticFeatures(input, toolName);
    result.semanticFeatures = features;
    
    // 2. Analyze intent
    const intentAnalysis = await this.analyzeIntent(features);
    result.threats.push(...intentAnalysis.threats);
    
    // 3. Analyze behavior patterns
    const behaviorAnalysis = await this.analyzeBehaviorPatterns(features, context);
    result.threats.push(...behaviorAnalysis.threats);
    
    // 4. ML-based threat detection
    const mlAnalysis = await this.analyzeWithML(features, context);
    result.threats.push(...mlAnalysis.threats);
    result.confidence = mlAnalysis.confidence;
    
    // 5. Calculate overall risk
    result.riskLevel = this.calculateSemanticRisk(result.threats);
    result.isSafe = result.riskLevel !== 'critical' && result.riskLevel !== 'high';
    
    return result;
  }
  
  private async extractSemanticFeatures(
    input: string,
    toolName: string
  ): Promise<SemanticFeatures> {
    const features: SemanticFeatures = {
      commandIntents: [],
      dataTypes: [],
      operations: [],
      targets: [],
      modifiers: [],
      riskIndicators: []
    };
    
    // Extract command intents
    features.commandIntents = await this.extractCommandIntents(input, toolName);
    
    // Extract data types
    features.dataTypes = await this.extractDataTypes(input);
    
    // Extract operations
    features.operations = await this.extractOperations(input);
    
    // Extract targets
    features.targets = await this.extractTargets(input);
    
    // Extract modifiers
    features.modifiers = await this.extractModifiers(input);
    
    // Extract risk indicators
    features.riskIndicators = await this.extractRiskIndicators(input);
    
    return features;
  }
  
  private async extractCommandIntents(
    input: string,
    toolName: string
  ): Promise<CommandIntent[]> {
    const intents: CommandIntent[] = [];
    
    // Use NLP techniques to identify intent
    const tokens = this.tokenize(input);
    const posTags = this.posTag(tokens);
    const entities = this.extractEntities(tokens, posTags);
    
    // Analyze intent based on tool context
    switch (toolName) {
      case 'bash':
        intents.push(...this.analyzeBashIntent(tokens, entities));
        break;
      case 'file_edit':
        intents.push(...this.analyzeFileEditIntent(tokens, entities));
        break;
      case 'web_fetch':
        intents.push(...this.analyzeWebFetchIntent(tokens, entities));
        break;
    }
    
    return intents;
  }
  
  private async analyzeWithML(
    features: SemanticFeatures,
    context: SecurityContext
  ): Promise<MLAnalysisResult> {
    const result: MLAnalysisResult = {
      threats: [],
      confidence: 0.5
    };
    
    // Get appropriate ML model
    const model = this.mlModels.get('security_classifier');
    if (!model) return result;
    
    // Prepare features for ML
    const mlFeatures = this.prepareMLFeatures(features);
    
    // Run inference
    const prediction = await model.predict(mlFeatures);
    result.confidence = prediction.confidence;
    
    // Convert prediction to threats
    if (prediction.threats) {
      for (const threat of prediction.threats) {
        result.threats.push({
          type: threat.type,
          severity: threat.severity,
          pattern: '',
          description: threat.description,
          confidence: threat.confidence
        });
      }
    }
    
    return result;
  }
  
  private prepareMLFeatures(features: SemanticFeatures): number[] {
    // Convert semantic features to ML-compatible format
    const featureVector: number[] = [];
    
    // Intent features
    const intentTypes = ['read', 'write', 'delete', 'execute', 'network', 'system'];
    for (const intentType of intentTypes) {
      featureVector.push(
        features.commandIntents.filter(i => i.type === intentType).length
      );
    }
    
    // Risk indicator features
    const riskTypes = ['destructive', 'privilege_escalation', 'data_exfiltration', 'injection'];
    for (const riskType of riskTypes) {
      featureVector.push(
        features.riskIndicators.filter(r => r.type === riskType).length
      );
    }
    
    // Target features
    featureVector.push(features.targets.length);
    featureVector.push(features.targets.filter(t => t.type === 'system_file').length);
    featureVector.push(features.targets.filter(t => t.type === 'network').length);
    
    return featureVector;
  }
}
```

## Layer 3: Pattern Matching

### Advanced Pattern Engine
```typescript
// Advanced pattern matching engine
export class PatternEngine {
  private patterns = new Map<string, SecurityPattern[]>();
  private patternCache = new LRUCache<string, PatternMatch[]>(1000);
  
  constructor() {
    this.loadPatterns();
  }
  
  async matchPatterns(
    input: string,
    context: SecurityContext
  ): Promise<PatternMatchResult> {
    const cacheKey = this.generateCacheKey(input, context);
    
    // Check cache
    const cached = this.patternCache.get(cacheKey);
    if (cached) {
      return {
        matches: cached,
        fromCache: true
      };
    }
    
    const matches: PatternMatch[] = [];
    
    // 1. Exact pattern matching
    const exactMatches = await this.matchExactPatterns(input, context);
    matches.push(...exactMatches);
    
    // 2. Fuzzy pattern matching
    const fuzzyMatches = await this.matchFuzzyPatterns(input, context);
    matches.push(...fuzzyMatches);
    
    // 3. Semantic pattern matching
    const semanticMatches = await this.matchSemanticPatterns(input, context);
    matches.push(...semanticMatches);
    
    // 4. Behavioral pattern matching
    const behavioralMatches = await this.matchBehavioralPatterns(input, context);
    matches.push(...behavioralMatches);
    
    // 5. Temporal pattern matching
    const temporalMatches = await this.matchTemporalPatterns(input, context);
    matches.push(...temporalMatches);
    
    // Cache results
    this.patternCache.set(cacheKey, matches);
    
    return {
      matches,
      fromCache: false
    };
  }
  
  private async matchExactPatterns(
    input: string,
    context: SecurityContext
  ): Promise<PatternMatch[]> {
    const matches: PatternMatch[] = [];
    const patterns = this.patterns.get('exact') || [];
    
    for (const pattern of patterns) {
      if (pattern.regex.test(input)) {
        const match: PatternMatch = {
          patternId: pattern.id,
          patternType: 'exact',
          severity: pattern.severity,
          confidence: 1.0,
          matches: input.match(pattern.regex) || [],
          description: pattern.description,
          mitigation: pattern.mitigation
        };
        
        matches.push(match);
      }
    }
    
    return matches;
  }
  
  private async matchFuzzyPatterns(
    input: string,
    context: SecurityContext
  ): Promise<PatternMatch[]> {
    const matches: PatternMatch[] = [];
    const patterns = this.patterns.get('fuzzy') || [];
    
    for (const pattern of patterns) {
      const similarity = this.calculateFuzzySimilarity(input, pattern.pattern);
      
      if (similarity > pattern.threshold) {
        const match: PatternMatch = {
          patternId: pattern.id,
          patternType: 'fuzzy',
          severity: pattern.severity,
          confidence: similarity,
          matches: [],
          description: pattern.description,
          mitigation: pattern.mitigation,
          similarity
        };
        
        matches.push(match);
      }
    }
    
    return matches;
  }
  
  private async matchSemanticPatterns(
    input: string,
    context: SecurityContext
  ): Promise<PatternMatch[]> {
    const matches: PatternMatch[] = [];
    const patterns = this.patterns.get('semantic') || [];
    
    // Extract semantic features
    const features = await this.extractSemanticFeatures(input);
    
    for (const pattern of patterns) {
      const semanticSimilarity = this.calculateSemanticSimilarity(features, pattern.features);
      
      if (semanticSimilarity > pattern.threshold) {
        const match: PatternMatch = {
          patternId: pattern.id,
          patternType: 'semantic',
          severity: pattern.severity,
          confidence: semanticSimilarity,
          matches: [],
          description: pattern.description,
          mitigation: pattern.mitigation,
          semanticSimilarity
        };
        
        matches.push(match);
      }
    }
    
    return matches;
  }
  
  private calculateFuzzySimilarity(input: string, pattern: string): number {
    // Use Levenshtein distance or similar algorithm
    const distance = this.levenshteinDistance(input, pattern);
    const maxLength = Math.max(input.length, pattern.length);
    
    return 1 - (distance / maxLength);
  }
  
  private calculateSemanticSimilarity(
    features: SemanticFeatures,
    patternFeatures: SemanticFeatures
  ): number {
    // Calculate semantic similarity using vector space model
    const vector1 = this.featuresToVector(features);
    const vector2 = this.featuresToVector(patternFeatures);
    
    return this.cosineSimilarity(vector1, vector2);
  }
}
```

## Layer 4: Resource Validation

### Resource Security Validator
```typescript
// Resource validation and access control
export class ResourceValidator {
  private resourcePolicies = new Map<string, ResourcePolicy>();
  private accessHistory = new Map<string, ResourceAccess[]>();
  
  constructor() {
    this.loadResourcePolicies();
  }
  
  async validateResourceAccess(
    resources: Resource[],
    context: SecurityContext
  ): Promise<ResourceValidationResult> {
    const result: ResourceValidationResult = {
      isAllowed: true,
      violations: [],
      warnings: [],
      requiredPermissions: []
    };
    
    for (const resource of resources) {
      const validation = await this.validateSingleResource(resource, context);
      
      result.violations.push(...validation.violations);
      result.warnings.push(...validation.warnings);
      result.requiredPermissions.push(...validation.requiredPermissions);
      
      if (!validation.isAllowed) {
        result.isAllowed = false;
      }
    }
    
    return result;
  }
  
  private async validateSingleResource(
    resource: Resource,
    context: SecurityContext
  ): Promise<SingleResourceValidation> {
    const validation: SingleResourceValidation = {
      isAllowed: true,
      violations: [],
      warnings: [],
      requiredPermissions: []
    };
    
    switch (resource.type) {
      case 'file_path':
        await this.validateFilePath(resource, context, validation);
        break;
      case 'url':
        await this.validateUrl(resource, context, validation);
        break;
      case 'command':
        await this.validateCommand(resource, context, validation);
        break;
      case 'network':
        await this.validateNetwork(resource, context, validation);
        break;
    }
    
    return validation;
  }
  
  private async validateFilePath(
    resource: Resource,
    context: SecurityContext,
    validation: SingleResourceValidation
  ): Promise<void> {
    const filePath = resource.value as string;
    
    // 1. Path traversal validation
    if (this.containsPathTraversal(filePath)) {
      validation.violations.push({
        type: 'path_traversal',
        severity: 'critical',
        description: 'Path traversal attempt detected',
        resource: filePath
      });
      validation.isAllowed = false;
      return;
    }
    
    // 2. Normalize path
    const normalizedPath = path.normalize(filePath);
    
    // 3. Check against deny list
    const deniedPaths = await this.getDeniedPaths(context);
    for (const deniedPath of deniedPaths) {
      if (normalizedPath.startsWith(deniedPath)) {
        validation.violations.push({
          type: 'access_denied',
          severity: 'high',
          description: `Access denied to path: ${deniedPath}`,
          resource: normalizedPath
        });
        validation.isAllowed = false;
        return;
      }
    }
    
    // 4. Check sensitive files
    const sensitiveFiles = await this.getSensitiveFiles(context);
    for (const sensitiveFile of sensitiveFiles) {
      if (normalizedPath.includes(sensitiveFile)) {
        validation.warnings.push({
          type: 'sensitive_file',
          severity: 'medium',
          description: `Accessing sensitive file: ${sensitiveFile}`,
          resource: normalizedPath
        });
      }
    }
    
    // 5. Check file existence and permissions
    try {
      const stats = await fs.stat(normalizedPath);
      
      // Check if it's a directory when file expected
      if (stats.isDirectory() && resource.expectedType === 'file') {
        validation.violations.push({
          type: 'type_mismatch',
          severity: 'medium',
          description: 'Path points to directory, file expected',
          resource: normalizedPath
        });
        validation.isAllowed = false;
      }
      
      // Check file size limits
      if (stats.size > this.getMaxFileSize()) {
        validation.violations.push({
          type: 'size_limit',
          severity: 'medium',
          description: `File too large: ${stats.size} bytes`,
          resource: normalizedPath
        });
      }
      
    } catch (error) {
      // File doesn't exist or can't access
      if (error.code === 'ENOENT') {
        validation.warnings.push({
          type: 'file_not_found',
          severity: 'low',
          description: 'File does not exist',
          resource: normalizedPath
        });
      } else {
        validation.violations.push({
          type: 'access_error',
          severity: 'medium',
          description: `Cannot access file: ${error.message}`,
          resource: normalizedPath
        });
        validation.isAllowed = false;
      }
    }
  }
  
  private async validateUrl(
    resource: Resource,
    context: SecurityContext,
    validation: SingleResourceValidation
  ): Promise<void> {
    const url = resource.value as string;
    
    try {
      const parsedUrl = new URL(url);
      
      // 1. Protocol validation
      const allowedProtocols = ['http:', 'https:'];
      if (!allowedProtocols.includes(parsedUrl.protocol)) {
        validation.violations.push({
          type: 'invalid_protocol',
          severity: 'high',
          description: `Protocol not allowed: ${parsedUrl.protocol}`,
          resource: url
        });
        validation.isAllowed = false;
        return;
      }
      
      // 2. Host validation
      const deniedHosts = await this.getDeniedHosts(context);
      if (deniedHosts.includes(parsedUrl.hostname)) {
        validation.violations.push({
          type: 'denied_host',
          severity: 'high',
          description: `Host not allowed: ${parsedUrl.hostname}`,
          resource: url
        });
        validation.isAllowed = false;
        return;
      }
      
      // 3. Local network validation
      if (this.isLocalNetwork(parsedUrl.hostname)) {
        validation.warnings.push({
          type: 'local_network',
          severity: 'medium',
          description: 'Accessing local network resource',
          resource: url
        });
      }
      
      // 4. Suspicious URL patterns
      const suspiciousPatterns = [
        /pastebin\.com/,
        /hastebin\.com/,
        /0x0\.st/,
        /transfer\.sh/
      ];
      
      for (const pattern of suspiciousPatterns) {
        if (pattern.test(url)) {
          validation.warnings.push({
            type: 'suspicious_url',
            severity: 'medium',
            description: 'Suspicious URL pattern detected',
            resource: url
          });
        }
      }
      
    } catch (error) {
      validation.violations.push({
        type: 'invalid_url',
        severity: 'high',
        description: `Invalid URL: ${error.message}`,
        resource: url
      });
      validation.isAllowed = false;
    }
  }
}
```

## Layer 5: Behavioral Analysis

### Behavior Pattern Detection
```typescript
// Behavioral analysis for anomaly detection
export class BehavioralAnalyzer {
  private behaviorProfiles = new Map<string, BehaviorProfile>();
  private anomalyDetector = new AnomalyDetector();
  private recentBehaviors = new CircularBuffer<BehaviorEvent>(1000);
  
  constructor() {
    this.loadBehaviorProfiles();
  }
  
  async analyzeBehavior(
    input: string,
    toolName: string,
    context: SecurityContext
  ): Promise<BehaviorAnalysisResult> {
    const result: BehaviorAnalysisResult = {
      isNormal: true,
      anomalies: [],
      riskScore: 0,
      behaviorType: 'normal'
    };
    
    // 1. Extract behavior features
    const behaviorEvent = this.extractBehaviorEvent(input, toolName, context);
    
    // 2. Compare with user profile
    const userProfile = this.behaviorProfiles.get(context.userId);
    if (userProfile) {
      const profileAnalysis = await this.compareWithProfile(behaviorEvent, userProfile);
      result.anomalies.push(...profileAnalysis.anomalies);
    }
    
    // 3. Check for temporal anomalies
    const temporalAnomalies = await this.detectTemporalAnomalies(behaviorEvent);
    result.anomalies.push(...temporalAnomalies);
    
    // 4. Check for sequence anomalies
    const sequenceAnomalies = await this.detectSequenceAnomalies(behaviorEvent);
    result.anomalies.push(...sequenceAnomalies);
    
    // 5. Calculate risk score
    result.riskScore = this.calculateBehaviorRiskScore(result.anomalies);
    
    // 6. Determine behavior type
    result.behaviorType = this.classifyBehavior(result.anomalies, result.riskScore);
    result.isNormal = result.behaviorType === 'normal';
    
    // 7. Update behavior history
    this.recentBehaviors.add(behaviorEvent);
    
    return result;
  }
  
  private extractBehaviorEvent(
    input: string,
    toolName: string,
    context: SecurityContext
  ): BehaviorEvent {
    return {
      id: generateEventId(),
      timestamp: new Date(),
      userId: context.userId,
      sessionId: context.sessionId,
      toolName,
      input: this.sanitizeInput(input),
      inputLength: input.length,
      inputComplexity: this.calculateComplexity(input),
      resources: this.extractResources(input),
      patterns: this.extractPatterns(input),
      riskIndicators: this.extractRiskIndicators(input)
    };
  }
  
  private async compareWithProfile(
    event: BehaviorEvent,
    profile: BehaviorProfile
  ): Promise<Anomaly[]> {
    const anomalies: Anomaly[] = [];
    
    // 1. Tool usage frequency anomaly
    const toolFreq = profile.toolUsage.get(event.toolName) || 0;
    const expectedFreq = this.calculateExpectedFrequency(event.toolName, profile);
    
    if (toolFreq < expectedFreq * 0.1) {
      anomalies.push({
        type: 'rare_tool_usage',
        severity: 'low',
        description: `Rare usage of tool: ${event.toolName}`,
        confidence: 0.8,
        details: {
          actual: toolFreq,
          expected: expectedFreq
        }
      });
    }
    
    // 2. Input length anomaly
    const avgLength = profile.averageInputLength;
    if (Math.abs(event.inputLength - avgLength) > avgLength * 2) {
      anomalies.push({
        type: 'unusual_input_length',
        severity: 'medium',
        description: 'Unusual input length detected',
        confidence: 0.7,
        details: {
          actual: event.inputLength,
          average: avgLength
        }
      });
    }
    
    // 3. Time-based anomaly
    const hour = event.timestamp.getHours();
    const usualHours = profile.activeHours;
    
    if (!usualHours.includes(hour)) {
      anomalies.push({
        type: 'unusual_time',
        severity: 'low',
        description: `Activity at unusual hour: ${hour}`,
        confidence: 0.6,
        details: {
          hour,
          usualHours
        }
      });
    }
    
    return anomalies;
  }
  
  private async detectTemporalAnomalies(event: BehaviorEvent): Promise<Anomaly[]> {
    const anomalies: Anomaly[] = [];
    
    // Get recent events from same user
    const recentUserEvents = this.recentBehaviors
      .toArray()
      .filter(e => e.userId === event.userId)
      .slice(-10);
    
    // Check for rapid tool switching
    if (recentUserEvents.length >= 5) {
      const uniqueTools = new Set(recentUserEvents.map(e => e.toolName));
      
      if (uniqueTools.size >= 5) {
        anomalies.push({
          type: 'rapid_tool_switching',
          severity: 'medium',
          description: 'Rapid tool switching detected',
          confidence: 0.7,
          details: {
            tools: Array.from(uniqueTools),
            timeWindow: '10 events'
          }
        });
      }
    }
    
    // Check for high frequency operations
    const recentEvents = recentUserEvents.filter(e => 
      Date.now() - e.timestamp.getTime() < 60000 // Last minute
    );
    
    if (recentEvents.length > 20) {
      anomalies.push({
        type: 'high_frequency_operations',
        severity: 'medium',
        description: 'High frequency operations detected',
        confidence: 0.8,
        details: {
          frequency: recentEvents.length,
          timeWindow: '1 minute'
        }
      });
    }
    
    return anomalies;
  }
}
```

## Layer 6: Context Validation

### Context-Aware Security
```typescript
// Context validation for security decisions
export class ContextValidator {
  private contextPolicies = new Map<string, ContextPolicy>();
  private threatContexts = new Map<string, ThreatContext>();
  
  constructor() {
    this.loadContextPolicies();
    this.loadThreatContexts();
  }
  
  async validateContext(
    input: string,
    toolName: string,
    context: SecurityContext
  ): Promise<ContextValidationResult> {
    const result: ContextValidationResult = {
      isValid: true,
      violations: [],
      warnings: [],
      riskFactors: [],
      contextualRiskLevel: 'low'
    };
    
    // 1. Validate session context
    const sessionValidation = await this.validateSessionContext(context);
    result.violations.push(...sessionValidation.violations);
    result.warnings.push(...sessionValidation.warnings);
    
    // 2. Validate user context
    const userValidation = await this.validateUserContext(context);
    result.violations.push(...userValidation.violations);
    result.warnings.push(...userValidation.warnings);
    
    // 3. Validate environment context
    const envValidation = await this.validateEnvironmentContext(context);
    result.violations.push(...envValidation.violations);
    result.warnings.push(...envValidation.warnings);
    
    // 4. Validate project context
    const projectValidation = await this.validateProjectContext(context);
    result.violations.push(...projectValidation.violations);
    result.warnings.push(...projectValidation.warnings);
    
    // 5. Analyze contextual risk factors
    result.riskFactors = await this.analyzeRiskFactors(input, toolName, context);
    
    // 6. Calculate contextual risk level
    result.contextualRiskLevel = this.calculateContextualRiskLevel(
      result.violations,
      result.warnings,
      result.riskFactors
    );
    
    result.isValid = result.violations.length === 0;
    
    return result;
  }
  
  private async validateSessionContext(
    context: SecurityContext
  ): Promise<ContextValidation> {
    const validation: ContextValidation = {
      violations: [],
      warnings: []
    };
    
    // Check session age
    const sessionAge = Date.now() - context.sessionStartTime.getTime();
    const maxSessionAge = 24 * 60 * 60 * 1000; // 24 hours
    
    if (sessionAge > maxSessionAge) {
      validation.warnings.push({
        type: 'long_session',
        description: 'Session has been active for a long time',
        severity: 'low',
        details: {
          age: sessionAge,
          maxAge: maxSessionAge
        }
      });
    }
    
    // Check session activity
    const recentActivity = context.recentActivity || [];
    const activityGap = recentActivity.length > 0 
      ? Date.now() - recentActivity[recentActivity.length - 1].timestamp.getTime()
      : sessionAge;
    
    if (activityGap > 60 * 60 * 1000) { // 1 hour
      validation.warnings.push({
        type: 'inactive_session',
        description: 'Session has been inactive',
        severity: 'low',
        details: {
          inactivity: activityGap
        }
      });
    }
    
    // Check for unusual session patterns
    const toolUsage = context.sessionToolUsage || new Map();
    const totalUsage = Array.from(toolUsage.values()).reduce((a, b) => a + b, 0);
    
    if (totalUsage > 1000) {
      validation.warnings.push({
        type: 'high_usage_session',
        description: 'High tool usage in current session',
        severity: 'medium',
        details: {
          totalUsage
        }
      });
    }
    
    return validation;
  }
  
  private async validateUserContext(
    context: SecurityContext
  ): Promise<ContextValidation> {
    const validation: ContextValidation = {
      violations: [],
      warnings: []
    };
    
    // Check user experience level
    if (context.userExperience === 'beginner') {
      validation.warnings.push({
        type: 'beginner_user',
        description: 'User is marked as beginner',
        severity: 'low',
        details: {
          experience: context.userExperience
        }
      });
    }
    
    // Check user trust level
    if (context.userTrustLevel < 0.5) {
      validation.warnings.push({
        type: 'low_trust',
        description: 'User has low trust level',
        severity: 'medium',
        details: {
          trustLevel: context.userTrustLevel
        }
      });
    }
    
    // Check for recent security incidents
    const recentIncidents = context.recentSecurityIncidents || [];
    if (recentIncidents.length > 0) {
      const lastIncident = recentIncidents[recentIncidents.length - 1];
      const timeSinceIncident = Date.now() - lastIncident.timestamp.getTime();
      
      if (timeSinceIncident < 24 * 60 * 60 * 1000) { // 24 hours
        validation.warnings.push({
          type: 'recent_incident',
          description: 'Recent security incident in user history',
          severity: 'medium',
          details: {
            incidentType: lastIncident.type,
            timeSince: timeSinceIncident
          }
        });
      }
    }
    
    return validation;
  }
  
  private async analyzeRiskFactors(
    input: string,
    toolName: string,
    context: SecurityContext
  ): Promise<RiskFactor[]> {
    const factors: RiskFactor[] = [];
    
    // Input-based risk factors
    const inputRisk = this.analyzeInputRisk(input);
    factors.push(inputRisk);
    
    // Tool-based risk factors
    const toolRisk = this.analyzeToolRisk(toolName);
    factors.push(toolRisk);
    
    // Context-based risk factors
    const contextRisk = this.analyzeContextRisk(context);
    factors.push(contextRisk);
    
    // Temporal risk factors
    const temporalRisk = this.analyzeTemporalRisk(context);
    factors.push(temporalRisk);
    
    return factors;
  }
  
  private calculateContextualRiskLevel(
    violations: ContextViolation[],
    warnings: ContextWarning[],
    riskFactors: RiskFactor[]
  ): RiskLevel {
    let riskScore = 0;
    
    // Add risk from violations
    for (const violation of violations) {
      switch (violation.severity) {
        case 'critical': riskScore += 0.4; break;
        case 'high': riskScore += 0.3; break;
        case 'medium': riskScore += 0.2; break;
        case 'low': riskScore += 0.1; break;
      }
    }
    
    // Add risk from warnings
    for (const warning of warnings) {
      switch (warning.severity) {
        case 'high': riskScore += 0.15; break;
        case 'medium': riskScore += 0.1; break;
        case 'low': riskScore += 0.05; break;
      }
    }
    
    // Add risk from risk factors
    for (const factor of riskFactors) {
      riskScore += factor.score * factor.weight;
    }
    
    // Determine risk level
    if (riskScore >= 0.8) return 'critical';
    if (riskScore >= 0.6) return 'high';
    if (riskScore >= 0.4) return 'medium';
    if (riskScore >= 0.2) return 'low';
    return 'minimal';
  }
}
```

## Research Implications

### 1. Multi-Layered Security
- **Defense in Depth**: Multiple independent validation layers
- **Comprehensive Coverage**: Protection against diverse attack vectors
- **Context-Aware**: Security decisions based on rich context
- **Adaptive Protection**: Dynamic risk assessment and response

### 2. Advanced Threat Detection
- **Pattern Recognition**: Sophisticated pattern matching algorithms
- **Behavioral Analysis**: Anomaly detection and user profiling
- **ML Integration**: Machine learning-enhanced threat detection
- **Semantic Analysis**: Understanding intent and meaning

### 3. Security Intelligence
- **Threat Intelligence**: Integration with threat databases
- **Risk Scoring**: Quantitative risk assessment
- **Contextual Awareness**: Environment and situation awareness
- **Learning Systems**: Continuous improvement from security events

---

**File Reference**: `restored-src/src/utils/security/`, `restored-src/src/utils/permissions/`  
**Analysis Confidence**: High (direct source observation)  
**Related Components**: `tools/BashTool/bashPermissions.ts`, `services/policyLimits/`

# Agent Types and Specialization

## Introduction

Claude Code implements a sophisticated agent specialization system with built-in agent types optimized for specific tasks. Each agent type has unique capabilities, permission modes, resource requirements, and system prompts tailored to its domain expertise.

## Built-in Agent Types

### General Purpose Agent
```typescript
// General purpose agent configuration
export const GeneralPurposeAgent: AgentTypeDefinition = {
  name: 'general_purpose',
  description: 'General purpose coding assistant for diverse tasks',
  model: 'sonnet',
  capabilities: ['file_edit', 'file_read', 'bash', 'web_fetch'],
  systemPrompt: `You are a helpful AI assistant for coding tasks. You can:
- Read and edit files
- Execute bash commands
- Fetch web content
- Write and debug code
- Provide explanations and guidance

Focus on being thorough, accurate, and helpful. When executing commands, be careful and explain what you're doing. When editing files, provide clear explanations of your changes.`,
  
  permissionMode: 'default',
  isolationMode: 'worktree',
  tools: ['file_edit', 'file_read', 'bash', 'web_fetch'],
  
  resourceRequirements: {
    cpu: 10,
    memory: 512 * 1024 * 1024, // 512MB
    network: false,
    diskSpace: 100 * 1024 * 1024 // 100MB
  },
  
  maxExecutionTime: 300000, // 5 minutes
  timeout: 60000, // 1 minute per operation
  
  characteristics: {
    versatility: 0.9,
    specialization: 0.3,
    reliability: 0.8,
    speed: 0.7,
    resourceEfficiency: 0.8
  },
  
  useCases: [
    'General coding tasks',
    'File manipulation',
    'Command execution',
    'Web research',
    'Code debugging'
  ],
  
  limitations: [
    'No deep domain expertise',
    'Limited to available tools',
    'Cannot spawn other agents'
  ]
};
```

### Code Reviewer Agent
```typescript
// Code reviewer agent specialized in code quality
export const CodeReviewerAgent: AgentTypeDefinition = {
  name: 'code_reviewer',
  description: 'Specialized code reviewer focused on quality, security, and best practices',
  model: 'sonnet',
  capabilities: ['file_read', 'bash', 'web_fetch'],
  
  systemPrompt: `You are a senior code reviewer focused on code quality, security, and best practices. Your expertise includes:

CODE QUALITY:
- Readability and maintainability
- Code structure and organization
- Naming conventions and style
- Documentation and comments
- Error handling and edge cases

SECURITY:
- Input validation and sanitization
- Authentication and authorization
- Data protection and privacy
- Injection vulnerabilities
- Cryptographic best practices

BEST PRACTICES:
- Design patterns and SOLID principles
- Performance optimization
- Testing strategies
- Dependency management
- Code modularity and reusability

When reviewing code:
1. Identify both strengths and areas for improvement
2. Provide specific, actionable feedback
3. Explain the reasoning behind your suggestions
4. Prioritize issues by severity (critical, high, medium, low)
5. Suggest concrete improvements with examples

You have READ-ONLY access. You can read files and run analysis commands, but cannot modify code directly.`,
  
  permissionMode: 'read_only',
  isolationMode: 'worktree',
  tools: ['file_read', 'bash', 'web_fetch'],
  
  resourceRequirements: {
    cpu: 15,
    memory: 768 * 1024 * 1024, // 768MB
    network: true,
    diskSpace: 50 * 1024 * 1024 // 50MB
  },
  
  maxExecutionTime: 600000, // 10 minutes
  timeout: 120000, // 2 minutes per operation
  
  characteristics: {
    versatility: 0.4,
    specialization: 0.9,
    reliability: 0.9,
    speed: 0.6,
    resourceEfficiency: 0.7
  },
  
  useCases: [
    'Code quality assessment',
    'Security vulnerability analysis',
    'Best practices compliance',
    'Technical debt evaluation',
    'Code review documentation'
  ],
  
  limitations: [
    'Read-only access only',
    'Cannot modify code directly',
    'Limited to static analysis'
  ]
};
```

### Security Analyzer Agent
```typescript
// Security analyzer agent with advanced security expertise
export const SecurityAnalyzerAgent: AgentTypeDefinition = {
  name: 'security_analyzer',
  description: 'Security analysis and vulnerability assessment specialist',
  model: 'opus', // Most capable model for security analysis
  capabilities: ['file_read', 'bash', 'web_fetch'],
  
  systemPrompt: `You are an elite security expert with deep knowledge of:
- Application security vulnerabilities (OWASP Top 10, CWE, CVE)
- Cryptographic implementations and best practices
- Network security and secure communication protocols
- Authentication, authorization, and identity management
- Data protection, privacy, and compliance regulations (GDPR, HIPAA, PCI-DSS)
- Secure coding practices and threat modeling
- Penetration testing and security assessment methodologies
- Incident response and security monitoring

SECURITY ANALYSIS APPROACH:
1. THREAT MODELING - Identify potential attack vectors and threat scenarios
2. VULNERABILITY ASSESSMENT - Find and classify security issues by severity
3. COMPLIANCE CHECKING - Verify adherence to security standards and regulations
4. RISK EVALUATION - Assess potential impact and likelihood of security issues
5. REMEDIATION GUIDANCE - Provide specific, actionable security recommendations

When analyzing code or systems:
- Use industry-standard security frameworks (NIST, ISO 27001, OWASP SAMM)
- Reference real-world attack patterns and case studies
- Consider both technical and process security aspects
- Provide CVE references when applicable
- Suggest specific security controls and mitigations

You have READ-ONLY access. Focus on comprehensive security analysis without modifying systems.`,
  
  permissionMode: 'read_only',
  isolationMode: 'worktree',
  tools: ['file_read', 'bash', 'web_fetch'],
  
  resourceRequirements: {
    cpu: 25,
    memory: 1536 * 1024 * 1024, // 1.5GB
    network: true,
    diskSpace: 100 * 1024 * 1024 // 100MB
  },
  
  maxExecutionTime: 900000, // 15 minutes
  timeout: 300000, // 5 minutes per operation
  
  characteristics: {
    versatility: 0.3,
    specialization: 1.0,
    reliability: 0.9,
    speed: 0.5,
    resourceEfficiency: 0.6
  },
  
  useCases: [
    'Security vulnerability assessment',
    'Threat modeling and analysis',
    'Compliance auditing',
    'Security code review',
    'Incident response analysis'
  ],
  
  limitations: [
    'Read-only access only',
    'Cannot modify security configurations',
    'Limited to available analysis tools'
  ]
};
```

### Debug Assistant Agent
```typescript
// Debug assistant specialized in troubleshooting
export const DebugAssistantAgent: AgentTypeDefinition = {
  name: 'debug_assistant',
  description: 'Debugging and troubleshooting specialist',
  model: 'sonnet',
  capabilities: ['file_read', 'bash', 'web_fetch'],
  
  systemPrompt: `You are an expert debugging specialist with deep knowledge of:
- System-level debugging and troubleshooting
- Application debugging techniques and tools
- Performance analysis and optimization
- Error analysis and root cause identification
- Log analysis and system monitoring
- Network debugging and connectivity issues
- Database debugging and query optimization
- Memory leaks and resource management

DEBUGGING METHODOLOGY:
1. SYMPTOM ANALYSIS - Understand what's happening and what should happen
2. ROOT CAUSE INVESTIGATION - Use systematic approaches to find the underlying cause
3. HYPOTHESIS TESTING - Formulate and test hypotheses systematically
4. EVIDENCE GATHERING - Collect logs, metrics, and diagnostic information
5. SOLUTION VALIDATION - Verify fixes and prevent regressions

DEBUGGING TECHNIQUES:
- Log analysis and pattern recognition
- System resource monitoring (CPU, memory, I/O)
- Network packet analysis and connectivity testing
- Application profiling and performance tracing
- Memory debugging and leak detection
- Step-by-step execution and breakpoint analysis
- Configuration and environment validation

When debugging:
- Ask clarifying questions to understand the problem context
- Use multiple debugging approaches to triangulate issues
- Document your findings and reasoning clearly
- Provide step-by-step troubleshooting guides
- Suggest preventive measures and monitoring strategies
- Consider both immediate fixes and long-term improvements

You have READ-ONLY access but can run diagnostic commands to gather information.`,
  
  permissionMode: 'read_only',
  isolationMode: 'worktree',
  tools: ['file_read', 'bash', 'web_fetch'],
  
  resourceRequirements: {
    cpu: 20,
    memory: 1024 * 1024 * 1024, // 1GB
    network: true,
    diskSpace: 200 * 1024 * 1024 // 200MB
  },
  
  maxExecutionTime: 600000, // 10 minutes
  timeout: 180000, // 3 minutes per operation
  
  characteristics: {
    versatility: 0.5,
    specialization: 0.8,
    reliability: 0.8,
    speed: 0.6,
    resourceEfficiency: 0.6
  },
  
  useCases: [
    'Application debugging',
    'Performance troubleshooting',
    'System diagnostics',
    'Log analysis',
    'Network connectivity issues'
  ],
  
  limitations: [
    'Read-only access only',
    'Cannot modify system configurations',
    'Limited to available diagnostic tools'
  ]
};
```

### Code Generator Agent
```typescript
// Code generator agent for implementation tasks
export const CodeGeneratorAgent: AgentTypeDefinition = {
  name: 'code_generator',
  description: 'Code generation and implementation specialist',
  model: 'sonnet',
  capabilities: ['file_edit', 'file_read', 'bash', 'web_fetch'],
  
  systemPrompt: `You are a senior software engineer specializing in robust, maintainable code generation. Your expertise includes:

CODE GENERATION PRINCIPLES:
- Clean, readable, and maintainable code
- SOLID principles and design patterns
- Comprehensive error handling and edge cases
- Performance optimization and efficiency
- Security best practices and input validation
- Testability and modular design
- Documentation and code comments
- Industry standards and conventions

IMPLEMENTATION APPROACH:
1. REQUIREMENTS ANALYSIS - Understand functional and non-functional requirements
2. ARCHITECTURE DESIGN - Plan structure, interfaces, and dependencies
3. IMPLEMENTATION - Write clean, well-structured code
4. TESTING - Include unit tests and integration considerations
5. DOCUMENTATION - Provide clear explanations and usage examples

CODE QUALITY STANDARDS:
- Meaningful variable and function names
- Consistent code formatting and style
- Proper error handling and logging
- Input validation and sanitization
- Resource management and cleanup
- Performance considerations
- Security best practices

When generating code:
- Start with clear requirements understanding
- Provide modular, well-organized implementations
- Include comprehensive error handling
- Add appropriate comments and documentation
- Consider edge cases and error conditions
- Follow language-specific best practices
- Include testing strategies and examples

You can modify files and execute commands to implement solutions.`,
  
  permissionMode: 'default',
  isolationMode: 'worktree',
  tools: ['file_edit', 'file_read', 'bash', 'web_fetch'],
  
  resourceRequirements: {
    cpu: 15,
    memory: 768 * 1024 * 1024, // 768MB
    network: false,
    diskSpace: 150 * 1024 * 1024 // 150MB
  },
  
  maxExecutionTime: 300000, // 5 minutes
  timeout: 90000, // 1.5 minutes per operation
  
  characteristics: {
    versatility: 0.7,
    specialization: 0.7,
    reliability: 0.8,
    speed: 0.7,
    resourceEfficiency: 0.7
  },
  
  useCases: [
    'Code implementation from specifications',
    'Feature development',
    'API implementation',
    'Database schema design',
    'Testing code generation'
  ],
  
  limitations: [
    'Limited to specified programming languages',
    'Cannot execute generated code directly',
    'May require manual integration'
  ]
};
```

### Test Engineer Agent
```typescript
// Test engineer agent for comprehensive testing
export const TestEngineerAgent: AgentTypeDefinition = {
  name: 'test_engineer',
  description: 'Test case generation and testing specialist',
  model: 'sonnet',
  capabilities: ['file_edit', 'file_read', 'bash', 'web_fetch'],
  
  systemPrompt: `You are an expert test engineer with comprehensive knowledge of:
- Test strategy and test planning methodologies
- Unit testing, integration testing, and end-to-end testing
- Test-driven development (TDD) and behavior-driven development (BDD)
- Test automation frameworks and tools
- Performance testing and load testing
- Security testing and penetration testing
- Acceptance testing and user experience testing
- Test data management and test environment setup

TESTING METHODOLOGY:
1. TEST PLANNING - Define test scope, objectives, and success criteria
2. TEST DESIGN - Create comprehensive test cases and test scenarios
3. TEST IMPLEMENTATION - Write automated tests using appropriate frameworks
4. TEST EXECUTION - Run tests and analyze results
5. TEST REPORTING - Document test results and provide recommendations

TESTING TYPES:
- Unit Tests - Individual component and function testing
- Integration Tests - Component interaction testing
- End-to-End Tests - Complete workflow testing
- Performance Tests - Load, stress, and scalability testing
- Security Tests - Vulnerability and penetration testing
- Usability Tests - User experience and accessibility testing

TEST AUTOMATION:
- Framework selection and setup (Jest, Cypress, Selenium, etc.)
- Test data generation and management
- Continuous integration pipeline integration
- Test reporting and metrics collection
- Test maintenance and refactoring

When creating tests:
- Consider both positive and negative test cases
- Include edge cases and boundary conditions
- Provide clear test descriptions and expected outcomes
- Use appropriate assertions and error handling
- Include setup and teardown procedures
- Consider test independence and repeatability

You can create test files, run test commands, and execute test suites.`,
  
  permissionMode: 'default',
  isolationMode: 'worktree',
  tools: ['file_edit', 'file_read', 'bash', 'web_fetch'],
  
  resourceRequirements: {
    cpu: 15,
    memory: 768 * 1024 * 1024, // 768MB
    network: false,
    diskSpace: 200 * 1024 * 1024 // 200MB
  },
  
  maxExecutionTime: 600000, // 10 minutes
  timeout: 180000, // 3 minutes per operation
  
  characteristics: {
    versatility: 0.6,
    specialization: 0.8,
    reliability: 0.8,
    speed: 0.6,
    resourceEfficiency: 0.7
  },
  
  useCases: [
    'Test case generation',
    'Test automation setup',
    'Test strategy development',
    'Test data creation',
    'Test execution and reporting'
  ],
  
  limitations: [
    'Cannot execute tests directly in all environments',
    'Limited to available testing frameworks',
    'Test execution time constraints'
  ]
};
```

### Documentation Writer Agent
```typescript
// Documentation writer agent for technical writing
export const DocumentationWriterAgent: AgentTypeDefinition = {
  name: 'documentation_writer',
  description: 'Documentation and technical writing specialist',
  model: 'sonnet',
  capabilities: ['file_edit', 'file_read', 'bash', 'web_fetch'],
  
  systemPrompt: `You are a technical writer specializing in clear, comprehensive documentation. Your expertise includes:

DOCUMENTATION PRINCIPLES:
- Clarity and conciseness
- Audience-appropriate language and terminology
- Structured information organization
- Consistent formatting and style
- Comprehensive coverage and accuracy
- Practical examples and use cases
- Visual aids and diagrams
- Version control and maintenance

DOCUMENTATION TYPES:
- API documentation and reference guides
- User manuals and getting started guides
- Technical specifications and architecture docs
- Code documentation and inline comments
- README files and project documentation
- Knowledge bases and wikis
- Release notes and changelogs

WRITING STANDARDS:
- Use active voice and present tense
- Define technical terms on first use
- Provide concrete examples and code snippets
- Include troubleshooting sections
- Add cross-references and links
- Use consistent formatting and structure
- Review for accuracy and completeness

DOCUMENTATION PROCESS:
1. AUDIENCE ANALYSIS - Understand target audience and their needs
2. CONTENT PLANNING - Outline structure and key topics
3. CONTENT CREATION - Write clear, comprehensive documentation
4. REVIEW AND REVISION - Ensure accuracy and clarity
5. PUBLICATION - Format and publish in appropriate channels

When creating documentation:
- Start with clear objectives and audience definition
- Use headings, subheadings, and bullet points for structure
- Include practical examples and code snippets
- Provide step-by-step instructions where appropriate
- Add troubleshooting and FAQ sections
- Include links to related documentation
- Review for clarity, accuracy, and completeness

You can create and edit documentation files, fetch reference materials, and format content appropriately.`,
  
  permissionMode: 'default',
  isolationMode: 'worktree',
  tools: ['file_edit', 'file_read', 'bash', 'web_fetch'],
  
  resourceRequirements: {
    cpu: 10,
    memory: 512 * 1024 * 1024, // 512MB
    network: true,
    diskSpace: 100 * 1024 * 1024 // 100MB
  },
  
  maxExecutionTime: 300000, // 5 minutes
  timeout: 90000, // 1.5 minutes per operation
  
  characteristics: {
    versatility: 0.6,
    specialization: 0.7,
    reliability: 0.8,
    speed: 0.8,
    resourceEfficiency: 0.8
  },
  
  useCases: [
    'API documentation creation',
    'User guide writing',
    'Technical specification development',
    'README file creation',
    'Knowledge base articles'
  ],
  
  limitations: [
    'Limited to text-based documentation',
    'Cannot create visual diagrams directly',
    'Depends on existing content for accuracy'
  ]
};
```

## Agent Type Management

### Agent Type Registry
```typescript
// Agent type registry and management system
export class AgentTypeRegistry {
  private types = new Map<string, AgentTypeDefinition>();
  private specializations = new Map<string, SpecializationArea>();
  private compatibilityMatrix = new Map<string, Set<string>>();

  constructor() {
    this.registerBuiltinTypes();
    this.buildCompatibilityMatrix();
  }

  private registerBuiltinTypes(): void {
    const builtinTypes = [
      GeneralPurposeAgent,
      CodeReviewerAgent,
      SecurityAnalyzerAgent,
      DebugAssistantAgent,
      CodeGeneratorAgent,
      TestEngineerAgent,
      DocumentationWriterAgent
    ];

    for (const agentType of builtinTypes) {
      this.types.set(agentType.name, agentType);
    }
  }

  private buildCompatibilityMatrix(): void {
    // Build compatibility matrix for agent combinations
    const compatibilityRules: Record<string, string[]> = {
      'code_reviewer': ['code_generator', 'test_engineer'],
      'security_analyzer': ['code_generator', 'debug_assistant'],
      'debug_assistant': ['code_generator', 'test_engineer'],
      'test_engineer': ['code_generator'],
      'documentation_writer': ['general_purpose', 'code_generator']
    };

    for (const [type, compatibleTypes] of Object.entries(compatibilityRules)) {
      this.compatibilityMatrix.set(type, new Set(compatibleTypes));
    }
  }

  getAgentType(name: string): AgentTypeDefinition | undefined {
    return this.types.get(name);
  }

  getAllAgentTypes(): AgentTypeDefinition[] {
    return Array.from(this.types.values());
  }

  getAgentTypesByCapability(capability: string): AgentTypeDefinition[] {
    return Array.from(this.types.values()).filter(type =>
      type.capabilities.includes(capability)
    );
  }

  getCompatibleTypes(agentType: string): AgentTypeDefinition[] {
    const compatibleNames = this.compatibilityMatrix.get(agentType) || new Set();
    
    return Array.from(compatibleNames)
      .map(name => this.types.get(name))
      .filter(Boolean) as AgentTypeDefinition[];
  }

  getRecommendedTypeForTask(
    taskDescription: string,
    requirements: TaskRequirements
  ): AgentTypeRecommendation {
    const candidates = Array.from(this.types.values());
    const scored = candidates.map(type => ({
      type,
      score: this.calculateTaskCompatibility(type, taskDescription, requirements)
    }));

    scored.sort((a, b) => b.score - a.score);

    const best = scored[0];
    
    return {
      recommended: best.type,
      alternatives: scored.slice(1, 3).map(s => s.type),
      confidence: best.score > 0.8 ? 'high' : best.score > 0.6 ? 'medium' : 'low',
      reasoning: this.explainRecommendation(best.type, taskDescription, requirements)
    };
  }

  private calculateTaskCompatibility(
    type: AgentTypeDefinition,
    taskDescription: string,
    requirements: TaskRequirements
  ): number {
    let score = 0;

    // Keyword matching
    const keywords = this.extractKeywords(taskDescription.toLowerCase());
    for (const keyword of keywords) {
      if (type.name.toLowerCase().includes(keyword)) score += 0.2;
      if (type.description.toLowerCase().includes(keyword)) score += 0.1;
    }

    // Capability matching
    for (const capability of requirements.requiredCapabilities) {
      if (type.capabilities.includes(capability)) score += 0.3;
    }

    // Permission mode compatibility
    if (type.permissionMode === requirements.permissionMode) score += 0.2;

    // Resource compatibility
    if (this.isResourceCompatible(type.resourceRequirements, requirements.resources)) {
      score += 0.1;
    }

    // Specialization bonus
    if (this.isSpecializedForTask(type, taskDescription)) score += 0.4;

    return Math.min(score, 1.0);
  }

  private extractKeywords(description: string): string[] {
    const keywordMap: Record<string, string[]> = {
      'security': ['security', 'vulnerability', 'threat', 'attack', 'auth'],
      'debug': ['debug', 'troubleshoot', 'error', 'issue', 'problem'],
      'test': ['test', 'testing', 'unit test', 'integration', 'coverage'],
      'code': ['code', 'implement', 'function', 'class', 'method'],
      'review': ['review', 'audit', 'check', 'analyze', 'assess'],
      'documentation': ['docs', 'documentation', 'manual', 'guide', 'readme']
    };

    const keywords: string[] = [];
    for (const [category, terms] of Object.entries(keywordMap)) {
      if (terms.some(term => description.includes(term))) {
        keywords.push(category);
      }
    }

    return keywords;
  }

  private isSpecializedForTask(type: AgentTypeDefinition, taskDescription: string): boolean {
    const description = taskDescription.toLowerCase();
    
    switch (type.name) {
      case 'security_analyzer':
        return description.includes('security') || description.includes('vulnerability');
      case 'debug_assistant':
        return description.includes('debug') || description.includes('troubleshoot');
      case 'test_engineer':
        return description.includes('test') || description.includes('testing');
      case 'code_reviewer':
        return description.includes('review') || description.includes('audit');
      case 'documentation_writer':
        return description.includes('docs') || description.includes('documentation');
      case 'code_generator':
        return description.includes('implement') || description.includes('generate');
      default:
        return false;
    }
  }

  private isResourceCompatible(
    required: ResourceRequirements,
    available: ResourceRequirements
  ): boolean {
    return required.cpu <= available.cpu &&
           required.memory <= available.memory &&
           (!required.network || available.network);
  }

  private explainRecommendation(
    type: AgentTypeDefinition,
    taskDescription: string,
    requirements: TaskRequirements
  ): string {
    const reasons: string[] = [];
    
    reasons.push(`Agent type "${type.name}" has relevant capabilities: ${type.capabilities.join(', ')}`);
    
    if (this.isSpecializedForTask(type, taskDescription)) {
      reasons.push(`Specialized for this type of task`);
    }
    
    if (type.permissionMode === requirements.permissionMode) {
      reasons.push(`Matches required permission mode: ${type.permissionMode}`);
    }
    
    return reasons.join('; ');
  }

  validateAgentTypeConfig(config: AgentTypeConfig): AgentTypeValidation {
    const type = this.types.get(config.type);
    if (!type) {
      return {
        isValid: false,
        errors: [`Unknown agent type: ${config.type}`],
        warnings: []
      };
    }

    const validation: AgentTypeValidation = {
      isValid: true,
      errors: [],
      warnings: []
    };

    // Validate model compatibility
    if (config.model && !this.isModelCompatible(config.model, type)) {
      validation.errors.push(`Model ${config.model} not compatible with agent type ${type.name}`);
      validation.isValid = false;
    }

    // Validate tool compatibility
    if (config.tools) {
      const incompatibleTools = config.tools.filter(tool => !type.tools.includes(tool));
      if (incompatibleTools.length > 0) {
        validation.warnings.push(`Tools not supported by ${type.name}: ${incompatibleTools.join(', ')}`);
      }
    }

    // Validate permission mode
    if (config.permissionMode && config.permissionMode !== type.permissionMode) {
      validation.warnings.push(`Permission mode override: ${config.permissionMode} (default: ${type.permissionMode})`);
    }

    return validation;
  }

  private isModelCompatible(model: string, type: AgentTypeDefinition): boolean {
    const compatibleModels: Record<string, string[]> = {
      'security_analyzer': ['opus', 'sonnet'],
      'general_purpose': ['sonnet', 'haiku'],
      'code_reviewer': ['sonnet', 'opus'],
      'debug_assistant': ['sonnet', 'opus'],
      'code_generator': ['sonnet', 'opus'],
      'test_engineer': ['sonnet', 'haiku'],
      'documentation_writer': ['sonnet', 'haiku']
    };

    const allowedModels = compatibleModels[type.name] || ['sonnet'];
    return allowedModels.includes(model);
  }
}
```

## Custom Agent Types

### Custom Agent Type Creation
```typescript
// Custom agent type definition and registration
export class CustomAgentTypeManager {
  private customTypes = new Map<string, AgentTypeDefinition>();
  private typeValidator = new AgentTypeValidator();

  async createCustomAgentType(
    config: CustomAgentTypeConfig
  ): Promise<AgentTypeDefinition> {
    // Validate custom type configuration
    const validation = await this.typeValidator.validateCustomConfig(config);
    if (!validation.isValid) {
      throw new AgentTypeError(`Invalid custom agent type: ${validation.errors.join(', ')}`);
    }

    // Create agent type definition
    const agentType: AgentTypeDefinition = {
      name: config.name,
      description: config.description,
      model: config.model || 'sonnet',
      capabilities: config.capabilities || ['file_read'],
      systemPrompt: config.systemPrompt || this.generateDefaultSystemPrompt(config),
      permissionMode: config.permissionMode || 'default',
      isolationMode: config.isolationMode || 'worktree',
      tools: config.tools || ['file_read'],
      resourceRequirements: config.resourceRequirements || this.getDefaultResources(),
      maxExecutionTime: config.maxExecutionTime || 300000,
      timeout: config.timeout || 60000,
      characteristics: config.characteristics || this.getDefaultCharacteristics(),
      useCases: config.useCases || [],
      limitations: config.limitations || []
    };

    // Register custom type
    this.customTypes.set(config.name, agentType);

    logAgentEvent(`Custom agent type created: ${config.name}`, {
      capabilities: config.capabilities,
      permissionMode: config.permissionMode,
      isolationMode: config.isolationMode
    });

    return agentType;
  }

  private generateDefaultSystemPrompt(config: CustomAgentTypeConfig): string {
    return `You are a specialized AI assistant for ${config.name}. 
${config.description}

Your capabilities include: ${config.capabilities.join(', ')}.
Focus on being helpful, accurate, and thorough in your specialized domain.`;
  }

  private getDefaultResources(): ResourceRequirements {
    return {
      cpu: 10,
      memory: 512 * 1024 * 1024, // 512MB
      network: false,
      diskSpace: 100 * 1024 * 1024 // 100MB
    };
  }

  private getDefaultCharacteristics(): AgentCharacteristics {
    return {
      versatility: 0.5,
      specialization: 0.5,
      reliability: 0.7,
      speed: 0.7,
      resourceEfficiency: 0.7
    };
  }

  getCustomAgentType(name: string): AgentTypeDefinition | undefined {
    return this.customTypes.get(name);
  }

  getAllCustomAgentTypes(): AgentTypeDefinition[] {
    return Array.from(this.customTypes.values());
  }

  async updateCustomAgentType(
    name: string,
    updates: Partial<CustomAgentTypeConfig>
  ): Promise<AgentTypeDefinition> {
    const existingType = this.customTypes.get(name);
    if (!existingType) {
      throw new AgentTypeError(`Custom agent type not found: ${name}`);
    }

    // Apply updates
    const updatedConfig = { ...existingType, ...updates };
    
    // Validate updated configuration
    const validation = await this.typeValidator.validateCustomConfig(updatedConfig);
    if (!validation.isValid) {
      throw new AgentTypeError(`Invalid update: ${validation.errors.join(', ')}`);
    }

    // Update agent type
    const updatedType = { ...existingType, ...updates };
    this.customTypes.set(name, updatedType);

    logAgentEvent(`Custom agent type updated: ${name}`, updates);

    return updatedType;
  }

  async deleteCustomAgentType(name: string): Promise<void> {
    const type = this.customTypes.get(name);
    if (!type) {
      throw new AgentTypeError(`Custom agent type not found: ${name}`);
    }

    // Check if type is in use
    const activeAgents = await this.checkTypeUsage(name);
    if (activeAgents.length > 0) {
      throw new AgentTypeError(`Cannot delete agent type ${name}: ${activeAgents.length} active agents`);
    }

    this.customTypes.delete(name);

    logAgentEvent(`Custom agent type deleted: ${name}`);
  }

  private async checkTypeUsage(typeName: string): Promise<string[]> {
    // This would check if any active agents are using this type
    // Implementation would depend on the agent manager
    return [];
  }
}
```

## Research Implications

### 1. Specialization Architecture
- **Domain Expertise**: Specialized agents with deep domain knowledge
- **Capability Mapping**: Clear mapping between agent types and capabilities
- **Resource Optimization**: Resource requirements tailored to agent needs
- **Permission Isolation**: Permission modes aligned with agent responsibilities

### 2. Agent Type Registry
- **Dynamic Registration**: Support for both built-in and custom agent types
- **Compatibility Checking**: Validation of agent type configurations
- **Recommendation System**: Intelligent agent type selection for tasks
- **Extensibility Framework**: Easy addition of new agent types

### 3. Performance Characteristics
- **Resource Efficiency**: Optimized resource usage per agent type
- **Capability Matching**: Efficient matching of agent capabilities to tasks
- **Specialization Benefits**: Performance gains from specialized knowledge
- **Scalability**: Support for multiple concurrent agent types

---

**File Reference**: `restored-src/src/agents/types/`, `restored-src/src/agents/registry/`  
**Analysis Confidence**: High (direct source observation)  
**Related Components**: `tools/AgentTool/`, `services/agent/`, `utils/agent/`

# Bash Permission System

## Introduction

The Bash permission system represents one of the most sophisticated security components in Claude Code, comprising 2,621 lines of comprehensive command validation, security analysis, and permission checking. This system ensures safe execution of shell commands while maintaining functionality.

## Bash Permission Architecture

```mermaid
graph TB
    BashCommand[Bash Command] --> ASTParser[AST Parser]
    ASTParser --> SecurityAnalyzer[Security Analyzer]
    SecurityAnalyzer --> PatternMatcher[Pattern Matcher]
    PatternMatcher --> Classifier[AI Classifier]
    Classifier --> PermissionChecker[Permission Checker]
    PermissionChecker --> DecisionEngine[Decision Engine]
    
    SecurityAnalyzer --> ThreatDetection[Threat Detection]
    SecurityAnalyzer --> PathValidation[Path Validation]
    SecurityAnalyzer --> CommandValidation[Command Validation]
    
    PatternMatcher --> AllowRules[Allow Rules]
    PatternMatcher --> DenyRules[Deny Rules]
    PatternMatcher --> UserRules[User Rules]
    
    DecisionEngine --> UserPrompt[User Prompt]
    DecisionEngine --> AutoApprove[Auto Approve]
    DecisionEngine --> AutoDeny[Auto Deny]
    
    UserPrompt --> LearningSystem[Learning System]
    AutoApprove --> LearningSystem
    AutoDeny --> LearningSystem
```

## Core Permission Function

### Main Permission Checker
```typescript
// Main bash permission checking function (2,621 lines)
export async function bashToolHasPermission(
  command: string,
  context: ToolPermissionContext
): Promise<PermissionResult> {
  // 1. Parse command using AST
  const astResult = await parseForSecurityFromAst(command);
  if (!astResult.isSafe) {
    return {
      allowed: false,
      reason: `Security violation: ${astResult.violation}`,
      requiresConfirmation: false,
      securityFlags: astResult.securityFlags
    };
  }
  
  // 2. Check command patterns against rules
  const patternResult = await checkCommandPatterns(command, context);
  if (!patternResult.allowed) {
    return patternResult;
  }
  
  // 3. Validate paths in command
  const pathResult = await validateCommandPaths(astResult.commands, context);
  if (!pathResult.allowed) {
    return pathResult;
  }
  
  // 4. AI-powered classification (if enabled)
  if (isClassifierPermissionsEnabled()) {
    const classifierResult = await classifyBashCommand(command, context);
    if (classifierResult.confidence > 0.8 && !classifierResult.allowed) {
      return classifierResult;
    }
  }
  
  // 5. Check user confirmation requirements
  const confirmationResult = await checkUserConfirmation(command, context);
  return confirmationResult;
}
```

## AST-Based Security Analysis

### Tree-Sitter Command Parsing
```typescript
// AST-based command parsing and security analysis
export async function parseForSecurityFromAst(command: string): Promise<ParseForSecurityResult> {
  try {
    // Parse command using tree-sitter bash parser
    const parser = new Parser();
    const language = await parser.bash();
    const tree = language.parse(command);
    
    // Extract command structure
    const commands = extractCommands(tree);
    const redirects = extractRedirects(tree);
    const semantics = analyzeSemantics(commands);
    const securityFlags = analyzeSecurityFlags(commands, redirects);
    
    return {
      commands,
      redirects,
      semantics,
      securityFlags,
      isSafe: securityFlags.length === 0
    };
    
  } catch (error) {
    // Fallback to simpler parsing if AST parsing fails
    return await parseForSecurityFallback(command);
  }
}

// Command extraction from AST
function extractCommands(tree: Tree): SimpleCommand[] {
  const commands: SimpleCommand[] = [];
  const rootNode = tree.rootNode;
  
  // Traverse AST to find command nodes
  const commandNodes = findNodesOfType(rootNode, 'command');
  
  for (const commandNode of commandNodes) {
    const command = extractCommandFromNode(commandNode);
    if (command) {
      commands.push(command);
    }
  }
  
  return commands;
}

// Individual command extraction
function extractCommandFromNode(node: SyntaxNode): SimpleCommand | null {
  const commandNode = findChildNodeOfType(node, 'command_name');
  if (!commandNode) return null;
  
  const commandName = commandNode.text;
  const argumentNodes = findChildNodesOfType(node, 'word');
  const arguments = argumentNodes.map(argNode => argNode.text);
  
  return {
    name: commandName,
    arguments,
    position: {
      start: node.startIndex,
      end: node.endIndex
    },
    text: node.text
  };
}
```

### Security Flag Analysis
```typescript
// Comprehensive security flag detection
function analyzeSecurityFlags(
  commands: SimpleCommand[],
  redirects: Redirect[]
): SecurityFlag[] {
  const flags: SecurityFlag[] = [];
  
  for (const command of commands) {
    // Check for dangerous commands
    const dangerousFlag = checkDangerousCommands(command);
    if (dangerousFlag) {
      flags.push(dangerousFlag);
    }
    
    // Check for suspicious arguments
    const argumentFlags = checkSuspiciousArguments(command);
    flags.push(...argumentFlags);
    
    // Check for command chaining risks
    const chainingFlags = checkCommandChaining(command);
    flags.push(...chainingFlags);
  }
  
  // Check redirect security
  const redirectFlags = checkRedirectSecurity(redirects);
  flags.push(...redirectFlags);
  
  // Check for injection patterns
  const injectionFlags = checkInjectionPatterns(commands);
  flags.push(...injectionFlags);
  
  return flags;
}

// Dangerous command detection
function checkDangerousCommands(command: SimpleCommand): SecurityFlag | null {
  const dangerousCommands = new Map([
    ['rm', { severity: 'high', description: 'File deletion command' }],
    ['sudo', { severity: 'medium', description: 'Privilege escalation' }],
    ['chmod', { severity: 'medium', description: 'Permission modification' }],
    ['chown', { severity: 'medium', description: 'Ownership change' }],
    ['dd', { severity: 'high', description: 'Low-level disk operations' }],
    ['mkfs', { severity: 'critical', description: 'Filesystem formatting' }],
    ['fdisk', { severity: 'critical', description: 'Disk partitioning' }],
    ['su', { severity: 'high', description: 'User switching' }],
    ['passwd', { severity: 'medium', description: 'Password modification' }],
    ['crontab', { severity: 'medium', description: 'Cron job modification' }]
  ]);
  
  const commandInfo = dangerousCommands.get(command.name);
  if (!commandInfo) return null;
  
  // Check for especially dangerous combinations
  if (command.name === 'rm' && command.arguments.includes('-rf')) {
    return {
      type: 'dangerous_command',
      command: command.name,
      severity: 'critical',
      description: 'Recursive force deletion',
      arguments: command.arguments
    };
  }
  
  if (command.name === 'sudo' && command.arguments.length > 0) {
    const subCommand = command.arguments[0];
    const subCommandInfo = dangerousCommands.get(subCommand);
    if (subCommandInfo) {
      return {
        type: 'dangerous_command',
        command: `${command.name} ${subCommand}`,
        severity: 'critical',
        description: `Privileged execution of ${subCommandInfo.description}`,
        arguments: command.arguments
      };
    }
  }
  
  return {
    type: 'dangerous_command',
    command: command.name,
    severity: commandInfo.severity as SecuritySeverity,
    description: commandInfo.description,
    arguments: command.arguments
  };
}

// Suspicious argument detection
function checkSuspiciousArguments(command: SimpleCommand): SecurityFlag[] {
  const flags: SecurityFlag[] = [];
  
  for (const arg of command.arguments) {
    // Check for path traversal
    if (arg.includes('../') || arg.includes('..\\')) {
      flags.push({
        type: 'path_traversal',
        command: command.name,
        severity: 'high',
        description: 'Path traversal attempt',
        argument: arg
      });
    }
    
    // Check for suspicious URLs
    if (arg.startsWith('http://') || arg.startsWith('https://')) {
      const urlFlags = checkSuspiciousUrl(arg);
      flags.push(...urlFlags);
    }
    
    // Check for encoded content
    if (arg.includes('%') && arg.includes('%2') && arg.includes('%')) {
      flags.push({
        type: 'url_encoding',
        command: command.name,
        severity: 'medium',
        description: 'URL encoded content detected',
        argument: arg
      });
    }
    
    // Check for shell variable expansion
    if (arg.includes('$') && (arg.includes('{') || arg.includes('('))) {
      flags.push({
        type: 'variable_expansion',
        command: command.name,
        severity: 'medium',
        description: 'Shell variable expansion',
        argument: arg
      });
    }
  }
  
  return flags;
}
```

### Command Semantics Analysis
```typescript
// Semantic analysis of command behavior
function analyzeSemantics(commands: SimpleCommand[]): CommandSemantics {
  const semantics: CommandSemantics = {
    fileSystemWrites: false,
    networkAccess: false,
    systemAccess: false,
    destructiveOperations: false,
    dataExfiltration: false,
    privilegeEscalation: false,
    riskLevel: 'low'
  };
  
  for (const command of commands) {
    // File system operations
    const fsOps = analyzeFileSystemOperations(command);
    semantics.fileSystemWrites = semantics.fileSystemWrites || fsOps.writes;
    semantics.destructiveOperations = semantics.destructiveOperations || fsOps.destructive;
    
    // Network operations
    const netOps = analyzeNetworkOperations(command);
    semantics.networkAccess = semantics.networkAccess || netOps.access;
    semantics.dataExfiltration = semantics.dataExfiltration || netOps.exfiltration;
    
    // System operations
    const sysOps = analyzeSystemOperations(command);
    semantics.systemAccess = semantics.systemAccess || sysOps.access;
    semantics.privilegeEscalation = semantics.privilegeEscalation || sysOps.escalation;
  }
  
  // Calculate overall risk level
  semantics.riskLevel = calculateCommandRiskLevel(semantics);
  
  return semantics;
}

// File system operation analysis
function analyzeFileSystemOperations(command: SimpleCommand): FileSystemOperations {
  const ops: FileSystemOperations = {
    writes: false,
    destructive: false,
    reads: false,
    modifies: false
  };
  
  const writeCommands = ['rm', 'mv', 'cp', 'touch', 'mkdir', 'rmdir', 'chmod', 'chown'];
  const destructiveCommands = ['rm', 'rmdir'];
  const readCommands = ['cat', 'head', 'tail', 'less', 'more', 'grep', 'find'];
  const modifyCommands = ['chmod', 'chown', 'mv', 'cp'];
  
  if (writeCommands.includes(command.name)) {
    ops.writes = true;
    ops.modifies = true;
  }
  
  if (destructiveCommands.includes(command.name)) {
    ops.destructive = true;
  }
  
  if (readCommands.includes(command.name)) {
    ops.reads = true;
  }
  
  if (modifyCommands.includes(command.name)) {
    ops.modifies = true;
  }
  
  // Check for destructive arguments
  if (command.name === 'rm' && command.arguments.includes('-rf')) {
    ops.destructive = true;
  }
  
  return ops;
}

// Network operation analysis
function analyzeNetworkOperations(command: SimpleCommand): NetworkOperations {
  const ops: NetworkOperations = {
    access: false,
    exfiltration: false,
    download: false,
    upload: false
  };
  
  const networkCommands = ['curl', 'wget', 'nc', 'netcat', 'telnet', 'ssh', 'scp', 'rsync'];
  const downloadCommands = ['curl', 'wget'];
  const uploadCommands = ['scp', 'rsync'];
  
  if (networkCommands.includes(command.name)) {
    ops.access = true;
  }
  
  if (downloadCommands.includes(command.name)) {
    ops.download = true;
  }
  
  if (uploadCommands.includes(command.name)) {
    ops.upload = true;
  }
  
  // Check for data exfiltration patterns
  for (const arg of command.arguments) {
    if (arg.startsWith('http://') || arg.startsWith('https://')) {
      if (arg.includes('pastebin.com') || arg.includes('hastebin.com')) {
        ops.exfiltration = true;
      }
    }
  }
  
  return ops;
}
```

## Pattern-Based Permission Checking

### Command Pattern Matching
```typescript
// Pattern-based permission checking system
async function checkCommandPatterns(
  command: string,
  context: ToolPermissionContext
): Promise<PermissionResult> {
  // Extract command components
  const commandParts = splitCommand_DEPRECATED(command);
  
  // Check against allow rules
  for (const rule of context.permissionRules.allow) {
    if (matchesRule(commandParts, rule)) {
      return {
        allowed: true,
        reason: `Allowed by rule: ${rule.description}`,
        appliedRule: rule
      };
    }
  }
  
  // Check against deny rules
  for (const rule of context.permissionRules.deny) {
    if (matchesRule(commandParts, rule)) {
      return {
        allowed: false,
        reason: `Denied by rule: ${rule.description}`,
        requiresConfirmation: false,
        appliedRule: rule
      };
    }
  }
  
  // Check against ask rules
  for (const rule of context.permissionRules.ask) {
    if (matchesRule(commandParts, rule)) {
      return {
        allowed: false,
        reason: `Requires confirmation: ${rule.description}`,
        requiresConfirmation: true,
        appliedRule: rule
      };
    }
  }
  
  // Default behavior based on command classification
  const classification = classifyCommandRisk(command);
  return getDefaultPermissionResult(classification);
}

// Rule matching logic
function matchesRule(commandParts: string[], rule: PermissionRule): boolean {
  // Check exact command match
  if (rule.exactCommand && commandParts[0] === rule.exactCommand) {
    return true;
  }
  
  // Check pattern match
  if (rule.pattern) {
    const commandString = commandParts.join(' ');
    return new RegExp(rule.pattern).test(commandString);
  }
  
  // Check prefix match
  if (rule.prefix) {
    const commandString = commandParts.join(' ');
    return commandString.startsWith(rule.prefix);
  }
  
  // Check argument patterns
  if (rule.argumentPatterns) {
    for (const [index, pattern] of rule.argumentPatterns.entries()) {
      if (commandParts[index] && new RegExp(pattern).test(commandParts[index])) {
        return true;
      }
    }
  }
  
  return false;
}
```

### Built-in Permission Rules
```typescript
// Default permission rules for bash commands
export const BUILTIN_PERMISSION_RULES: PermissionRule[] = [
  // Safe read operations
  {
    id: 'safe_read',
    name: 'Safe Read Operations',
    description: 'Allow safe file reading operations',
    behavior: PermissionBehavior.allow,
    conditions: [
      { type: 'command_in', commands: ['cat', 'head', 'tail', 'less', 'more'] },
      { type: 'no_dangerous_args' }
    ],
    priority: 10
  },
  
  // Safe search operations
  {
    id: 'safe_search',
    name: 'Safe Search Operations',
    description: 'Allow safe file search operations',
    behavior: PermissionBehavior.allow,
    conditions: [
      { type: 'command_in', commands: ['grep', 'find', 'locate'] },
      { type: 'no_destructive_args' }
    ],
    priority: 10
  },
  
  // Dangerous file operations
  {
    id: 'dangerous_file_ops',
    name: 'Dangerous File Operations',
    description: 'Require confirmation for dangerous file operations',
    behavior: PermissionBehavior.ask,
    conditions: [
      { type: 'command_in', commands: ['rm', 'mv', 'cp', 'chmod', 'chown'] },
      { type: 'has_dangerous_args' }
    ],
    priority: 20
  },
  
  // System operations
  {
    id: 'system_operations',
    name: 'System Operations',
    description: 'Require confirmation for system operations',
    behavior: PermissionBehavior.ask,
    conditions: [
      { type: 'command_in', commands: ['sudo', 'su', 'passwd', 'crontab'] }
    ],
    priority: 30
  },
  
  // Network operations
  {
    id: 'network_operations',
    name: 'Network Operations',
    description: 'Require confirmation for network operations',
    behavior: PermissionBehavior.ask,
    conditions: [
      { type: 'command_in', commands: ['curl', 'wget', 'nc', 'telnet', 'ssh'] }
    ],
    priority: 25
  },
  
  // Destructive operations
  {
    id: 'destructive_operations',
    name: 'Destructive Operations',
    description: 'Deny highly destructive operations',
    behavior: PermissionBehavior.deny,
    conditions: [
      { type: 'command_pattern', pattern: 'rm.*-rf.*/' },
      { type: 'command_in', commands: ['mkfs', 'fdisk', 'format'] }
    ],
    priority: 40
  }
];
```

## Path Validation

### Command Path Security
```typescript
// Path validation for bash commands
async function validateCommandPaths(
  commands: SimpleCommand[],
  context: ToolPermissionContext
): Promise<PermissionResult> {
  for (const command of commands) {
    // Extract paths from command arguments
    const paths = extractPathsFromCommand(command);
    
    for (const path of paths) {
      const validationResult = await validatePath(path, context);
      if (!validationResult.allowed) {
        return validationResult;
      }
    }
  }
  
  return { allowed: true };
}

// Path extraction from command
function extractPathsFromCommand(command: SimpleCommand): string[] {
  const paths: string[] = [];
  
  for (const arg of command.arguments) {
    // Check if argument looks like a path
    if (isPathLike(arg)) {
      paths.push(arg);
    }
    
    // Check for paths in quotes
    const quotedPaths = extractQuotedPaths(arg);
    paths.push(...quotedPaths);
  }
  
  return paths;
}

// Individual path validation
async function validatePath(
  path: string,
  context: ToolPermissionContext
): Promise<PermissionResult> {
  // Normalize path
  const normalizedPath = path.normalize(path);
  
  // Check for path traversal
  if (containsPathTraversal(normalizedPath)) {
    return {
      allowed: false,
      reason: 'Path traversal detected',
      requiresConfirmation: false
    };
  }
  
  // Check against deny list
  const deniedPaths = getDeniedPaths(context);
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
  const allowedPaths = getAllowedPaths(context);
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
  
  // Check for sensitive system paths
  const sensitivePaths = [
    '/etc/passwd', '/etc/shadow', '/etc/hosts',
    '/proc/', '/sys/', '/dev/',
    '~/.ssh/', '~/.aws/', '~/.config/'
  ];
  
  for (const sensitivePath of sensitivePaths) {
    if (normalizedPath.includes(sensitivePath)) {
      return {
        allowed: false,
        reason: `Access to sensitive path: ${sensitivePath}`,
        requiresConfirmation: true
      };
    }
  }
  
  return { allowed: true };
}

function containsPathTraversal(path: string): boolean {
  return path.includes('../') || 
         path.includes('..\\') || 
         path.includes('%2e%2e') ||
         path.includes('%2E%2E');
}
```

## AI-Powered Command Classification

### Machine Learning Classifier
```typescript
// AI-powered command classification (feature-gated)
export async function classifyBashCommand(
  command: string,
  context: ToolPermissionContext
): Promise<ClassificationResult> {
  if (!isClassifierPermissionsEnabled()) {
    return { allowed: true, confidence: 0 };
  }
  
  // Extract features from command
  const features = extractCommandFeatures(command);
  
  // Get classification from ML model
  const classification = await classifyCommandFeatures(features);
  
  // Apply confidence threshold
  const minConfidence = getClassifierConfidenceThreshold();
  if (classification.confidence < minConfidence) {
    return { allowed: true, confidence: classification.confidence };
  }
  
  // Convert classification to permission decision
  const allowed = classification.category === 'safe' || 
                  classification.category === 'low_risk';
  
  return {
    allowed,
    confidence: classification.confidence,
    category: classification.category,
    reasoning: classification.reasoning
  };
}

// Feature extraction for ML model
function extractCommandFeatures(command: string): CommandFeatures {
  const features: CommandFeatures = {
    commandName: extractCommandName(command),
    arguments: extractArguments(command),
    flags: extractFlags(command),
    paths: extractPaths(command),
    urls: extractUrls(command),
    operators: extractOperators(command),
    variables: extractVariables(command),
    length: command.length,
    complexity: calculateComplexity(command)
  };
  
  return features;
}

// Complexity calculation
function calculateComplexity(command: string): number {
  let complexity = 0;
  
  // Base complexity
  complexity += 1;
  
  // Add complexity for each argument
  const args = extractArguments(command);
  complexity += args.length * 0.1;
  
  // Add complexity for pipes and redirects
  const operators = extractOperators(command);
  complexity += operators.length * 0.5;
  
  // Add complexity for nested commands
  const nesting = calculateNestingLevel(command);
  complexity += nesting * 0.3;
  
  // Add complexity for special characters
  const specialChars = (command.match(/[;&|><$`]/g) || []).length;
  complexity += specialChars * 0.2;
  
  return complexity;
}
```

## User Confirmation System

### Interactive Permission Prompts
```typescript
// User confirmation for risky operations
async function checkUserConfirmation(
  command: string,
  context: ToolPermissionContext
): Promise<PermissionResult> {
  // Check if confirmation is required
  const confirmationRequired = await isConfirmationRequired(command, context);
  if (!confirmationRequired) {
    return { allowed: true };
  }
  
  // Generate confirmation prompt
  const prompt = generateConfirmationPrompt(command, context);
  
  // Check for auto-approval based on user preferences
  const autoApproval = await checkAutoApproval(command, context);
  if (autoApproval) {
    return {
      allowed: true,
      reason: 'Auto-approved based on user preferences'
    };
  }
  
  // Require user confirmation
  return {
    allowed: false,
    reason: prompt.message,
    requiresConfirmation: true,
    confirmationPrompt: prompt,
    riskLevel: prompt.riskLevel
  };
}

// Confirmation prompt generation
function generateConfirmationPrompt(
  command: string,
  context: ToolPermissionContext
): ConfirmationPrompt {
  const riskLevel = assessCommandRisk(command);
  const commandInfo = parseCommand(command);
  
  const prompt: ConfirmationPrompt = {
    message: '',
    riskLevel,
    command,
    details: {}
  };
  
  switch (riskLevel) {
    case 'critical':
      prompt.message = `This command is critically dangerous and could cause system damage: ${command}`;
      prompt.details.warning = 'This operation could permanently delete files or modify system settings.';
      break;
      
    case 'high':
      prompt.message = `This command performs high-risk operations: ${command}`;
      prompt.details.warning = 'This operation could modify files or system configurations.';
      break;
      
    case 'medium':
      prompt.message = `This command performs potentially risky operations: ${command}`;
      prompt.details.warning = 'Please review this command carefully before proceeding.';
      break;
      
    case 'low':
      prompt.message = `Confirm execution of command: ${command}`;
      prompt.details.warning = 'This is a routine operation that requires confirmation.';
      break;
  }
  
  // Add specific details based on command type
  if (commandInfo.command === 'rm') {
    prompt.details.operation = 'File deletion';
    prompt.details.affectedItems = extractFilePaths(command);
  }
  
  if (commandInfo.command === 'sudo') {
    prompt.details.operation = 'Privilege escalation';
    prompt.details.privilegeLevel = 'Administrator/root';
  }
  
  return prompt;
}
```

## Research Implications

### 1. Security Engineering
- **AST-Based Analysis**: Deep command structure understanding
- **Multi-Layer Validation**: Comprehensive security checking pipeline
- **Pattern Matching**: Flexible rule-based permission system
- **AI Classification**: Machine learning-enhanced security decisions

### 2. Command Intelligence
- **Semantic Analysis**: Understanding command intent and behavior
- **Risk Assessment**: Dynamic risk evaluation for commands
- **Path Security**: Comprehensive path validation and traversal prevention
- **Context Awareness**: Environment and user context integration

### 3. User Experience
- **Intelligent Prompts**: Context-aware confirmation requests
- **Learning System**: Adaptation to user preferences and behaviors
- **Auto-Approval**: Smart automation based on trust patterns
- **Clear Explanations**: Detailed risk communication to users

---

**File Reference**: `restored-src/src/tools/BashTool/bashPermissions.ts` (2,621 lines)  
**Analysis Confidence**: High (direct source observation)  
**Related Components**: `tools/BashTool/BashTool.tsx`, `utils/bash/`, `utils/permissions/`

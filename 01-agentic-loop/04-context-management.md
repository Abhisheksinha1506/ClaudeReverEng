# Context Management

## Introduction

Context management in Claude Code handles the intelligent optimization of conversation history, token budgeting, and memory integration. This system ensures efficient use of API tokens while preserving important context throughout extended conversations.

## Token Budget System

### Token Budget State Management
```typescript
// Token budget tracking and optimization
interface TokenBudgetState {
  currentTokens: number;
  maxTokens: number;
  warningThreshold: number;
  compactThreshold: number;
  lastCompactTime: number;
  compactHistory: CompactOperation[];
}

interface CompactOperation {
  timestamp: Date;
  originalTokenCount: number;
  compactedTokenCount: number;
  method: 'auto' | 'reactive' | 'manual';
  messagesRemoved: number;
}
```

### Token Counting and Estimation
```typescript
// Accurate token counting with estimation fallback
async function tokenCountWithEstimation(
  messages: Message[]
): Promise<number> {
  try {
    // Use exact token counting when available
    return await countExactTokens(messages);
  } catch (error) {
    // Fall back to estimation for large contexts
    return estimateTokenCount(messages);
  }
}

// Token estimation for large contexts
function estimateTokenCount(messages: Message[]): number {
  let totalTokens = 0;
  
  for (const message of messages) {
    // Estimate based on content length and type
    switch (message.type) {
      case 'user':
        totalTokens += estimateUserMessageTokens(message);
        break;
      case 'assistant':
        totalTokens += estimateAssistantMessageTokens(message);
        break;
      case 'tool_use':
        totalTokens += estimateToolUseTokens(message);
        break;
      case 'tool_result':
        totalTokens += estimateToolResultTokens(message);
        break;
    }
  }
  
  return totalTokens;
}
```

### Token Warning State Calculation
```typescript
// Token budget monitoring and warnings
function calculateTokenWarningState(
  tokenCount: number,
  context: ToolUseContext
): AutoCompactTrackingState {
  const maxTokens = ESCALATED_MAX_TOKENS;
  const warningThreshold = maxTokens * 0.8; // 80% warning
  const compactThreshold = maxTokens * 0.9; // 90% compaction
  
  return {
    tokenCount,
    maxTokens,
    isNearLimit: tokenCount > warningThreshold,
    needsCompaction: tokenCount > compactThreshold,
    shouldWarn: tokenCount > warningThreshold && tokenCount <= compactThreshold,
    autoCompactEnabled: isAutoCompactEnabled()
  };
}
```

## Context Compaction Strategies

### Auto-Compaction System
```typescript
// Intelligent message compaction pipeline
async function buildPostCompactMessages(
  messages: Message[]
): Promise<Message[]> {
  // 1. Analyze message importance and relevance
  const messageAnalysis = await analyzeMessageImportance(messages);
  
  // 2. Select critical messages to preserve
  const preservedMessages = selectCriticalMessages(messages, messageAnalysis);
  
  // 3. Summarize less important messages
  const summarizedMessages = await summarizeNonCriticalMessages(
    messages.filter(msg => !preservedMessages.includes(msg))
  );
  
  // 4. Insert compaction boundary markers
  const compactBoundary = createMicrocompactBoundaryMessage();
  
  // 5. Reassemble conversation with optimal ordering
  return reassembleOptimalConversation([
    ...preservedMessages,
    compactBoundary,
    ...summarizedMessages
  ]);
}
```

### Message Importance Analysis
```typescript
// Sophisticated message importance scoring
interface MessageImportance {
  message: Message;
  score: number;
  factors: ImportanceFactors;
  category: 'critical' | 'important' | 'summary' | 'removable';
}

interface ImportanceFactors {
  recency: number;        // More recent messages are more important
  userMentions: number;   // Messages containing user mentions
  toolResults: number;    // Messages with significant tool results
  errors: number;         // Error messages are important
  code: number;           // Code-related messages have higher importance
  length: number;         // Message length factor
  semantic: number;      // Semantic importance based on content
}

async function analyzeMessageImportance(
  messages: Message[]
): Promise<MessageImportance[]> {
  const analysis: MessageImportance[] = [];
  
  for (let i = 0; i < messages.length; i++) {
    const message = messages[i];
    const factors = await calculateImportanceFactors(message, i, messages);
    const score = calculateImportanceScore(factors);
    const category = categorizeImportance(score);
    
    analysis.push({
      message,
      score,
      factors,
      category
    });
  }
  
  return analysis.sort((a, b) => b.score - a.score);
}
```

### Message Summarization
```typescript
// Intelligent message summarization
async function summarizeMessages(
  messages: Message[]
): Promise<Message[]> {
  const summaries: Message[] = [];
  
  // Group related messages for summarization
  const messageGroups = groupRelatedMessages(messages);
  
  for (const group of messageGroups) {
    if (group.length === 1) {
      // Single message - check if it needs summarization
      const message = group[0];
      if (shouldSummarizeMessage(message)) {
        const summary = await summarizeMessage(message);
        summaries.push(summary);
      } else {
        summaries.push(message);
      }
    } else {
      // Multiple messages - create group summary
      const summary = await summarizeMessageGroup(group);
      summaries.push(summary);
    }
  }
  
  return summaries;
}

// Individual message summarization
async function summarizeMessage(
  message: Message
): Promise<Message> {
  const summaryPrompt = createSummaryPrompt(message);
  const summaryResponse = await callSummaryAPI(summaryPrompt);
  
  return createSummaryMessage(message, summaryResponse);
}
```

### Compaction Boundary Management
```typescript
// Compaction boundary markers for context tracking
function createMicrocompactBoundaryMessage(): Message {
  return {
    type: 'system',
    content: `[Context compacted at ${new Date().toISOString()}]`,
    timestamp: new Date(),
    id: generateMessageId(),
    metadata: {
      type: 'compact_boundary',
      originalMessageCount: 0, // To be filled during compaction
      tokenSavings: 0 // To be calculated
    }
  };
}

// Track compaction operations
function recordCompactionOperation(
  originalMessages: Message[],
  compactedMessages: Message[]
): CompactOperation {
  return {
    timestamp: new Date(),
    originalTokenCount: countTokens(originalMessages),
    compactedTokenCount: countTokens(compactedMessages),
    method: 'auto',
    messagesRemoved: originalMessages.length - compactedMessages.length
  };
}
```

## Advanced Compaction Features

### Reactive Compaction (Feature-Gated)
```typescript
// Dynamic context optimization based on usage patterns
if (reactiveCompact) {
  await reactiveCompact.execute(messages, context);
}

// Reactive compaction implementation
class ReactiveCompact {
  async execute(
    messages: Message[],
    context: ToolUseContext
  ): Promise<Message[]> {
    // Analyze usage patterns
    const patterns = await analyzeUsagePatterns(messages);
    
    // Apply pattern-based compaction
    const compacted = await this.applyPatternCompaction(messages, patterns);
    
    // Optimize for current query context
    const optimized = await this.optimizeForQuery(compacted, context.query);
    
    return optimized;
  }
  
  private async analyzeUsagePatterns(
    messages: Message[]
  ): Promise<UsagePatterns> {
    return {
      frequentlyReferenced: await findFrequentlyReferenced(messages),
      rarelyUsed: await findRarelyUsed(messages),
      codeBlocks: await extractCodeBlocks(messages),
      errors: await extractErrors(messages),
      userQueries: await extractUserQueries(messages)
    };
  }
}
```

### Context Collapse (Feature-Gated)
```typescript
// Advanced context optimization
if (contextCollapse) {
  await contextCollapse.optimizeContext(messages, context);
}

// Context collapse implementation
class ContextCollapse {
  async optimizeContext(
    messages: Message[],
    context: ToolUseContext
  ): Promise<Message[]> {
    // 1. Identify redundant information
    const redundantInfo = await findRedundantInformation(messages);
    
    // 2. Merge similar messages
    const mergedMessages = await mergeSimilarMessages(messages, redundantInfo);
    
    // 3. Compress repetitive patterns
    const compressedMessages = await compressRepetitivePatterns(mergedMessages);
    
    // 4. Optimize ordering for coherence
    const optimizedMessages = await optimizeMessageOrdering(compressedMessages);
    
    return optimizedMessages;
  }
}
```

## Memory Integration

### Memory Context Assembly
```typescript
// Memory system integration for context enhancement
async function generateMemoryContext(
  context: ToolUseContext
): Promise<string> {
  const memoryComponents = await Promise.all([
    loadMemoryPrompt(),
    getRelevantMemories(context.query),
    getWorkingMemory(context.sessionId)
  ]);
  
  const [memoryPrompt, relevantMemories, workingMemory] = memoryComponents;
  
  if (!memoryPrompt && relevantMemories.length === 0 && !workingMemory) {
    return '';
  }
  
  let memoryContent = '# Memory Context\n\n';
  
  if (memoryPrompt) {
    memoryContent += `${memoryPrompt}\n\n`;
  }
  
  if (relevantMemories.length > 0) {
    memoryContent += '## Relevant Memories\n';
    relevantMemories.forEach((memory, index) => {
      memoryContent += `### Memory ${index + 1}\n${memory.content}\n\n`;
    });
  }
  
  if (workingMemory) {
    memoryContent += '## Working Memory\n';
    memoryContent += `${workingMemory.content}\n\n`;
  }
  
  return memoryContent;
}
```

### Attachment Processing
```typescript
// File and attachment context integration
async function processAttachments(
  context: ToolUseContext
): Promise<AttachmentMessage[]> {
  // Start relevant memory prefetch
  await startRelevantMemoryPrefetch(context.query);
  
  // Get attachment messages
  const attachments = await getAttachmentMessages();
  
  // Filter and optimize attachments
  const optimizedAttachments = await optimizeAttachments(attachments, context);
  
  // Filter duplicate attachments
  const uniqueAttachments = filterDuplicateMemoryAttachments(optimizedAttachments);
  
  return uniqueAttachments;
}

// Attachment optimization for context
async function optimizeAttachments(
  attachments: AttachmentMessage[],
  context: ToolUseContext
): Promise<AttachmentMessage[]> {
  return attachments.filter(attachment => {
    // Check attachment relevance to current query
    return isAttachmentRelevant(attachment, context.query);
  });
}
```

### Skill Prefetching (Feature-Gated)
```typescript
// Intelligent skill prefetching
if (skillPrefetch) {
  await skillPrefetch.prefetchSkills(context.query);
}

// Skill prefetch implementation
class SkillPrefetch {
  async prefetchSkills(query: string): Promise<void> {
    // Analyze query to identify relevant skills
    const relevantSkills = await this.identifyRelevantSkills(query);
    
    // Prefetch skill definitions and examples
    await Promise.all(
      relevantSkills.map(skill => this.prefetchSkill(skill))
    );
  }
  
  private async identifyRelevantSkills(query: string): Promise<Skill[]> {
    // Use semantic matching to find relevant skills
    return await this.semanticSkillSearch(query);
  }
}
```

## Performance Optimization

### Caching Strategies
```typescript
// Memoized context operations
const memoizedTokenCount = memoize(
  async (messages: Message[]) => tokenCountWithEstimation(messages),
  { maxAge: 30000 } // 30 second cache
);

const memoizedCompactMessages = memoize(
  async (messages: Message[]) => buildPostCompactMessages(messages),
  { maxAge: 60000 } // 1 minute cache
);

const memoizedMemoryContext = memoize(
  async (query: string, sessionId: string) => {
    const context = { query, sessionId } as ToolUseContext;
    return generateMemoryContext(context);
  },
  { maxAge: 120000 } // 2 minute cache
);
```

### Lazy Loading
```typescript
// Lazy context component loading
class LazyContextLoader {
  private loadedComponents = new Set<string>();
  
  async loadComponent(componentName: string): Promise<any> {
    if (this.loadedComponents.has(componentName)) {
      return this.getCachedComponent(componentName);
    }
    
    const component = await this.importComponent(componentName);
    this.cacheComponent(componentName, component);
    this.loadedComponents.add(componentName);
    
    return component;
  }
}
```

### Background Processing
```typescript
// Background context optimization
class BackgroundContextOptimizer {
  private optimizationQueue: OptimizationTask[] = [];
  
  async scheduleOptimization(
    messages: Message[],
    priority: 'low' | 'medium' | 'high'
  ): Promise<void> {
    const task: OptimizationTask = {
      messages,
      priority,
      timestamp: Date.now()
    };
    
    this.optimizationQueue.push(task);
    this.processQueue();
  }
  
  private async processQueue(): Promise<void> {
    // Process high priority tasks first
    const sortedTasks = this.optimizationQueue.sort((a, b) => {
      const priorityOrder = { high: 3, medium: 2, low: 1 };
      return priorityOrder[b.priority] - priorityOrder[a.priority];
    });
    
    for (const task of sortedTasks) {
      await this.optimizeContext(task.messages);
      this.removeTask(task);
    }
  }
}
```

## Monitoring and Analytics

### Context Performance Metrics
```typescript
// Context optimization performance tracking
interface ContextMetrics {
  compactionOperations: number;
  tokenSavings: number;
  compressionRatio: number;
  processingTime: number;
  memoryUsage: number;
  cacheHitRate: number;
}

function trackContextPerformance(
  operation: string,
  metrics: Partial<ContextMetrics>
): void {
  logEvent('context_performance', {
    operation,
    timestamp: new Date(),
    ...metrics
  });
}
```

### Quality Assurance
```typescript
// Context quality validation
async function validateContextQuality(
  originalMessages: Message[],
  compactedMessages: Message[]
): Promise<ContextQualityReport> {
  return {
    coherenceScore: await calculateCoherence(compactedMessages),
    informationRetention: await calculateInformationRetention(originalMessages, compactedMessages),
    queryRelevance: await calculateQueryRelevance(compactedMessages),
    tokenEfficiency: calculateTokenEfficiency(originalMessages, compactedMessages)
  };
}
```

## Research Implications

### 1. Context Optimization
- **Intelligent Compaction**: Multi-factor message importance analysis
- **Adaptive Strategies**: Feature-gated compaction methods
- **Memory Integration**: Seamless memory system integration
- **Performance Optimization**: Caching and lazy loading strategies

### 2. Token Efficiency
- **Budget Management**: Sophisticated token tracking and warnings
- **Compression Techniques**: Advanced message summarization
- **Quality Preservation**: Context quality validation
- **Adaptive Thresholds**: Dynamic compaction triggers

### 3. Memory Architecture
- **Working Memory**: Session-based memory management
- **Long-term Memory**: Persistent context storage
- **Skill Integration**: Intelligent skill prefetching
- **Attachment Handling**: Optimized file context management

---

**File Reference**: `restored-src/src/services/compact/`, `restored-src/src/utils/tokens.ts`  
**Analysis Confidence**: High (direct source observation)  
**Related Components**: `query.ts`, `services/contextCollapse/`, `utils/memory/`

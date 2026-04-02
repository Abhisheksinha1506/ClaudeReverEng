# Agent Communication Patterns

## Introduction

Claude Code's multi-agent system implements sophisticated communication patterns that enable agents to collaborate, share information, and coordinate their activities effectively. This document examines the messaging protocols, communication channels, and coordination mechanisms that support agent interactions.

## Communication Architecture

### Message Types and Protocols
```typescript
// Agent message types and communication protocols
export enum AgentMessageType {
  TASK_ASSIGNMENT = 'task_assignment',
  TASK_STATUS = 'task_status',
  TASK_COMPLETION = 'task_completion',
  COLLABORATION_REQUEST = 'collaboration_request',
  COLLABORATION_RESPONSE = 'collaboration_response',
  RESOURCE_REQUEST = 'resource_request',
  RESOURCE_RESPONSE = 'resource_response',
  STATUS_UPDATE = 'status_update',
  ERROR_REPORT = 'error_report',
  COORDINATION_MESSAGE = 'coordination_message',
  TEAM_MESSAGE = 'team_message',
  BROADCAST_MESSAGE = 'broadcast_message'
}

export interface AgentMessage {
  id: string;
  type: AgentMessageType;
  senderId: string;
  recipientId?: string;
  teamId?: string;
  timestamp: Date;
  priority: MessagePriority;
  content: MessageContent;
  metadata: MessageMetadata;
}

export interface MessageContent {
  subject?: string;
  body: string;
  data?: any;
  attachments?: MessageAttachment[];
  actionItems?: ActionItem[];
}

export interface MessageMetadata {
  requiresResponse: boolean;
  responseTimeout?: number;
  correlationId?: string;
  conversationId?: string;
  tags: string[];
  encryptionRequired: boolean;
  persistenceRequired: boolean;
}
```

### Communication Channel Manager
```typescript
// Central communication channel management
export class CommunicationChannelManager {
  private channels = new Map<string, CommunicationChannel>();
  private messageRouter = new MessageRouter();
  private messageQueue = new MessageQueue();
  private messageLogger = new MessageLogger();

  constructor(
    private config: CommunicationConfig,
    private eventEmitter: EventEmitter
  ) {
    this.initializeChannels();
    this.setupMessageRouting();
  }

  private initializeChannels(): void {
    // Direct agent-to-agent channel
    this.channels.set('direct', new DirectChannel({
      encryption: true,
      persistence: true,
      maxSize: 10000
    }));

    // Team communication channel
    this.channels.set('team', new TeamChannel({
      encryption: true,
      persistence: true,
      broadcast: true,
      maxSize: 5000
    }));

    // Coordination channel
    this.channels.set('coordination', new CoordinationChannel({
      encryption: true,
      persistence: true,
      priority: true,
      maxSize: 2000
    }));

    // Broadcast channel
    this.channels.set('broadcast', new BroadcastChannel({
      encryption: false,
      persistence: false,
      maxSize: 1000
    }));
  }

  private setupMessageRouting(): void {
    this.messageRouter.on('route', async (message: AgentMessage) => {
      await this.routeMessage(message);
    });

    this.messageRouter.on('route_failed', (error: RoutingError) => {
      this.handleRoutingError(error);
    });
  }

  async sendMessage(message: AgentMessage): Promise<MessageDeliveryResult> {
    try {
      // Validate message
      const validation = await this.validateMessage(message);
      if (!validation.isValid) {
        throw new MessageValidationError(validation.errors.join(', '));
      }

      // Process message
      const processedMessage = await this.processMessage(message);

      // Route message
      const deliveryResult = await this.messageRouter.route(processedMessage);

      // Log message
      await this.messageLogger.log(processedMessage, deliveryResult);

      // Emit message sent event
      this.eventEmitter.emit('message:sent', {
        message: processedMessage,
        delivery: deliveryResult
      });

      return deliveryResult;

    } catch (error) {
      // Log error
      await this.messageLogger.logError(message, error);

      // Emit error event
      this.eventEmitter.emit('message:error', {
        message,
        error
      });

      throw error;
    }
  }

  private async validateMessage(message: AgentMessage): Promise<MessageValidation> {
    const validation: MessageValidation = {
      isValid: true,
      errors: [],
      warnings: []
    };

    // Validate required fields
    if (!message.id) {
      validation.errors.push('Message ID is required');
      validation.isValid = false;
    }

    if (!message.type) {
      validation.errors.push('Message type is required');
      validation.isValid = false;
    }

    if (!message.senderId) {
      validation.errors.push('Sender ID is required');
      validation.isValid = false;
    }

    if (!message.content || !message.content.body) {
      validation.errors.push('Message content body is required');
      validation.isValid = false;
    }

    // Validate message type
    if (!Object.values(AgentMessageType).includes(message.type)) {
      validation.errors.push(`Invalid message type: ${message.type}`);
      validation.isValid = false;
    }

    // Validate recipient
    if (message.recipientId && message.teamId) {
      validation.warnings.push('Both recipientId and teamId specified - teamId will take precedence');
    }

    // Validate priority
    if (!Object.values(MessagePriority).includes(message.priority)) {
      validation.warnings.push(`Invalid priority: ${message.priority}, using default`);
      message.priority = MessagePriority.NORMAL;
    }

    return validation;
  }

  private async processMessage(message: AgentMessage): Promise<AgentMessage> {
    // Add timestamp if not present
    if (!message.timestamp) {
      message.timestamp = new Date();
    }

    // Generate correlation ID if not present
    if (!message.metadata.correlationId) {
      message.metadata.correlationId = generateCorrelationId();
    }

    // Generate conversation ID if not present
    if (!message.metadata.conversationId) {
      message.metadata.conversationId = generateConversationId(message.senderId, message.recipientId);
    }

    // Apply encryption if required
    if (message.metadata.encryptionRequired) {
      message.content = await this.encryptMessage(message.content);
    }

    // Compress large messages
    if (this.isLargeMessage(message)) {
      message.content = await this.compressMessage(message.content);
      message.metadata.compressed = true;
    }

    return message;
  }

  private async routeMessage(message: AgentMessage): Promise<MessageDeliveryResult> {
    const channelType = this.determineChannelType(message);
    const channel = this.channels.get(channelType);

    if (!channel) {
      throw new Error(`Channel not found: ${channelType}`);
    }

    return await channel.deliver(message);
  }

  private determineChannelType(message: AgentMessage): string {
    if (message.teamId) {
      return 'team';
    }

    if (message.recipientId) {
      return 'direct';
    }

    if (message.type === AgentMessageType.COORDINATION_MESSAGE) {
      return 'coordination';
    }

    return 'broadcast';
  }

  private isLargeMessage(message: AgentMessage): boolean {
    const size = JSON.stringify(message.content).length;
    return size > this.config.maxMessageSize;
  }

  private async encryptMessage(content: MessageContent): Promise<MessageContent> {
    const encrypted = await this.encryptionService.encrypt(JSON.stringify(content));
    return {
      ...content,
      encrypted: true,
      data: encrypted
    };
  }

  private async compressMessage(content: MessageContent): Promise<MessageContent> {
    const compressed = await this.compressionService.compress(JSON.stringify(content));
    return {
      ...content,
      compressed: true,
      data: compressed
    };
  }

  async receiveMessage(message: AgentMessage): Promise<void> {
    try {
      // Decrypt if encrypted
      if (message.content.encrypted) {
        message.content = await this.decryptMessage(message.content);
      }

      // Decompress if compressed
      if (message.content.compressed) {
        message.content = await this.decompressMessage(message.content);
      }

      // Process received message
      await this.processReceivedMessage(message);

      // Emit message received event
      this.eventEmitter.emit('message:received', message);

    } catch (error) {
      this.eventEmitter.emit('message:receive_error', {
        message,
        error
      });
    }
  }

  private async processReceivedMessage(message: AgentMessage): Promise<void> {
    // Check if response is required
    if (message.metadata.requiresResponse) {
      await this.scheduleResponseCheck(message);
    }

    // Handle message based on type
    switch (message.type) {
      case AgentMessageType.TASK_ASSIGNMENT:
        await this.handleTaskAssignment(message);
        break;
      case AgentMessageType.COLLABORATION_REQUEST:
        await this.handleCollaborationRequest(message);
        break;
      case AgentMessageType.RESOURCE_REQUEST:
        await this.handleResourceRequest(message);
        break;
      case AgentMessageType.COORDINATION_MESSAGE:
        await this.handleCoordinationMessage(message);
        break;
      default:
        // Handle general message
        await this.handleGeneralMessage(message);
    }
  }

  private async handleTaskAssignment(message: AgentMessage): Promise<void> {
    const taskAssignment = message.content.data as TaskAssignment;
    
    // Validate task assignment
    const validation = await this.validateTaskAssignment(taskAssignment);
    if (!validation.isValid) {
      await this.sendErrorResponse(message, validation.errors.join(', '));
      return;
    }

    // Execute task
    try {
      const result = await this.executeTask(taskAssignment);
      
      // Send task completion message
      await this.sendTaskCompletion(message, result);
      
    } catch (error) {
      await this.sendTaskError(message, error);
    }
  }

  private async handleCollaborationRequest(message: AgentMessage): Promise<void> {
    const collaborationRequest = message.content.data as CollaborationRequest;
    
    // Evaluate collaboration request
    const evaluation = await this.evaluateCollaborationRequest(collaborationRequest);
    
    // Send response
    const response: AgentMessage = {
      id: generateMessageId(),
      type: AgentMessageType.COLLABORATION_RESPONSE,
      senderId: getCurrentAgentId(),
      recipientId: message.senderId,
      timestamp: new Date(),
      priority: MessagePriority.NORMAL,
      content: {
        subject: `Response to: ${message.content.subject}`,
        body: `Collaboration request ${evaluation.accepted ? 'accepted' : 'declined'}`,
        data: evaluation
      },
      metadata: {
        requiresResponse: false,
        correlationId: message.metadata.correlationId,
        conversationId: message.metadata.conversationId,
        tags: ['collaboration'],
        encryptionRequired: false,
        persistenceRequired: true
      }
    };

    await this.sendMessage(response);
  }

  private async handleResourceRequest(message: AgentMessage): Promise<void> {
    const resourceRequest = message.content.data as ResourceRequest;
    
    // Check resource availability
    const availability = await this.checkResourceAvailability(resourceRequest);
    
    // Allocate resources if available
    if (availability.available) {
      const allocation = await this.allocateResources(resourceRequest);
      
      const response: AgentMessage = {
        id: generateMessageId(),
        type: AgentMessageType.RESOURCE_RESPONSE,
        senderId: getCurrentAgentId(),
        recipientId: message.senderId,
        timestamp: new Date(),
        priority: MessagePriority.HIGH,
        content: {
          subject: `Resource allocation for: ${message.content.subject}`,
          body: `Resources allocated successfully`,
          data: { available: true, allocation }
        },
        metadata: {
          requiresResponse: false,
          correlationId: message.metadata.correlationId,
          conversationId: message.metadata.conversationId,
          tags: ['resource'],
          encryptionRequired: false,
          persistenceRequired: true
        }
      };

      await this.sendMessage(response);
    } else {
      // Send resource unavailable response
      await this.sendResourceUnavailable(message, availability.reason);
    }
  }

  private async handleCoordinationMessage(message: AgentMessage): Promise<void> {
    const coordinationData = message.content.data as CoordinationData;
    
    // Process coordination message
    switch (coordinationData.action) {
      case 'sync':
        await this.handleSync(coordinationData);
        break;
      case 'lock':
        await this.handleLock(coordinationData);
        break;
      case 'unlock':
        await this.handleUnlock(coordinationData);
        break;
      case 'barrier':
        await this.handleBarrier(coordinationData);
        break;
    }
  }

  private scheduleResponseCheck(message: AgentMessage): void {
    const timeout = message.metadata.responseTimeout || this.config.defaultResponseTimeout;
    
    setTimeout(async () => {
      const hasResponded = await this.checkIfResponded(message.metadata.correlationId!);
      
      if (!hasResponded) {
        // Emit timeout event
        this.eventEmitter.emit('message:timeout', {
          message,
          timeout
        });
      }
    }, timeout);
  }

  async getMessageHistory(
    agentId: string,
    limit?: number,
    filters?: MessageFilters
  ): Promise<AgentMessage[]> {
    return await this.messageLogger.getHistory(agentId, limit, filters);
  }

  async getConversation(conversationId: string): Promise<Conversation> {
    return await this.messageLogger.getConversation(conversationId);
  }
}
```

## Team Communication Patterns

### Team Channel Implementation
```typescript
// Team-specific communication channel
export class TeamChannel implements CommunicationChannel {
  private teamMembers = new Set<string>();
  private messageHistory = new CircularBuffer<TeamMessage>(1000);
  private subscriptions = new Map<string, MessageSubscription>();

  constructor(private config: TeamChannelConfig) {}

  async initialize(teamId: string, members: string[]): Promise<void> {
    // Store team members
    this.teamMembers = new Set(members);

    // Setup subscriptions for each member
    for (const memberId of members) {
      const subscription = new MessageSubscription({
        agentId: memberId,
        teamId,
        filters: this.getDefaultFilters(),
        handlers: this.getDefaultHandlers()
      });

      this.subscriptions.set(memberId, subscription);
    }
  }

  async deliver(message: AgentMessage): Promise<MessageDeliveryResult> {
    const startTime = Date.now();
    const deliveries: MessageDelivery[] = [];

    try {
      // Validate team membership
      if (!this.teamMembers.has(message.senderId)) {
        throw new Error(`Sender ${message.senderId} is not a team member`);
      }

      // Determine recipients
      const recipients = this.determineRecipients(message);

      // Deliver to each recipient
      for (const recipientId of recipients) {
        const delivery = await this.deliverToMember(message, recipientId);
        deliveries.push(delivery);
      }

      // Store in history
      this.messageHistory.add({
        message,
        deliveries,
        timestamp: new Date()
      });

      return {
        success: true,
        deliveries,
        deliveryTime: Date.now() - startTime,
        recipientCount: recipients.length
      };

    } catch (error) {
      return {
        success: false,
        error: error.message,
        deliveryTime: Date.now() - startTime,
        recipientCount: 0
      };
    }
  }

  private determineRecipients(message: AgentMessage): string[] {
    if (message.recipientId) {
      // Direct message to specific team member
      if (this.teamMembers.has(message.recipientId)) {
        return [message.recipientId];
      }
      return [];
    }

    // Broadcast to all team members except sender
    return Array.from(this.teamMembers).filter(id => id !== message.senderId);
  }

  private async deliverToMember(
    message: AgentMessage,
    recipientId: string
  ): Promise<MessageDelivery> {
    const subscription = this.subscriptions.get(recipientId);
    if (!subscription) {
      return {
        recipientId,
        success: false,
        error: 'Recipient not subscribed'
      };
    }

    try {
      // Apply subscription filters
      if (!this.passesFilters(message, subscription.filters)) {
        return {
          recipientId,
          success: true,
          filtered: true,
          reason: 'Message filtered by subscription'
        };
      }

      // Deliver message
      await subscription.handler(message);

      return {
        recipientId,
        success: true,
        deliveredAt: new Date()
      };

    } catch (error) {
      return {
        recipientId,
        success: false,
        error: error.message
      };
    }
  }

  private passesFilters(message: AgentMessage, filters: MessageFilters): boolean {
    // Message type filter
    if (filters.messageTypes && !filters.messageTypes.includes(message.type)) {
      return false;
    }

    // Priority filter
    if (filters.minPriority && this.comparePriority(message.priority, filters.minPriority) < 0) {
      return false;
    }

    // Tag filter
    if (filters.requiredTags && !this.hasRequiredTags(message.metadata.tags, filters.requiredTags)) {
      return false;
    }

    // Sender filter
    if (filters.allowedSenders && !filters.allowedSenders.includes(message.senderId)) {
      return false;
    }

    return true;
  }

  private comparePriority(priority1: MessagePriority, priority2: MessagePriority): number {
    const priorityOrder = {
      [MessagePriority.LOW]: 0,
      [MessagePriority.NORMAL]: 1,
      [MessagePriority.HIGH]: 2,
      [MessagePriority.CRITICAL]: 3
    };

    return priorityOrder[priority1] - priorityOrder[priority2];
  }

  private hasRequiredTags(messageTags: string[], requiredTags: string[]): boolean {
    return requiredTags.every(tag => messageTags.includes(tag));
  }

  async subscribe(agentId: string, subscription: MessageSubscription): Promise<void> {
    if (!this.teamMembers.has(agentId)) {
      throw new Error(`Agent ${agentId} is not a team member`);
    }

    this.subscriptions.set(agentId, subscription);
  }

  async unsubscribe(agentId: string): Promise<void> {
    this.subscriptions.delete(agentId);
  }

  async addMember(agentId: string): Promise<void> {
    this.teamMembers.add(agentId);
    
    // Create default subscription
    const subscription = new MessageSubscription({
      agentId,
      teamId: this.config.teamId,
      filters: this.getDefaultFilters(),
      handlers: this.getDefaultHandlers()
    });

    this.subscriptions.set(agentId, subscription);
  }

  async removeMember(agentId: string): Promise<void> {
    this.teamMembers.delete(agentId);
    this.subscriptions.delete(agentId);
  }

  getTeamMembers(): string[] {
    return Array.from(this.teamMembers);
  }

  getMessageHistory(limit?: number): TeamMessage[] {
    return this.messageHistory.toArray().slice(-limit);
  }

  private getDefaultFilters(): MessageFilters {
    return {
      messageTypes: Object.values(AgentMessageType),
      minPriority: MessagePriority.NORMAL,
      requiredTags: [],
      allowedSenders: []
    };
  }

  private getDefaultHandlers(): MessageHandler[] {
    return [
      new LoggingHandler(),
      new PersistenceHandler(),
      new NotificationHandler()
    ];
  }
}
```

### Collaboration Patterns
```typescript
// Agent collaboration patterns and workflows
export class CollaborationManager {
  private collaborations = new Map<string, Collaboration>();
  private collaborationQueue = new PriorityQueue<CollaborationRequest>();
  private collaborationHistory = new Map<string, CollaborationHistory>();

  constructor(
    private communicationManager: CommunicationChannelManager,
    private config: CollaborationConfig
  ) {
    this.initializeCollaborationPatterns();
  }

  private initializeCollaborationPatterns(): void {
    // Sequential collaboration
    this.collaborationPatterns.set('sequential', new SequentialCollaboration());
    
    // Parallel collaboration
    this.collaborationPatterns.set('parallel', new ParallelCollaboration());
    
    // Hierarchical collaboration
    this.collaborationPatterns.set('hierarchical', new HierarchicalCollaboration());
    
    // Consensus-based collaboration
    this.collaborationPatterns.set('consensus', new ConsensusCollaboration());
  }

  async initiateCollaboration(
    request: CollaborationRequest
  ): Promise<Collaboration> {
    // Validate collaboration request
    const validation = await this.validateCollaborationRequest(request);
    if (!validation.isValid) {
      throw new CollaborationError(`Invalid collaboration request: ${validation.errors.join(', ')}`);
    }

    // Create collaboration instance
    const collaboration: Collaboration = {
      id: generateCollaborationId(),
      type: request.type || 'sequential',
      participants: request.participants,
      initiator: request.initiator,
      task: request.task,
      status: 'pending',
      createdAt: new Date(),
      phases: [],
      currentPhase: 0,
      results: new Map(),
      metadata: request.metadata || {}
    };

    // Initialize collaboration phases
    await this.initializeCollaborationPhases(collaboration);

    // Register collaboration
    this.collaborations.set(collaboration.id, collaboration);

    // Start collaboration
    await this.startCollaboration(collaboration);

    return collaboration;
  }

  private async initializeCollaborationPhases(collaboration: Collaboration): Promise<void> {
    const pattern = this.collaborationPatterns.get(collaboration.type);
    if (!pattern) {
      throw new Error(`Unknown collaboration pattern: ${collaboration.type}`);
    }

    collaboration.phases = await pattern.createPhases(collaboration);
  }

  private async startCollaboration(collaboration: Collaboration): Promise<void> {
    collaboration.status = 'active';
    collaboration.startedAt = new Date();

    // Send collaboration start messages
    await this.sendCollaborationStartMessages(collaboration);

    // Execute first phase
    await this.executeCollaborationPhase(collaboration, 0);
  }

  private async sendCollaborationStartMessages(collaboration: Collaboration): Promise<void> {
    const message: AgentMessage = {
      id: generateMessageId(),
      type: AgentMessageType.COLLABORATION_REQUEST,
      senderId: collaboration.initiator,
      timestamp: new Date(),
      priority: MessagePriority.NORMAL,
      content: {
        subject: `Collaboration started: ${collaboration.task.description}`,
        body: `Collaboration ${collaboration.id} has started. Phase 1: ${collaboration.phases[0].name}`,
        data: {
          collaborationId: collaboration.id,
          phase: 0,
          task: collaboration.task
        }
      },
      metadata: {
        requiresResponse: true,
        correlationId: collaboration.id,
        conversationId: collaboration.id,
        tags: ['collaboration', 'start'],
        encryptionRequired: false,
        persistenceRequired: true
      }
    };

    // Send to all participants
    for (const participant of collaboration.participants) {
      const participantMessage = { ...message, recipientId: participant };
      await this.communicationManager.sendMessage(participantMessage);
    }
  }

  private async executeCollaborationPhase(
    collaboration: Collaboration,
    phaseIndex: number
  ): Promise<void> {
    const phase = collaboration.phases[phaseIndex];
    
    try {
      // Execute phase
      const result = await this.executePhase(collaboration, phase);
      
      // Store phase result
      collaboration.results.set(phaseIndex, result);
      
      // Check if collaboration is complete
      if (phaseIndex === collaboration.phases.length - 1) {
        await this.completeCollaboration(collaboration);
      } else {
        // Move to next phase
        collaboration.currentPhase = phaseIndex + 1;
        await this.executeCollaborationPhase(collaboration, phaseIndex + 1);
      }
      
    } catch (error) {
      await this.handleCollaborationError(collaboration, phaseIndex, error);
    }
  }

  private async executePhase(
    collaboration: Collaboration,
    phase: CollaborationPhase
  ): Promise<PhaseResult> {
    const pattern = this.collaborationPatterns.get(collaboration.type);
    
    switch (phase.type) {
      case 'sequential':
        return await this.executeSequentialPhase(collaboration, phase);
      case 'parallel':
        return await this.executeParallelPhase(collaboration, phase);
      case 'consensus':
        return await this.executeConsensusPhase(collaboration, phase);
      default:
        throw new Error(`Unknown phase type: ${phase.type}`);
    }
  }

  private async executeSequentialPhase(
    collaboration: Collaboration,
    phase: CollaborationPhase
  ): Promise<PhaseResult> {
    const results: AgentResult[] = [];
    
    // Execute participants in sequence
    for (const participant of phase.participants) {
      const message: AgentMessage = {
        id: generateMessageId(),
        type: AgentMessageType.TASK_ASSIGNMENT,
        senderId: collaboration.initiator,
        recipientId: participant,
        timestamp: new Date(),
        priority: MessagePriority.NORMAL,
        content: {
          subject: `Phase task: ${phase.name}`,
          body: phase.description,
          data: {
            collaborationId: collaboration.id,
            phaseIndex: collaboration.currentPhase,
            task: phase.task,
            dependencies: results
          }
        },
        metadata: {
          requiresResponse: true,
          correlationId: `${collaboration.id}-${collaboration.currentPhase}-${participant}`,
          conversationId: collaboration.id,
          tags: ['collaboration', 'phase', 'sequential'],
          encryptionRequired: false,
          persistenceRequired: true
        }
      };

      // Send task assignment
      await this.communicationManager.sendMessage(message);

      // Wait for response
      const response = await this.waitForPhaseResponse(message.metadata.correlationId!);
      results.push(response);
    }

    return {
      type: 'sequential',
      results,
      completedAt: new Date(),
      success: true
    };
  }

  private async executeParallelPhase(
    collaboration: Collaboration,
    phase: CollaborationPhase
  ): Promise<PhaseResult> {
    // Execute all participants in parallel
    const promises = phase.participants.map(async (participant) => {
      const message: AgentMessage = {
        id: generateMessageId(),
        type: AgentMessageType.TASK_ASSIGNMENT,
        senderId: collaboration.initiator,
        recipientId: participant,
        timestamp: new Date(),
        priority: MessagePriority.NORMAL,
        content: {
          subject: `Phase task: ${phase.name}`,
          body: phase.description,
          data: {
            collaborationId: collaboration.id,
            phaseIndex: collaboration.currentPhase,
            task: phase.task
          }
        },
        metadata: {
          requiresResponse: true,
          correlationId: `${collaboration.id}-${collaboration.currentPhase}-${participant}`,
          conversationId: collaboration.id,
          tags: ['collaboration', 'phase', 'parallel'],
          encryptionRequired: false,
          persistenceRequired: true
        }
      };

      await this.communicationManager.sendMessage(message);
      return await this.waitForPhaseResponse(message.metadata.correlationId!);
    });

    const results = await Promise.all(promises);

    return {
      type: 'parallel',
      results,
      completedAt: new Date(),
      success: true
    };
  }

  private async executeConsensusPhase(
    collaboration: Collaboration,
    phase: CollaborationPhase
  ): Promise<PhaseResult> {
    // First, get individual opinions
    const opinions = await this.gatherConsensusOpinions(collaboration, phase);
    
    // Then, reach consensus
    const consensus = await this.reachConsensus(opinions, phase);
    
    return {
      type: 'consensus',
      results: [consensus],
      opinions,
      consensus,
      completedAt: new Date(),
      success: true
    };
  }

  private async gatherConsensusOpinions(
    collaboration: Collaboration,
    phase: CollaborationPhase
  ): Promise<AgentResult[]> {
    const promises = phase.participants.map(async (participant) => {
      const message: AgentMessage = {
        id: generateMessageId(),
        type: AgentMessageType.TASK_ASSIGNMENT,
        senderId: collaboration.initiator,
        recipientId: participant,
        timestamp: new Date(),
        priority: MessagePriority.HIGH,
        content: {
          subject: `Consensus phase: ${phase.name}`,
          body: `Please provide your opinion for: ${phase.description}`,
          data: {
            collaborationId: collaboration.id,
            phaseIndex: collaboration.currentPhase,
            task: phase.task,
            consensusRequired: true
          }
        },
        metadata: {
          requiresResponse: true,
          correlationId: `${collaboration.id}-${collaboration.currentPhase}-${participant}`,
          conversationId: collaboration.id,
          tags: ['collaboration', 'phase', 'consensus'],
          encryptionRequired: false,
          persistenceRequired: true
        }
      };

      await this.communicationManager.sendMessage(message);
      return await this.waitForPhaseResponse(message.metadata.correlationId!);
    });

    return await Promise.all(promises);
  }

  private async reachConsensus(
    opinions: AgentResult[],
    phase: CollaborationPhase
  ): Promise<AgentResult> {
    // Analyze opinions for consensus
    const analysis = await this.analyzeOpinions(opinions);
    
    // Determine consensus result
    if (analysis.consensusReached) {
      return {
        success: true,
        content: `Consensus reached: ${analysis.consensusResult}`,
        consensus: analysis.consensusResult,
        confidence: analysis.confidence
      };
    } else {
      // No consensus - may need additional discussion
      return {
        success: false,
        content: `No consensus reached. Disagreement: ${analysis.disagreementReason}`,
        consensus: null,
        confidence: 0,
        requiresFurtherDiscussion: true
      };
    }
  }

  private async analyzeOpinions(opinions: AgentResult[]): Promise<ConsensusAnalysis> {
    // Extract opinions from results
    const opinionTexts = opinions.map(result => result.content);
    
    // Use AI to analyze consensus
    const analysisPrompt = `
Analyze the following opinions for consensus:

${opinionTexts.map((opinion, index) => `Opinion ${index + 1}: ${opinion}`).join('\n')}

Provide:
1. Whether consensus was reached (true/false)
2. The consensus result if reached
3. Confidence level (0-1)
4. Reason for disagreement if no consensus
`;

    const analysisResult = await this.analyzeConsensus(analysisPrompt);
    
    return {
      consensusReached: analysisResult.consensusReached,
      consensusResult: analysisResult.consensusResult,
      confidence: analysisResult.confidence,
      disagreementReason: analysisResult.disagreementReason
    };
  }

  private async waitForPhaseResponse(correlationId: string): Promise<AgentResult> {
    return new Promise((resolve, reject) => {
      const timeout = setTimeout(() => {
        reject(new Error(`Phase response timeout for ${correlationId}`));
      }, this.config.phaseTimeout);

      const handler = (message: AgentMessage) => {
        if (message.metadata.correlationId === correlationId) {
          clearTimeout(timeout);
          this.communicationManager.off('message:received', handler);
          resolve(message.content.data as AgentResult);
        }
      };

      this.communicationManager.on('message:received', handler);
    });
  }

  async completeCollaboration(collaboration: Collaboration): Promise<void> {
    collaboration.status = 'completed';
    collaboration.completedAt = new Date();

    // Send completion messages
    await this.sendCollaborationCompletionMessages(collaboration);

    // Store in history
    const history = this.collaborationHistory.get(collaboration.initiator) || [];
    history.push({
      collaboration,
      completedAt: new Date()
    });
    this.collaborationHistory.set(collaboration.initiator, history);

    // Cleanup
    this.collaborations.delete(collaboration.id);
  }

  private async sendCollaborationCompletionMessages(collaboration: Collaboration): Promise<void> {
    const message: AgentMessage = {
      id: generateMessageId(),
      type: AgentMessageType.TASK_COMPLETION,
      senderId: collaboration.initiator,
      timestamp: new Date(),
      priority: MessagePriority.NORMAL,
      content: {
        subject: `Collaboration completed: ${collaboration.task.description}`,
        body: `Collaboration ${collaboration.id} has completed successfully.`,
        data: {
          collaborationId: collaboration.id,
          results: Array.from(collaboration.results.values()),
          duration: collaboration.completedAt!.getTime() - collaboration.startedAt!.getTime()
        }
      },
      metadata: {
        requiresResponse: false,
        correlationId: collaboration.id,
        conversationId: collaboration.id,
        tags: ['collaboration', 'completion'],
        encryptionRequired: false,
        persistenceRequired: true
      }
    };

    // Send to all participants
    for (const participant of collaboration.participants) {
      const participantMessage = { ...message, recipientId: participant };
      await this.communicationManager.sendMessage(participantMessage);
    }
  }

  getCollaboration(collaborationId: string): Collaboration | undefined {
    return this.collaborations.get(collaborationId);
  }

  getActiveCollaborations(): Collaboration[] {
    return Array.from(this.collaborations.values()).filter(c => c.status === 'active');
  }

  getCollaborationHistory(agentId: string): CollaborationHistory {
    return this.collaborationHistory.get(agentId) || [];
  }
}
```

## Research Implications

### 1. Communication Architecture
- **Message Protocol**: Structured message types and metadata
- **Channel Management**: Multiple communication channels for different purposes
- **Routing System**: Intelligent message routing based on type and recipient
- **Persistence Layer**: Message history and conversation tracking

### 2. Team Collaboration
- **Team Channels**: Specialized communication for team-based agents
- **Subscription Management**: Flexible message filtering and subscriptions
- **Broadcast Patterns**: Efficient team-wide message distribution
- **Member Management**: Dynamic team member addition and removal

### 3. Collaboration Patterns
- **Sequential Execution**: Ordered agent participation
- **Parallel Execution**: Concurrent agent participation
- **Consensus Building**: Agreement-based decision making
- **Hierarchical Coordination**: Multi-level collaboration structures

---

**File Reference**: `restored-src/src/communication/`, `restored-src/src/team/`  
**Analysis Confidence**: High (direct source observation)  
**Related Components**: `services/agent/`, `services/coordinator/`, `utils/messaging/`

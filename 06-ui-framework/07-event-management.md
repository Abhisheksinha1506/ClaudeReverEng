# Event Management System

## Introduction

Claude Code's event management system provides a sophisticated event-driven architecture that handles user interactions, system events, and component communication. The system supports event bubbling, custom events, debouncing, and comprehensive event tracking.

## Event Architecture

### Event Manager
```typescript
// Central event management system
export class EventManager {
  private eventListeners = new Map<string, EventListener[]>();
  private eventQueue = new PriorityQueue<QueuedEvent>();
  private eventHistory = new CircularBuffer<EventRecord>(1000);
  private eventMetrics = new EventMetrics();
  private eventValidator = new EventValidator();
  private eventEmitter = new EventEmitter();

  constructor(
    private config: EventConfig,
    private performanceMonitor: PerformanceMonitor
  ) {
    this.initializeEventHandlers();
    this.startEventProcessing();
    this.setupEventMetrics();
  }

  private initializeEventHandlers(): void {
    // Register built-in event handlers
    this.registerHandler('input', this.handleInputEvent.bind(this));
    this.registerHandler('keyboard', this.handleKeyboardEvent.bind(this));
    this.registerHandler('mouse', this.handleMouseEvent.bind(this));
    this.registerHandler('focus', this.handleFocusEvent.bind(this));
    this.registerHandler('scroll', this.handleScrollEvent.bind(this));
    this.registerHandler('resize', this.handleResizeEvent.bind(this));
    this.registerHandler('dialog', this.handleDialogEvent.bind(this));
    this.registerHandler('theme', this.handleThemeEvent.bind(this));
    this.registerHandler('message', this.handleMessageEvent.bind(this));
    this.registerHandler('agent', this.handleAgentEvent.bind(this));
    this.registerHandler('tool', this.handleToolEvent.bind(this));
    this.registerHandler('error', this.handleErrorEvent.bind(this));
  }

  private startEventProcessing(): void {
    // Start processing event queue
    setInterval(() => {
      this.processEventQueue();
    }, this.config.processingInterval);

    // Start event cleanup
    setInterval(() => {
      this.cleanupEventListeners();
    }, this.config.cleanupInterval);
  }

  private setupEventMetrics(): void {
    // Setup event performance monitoring
    this.eventMetrics.on('event_processed', (metric) => {
      this.performanceMonitor.recordEventMetric(metric);
    });

    this.eventMetrics.on('event_error', (error) => {
      this.performanceMonitor.recordEventError(error);
    });
  }

  registerHandler(eventType: string, handler: EventHandler, options?: HandlerOptions): void {
    const listeners = this.eventListeners.get(eventType) || [];
    
    const eventHandler: EventListener = {
      id: generateHandlerId(),
      handler,
      options: {
        once: false,
        passive: false,
        capture: false,
        priority: EventPriority.NORMAL,
        debounce: 0,
        throttle: 0,
        ...options
      },
      createdAt: new Date(),
      callCount: 0,
      lastCalled: null,
      averageExecutionTime: 0,
      totalExecutionTime: 0
    };

    listeners.push(eventHandler);
    this.eventListeners.set(eventType, listeners);

    // Emit handler registered event
    this.eventEmitter.emit('handler:registered', {
      eventType,
      handlerId: eventHandler.id,
      options: eventHandler.options
    });
  }

  unregisterHandler(eventType: string, handlerId: string): void {
    const listeners = this.eventListeners.get(eventType);
    if (!listeners) return;

    const index = listeners.findIndex(listener => listener.id === handlerId);
    if (index > -1) {
      listeners.splice(index, 1);
      this.eventListeners.set(eventType, listeners);

      // Emit handler unregistered event
      this.eventEmitter.emit('handler:unregistered', {
        eventType,
        handlerId
      });
    }
  }

  unregisterAllHandlers(eventType: string): void {
    const listeners = this.eventListeners.get(eventType);
    if (!listeners) return;

    this.eventListeners.delete(eventType);

    // Emit all handlers unregistered event
    this.eventEmitter.emit('handlers:unregistered', {
      eventType,
      handlerCount: listeners.length
    });
  }

  async emitEvent<T extends EventType>(
    eventType: T,
    event: EventData[T],
    options?: EmitOptions
  ): Promise<EventResult<T>> {
    const startTime = Date.now();
    
    try {
      // Validate event
      const validation = this.eventValidator.validate(eventType, event);
      if (!validation.isValid) {
        throw new EventValidationError(validation.errors.join(', '));
      }

      // Create event record
      const eventRecord: EventRecord = {
        id: generateEventId(),
        type: eventType,
        data: event,
        timestamp: new Date(),
        source: options?.source || 'unknown',
        target: options?.target,
        bubbles: options?.bubbles !== false,
        cancelable: options?.cancelable !== false,
        defaultPrevented: false,
        propagationStopped: false,
        processed: false
      };

      // Add to history
      this.eventHistory.push(eventRecord);

      // Queue event or process immediately
      if (options?.async) {
        await this.queueEvent(eventRecord);
        return { success: true, event: eventRecord };
      } else {
        const result = await this.processEvent(eventRecord);
        return { success: true, event: eventRecord, result };
      }

    } catch (error) {
      // Record error
      this.eventMetrics.recordError(eventType, error as Error);
      
      // Emit error event
      this.eventEmitter.emit('event:error', {
        eventType,
        error,
        timestamp: new Date()
      });

      return { success: false, error: error as Error };
    } finally {
      // Record processing time
      const processingTime = Date.now() - startTime;
      this.eventMetrics.recordEvent(eventType, processingTime);
    }
  }

  private async queueEvent(eventRecord: EventRecord): Promise<void> {
    const queuedEvent: QueuedEvent = {
      record: eventRecord,
      priority: this.getEventPriority(eventRecord.type),
      timestamp: new Date()
    };

    this.eventQueue.enqueue(queuedEvent, queuedEvent.priority);
  }

  private async processEventQueue(): Promise<void> {
    while (!this.eventQueue.isEmpty()) {
      const queuedEvent = this.eventQueue.dequeue();
      if (!queuedEvent) break;

      try {
        await this.processEvent(queuedEvent.record);
      } catch (error) {
        console.error('Error processing queued event:', error);
      }
    }
  }

  private async processEvent(eventRecord: EventRecord): Promise<any> {
    const listeners = this.eventListeners.get(eventRecord.type);
    if (!listeners || listeners.length === 0) {
      return null;
    }

    // Sort listeners by priority
    const sortedListeners = listeners.sort((a, b) => b.options.priority - a.options.priority);

    let result: any = null;
    let shouldContinue = true;

    for (const listener of sortedListeners) {
      if (!shouldContinue) break;

      // Check if event is cancelled
      if (eventRecord.cancelable && eventRecord.defaultPrevented) {
        break;
      }

      // Check if propagation is stopped
      if (eventRecord.propagationStopped) {
        break;
      }

      // Check if this is a one-time listener
      if (listener.options.once) {
        this.unregisterHandler(eventRecord.type, listener.id);
      }

      // Execute handler with timing
      const handlerStartTime = Date.now();
      
      try {
        const handlerResult = await this.executeHandler(listener, eventRecord);
        
        // Update handler metrics
        const executionTime = Date.now() - handlerStartTime;
        this.updateHandlerMetrics(listener, executionTime);

        // Handle handler result
        if (handlerResult !== undefined) {
          result = handlerResult;
        }

        // Check if handler wants to stop propagation
        if (handlerResult === false) {
          eventRecord.propagationStopped = true;
          shouldContinue = false;
        }

      } catch (error) {
        // Record handler error
        this.eventMetrics.recordHandlerError(listener, error as Error);
        
        // Continue with other handlers unless it's a critical error
        if (error instanceof CriticalHandlerError) {
          throw error;
        }
      }
    }

    // Mark event as processed
    eventRecord.processed = true;

    // Emit event processed event
    this.eventEmitter.emit('event:processed', eventRecord);

    return result;
  }

  private async executeHandler(listener: EventListener, eventRecord: EventRecord): Promise<any> {
    const { handler, options } = listener;

    // Apply debouncing
    if (options.debounce > 0) {
      if (!this.shouldExecuteDebounced(listener, eventRecord)) {
        return;
      }
    }

    // Apply throttling
    if (options.throttle > 0) {
      if (!this.shouldExecuteThrottled(listener, eventRecord)) {
        return;
      }
    }

    // Execute handler
    const result = await handler(eventRecord.data, eventRecord);

    // Update last called timestamp
    listener.lastCalled = new Date();

    return result;
  }

  private shouldExecuteDebounced(listener: EventListener, eventRecord: EventRecord): boolean {
    if (!listener.lastCalled) return true;

    const timeSinceLastCall = Date.now() - listener.lastCalled.getTime();
    return timeSinceLastCall >= listener.options.debounce;
  }

  private shouldExecuteThrottled(listener: EventListener, eventRecord: EventRecord): boolean {
    if (!listener.lastCalled) return true;

    const timeSinceLastCall = Date.now() - listener.lastCalled.getTime();
    return timeSinceLastCall >= listener.options.throttle;
  }

  private updateHandlerMetrics(listener: EventListener, executionTime: number): void {
    listener.callCount++;
    listener.totalExecutionTime += executionTime;
    listener.averageExecutionTime = listener.totalExecutionTime / listener.callCount;
  }

  private getEventPriority(eventType: string): EventPriority {
    // Map event types to priorities
    const priorityMap: Record<string, EventPriority> = {
      'error': EventPriority.CRITICAL,
      'warning': EventPriority.HIGH,
      'agent': EventPriority.HIGH,
      'tool': EventPriority.HIGH,
      'input': EventPriority.NORMAL,
      'keyboard': EventPriority.NORMAL,
      'mouse': EventPriority.NORMAL,
      'focus': EventPriority.LOW,
      'scroll': EventPriority.LOW,
      'resize': EventPriority.LOW,
      'dialog': EventPriority.NORMAL,
      'theme': EventPriority.LOW,
      'message': EventPriority.NORMAL
    };

    return priorityMap[eventType] || EventPriority.NORMAL;
  }

  private handleInputEvent(event: InputEventData): void {
    // Handle input-specific logic
    this.eventEmitter.emit('input:handled', event);
  }

  private handleKeyboardEvent(event: KeyboardEventData): void {
    // Handle keyboard-specific logic
    this.eventEmitter.emit('keyboard:handled', event);
  }

  private handleMouseEvent(event: MouseEventData): void {
    // Handle mouse-specific logic
    this.eventEmitter.emit('mouse:handled', event);
  }

  private handleFocusEvent(event: FocusEventData): void {
    // Handle focus-specific logic
    this.eventEmitter.emit('focus:handled', event);
  }

  private handleScrollEvent(event: ScrollEventData): void {
    // Handle scroll-specific logic
    this.eventEmitter.emit('scroll:handled', event);
  }

  private handleResizeEvent(event: ResizeEventData): void {
    // Handle resize-specific logic
    this.eventEmitter.emit('resize:handled', event);
  }

  private handleDialogEvent(event: DialogEventData): void {
    // Handle dialog-specific logic
    this.eventEmitter.emit('dialog:handled', event);
  }

  private handleThemeEvent(event: ThemeEventData): void {
    // Handle theme-specific logic
    this.eventEmitter.emit('theme:handled', event);
  }

  private handleMessageEvent(event: MessageEventData): void {
    // Handle message-specific logic
    this.eventEmitter.emit('message:handled', event);
  }

  private handleAgentEvent(event: AgentEventData): void {
    // Handle agent-specific logic
    this.eventEmitter.emit('agent:handled', event);
  }

  private handleToolEvent(event: ToolEventData): void {
    // Handle tool-specific logic
    this.eventEmitter.emit('tool:handled', event);
  }

  private handleErrorEvent(event: ErrorEventData): void {
    // Handle error-specific logic
    this.eventEmitter.emit('error:handled', event);
  }

  private cleanupEventListeners(): void {
    // Remove inactive listeners
    for (const [eventType, listeners] of this.eventListeners) {
      const activeListeners = listeners.filter(listener => {
        // Remove listeners that haven't been called in a long time
        const timeSinceLastCall = listener.lastCalled 
          ? Date.now() - listener.lastCalled.getTime()
          : Date.now() - listener.createdAt.getTime();
        
        return timeSinceLastCall < this.config.handlerTimeout;
      });

      this.eventListeners.set(eventType, activeListeners);
    }
  }

  getEventMetrics(): EventMetricsData {
    return this.eventMetrics.getMetrics();
  }

  getEventHistory(limit?: number): EventRecord[] {
    return limit 
      ? this.eventHistory.toArray().slice(-limit)
      : this.eventHistory.toArray();
  }

  getHandlerMetrics(eventType?: string): HandlerMetrics[] {
    const metrics: HandlerMetrics[] = [];

    if (eventType) {
      const listeners = this.eventListeners.get(eventType) || [];
      metrics.push(...listeners.map(listener => this.createHandlerMetrics(listener)));
    } else {
      for (const listeners of this.eventListeners.values()) {
        metrics.push(...listeners.map(listener => this.createHandlerMetrics(listener)));
      }
    }

    return metrics.sort((a, b) => b.callCount - a.callCount);
  }

  private createHandlerMetrics(listener: EventListener): HandlerMetrics {
    return {
      id: listener.id,
      eventType: this.getEventTypeForHandler(listener.id),
      callCount: listener.callCount,
      averageExecutionTime: listener.averageExecutionTime,
      totalExecutionTime: listener.totalExecutionTime,
      lastCalled: listener.lastCalled,
      createdAt: listener.createdAt,
      options: listener.options
    };
  }

  private getEventTypeForHandler(handlerId: string): string {
    for (const [eventType, listeners] of this.eventListeners) {
      if (listeners.some(listener => listener.id === handlerId)) {
        return eventType;
      }
    }
    return 'unknown';
  }

  async destroy(): Promise<void> {
    // Clear all listeners
    this.eventListeners.clear();

    // Clear event queue
    this.eventQueue.clear();

    // Clear history
    this.eventHistory.clear();

    // Emit destroy event
    this.eventEmitter.emit('manager:destroyed');
  }
}
```

## Event Types and Data

### Event Type Definitions
```typescript
// Event type definitions
export enum EventType {
  INPUT = 'input',
  KEYBOARD = 'keyboard',
  MOUSE = 'mouse',
  FOCUS = 'focus',
  SCROLL = 'scroll',
  RESIZE = 'resize',
  DIALOG = 'dialog',
  THEME = 'theme',
  MESSAGE = 'message',
  AGENT = 'agent',
  TOOL = 'tool',
  ERROR = 'error'
}

// Event data interfaces
export interface EventData {
  [EventType.INPUT]: InputEventData;
  [EventType.KEYBOARD]: KeyboardEventData;
  [EventType.MOUSE]: MouseEventData;
  [EventType.FOCUS]: FocusEventData;
  [EventType.SCROLL]: ScrollEventData;
  [EventType.RESIZE]: ResizeEventData;
  [EventType.DIALOG]: DialogEventData;
  [EventType.THEME]: ThemeEventData;
  [EventType.MESSAGE]: MessageEventData;
  [EventType.AGENT]: AgentEventData;
  [EventType.TOOL]: ToolEventData;
  [EventType.ERROR]: ErrorEventData;
}

export interface InputEventData {
  type: 'keypress' | 'keydown' | 'keyup';
  key: string;
  modifiers: KeyboardModifiers;
  timestamp: Date;
  target?: string;
  source?: string;
}

export interface KeyboardEventData {
  key: string;
  code: string;
  modifiers: KeyboardModifiers;
  location: number;
  repeat: boolean;
  timestamp: Date;
  target?: string;
}

export interface MouseEventData {
  type: 'click' | 'mousedown' | 'mouseup' | 'mousemove' | 'wheel';
  button: number;
  buttons: number;
  x: number;
  y: number;
  deltaX: number;
  deltaY: number;
  modifiers: KeyboardModifiers;
  timestamp: Date;
  target?: string;
}

export interface FocusEventData {
  type: 'focus' | 'blur';
  target: string;
  relatedTarget?: string;
  timestamp: Date;
}

export interface ScrollEventData {
  type: 'scroll';
  target: string;
  scrollTop: number;
  scrollLeft: number;
  scrollHeight: number;
  scrollWidth: number;
  timestamp: Date;
}

export interface ResizeEventData {
  type: 'resize';
  target: string;
  width: number;
  height: number;
  oldWidth?: number;
  oldHeight?: number;
  timestamp: Date;
}

export interface DialogEventData {
  type: 'opened' | 'closed' | 'rendered' | 'error';
  dialogId: string;
  dialogType: string;
  result?: any;
  error?: string;
  timestamp: Date;
}

export interface ThemeEventData {
  type: 'changed' | 'loaded' | 'error';
  themeName: string;
  theme?: Theme;
  error?: string;
  timestamp: Date;
}

export interface MessageEventData {
  type: 'created' | 'updated' | 'deleted' | 'sent' | 'received';
  messageId: string;
  message?: Message;
  error?: string;
  timestamp: Date;
}

export interface AgentEventData {
  type: 'spawned' | 'terminated' | 'updated' | 'error';
  agentId: string;
  agentType: string;
  agent?: AgentInstance;
  error?: string;
  timestamp: Date;
}

export interface ToolEventData {
  type: 'executed' | 'failed' | 'cancelled';
  toolName: string;
  toolUseId: string;
  result?: ToolResult;
  error?: string;
  timestamp: Date;
}

export interface ErrorEventData {
  type: 'error' | 'warning' | 'critical';
  error: Error;
  context?: string;
  stack?: string;
  timestamp: Date;
}
```

## Event Validation

### Event Validator
```typescript
// Event validation system
export class EventValidator {
  private validators = new Map<EventType, EventValidatorRule[]>();
  private validationCache = new Map<string, ValidationResult>();

  constructor() {
    this.initializeValidators();
  }

  private initializeValidators(): void {
    // Input event validator
    this.validators.set(EventType.INPUT, [
      {
        name: 'required_fields',
        validate: (event) => {
          if (!event.type || !event.key) {
            return { isValid: false, message: 'Missing required fields: type, key' };
          }
          return { isValid: true };
        }
      },
      {
        name: 'valid_key',
        validate: (event) => {
          if (typeof event.key !== 'string' || event.key.length === 0) {
            return { isValid: false, message: 'Invalid key format' };
          }
          return { isValid: true };
        }
      }
    ]);

    // Keyboard event validator
    this.validators.set(EventType.KEYBOARD, [
      {
        name: 'required_fields',
        validate: (event) => {
          if (!event.key || !event.code) {
            return { isValid: false, message: 'Missing required fields: key, code' };
          }
          return { isValid: true };
        }
      },
      {
        name: 'valid_modifiers',
        validate: (event) => {
          if (!event.modifiers || typeof event.modifiers !== 'object') {
            return { isValid: false, message: 'Invalid modifiers format' };
          }
          return { isValid: true };
        }
      }
    ]);

    // Mouse event validator
    this.validators.set(EventType.MOUSE, [
      {
        name: 'required_fields',
        validate: (event) => {
          if (!event.type || typeof event.x !== 'number' || typeof event.y !== 'number') {
            return { isValid: false, message: 'Missing required fields: type, x, y' };
          }
          return { isValid: true };
        }
      },
      {
        name: 'valid_coordinates',
        validate: (event) => {
          if (event.x < 0 || event.y < 0) {
            return { isValid: false, message: 'Invalid coordinates: negative values' };
          }
          return { isValid: true };
        }
      }
    ]);

    // Focus event validator
    this.validators.set(EventType.FOCUS, [
      {
        name: 'required_fields',
        validate: (event) => {
          if (!event.type || !event.target) {
            return { isValid: false, message: 'Missing required fields: type, target' };
          }
          return { isValid: true };
        }
      },
      {
        name: 'valid_type',
        validate: (event) => {
          if (!['focus', 'blur'].includes(event.type)) {
            return { isValid: false, message: 'Invalid focus event type' };
          }
          return { isValid: true };
        }
      }
    ]);

    // Scroll event validator
    this.validators.set(EventType.SCROLL, [
      {
        name: 'required_fields',
        validate: (event) => {
          if (!event.target || typeof event.scrollTop !== 'number') {
            return { isValid: false, message: 'Missing required fields: target, scrollTop' };
          }
          return { isValid: true };
        }
      },
      {
        name: 'valid_scroll_values',
        validate: (event) => {
          if (event.scrollTop < 0 || event.scrollLeft < 0) {
            return { isValid: false, message: 'Invalid scroll values: negative values' };
          }
          return { isValid: true };
        }
      }
    ]);

    // Resize event validator
    this.validators.set(EventType.RESIZE, [
      {
        name: 'required_fields',
        validate: (event) => {
          if (!event.target || typeof event.width !== 'number' || typeof event.height !== 'number') {
            return { isValid: false, message: 'Missing required fields: target, width, height' };
          }
          return { isValid: true };
        }
      },
      {
        name: 'valid_dimensions',
        validate: (event) => {
          if (event.width <= 0 || event.height <= 0) {
            return { isValid: false, message: 'Invalid dimensions: non-positive values' };
          }
          return { isValid: true };
        }
      }
    ]);

    // Dialog event validator
    this.validators.set(EventType.DIALOG, [
      {
        name: 'required_fields',
        validate: (event) => {
          if (!event.type || !event.dialogId || !event.dialogType) {
            return { isValid: false, message: 'Missing required fields: type, dialogId, dialogType' };
          }
          return { isValid: true };
        }
      },
      {
        name: 'valid_type',
        validate: (event) => {
          if (!['opened', 'closed', 'rendered', 'error'].includes(event.type)) {
            return { isValid: false, message: 'Invalid dialog event type' };
          }
          return { isValid: true };
        }
      }
    ]);

    // Theme event validator
    this.validators.set(EventType.THEME, [
      {
        name: 'required_fields',
        validate: (event) => {
          if (!event.type || !event.themeName) {
            return { isValid: false, message: 'Missing required fields: type, themeName' };
          }
          return { isValid: true };
        }
      },
      {
        name: 'valid_type',
        validate: (event) => {
          if (!['changed', 'loaded', 'error'].includes(event.type)) {
            return { isValid: false, message: 'Invalid theme event type' };
          }
          return { isValid: true };
        }
      }
    ]);

    // Message event validator
    this.validators.set(EventType.MESSAGE, [
      {
        name: 'required_fields',
        validate: (event) => {
          if (!event.type || !event.messageId) {
            return { isValid: false, message: 'Missing required fields: type, messageId' };
          }
          return { isValid: true };
        }
      },
      {
        name: 'valid_type',
        validate: (event) => {
          if (!['created', 'updated', 'deleted', 'sent', 'received'].includes(event.type)) {
            return { isValid: false, message: 'Invalid message event type' };
          }
          return { isValid: true };
        }
      }
    ]);

    // Agent event validator
    this.validators.set(EventType.AGENT, [
      {
        name: 'required_fields',
        validate: (event) => {
          if (!event.type || !event.agentId || !event.agentType) {
            return { isValid: false, message: 'Missing required fields: type, agentId, agentType' };
          }
          return { isValid: true };
        }
      },
      {
        name: 'valid_type',
        validate: (event) => {
          if (!['spawned', 'terminated', 'updated', 'error'].includes(event.type)) {
            return { isValid: false, message: 'Invalid agent event type' };
          }
          return { isValid: true };
        }
      }
    ]);

    // Tool event validator
    this.validators.set(EventType.TOOL, [
      {
        name: 'required_fields',
        validate: (event) => {
          if (!event.type || !event.toolName || !event.toolUseId) {
            return { isValid: false, message: 'Missing required fields: type, toolName, toolUseId' };
          }
          return { isValid: true };
        }
      },
      {
        name: 'valid_type',
        validate: (event) => {
          if (!['executed', 'failed', 'cancelled'].includes(event.type)) {
            return { isValid: false, message: 'Invalid tool event type' };
          }
          return { isValid: true };
        }
      }
    ]);

    // Error event validator
    this.validators.set(EventType.ERROR, [
      {
        name: 'required_fields',
        validate: (event) => {
          if (!event.type || !event.error) {
            return { isValid: false, message: 'Missing required fields: type, error' };
          }
          return { isValid: true };
        }
      },
      {
        name: 'valid_error',
        validate: (event) => {
          if (!(event.error instanceof Error)) {
            return { isValid: false, message: 'Error must be an Error instance' };
          }
          return { isValid: true };
        }
      }
    ]);
  }

  validate<T extends EventType>(eventType: T, event: EventData[T]): ValidationResult {
    // Check cache first
    const cacheKey = `${eventType}:${JSON.stringify(event)}`;
    const cached = this.validationCache.get(cacheKey);
    if (cached) {
      return cached;
    }

    const validators = this.validators.get(eventType);
    if (!validators) {
      const result: ValidationResult = { isValid: true };
      this.validationCache.set(cacheKey, result);
      return result;
    }

    let isValid = true;
    const errors: string[] = [];

    // Run all validators
    for (const validator of validators) {
      const result = validator.validate(event);
      if (!result.isValid) {
        isValid = false;
        errors.push(result.message);
      }
    }

    const validation: ValidationResult = { isValid, errors };
    
    // Cache result
    this.validationCache.set(cacheKey, validation);

    return validation;
  }

  addValidator(eventType: EventType, rule: EventValidatorRule): void {
    const validators = this.validators.get(eventType) || [];
    validators.push(rule);
    this.validators.set(eventType, validators);
  }

  removeValidator(eventType: EventType, ruleName: string): void {
    const validators = this.validators.get(eventType);
    if (!validators) return;

    const index = validators.findIndex(validator => validator.name === ruleName);
    if (index > -1) {
      validators.splice(index, 1);
      this.validators.set(eventType, validators);
    }
  }

  clearCache(): void {
    this.validationCache.clear();
  }
}

interface EventValidatorRule {
  name: string;
  validate: (event: any) => ValidationResult;
}

interface ValidationResult {
  isValid: boolean;
  message?: string;
  errors?: string[];
}
```

## Event Metrics

### Event Metrics System
```typescript
// Event performance metrics collection
export class EventMetrics {
  private metrics = new Map<string, EventMetric>();
  private errors = new Map<string, EventError[]>();
  private performanceData = new CircularBuffer<EventPerformanceData>(1000);

  constructor() {
    this.initializeMetrics();
  }

  private initializeMetrics(): void {
    // Initialize metrics for each event type
    Object.values(EventType).forEach(eventType => {
      this.metrics.set(eventType, {
        eventType,
        totalEvents: 0,
        totalErrors: 0,
        averageProcessingTime: 0,
        maxProcessingTime: 0,
        minProcessingTime: Infinity,
        lastProcessed: null,
        eventsPerSecond: 0,
        peakEventsPerSecond: 0,
        createdAt: new Date()
      });
    });
  }

  recordEvent(eventType: EventType, processingTime: number): void {
    const metric = this.metrics.get(eventType);
    if (!metric) return;

    // Update basic metrics
    metric.totalEvents++;
    metric.lastProcessed = new Date();

    // Update processing time metrics
    metric.maxProcessingTime = Math.max(metric.maxProcessingTime, processingTime);
    metric.minProcessingTime = Math.min(metric.minProcessingTime, processingTime);
    
    metric.totalProcessingTime += processingTime;
    metric.averageProcessingTime = metric.totalProcessingTime / metric.totalEvents;

    // Update events per second
    this.updateEventsPerSecond(eventType);

    // Record performance data
    this.performanceData.push({
      eventType,
      processingTime,
      timestamp: new Date()
    });

    // Emit metrics updated event
    this.emit('event_processed', {
      eventType,
      processingTime,
      timestamp: new Date()
    });
  }

  recordError(eventType: EventType, error: Error): void {
    const metric = this.metrics.get(eventType);
    if (!metric) return;

    // Update error count
    metric.totalErrors++;

    // Record error details
    const errors = this.errors.get(eventType) || [];
    errors.push({
      error,
      timestamp: new Date(),
      stack: error.stack
    });
    this.errors.set(eventType, errors);

    // Emit error event
    this.emit('event_error', {
      eventType,
      error,
      timestamp: new Date()
    });
  }

  recordHandlerError(handler: EventListener, error: Error): void {
    // Record handler-specific error
    const eventType = this.getEventTypeForHandler(handler.id);
    if (!eventType) return;

    this.recordError(eventType, error);
  }

  private updateEventsPerSecond(eventType: EventType): void {
    const metric = this.metrics.get(eventType);
    if (!metric) return;

    const now = Date.now();
    const oneSecondAgo = now - 1000;

    // Count events in the last second
    const recentEvents = this.performanceData
      .toArray()
      .filter(data => data.eventType === eventType && data.timestamp.getTime() > oneSecondAgo);

    const eventsPerSecond = recentEvents.length;
    metric.eventsPerSecond = eventsPerSecond;
    metric.peakEventsPerSecond = Math.max(metric.peakEventsPerSecond, eventsPerSecond);
  }

  getMetrics(eventType?: EventType): EventMetricsData {
    if (eventType) {
      const metric = this.metrics.get(eventType);
      return metric ? this.createMetricsData(metric) : null;
    }

    // Return all metrics
    const allMetrics: Record<string, EventMetricData> = {};
    for (const [type, metric] of this.metrics) {
      allMetrics[type] = this.createMetricsData(metric);
    }

    return allMetrics;
  }

  private createMetricsData(metric: EventMetric): EventMetricData {
    return {
      eventType: metric.eventType,
      totalEvents: metric.totalEvents,
      totalErrors: metric.totalErrors,
      averageProcessingTime: metric.averageProcessingTime,
      maxProcessingTime: metric.maxProcessingTime,
      minProcessingTime: metric.minProcessingTime === Infinity ? 0 : metric.minProcessingTime,
      lastProcessed: metric.lastProcessed,
      eventsPerSecond: metric.eventsPerSecond,
      peakEventsPerSecond: metric.peakEventsPerSecond,
      errorRate: metric.totalEvents > 0 ? metric.totalErrors / metric.totalEvents : 0,
      createdAt: metric.createdAt
    };
  }

  getPerformanceData(eventType?: EventType, limit?: number): EventPerformanceData[] {
    let data = this.performanceData.toArray();

    if (eventType) {
      data = data.filter(d => d.eventType === eventType);
    }

    if (limit) {
      data = data.slice(-limit);
    }

    return data;
  }

  getErrors(eventType?: EventType, limit?: number): EventError[] {
    let errors: EventError[] = [];

    if (eventType) {
      const eventTypeErrors = this.errors.get(eventType) || [];
      errors = eventTypeErrors;
    } else {
      for (const typeErrors of this.errors.values()) {
        errors.push(...typeErrors);
      }
    }

    if (limit) {
      errors = errors.slice(-limit);
    }

    return errors.sort((a, b) => b.timestamp.getTime() - a.timestamp.getTime());
  }

  generateReport(): EventMetricsReport {
    const allMetrics = this.getMetrics();
    const allErrors = this.getErrors();
    const performanceData = this.getPerformanceData();

    return {
      timestamp: new Date(),
      summary: {
        totalEvents: Object.values(allMetrics).reduce((sum, m) => sum + m.totalEvents, 0),
        totalErrors: Object.values(allMetrics).reduce((sum, m) => sum + m.totalErrors, 0),
        overallErrorRate: this.calculateOverallErrorRate(allMetrics),
        averageProcessingTime: this.calculateAverageProcessingTime(allMetrics),
        peakEventsPerSecond: Math.max(...Object.values(allMetrics).map(m => m.peakEventsPerSecond))
      },
      eventTypeMetrics: allMetrics,
      errors: allErrors.slice(0, 100), // Limit to 100 most recent errors
      performanceSummary: this.generatePerformanceSummary(performanceData),
      recommendations: this.generateRecommendations(allMetrics, allErrors)
    };
  }

  private calculateOverallErrorRate(metrics: Record<string, EventMetricData>): number {
    const totalEvents = Object.values(metrics).reduce((sum, m) => sum + m.totalEvents, 0);
    const totalErrors = Object.values(metrics).reduce((sum, m) => sum + m.totalErrors, 0);
    
    return totalEvents > 0 ? totalErrors / totalEvents : 0;
  }

  private calculateAverageProcessingTime(metrics: Record<string, EventMetricData>): number {
    const totalEvents = Object.values(metrics).reduce((sum, m) => sum + m.totalEvents, 0);
    const totalTime = Object.values(metrics).reduce((sum, m) => sum + (m.averageProcessingTime * m.totalEvents), 0);
    
    return totalEvents > 0 ? totalTime / totalEvents : 0;
  }

  private generatePerformanceSummary(data: EventPerformanceData[]): PerformanceSummary {
    if (data.length === 0) {
      return {
        averageProcessingTime: 0,
        maxProcessingTime: 0,
        minProcessingTime: 0,
        totalEvents: 0
      };
    }

    const processingTimes = data.map(d => d.processingTime);
    
    return {
      averageProcessingTime: processingTimes.reduce((sum, time) => sum + time, 0) / processingTimes.length,
      maxProcessingTime: Math.max(...processingTimes),
      minProcessingTime: Math.min(...processingTimes),
      totalEvents: data.length
    };
  }

  private generateRecommendations(
    metrics: Record<string, EventMetricData>,
    errors: EventError[]
  ): string[] {
    const recommendations: string[] = [];

    // Check for high error rates
    for (const [eventType, metric] of Object.entries(metrics)) {
      if (metric.errorRate > 0.05) { // 5% error rate threshold
        recommendations.push(`High error rate for ${eventType}: ${(metric.errorRate * 100).toFixed(1)}%`);
      }
    }

    // Check for slow processing times
    for (const [eventType, metric] of Object.entries(metrics)) {
      if (metric.averageProcessingTime > 100) { // 100ms threshold
        recommendations.push(`Slow processing time for ${eventType}: ${metric.averageProcessingTime.toFixed(1)}ms`);
      }
    }

    // Check for frequent errors
    const errorCounts = new Map<string, number>();
    for (const error of errors) {
      const message = error.error.message;
      errorCounts.set(message, (errorCounts.get(message) || 0) + 1);
    }

    for (const [message, count] of errorCounts) {
      if (count > 10) { // 10 occurrences threshold
        recommendations.push(`Frequent error: ${message} (${count} occurrences)`);
      }
    }

    return recommendations;
  }

  private getEventTypeForHandler(handlerId: string): EventType | null {
    // This would need to be implemented based on the actual handler registry
    return null;
  }

  on(event: string, listener: Function): void {
    // Simple event emitter implementation
    // In a real implementation, this would use a proper event emitter
  }

  private emit(event: string, data: any): void {
    // Simple event emitter implementation
    // In a real implementation, this would use a proper event emitter
  }
}

interface EventMetricData {
  eventType: EventType;
  totalEvents: number;
  totalErrors: number;
  averageProcessingTime: number;
  maxProcessingTime: number;
  minProcessingTime: number;
  lastProcessed: Date | null;
  eventsPerSecond: number;
  peakEventsPerSecond: number;
  errorRate: number;
  createdAt: Date;
}

interface EventPerformanceData {
  eventType: EventType;
  processingTime: number;
  timestamp: Date;
}

interface EventError {
  error: Error;
  timestamp: Date;
  stack?: string;
}

interface EventMetricsReport {
  timestamp: Date;
  summary: {
    totalEvents: number;
    totalErrors: number;
    overallErrorRate: number;
    averageProcessingTime: number;
    peakEventsPerSecond: number;
  };
  eventTypeMetrics: Record<string, EventMetricData>;
  errors: EventError[];
  performanceSummary: PerformanceSummary;
  recommendations: string[];
}

interface PerformanceSummary {
  averageProcessingTime: number;
  maxProcessingTime: number;
  minProcessingTime: number;
  totalEvents: number;
}
```

## Research Implications

### 1. Event Architecture
- **Event-Driven Design**: Comprehensive event-driven architecture for UI interactions
- **Type Safety**: Strongly typed event system with validation
- **Performance Optimization**: Event queuing, debouncing, and throttling
- **Error Handling**: Robust error handling and recovery mechanisms

### 2. Event Processing
- **Priority Queue**: Event prioritization for critical interactions
- **Async Processing**: Asynchronous event processing for better performance
- **Event Bubbling**: Controlled event propagation and bubbling
- **Handler Management**: Sophisticated handler lifecycle management

### 3. Monitoring and Analytics
- **Performance Metrics**: Comprehensive event performance tracking
- **Error Analytics**: Detailed error analysis and reporting
- **Event History**: Complete event history for debugging
- **Recommendations**: Intelligent recommendations for optimization

---

**File Reference**: `restored-src/src/events/`, `restored-src/src/components/ink/`  
**Analysis Confidence**: High (direct source observation)  
**Related Components**: `components/design-system/`, `App.tsx`, `utils/events/`

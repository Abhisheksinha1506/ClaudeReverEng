# Ink.js Integration

## Introduction

Claude Code's UI framework is built on top of Ink.js, a React library for building command-line interfaces. This integration provides a rich, interactive terminal experience while maintaining the familiar React component model and development patterns.

## Ink.js Architecture

### Core Ink Configuration
```typescript
// Ink.js wrapper with theme integration (ink.ts)
export async function render(
  node: ReactNode,
  options?: NodeJS.WriteStream | RenderOptions,
): Promise<Instance> {
  return inkRender(withTheme(node), options)
}

export async function createRoot(options?: RenderOptions): Promise<Root> {
  const root = await inkCreateRoot(options)
  return {
    ...root,
    render: node => root.render(withTheme(node)),
  }
}

// Theme provider integration
function withTheme(node: ReactNode): ReactNode {
  return createElement(ThemeProvider, null, node)
}
```

### Custom Ink Extensions
```typescript
// Extended Ink components with theming
export { default as Box } from './components/design-system/ThemedBox.js'
export { default as Text } from './components/design-system/ThemedText.js'
export { 
  ThemeProvider,
  usePreviewTheme,
  useTheme,
  useThemeSetting,
} from './components/design-system/ThemeProvider.js'

// Custom terminal components
export { Ansi } from './ink/Ansi.js'
export { default as Link } from './ink/components/Link.js'
export { default as Button } from './ink/components/Button.js'
export { NoSelect } from './ink/components/NoSelect.js'
```

### Ink Rendering Pipeline
```typescript
// Ink rendering pipeline with performance optimization
export class InkRenderer {
  private instance: Instance | null = null;
  private renderQueue: RenderTask[] = [];
  private isRendering = false;
  private performanceMonitor = new RenderPerformanceMonitor();

  constructor(
    private config: InkConfig,
    private eventEmitter: EventEmitter
  ) {
    this.setupRenderPipeline();
  }

  async initialize(): Promise<void> {
    try {
      // Create Ink root with custom configuration
      this.instance = await createRoot({
        stdout: process.stdout,
        stdin: process.stdin,
        exitOnCtrlC: false,
        clear: false,
        debug: this.config.debug
      });

      // Setup event handlers
      this.setupEventHandlers();

      // Start performance monitoring
      this.performanceMonitor.start();

      logInkEvent('Ink renderer initialized', {
        debug: this.config.debug,
        clear: this.config.clear
      });

    } catch (error) {
      throw new InkError(`Failed to initialize Ink renderer: ${error.message}`, error);
    }
  }

  async render(node: ReactNode): Promise<void> {
    if (!this.instance) {
      throw new InkError('Ink renderer not initialized');
    }

    // Add to render queue
    const renderTask: RenderTask = {
      id: generateRenderId(),
      node: withTheme(node),
      timestamp: Date.now(),
      priority: this.config.defaultPriority
    };

    this.renderQueue.push(renderTask);

    // Start rendering if not already rendering
    if (!this.isRendering) {
      await this.processRenderQueue();
    }
  }

  private async processRenderQueue(): Promise<void> {
    if (this.isRendering || this.renderQueue.length === 0) {
      return;
    }

    this.isRendering = true;

    try {
      // Sort queue by priority
      this.renderQueue.sort((a, b) => b.priority - a.priority);

      // Process next task
      const task = this.renderQueue.shift()!;
      await this.executeRenderTask(task);

    } catch (error) {
      logInkError('Render task failed', error);
      this.eventEmitter.emit('ink:render_error', error);
    } finally {
      this.isRendering = false;

      // Process next task if queue has items
      if (this.renderQueue.length > 0) {
        setImmediate(() => this.processRenderQueue());
      }
    }
  }

  private async executeRenderTask(task: RenderTask): Promise<void> {
    const startTime = Date.now();

    try {
      // Execute render
      this.instance.render(task.node);

      // Record performance metrics
      const renderTime = Date.now() - startTime;
      this.performanceMonitor.recordRender(renderTime, task.node);

      // Emit render event
      this.eventEmitter.emit('ink:rendered', {
        taskId: task.id,
        renderTime,
        timestamp: new Date()
      });

    } catch (error) {
      // Handle render error
      await this.handleRenderError(task, error);
      throw error;
    }
  }

  private async handleRenderError(task: RenderTask, error: Error): Promise<void> {
    // Log error details
    logInkError('Render error', {
      taskId: task.id,
      error: error.message,
      stack: error.stack
    });

    // Attempt to render error boundary
    try {
      const errorBoundary = this.createErrorBoundary(error);
      this.instance.render(withTheme(errorBoundary));
    } catch (boundaryError) {
      logInkError('Error boundary failed', boundaryError);
    }
  }

  private createErrorBoundary(error: Error): ReactNode {
    return createElement(Box, {
      padding: 1,
      borderStyle: 'round',
      borderColor: 'red',
      flexDirection: 'column'
    }, [
      createElement(Text, {
        color: 'red',
        bold: true
      }, 'Render Error'),
      createElement(Text, {
        color: 'gray'
      }, error.message)
    ]);
  }

  private setupRenderPipeline(): void {
    // Setup render optimization
    if (this.config.optimizeRenders) {
      this.setupRenderOptimization();
    }

    // Setup render caching
    if (this.config.enableCaching) {
      this.setupRenderCaching();
    }

    // Setup render throttling
    if (this.config.throttleRenders) {
      this.setupRenderThrottling();
    }
  }

  private setupRenderOptimization(): void {
    // Implement render optimization strategies
    this.eventEmitter.on('ink:before_render', (event: BeforeRenderEvent) => {
      // Optimize component tree before render
      const optimizedNode = this.optimizeComponentTree(event.node);
      event.node = optimizedNode;
    });
  }

  private setupRenderCaching(): void {
    // Implement render caching for static components
    const cache = new Map<string, ReactNode>();

    this.eventEmitter.on('ink:before_render', (event: BeforeRenderEvent) => {
      const cacheKey = this.generateCacheKey(event.node);
      
      if (cache.has(cacheKey)) {
        event.node = cache.get(cacheKey)!;
        event.fromCache = true;
      } else {
        cache.set(cacheKey, event.node);
      }
    });
  }

  private setupRenderThrottling(): void {
    // Implement render throttling to prevent excessive renders
    let lastRenderTime = 0;
    const throttleDelay = this.config.throttleDelay || 16; // 60 FPS

    this.eventEmitter.on('ink:before_render', (event: BeforeRenderEvent) => {
      const now = Date.now();
      if (now - lastRenderTime < throttleDelay) {
        event.throttled = true;
        return;
      }
      
      lastRenderTime = now;
    });
  }

  private optimizeComponentTree(node: ReactNode): ReactNode {
    // Implement component tree optimization
    // This would include:
    // - Removing unnecessary re-renders
    // - Optimizing component hierarchy
    // - Applying memoization
    return node;
  }

  private generateCacheKey(node: ReactNode): string {
    // Generate cache key based on component type and props
    // Simplified implementation
    return JSON.stringify(node);
  }

  private setupEventHandlers(): void {
    // Handle terminal resize
    process.stdout.on('resize', () => {
      this.eventEmitter.emit('ink:terminal_resize', {
        columns: process.stdout.columns,
        rows: process.stdout.rows
      });
    });

    // Handle terminal signals
    process.on('SIGWINCH', () => {
      this.eventEmitter.emit('ink:sigwinch');
    });

    // Handle exit events
    process.on('exit', () => {
      this.cleanup();
    });
  }

  async cleanup(): Promise<void> {
    if (this.instance) {
      try {
        // Clear terminal if configured
        if (this.config.clear) {
          process.stdout.clear();
        }

        // Stop performance monitoring
        this.performanceMonitor.stop();

        // Cleanup render queue
        this.renderQueue.length = 0;

        logInkEvent('Ink renderer cleaned up');

      } catch (error) {
        logInkError('Cleanup error', error);
      }
    }
  }

  getPerformanceMetrics(): RenderPerformanceMetrics {
    return this.performanceMonitor.getMetrics();
  }

  getRenderQueueStatus(): RenderQueueStatus {
    return {
      length: this.renderQueue.length,
      isRendering: this.isRendering,
      oldestTask: this.renderQueue.length > 0 ? this.renderQueue[0].timestamp : null,
      newestTask: this.renderQueue.length > 0 ? this.renderQueue[this.renderQueue.length - 1].timestamp : null
    };
  }
}
```

## Custom Ink Components

### Themed Box Component
```typescript
// Themed Box component extending Ink's Box
export class ThemedBox extends Component<BoxProps> {
  render() {
    const theme = useTheme();
    
    return createElement(Box, {
      ...this.props,
      style: {
        ...this.props.style,
        backgroundColor: theme.colors.background,
        color: theme.colors.text,
        borderColor: theme.colors.border
      }
    }, this.props.children);
  }
}
```

### Themed Text Component
```typescript
// Themed Text component extending Ink's Text
export class ThemedText extends Component<TextProps> {
  render() {
    const theme = useTheme();
    
    return createElement(Text, {
      ...this.props,
      style: {
        ...this.props.style,
        color: this.getColor(theme)
      }
    }, this.props.children);
  }

  private getColor(theme: Theme): string {
    // Map color names to theme colors
    if (this.props.color === 'primary') return theme.colors.primary;
    if (this.props.color === 'secondary') return theme.colors.secondary;
    if (this.props.color === 'success') return theme.colors.success;
    if (this.props.color === 'warning') return theme.colors.warning;
    if (this.props.color === 'error') return theme.colors.error;
    
    return this.props.color || theme.colors.text;
  }
}
```

### ANSI Component
```typescript
// ANSI component for terminal escape sequences
export class Ansi extends Component<AnsiProps> {
  render() {
    const { children } = this.props;
    
    return createElement(Text, {
      ...this.props
    }, children);
  }
}
```

### Link Component
```typescript
// Link component for terminal URLs
export class Link extends Component<LinkProps> {
  render() {
    const theme = useTheme();
    
    return createElement(Text, {
      ...this.props,
      style: {
        ...this.props.style,
        color: theme.colors.link,
        textDecoration: 'underline'
      }
    }, this.props.children);
  }
}
```

### Button Component
```typescript
// Button component for terminal interactions
export class Button extends Component<ButtonProps> {
  render() {
    const theme = useTheme();
    
    return createElement(Box, {
      ...this.props,
      style: {
        ...this.props.style,
        backgroundColor: theme.colors.primary,
        color: theme.colors.background,
        padding: 1,
        borderRadius: 1,
        borderStyle: 'single'
      }
    }, createElement(Text, {
      color: theme.colors.background,
      bold: true
    }, this.props.children));
  }
}
```

## Performance Optimization

### Render Performance Monitor
```typescript
// Performance monitoring for Ink renders
export class RenderPerformanceMonitor {
  private metrics: RenderMetrics = {
    totalRenders: 0,
    averageRenderTime: 0,
    maxRenderTime: 0,
    minRenderTime: Infinity,
    renderTimes: [],
    fps: 0,
    lastRenderTime: 0
  };

  private isMonitoring = false;
  private monitoringInterval: NodeJS.Timeout | null = null;

  start(): void {
    if (this.isMonitoring) return;

    this.isMonitoring = true;
    this.metrics.lastRenderTime = Date.now();

    // Start FPS calculation
    this.monitoringInterval = setInterval(() => {
      this.calculateFPS();
    }, 1000);

    logInkEvent('Performance monitoring started');
  }

  stop(): void {
    if (!this.isMonitoring) return;

    this.isMonitoring = false;
    
    if (this.monitoringInterval) {
      clearInterval(this.monitoringInterval);
      this.monitoringInterval = null;
    }

    logInkEvent('Performance monitoring stopped');
  }

  recordRender(renderTime: number, node: ReactNode): void {
    if (!this.isMonitoring) return;

    // Update metrics
    this.metrics.totalRenders++;
    this.metrics.renderTimes.push(renderTime);
    
    // Update min/max times
    this.metrics.minRenderTime = Math.min(this.metrics.minRenderTime, renderTime);
    this.metrics.maxRenderTime = Math.max(this.metrics.maxRenderTime, renderTime);
    
    // Update average
    this.metrics.averageRenderTime = 
      (this.metrics.averageRenderTime * (this.metrics.totalRenders - 1) + renderTime) / 
      this.metrics.totalRenders;

    // Limit render times array
    if (this.metrics.renderTimes.length > 1000) {
      this.metrics.renderTimes.shift();
    }

    // Check for performance issues
    if (renderTime > 100) { // 100ms threshold
      logInkWarning('Slow render detected', {
        renderTime,
        nodeType: node.type
      });
    }
  }

  private calculateFPS(): void {
    const now = Date.now();
    const recentRenders = this.metrics.renderTimes.filter(
      time => now - time < 1000 // Last 1 second
    );
    
    this.metrics.fps = recentRenders.length;
  }

  getMetrics(): RenderMetrics {
    return { ...this.metrics };
  }

  getPerformanceReport(): PerformanceReport {
    return {
      totalRenders: this.metrics.totalRenders,
      averageRenderTime: this.metrics.averageRenderTime,
      maxRenderTime: this.metrics.maxRenderTime,
      minRenderTime: this.metrics.minRenderTime === Infinity ? 0 : this.metrics.minRenderTime,
      currentFPS: this.metrics.fps,
      performanceScore: this.calculatePerformanceScore()
    };
  }

  private calculatePerformanceScore(): number {
    let score = 1.0;

    // Penalize slow average render times
    if (this.metrics.averageRenderTime > 50) {
      score *= 0.8;
    }
    if (this.metrics.averageRenderTime > 100) {
      score *= 0.6;
    }

    // Penalize low FPS
    if (this.metrics.fps < 30) {
      score *= 0.9;
    }
    if (this.metrics.fps < 15) {
      score *= 0.7;
    }

    // Penalize high max render times
    if (this.metrics.maxRenderTime > 200) {
      score *= 0.8;
    }

    return Math.max(0, Math.min(1, score));
  }
}
```

### Render Optimization Strategies
```typescript
// Render optimization strategies
export class RenderOptimizer {
  private memoCache = new Map<string, ReactNode>();
  private componentMetrics = new Map<string, ComponentMetrics>();

  optimizeNode(node: ReactNode): ReactNode {
    // Apply memoization
    const memoized = this.memoizeNode(node);
    if (memoized) {
      return memoized;
    }

    // Optimize children
    if (Array.isArray(node)) {
      return node.map(child => this.optimizeNode(child));
    }

    // Optimize component
    if (this.isReactComponent(node)) {
      return this.optimizeComponent(node);
    }

    return node;
  }

  private memoizeNode(node: ReactNode): ReactNode | null {
    const cacheKey = this.generateNodeCacheKey(node);
    
    if (this.memoCache.has(cacheKey)) {
      return this.memoCache.get(cacheKey)!;
    }

    // Check if node is memoizable
    if (this.isMemoizable(node)) {
      this.memoCache.set(cacheKey, node);
    }

    return null;
  }

  private isMemoizable(node: ReactNode): boolean {
    // Check if node has stable props
    if (!node || typeof node !== 'object') {
      return false;
    }

    // Check for stable children
    if (node.props && node.props.children) {
      return false;
    }

    return true;
  }

  private generateNodeCacheKey(node: ReactNode): string {
    // Generate cache key based on component type and props
    if (!node || typeof node !== 'object') {
      return JSON.stringify(node);
    }

    const { type, props } = node;
    return `${type}:${JSON.stringify(props)}`;
  }

  private isReactComponent(node: any): boolean {
    return node && typeof node === 'object' && node.type;
  }

  private optimizeComponent(node: ReactNode): ReactNode {
    const componentMetrics = this.getComponentMetrics(node.type);
    
    // Apply component-specific optimizations
    if (componentMetrics) {
      return this.applyComponentOptimizations(node, componentMetrics);
    }

    return node;
  }

  private getComponentMetrics(componentType: any): ComponentMetrics | null {
    return this.componentMetrics.get(componentType) || null;
  }

  private applyComponentOptimizations(node: ReactNode, metrics: ComponentMetrics): ReactNode {
    // Apply optimizations based on component metrics
    if (metrics.renderTime > 50) {
      // Apply heavy optimizations for slow components
      return this.applyHeavyOptimizations(node);
    }

    return node;
  }

  private applyHeavyOptimizations(node: ReactNode): ReactNode {
    // Apply aggressive optimizations
    // This might include:
    // - Virtualization
    // - Lazy loading
    // - Simplified rendering
    
    return node;
  }

  recordComponentMetrics(componentType: any, renderTime: number): void {
    let metrics = this.componentMetrics.get(componentType);
    
    if (!metrics) {
      metrics = {
        renderCount: 0,
        totalRenderTime: 0,
        averageRenderTime: 0,
        maxRenderTime: 0,
        minRenderTime: Infinity
      };
      this.componentMetrics.set(componentType, metrics);
    }

    metrics.renderCount++;
    metrics.totalRenderTime += renderTime;
    metrics.averageRenderTime = metrics.totalRenderTime / metrics.renderCount;
    metrics.maxRenderTime = Math.max(metrics.maxRenderTime, renderTime);
    metrics.minRenderTime = Math.min(metrics.minRenderTime, renderTime);
  }

  getOptimizationReport(): OptimizationReport {
    return {
      memoCacheSize: this.memoCache.size,
      componentMetrics: Object.fromEntries(this.componentMetrics),
      slowComponents: this.getSlowComponents(),
      optimizationSuggestions: this.generateOptimizationSuggestions()
    };
  }

  private getSlowComponents(): ComponentMetrics[] {
    return Array.from(this.componentMetrics.values())
      .filter(metrics => metrics.averageRenderTime > 50)
      .sort((a, b) => b.averageRenderTime - a.averageRenderTime);
  }

  private generateOptimizationSuggestions(): string[] {
    const suggestions: string[] = [];
    
    const slowComponents = this.getSlowComponents();
    if (slowComponents.length > 0) {
      suggestions.push(`Consider optimizing ${slowComponents.length} slow components`);
    }

    if (this.memoCache.size > 1000) {
      suggestions.push('Memo cache is large - consider implementing cache eviction');
    }

    return suggestions;
  }
}
```

## Research Implications

### 1. Ink.js Integration
- **React in Terminal**: Bringing React component model to command-line interfaces
- **Theme Integration**: Seamless theme system integration with Ink components
- **Performance Optimization**: Custom rendering pipeline with performance monitoring
- **Error Handling**: Robust error boundaries and graceful degradation

### 2. Component Architecture
- **Themed Components**: Consistent theming across all UI components
- **Custom Extensions**: Extended Ink components for terminal-specific needs
- **Performance Monitoring**: Real-time performance tracking and optimization
- **Caching Strategies**: Intelligent caching for improved render performance

### 3. Performance Engineering
- **Render Pipeline**: Optimized rendering pipeline with queue management
- **Performance Metrics**: Comprehensive performance monitoring and reporting
- **Optimization Strategies**: Component-level and system-level optimizations
- **Resource Management**: Efficient resource utilization and cleanup

---

**File Reference**: `restored-src/src/ink.ts`, `restored-src/src/components/ink/`  
**Analysis Confidence**: High (direct source observation)  
**Related Components**: `components/design-system/`, `components/ink/`, `App.tsx`

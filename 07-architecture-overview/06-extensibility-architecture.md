# Extensibility Architecture

## Introduction

Claude Code's extensibility architecture enables developers to extend and customize the system's capabilities through plugins, custom tools, themes, and integrations. This document examines the extension points, plugin system, and customization frameworks that make Claude Code a flexible and adaptable platform.

## Extensibility Overview

### Extension Points
```mermaid
graph TB
    subgraph "Core System"
        Core[Core Claude Code]
        ExtensionRegistry[Extension Registry]
        PluginManager[Plugin Manager]
    end
    
    subgraph "Extension Types"
        Tools[Custom Tools]
        Themes[Custom Themes]
        Commands[Custom Commands]
        Integrations[External Integrations]
    end
    
    subgraph "Extension Framework"
        PluginAPI[Plugin API]
        ToolAPI[Tool API]
        ThemeAPI[Theme API]
        CommandAPI[Command API]
    end
    
    subgraph "Extension Management"
        Discovery[Extension Discovery]
        Installation[Extension Installation]
        Configuration[Extension Configuration]
        Lifecycle[Extension Lifecycle]
    end
    
    Core --> ExtensionRegistry
    ExtensionRegistry --> PluginManager
    PluginManager --> Tools
    PluginManager --> Themes
    PluginManager --> Commands
    PluginManager --> Integrations
    Tools --> ToolAPI
    Themes --> ThemeAPI
    Commands --> CommandAPI
    PluginManager --> Discovery
    Discovery --> Installation
    Installation --> Configuration
    Configuration --> Lifecycle
```

### Extensibility Principles

#### 1. Open/Closed Principle
Claude Code is open for extension but closed for modification:

```typescript
export class ExtensibleArchitecture {
  private extensionPoints = new Map<string, ExtensionPoint>();
  private extensionRegistry = new ExtensionRegistry();
  private dependencyManager = new DependencyManager();

  registerExtensionPoint<T extends Extension>(
    name: string,
    point: ExtensionPoint<T>
  ): void {
    this.extensionPoints.set(name, point);
    console.log(`Extension point registered: ${name}`);
  }

  async loadExtension(extension: Extension): Promise<void> {
    // Validate extension
    await this.validateExtension(extension);
    
    // Resolve dependencies
    await this.dependencyManager.resolve(extension.dependencies);
    
    // Load extension
    await this.loadExtensionInternal(extension);
    
    // Register with extension points
    await this.registerWithExtensionPoints(extension);
    
    console.log(`Extension loaded: ${extension.name}`);
  }

  private async validateExtension(extension: Extension): Promise<void> {
    // Validate extension manifest
    if (!extension.manifest) {
      throw new Error('Extension must have a manifest');
    }

    // Validate extension API version
    if (!this.isAPIVersionCompatible(extension.manifest.apiVersion)) {
      throw new Error(`Incompatible API version: ${extension.manifest.apiVersion}`);
    }

    // Validate extension permissions
    await this.validatePermissions(extension.manifest.permissions);
  }

  private async loadExtensionInternal(extension: Extension): Promise<void> {
    // Create extension context
    const context = this.createExtensionContext(extension);
    
    // Initialize extension
    await extension.initialize(context);
    
    // Register extension
    this.extensionRegistry.register(extension);
  }

  private async registerWithExtensionPoints(extension: Extension): Promise<void> {
    for (const [pointName, point] of this.extensionPoints) {
      if (extension.implements(pointName)) {
        await point.register(extension);
      }
    }
  }

  private createExtensionContext(extension: Extension): ExtensionContext {
    return {
      extensionId: extension.id,
      version: extension.version,
      api: this.createExtensionAPI(extension),
      storage: this.createExtensionStorage(extension),
      logger: this.createExtensionLogger(extension)
    };
  }
}
```

#### 2. Plugin Architecture
Modular plugin system with clear interfaces:

```typescript
export interface Plugin {
  readonly id: string;
  readonly name: string;
  readonly version: string;
  readonly description: string;
  readonly author: string;
  readonly dependencies: string[];
  readonly permissions: Permission[];

  initialize(context: PluginContext): Promise<void>;
  destroy(): Promise<void>;
  getExtensionPoints(): string[];
}

export abstract class BasePlugin implements Plugin {
  protected context?: PluginContext;
  protected logger: PluginLogger;

  constructor(
    public readonly id: string,
    public readonly name: string,
    public readonly version: string,
    public readonly description: string,
    public readonly author: string,
    public readonly dependencies: string[] = [],
    public readonly permissions: Permission[] = []
  ) {
    this.logger = new PluginLogger(id);
  }

  async initialize(context: PluginContext): Promise<void> {
    this.context = context;
    this.logger.info(`Initializing plugin: ${this.name}`);
    
    await this.onInitialize();
    
    this.logger.info(`Plugin initialized: ${this.name}`);
  }

  async destroy(): Promise<void> {
    this.logger.info(`Destroying plugin: ${this.name}`);
    
    await this.onDestroy();
    
    this.logger.info(`Plugin destroyed: ${this.name}`);
  }

  protected abstract onInitialize(): Promise<void>;
  protected abstract onDestroy(): Promise<void>;

  getExtensionPoints(): string[] {
    return [];
  }

  protected getContext(): PluginContext {
    if (!this.context) {
      throw new Error('Plugin not initialized');
    }
    return this.context;
  }
}
```

## Plugin System

### Plugin Manager
```typescript
export class PluginManager {
  private plugins = new Map<string, Plugin>();
  private pluginStates = new Map<string, PluginState>();
  private pluginLoader = new PluginLoader();
  private dependencyResolver = new DependencyResolver();
  private permissionManager = new PermissionManager();

  async installPlugin(pluginSource: PluginSource): Promise<InstallResult> {
    try {
      // Load plugin from source
      const plugin = await this.pluginLoader.load(pluginSource);
      
      // Validate plugin
      await this.validatePlugin(plugin);
      
      // Resolve dependencies
      const dependencies = await this.dependencyResolver.resolve(plugin.dependencies);
      
      // Check permissions
      await this.permissionManager.checkPermissions(plugin.permissions);
      
      // Install dependencies first
      for (const dependency of dependencies) {
        if (!this.plugins.has(dependency.id)) {
          await this.installPlugin(dependency.source);
        }
      }
      
      // Initialize plugin
      await this.initializePlugin(plugin);
      
      // Register plugin
      this.plugins.set(plugin.id, plugin);
      this.pluginStates.set(plugin.id, PluginState.ACTIVE);
      
      return {
        success: true,
        plugin: plugin.id,
        dependencies: dependencies.map(d => d.id)
      };
      
    } catch (error) {
      return {
        success: false,
        error: error.message
      };
    }
  }

  async uninstallPlugin(pluginId: string): Promise<UninstallResult> {
    const plugin = this.plugins.get(pluginId);
    if (!plugin) {
      return {
        success: false,
        error: `Plugin not found: ${pluginId}`
      };
    }

    try {
      // Check for dependent plugins
      const dependents = this.findDependentPlugins(pluginId);
      
      if (dependents.length > 0) {
        return {
          success: false,
          error: `Cannot uninstall plugin ${pluginId}. Required by: ${dependents.join(', ')}`
        };
      }

      // Set state to uninstalling
      this.pluginStates.set(pluginId, PluginState.UNINSTALLING);
      
      // Destroy plugin
      await plugin.destroy();
      
      // Remove plugin
      this.plugins.delete(pluginId);
      this.pluginStates.delete(pluginId);
      
      return {
        success: true,
        plugin: pluginId
      };
      
    } catch (error) {
      // Restore state
      this.pluginStates.set(pluginId, PluginState.ACTIVE);
      
      return {
        success: false,
        error: error.message
      };
    }
  }

  async activatePlugin(pluginId: string): Promise<void> {
    const plugin = this.plugins.get(pluginId);
    if (!plugin) {
      throw new Error(`Plugin not found: ${pluginId}`);
    }

    const state = this.pluginStates.get(pluginId);
    if (state === PluginState.ACTIVE) {
      return; // Already active
    }

    // Activate plugin
    await this.activatePluginInternal(plugin);
    this.pluginStates.set(pluginId, PluginState.ACTIVE);
  }

  async deactivatePlugin(pluginId: string): Promise<void> {
    const plugin = this.plugins.get(pluginId);
    if (!plugin) {
      throw new Error(`Plugin not found: ${pluginId}`);
    }

    const state = this.pluginStates.get(pluginId);
    if (state !== PluginState.ACTIVE) {
      return; // Not active
    }

    // Deactivate plugin
    await this.deactivatePluginInternal(plugin);
    this.pluginStates.set(pluginId, PluginState.INACTIVE);
  }

  getPlugin(pluginId: string): Plugin | undefined {
    return this.plugins.get(pluginId);
  }

  getAllPlugins(): Plugin[] {
    return Array.from(this.plugins.values());
  }

  getPluginState(pluginId: string): PluginState | undefined {
    return this.pluginStates.get(pluginId);
  }

  private async validatePlugin(plugin: Plugin): Promise<void> {
    // Validate plugin structure
    if (!plugin.id || !plugin.name || !plugin.version) {
      throw new Error('Plugin must have id, name, and version');
    }

    // Validate version format
    if (!this.isValidVersion(plugin.version)) {
      throw new Error(`Invalid version format: ${plugin.version}`);
    }

    // Check for conflicts
    const existingPlugin = this.plugins.get(plugin.id);
    if (existingPlugin && existingPlugin.version !== plugin.version) {
      throw new Error(`Plugin ${plugin.id} already exists with different version`);
    }
  }

  private isValidVersion(version: string): boolean {
    // Semantic version validation
    return /^\d+\.\d+\.\d+/.test(version);
  }

  private findDependentPlugins(pluginId: string): string[] {
    const dependents: string[] = [];
    
    for (const [id, plugin] of this.plugins) {
      if (plugin.dependencies.includes(pluginId)) {
        dependents.push(id);
      }
    }
    
    return dependents;
  }

  private async initializePlugin(plugin: Plugin): Promise<void> {
    const context = this.createPluginContext(plugin);
    await plugin.initialize(context);
  }

  private async activatePluginInternal(plugin: Plugin): Promise<void> {
    // Plugin-specific activation logic
    this.logger.info(`Activating plugin: ${plugin.name}`);
  }

  private async deactivatePluginInternal(plugin: Plugin): Promise<void> {
    // Plugin-specific deactivation logic
    this.logger.info(`Deactivating plugin: ${plugin.name}`);
  }

  private createPluginContext(plugin: Plugin): PluginContext {
    return {
      pluginId: plugin.id,
      version: plugin.version,
      api: this.createPluginAPI(plugin),
      storage: this.createPluginStorage(plugin),
      logger: this.createPluginLogger(plugin),
      events: this.createPluginEvents(plugin)
    };
  }

  private createPluginAPI(plugin: Plugin): PluginAPI {
    return new PluginAPI(plugin, this);
  }

  private createPluginStorage(plugin: Plugin): PluginStorage {
    return new PluginStorage(plugin.id);
  }

  private createPluginLogger(plugin: Plugin): PluginLogger {
    return new PluginLogger(plugin.id);
  }

  private createPluginEvents(plugin: Plugin): PluginEvents {
    return new PluginEvents(plugin.id);
  }
}
```

### Tool Extension System
```typescript
export class ToolExtensionSystem {
  private customTools = new Map<string, CustomTool>();
  private toolRegistry = new ToolRegistry();
  private toolValidator = new ToolValidator();

  async registerCustomTool(tool: CustomTool): Promise<void> {
    // Validate tool
    await this.toolValidator.validateTool(tool);
    
    // Register with tool registry
    await this.toolRegistry.registerTool(tool.name, tool);
    
    // Store custom tool
    this.customTools.set(tool.name, tool);
    
    console.log(`Custom tool registered: ${tool.name}`);
  }

  async unregisterCustomTool(toolName: string): Promise<void> {
    const tool = this.customTools.get(toolName);
    if (!tool) {
      throw new Error(`Custom tool not found: ${toolName}`);
    }

    // Unregister from tool registry
    await this.toolRegistry.unregisterTool(toolName);
    
    // Remove custom tool
    this.customTools.delete(toolName);
    
    console.log(`Custom tool unregistered: ${toolName}`);
  }

  getCustomTool(toolName: string): CustomTool | undefined {
    return this.customTools.get(toolName);
  }

  getAllCustomTools(): CustomTool[] {
    return Array.from(this.customTools.values());
  }
}

export abstract class CustomTool implements Tool {
  protected logger: ToolLogger;

  constructor(
    public readonly name: string,
    public readonly description: string,
    public readonly inputSchema: any,
    public readonly permissions: Permission[] = []
  ) {
    this.logger = new ToolLogger(name);
  }

  abstract execute(input: any): Promise<any>;

  async validateInput(input: any): Promise<ValidationResult> {
    // Input validation logic
    return { isValid: true };
  }

  protected async executeWithMonitoring(input: any): Promise<any> {
    const startTime = Date.now();
    
    try {
      this.logger.info(`Executing tool: ${this.name}`);
      
      const result = await this.execute(input);
      
      const executionTime = Date.now() - startTime;
      this.logger.info(`Tool executed successfully: ${this.name} (${executionTime}ms)`);
      
      return result;
      
    } catch (error) {
      const executionTime = Date.now() - startTime;
      this.logger.error(`Tool execution failed: ${this.name} (${executionTime}ms)`, error);
      
      throw error;
    }
  }
}
```

## Theme System

### Theme Manager
```typescript
export class ThemeManager {
  private themes = new Map<string, Theme>();
  private customThemes = new Map<string, CustomTheme>();
  private themeLoader = new ThemeLoader();
  private themeValidator = new ThemeValidator();

  async loadTheme(themeSource: ThemeSource): Promise<ThemeLoadResult> {
    try {
      // Load theme from source
      const theme = await this.themeLoader.load(themeSource);
      
      // Validate theme
      await this.themeValidator.validate(theme);
      
      // Register theme
      this.themes.set(theme.name, theme);
      
      if (theme.custom) {
        this.customThemes.set(theme.name, theme as CustomTheme);
      }
      
      return {
        success: true,
        theme: theme.name
      };
      
    } catch (error) {
      return {
        success: false,
        error: error.message
      };
    }
  }

  async createCustomTheme(
    name: string,
    baseTheme: string,
    customizations: ThemeCustomizations
  ): Promise<ThemeCreateResult> {
    try {
      // Get base theme
      const base = this.themes.get(baseTheme);
      if (!base) {
        throw new Error(`Base theme not found: ${baseTheme}`);
      }

      // Create custom theme
      const customTheme = new CustomTheme({
        name,
        base,
        customizations
      });

      // Validate custom theme
      await this.themeValidator.validate(customTheme);
      
      // Register custom theme
      this.themes.set(name, customTheme);
      this.customThemes.set(name, customTheme);
      
      return {
        success: true,
        theme: name
      };
      
    } catch (error) {
      return {
        success: false,
        error: error.message
      };
    }
  }

  getTheme(name: string): Theme | undefined {
    return this.themes.get(name);
  }

  getAllThemes(): Theme[] {
    return Array.from(this.themes.values());
  }

  getCustomThemes(): CustomTheme[] {
    return Array.from(this.customThemes.values());
  }

  async applyTheme(name: string): Promise<void> {
    const theme = this.themes.get(name);
    if (!theme) {
      throw new Error(`Theme not found: ${name}`);
    }

    // Apply theme to UI
    await this.applyThemeToUI(theme);
  }

  private async applyThemeToUI(theme: Theme): Promise<void> {
    // Theme application logic
    console.log(`Applying theme: ${theme.name}`);
  }
}

export class CustomTheme implements Theme {
  public readonly custom = true;

  constructor(
    public readonly name: string,
    public readonly base: Theme,
    public readonly customizations: ThemeCustomizations
  ) {}

  get colors(): ThemeColors {
    return {
      ...this.base.colors,
      ...this.customizations.colors
    };
  }

  get styles(): ThemeStyles {
    return {
      ...this.base.styles,
      ...this.customizations.styles
    };
  }

  get spacing(): ThemeSpacing {
    return {
      ...this.base.spacing,
      ...this.customizations.spacing
    };
  }
}
```

## Command System

### Command Registry
```typescript
export class CommandRegistry {
  private commands = new Map<string, Command>();
  private commandAliases = new Map<string, string>();
  private commandValidator = new CommandValidator();

  async registerCommand(command: Command): Promise<void> {
    // Validate command
    await this.commandValidator.validate(command);
    
    // Register command
    this.commands.set(command.name, command);
    
    // Register aliases
    for (const alias of command.aliases || []) {
      this.commandAliases.set(alias, command.name);
    }
    
    console.log(`Command registered: ${command.name}`);
  }

  async unregisterCommand(commandName: string): Promise<void> {
    const command = this.commands.get(commandName);
    if (!command) {
      throw new Error(`Command not found: ${commandName}`);
    }

    // Remove aliases
    for (const [alias, name] of this.commandAliases) {
      if (name === commandName) {
        this.commandAliases.delete(alias);
      }
    }

    // Remove command
    this.commands.delete(commandName);
    
    console.log(`Command unregistered: ${commandName}`);
  }

  async executeCommand(
    commandName: string,
    args: string[],
    context: CommandContext
  ): Promise<CommandResult> {
    // Resolve alias
    const resolvedName = this.commandAliases.get(commandName) || commandName;
    
    // Get command
    const command = this.commands.get(resolvedName);
    if (!command) {
      throw new Error(`Command not found: ${commandName}`);
    }

    // Validate arguments
    await this.validateArguments(command, args);
    
    // Execute command
    return await command.execute(args, context);
  }

  getCommand(commandName: string): Command | undefined {
    const resolvedName = this.commandAliases.get(commandName) || commandName;
    return this.commands.get(resolvedName);
  }

  getAllCommands(): Command[] {
    return Array.from(this.commands.values());
  }

  private async validateArguments(command: Command, args: string[]): Promise<void> {
    // Argument validation logic
    if (command.requiredArgs && args.length < command.requiredArgs.length) {
      throw new Error(`Insufficient arguments for command: ${command.name}`);
    }
  }
}

export abstract class BaseCommand implements Command {
  protected logger: CommandLogger;

  constructor(
    public readonly name: string,
    public readonly description: string,
    public readonly aliases: string[] = [],
    public readonly requiredArgs: string[] = [],
    public readonly optionalArgs: string[] = []
  ) {
    this.logger = new CommandLogger(name);
  }

  abstract execute(args: string[], context: CommandContext): Promise<CommandResult>;

  protected async executeWithMonitoring(
    args: string[],
    context: CommandContext
  ): Promise<CommandResult> {
    const startTime = Date.now();
    
    try {
      this.logger.info(`Executing command: ${this.name}`);
      
      const result = await this.execute(args, context);
      
      const executionTime = Date.now() - startTime;
      this.logger.info(`Command executed successfully: ${this.name} (${executionTime}ms)`);
      
      return result;
      
    } catch (error) {
      const executionTime = Date.now() - startTime;
      this.logger.error(`Command execution failed: ${this.name} (${executionTime}ms)`, error);
      
      throw error;
    }
  }
}
```

## Integration Framework

### Integration Manager
```typescript
export class IntegrationManager {
  private integrations = new Map<string, Integration>();
  private integrationLoader = new IntegrationLoader();
  private integrationValidator = new IntegrationValidator();

  async installIntegration(
    integrationSource: IntegrationSource
  ): Promise<IntegrationResult> {
    try {
      // Load integration
      const integration = await this.integrationLoader.load(integrationSource);
      
      // Validate integration
      await this.integrationValidator.validate(integration);
      
      // Initialize integration
      await integration.initialize();
      
      // Register integration
      this.integrations.set(integration.name, integration);
      
      return {
        success: true,
        integration: integration.name
      };
      
    } catch (error) {
      return {
        success: false,
        error: error.message
      };
    }
  }

  async uninstallIntegration(integrationName: string): Promise<void> {
    const integration = this.integrations.get(integrationName);
    if (!integration) {
      throw new Error(`Integration not found: ${integrationName}`);
    }

    // Cleanup integration
    await integration.cleanup();
    
    // Remove integration
    this.integrations.delete(integrationName);
  }

  getIntegration(integrationName: string): Integration | undefined {
    return this.integrations.get(integrationName);
  }

  getAllIntegrations(): Integration[] {
    return Array.from(this.integrations.values());
  }

  async executeIntegrationAction(
    integrationName: string,
    action: string,
    params: any
  ): Promise<any> {
    const integration = this.integrations.get(integrationName);
    if (!integration) {
      throw new Error(`Integration not found: ${integrationName}`);
    }

    return await integration.executeAction(action, params);
  }
}

export abstract class BaseIntegration implements Integration {
  protected logger: IntegrationLogger;

  constructor(
    public readonly name: string,
    public readonly version: string,
    public readonly description: string,
    public readonly capabilities: string[]
  ) {
    this.logger = new IntegrationLogger(name);
  }

  abstract initialize(): Promise<void>;
  abstract cleanup(): Promise<void>;
  abstract executeAction(action: string, params: any): Promise<any>;

  protected async executeWithMonitoring(
    action: string,
    params: any
  ): Promise<any> {
    const startTime = Date.now();
    
    try {
      this.logger.info(`Executing integration action: ${action}`);
      
      const result = await this.executeAction(action, params);
      
      const executionTime = Date.now() - startTime;
      this.logger.info(`Integration action executed successfully: ${action} (${executionTime}ms)`);
      
      return result;
      
    } catch (error) {
      const executionTime = Date.now() - startTime;
      this.logger.error(`Integration action failed: ${action} (${executionTime}ms)`, error);
      
      throw error;
    }
  }
}
```

## Extension Discovery

### Extension Discovery
```typescript
export class ExtensionDiscovery {
  private discoverySources = new Map<string, DiscoverySource>();
  private extensionIndexer = new ExtensionIndexer();

  constructor() {
    this.initializeDiscoverySources();
  }

  private initializeDiscoverySources(): void {
    // Local file system source
    this.discoverySources.set('filesystem', new FileSystemDiscoverySource());
    
    // NPM registry source
    this.discoverySources.set('npm', new NPMDiscoverySource());
    
    // GitHub source
    this.discoverySources.set('github', new GitHubDiscoverySource());
    
    // Custom registry source
    this.discoverySources.set('registry', new RegistryDiscoverySource());
  }

  async discoverExtensions(query: DiscoveryQuery): Promise<DiscoveryResult> {
    const results: ExtensionInfo[] = [];
    
    // Search all sources
    for (const [sourceName, source] of this.discoverySources) {
      try {
        const sourceResults = await source.search(query);
        results.push(...sourceResults);
      } catch (error) {
        console.warn(`Discovery source ${sourceName} failed:`, error);
      }
    }

    // Index extensions
    await this.extensionIndexer.index(results);

    return {
      extensions: results,
      total: results.length,
      query
    };
  }

  async getExtensionDetails(extensionId: string): Promise<ExtensionDetails> {
    // Find extension in index
    const extension = await this.extensionIndexer.get(extensionId);
    if (!extension) {
      throw new Error(`Extension not found: ${extensionId}`);
    }

    // Get detailed information
    const details = await this.getExtensionDetailsInternal(extension);
    
    return details;
  }

  async installExtension(extensionId: string): Promise<InstallResult> {
    // Get extension details
    const details = await this.getExtensionDetails(extensionId);
    
    // Download extension
    const extensionSource = await this.downloadExtension(details);
    
    // Install extension
    const pluginManager = new PluginManager();
    return await pluginManager.installPlugin(extensionSource);
  }

  private async getExtensionDetailsInternal(extension: ExtensionInfo): Promise<ExtensionDetails> {
    // Get detailed information from source
    const source = this.discoverySources.get(extension.source);
    if (!source) {
      throw new Error(`Unknown source: ${extension.source}`);
    }

    return await source.getDetails(extension.id);
  }

  private async downloadExtension(details: ExtensionDetails): Promise<PluginSource> {
    // Download extension from source
    const source = this.discoverySources.get(details.source);
    if (!source) {
      throw new Error(`Unknown source: ${details.source}`);
    }

    return await source.download(details);
  }
}
```

## Research Implications

### 1. Extensibility Architecture
- **Plugin System**: Robust plugin architecture with lifecycle management
- **Extension Points**: Well-defined extension points for different capabilities
- **Dependency Management**: Sophisticated dependency resolution and management
- **Permission System**: Fine-grained permission control for extensions

### 2. Customization Frameworks
- **Tool Extensions**: Custom tool development framework
- **Theme System**: Flexible theme customization and creation
- **Command System**: Extensible command registration and execution
- **Integration Framework**: External system integration capabilities

### 3. Extension Management
- **Discovery System**: Multi-source extension discovery
- **Installation Management**: Automated extension installation and updates
- **Validation Framework**: Comprehensive extension validation and security
- **Lifecycle Management**: Complete extension lifecycle management

---

**File Reference**: `restored-src/src/plugins/`, `restored-src/src/extensions/`, `restored-src/src/themes/`  
**Analysis Confidence**: High (direct source observation)  
**Related Components**: All extensibility-related components and systems

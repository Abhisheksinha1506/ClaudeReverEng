# Claude Code Architecture Diagram

```mermaid
graph TB
    %% Main Entry Point
    CLI[CLI Entry Point<br/>main.tsx] --> Core[Core Systems]
    
    %% Core Systems
    Core --> Tools[Tools System]
    Core --> Commands[Commands System]
    Core --> Services[Services Layer]
    Core --> UI[UI Framework]
    
    %% Tools System
    Tools --> AgentTool[AgentTool<br/>AI Agent Management]
    Tools --> BashTool[BashTool<br/>Terminal Execution]
    Tools --> FileTools[File Tools<br/>Read/Write/Edit]
    Tools --> WebTool[WebFetchTool<br/>HTTP Requests]
    Tools --> NotebookTool[NotebookEditTool<br/>Jupyter Integration]
    Tools --> MiscTools[Other Tools<br/>Glob, TaskStop, Brief]
    
    %% Commands System
    Commands --> GitCommands[Git Commands<br/>commit, review, diff]
    Commands --> ConfigCommands[Config Commands<br/>config, login, logout]
    Commands --> FeatureCommands[Feature Commands<br/>mcp, skills, teleport]
    Commands --> PlatformCommands[Platform-specific<br/>agents-platform]
    
    %% Services Layer
    Services --> APIServices[API Services<br/>Bootstrap, Files, Referral]
    Services --> MCPServices[MCP Services<br/>Server Management, Registry]
    Services --> AnalyticsServices[Analytics<br/>GrowthBook, Telemetry]
    Services --> RemoteServices[Remote Services<br/>Settings, Policy Limits]
    Services --> AuthServices[Auth Services<br/>OAuth, Keychain]
    
    %% UI Framework
    UI --> InkUI[Ink.js<br/>React Terminal UI]
    UI --> InteractiveHelpers[Interactive Helpers<br/>Rich CLI Interactions]
    UI --> DialogLaunchers[Dialog Launchers<br/>Modal Interfaces]
    UI --> Screens[Screens<br/>Setup, Onboarding]
    
    %% Advanced Features
    CLI --> Advanced[Advanced Features]
    Advanced --> Coordinator[Coordinator Mode<br/>Multi-Agent Orchestration]
    Advanced --> Assistant[Assistant Mode<br/>KAIROS AI Companion]
    Advanced --> Plugins[Plugin System<br/>Extensible Functionality]
    Advanced --> Skills[Skills Framework<br/>Custom AI Capabilities]
    Advanced --> Voice[Voice Interaction<br/>Speech Control]
    Advanced --> Remote[Remote Sessions<br/>Distributed Development]
    
    %% State Management
    Core --> State[State Management]
    State --> ReactContext[React Context<br/>Application State]
    State --> History[History Tracking<br/>Session Persistence]
    State --> CostTracker[Cost Tracking<br/>Usage Monitoring]
    
    %% Performance & Infrastructure
    CLI --> Performance[Performance Layer]
    Performance --> StartupProfiling[Startup Profiling<br/>Performance Measurement]
    Performance --> AsyncInit[Async Initialization<br/>Parallel Loading]
    Performance --> KeychainPrefetch[Keychain Prefetch<br/>Credential Caching]
    
    %% External Integrations
    Services --> External[External Integrations]
    External --> GitHub[GitHub Integration<br/>Apps, Webhooks]
    External --> Slack[Slack Integration<br/>Notifications]
    External --> CloudProviders[Cloud Providers<br/>AWS, GCP]
    
    %% Feature Gates
    CLI --> FeatureGates[Feature Gates]
    FeatureGates --> CoordinatorMode[COORDINATOR_MODE]
    FeatureGates --> Kairos[KAIROS<br/>Assistant Mode]
    FeatureGates --> Proactive[PROACTIVE<br/>Proactive Features]
    FeatureGates --> AgentTriggers[AGENT_TRIGGERS<br/>Cron/Scheduling]
    
    %% Styling
    classDef entryPoint fill:#e1f5fe,stroke:#01579b,stroke-width:2px
    classDef core fill:#f3e5f5,stroke:#4a148c,stroke-width:2px
    classDef tools fill:#e8f5e8,stroke:#2e7d32,stroke-width:2px
    classDef services fill:#fff3e0,stroke:#e65100,stroke-width:2px
    classDef ui fill:#fce4ec,stroke:#880e4f,stroke-width:2px
    classDef advanced fill:#f1f8e9,stroke:#33691e,stroke-width:2px
    classDef state fill:#e0f2f1,stroke:#004d40,stroke-width:2px
    classDef performance fill:#fff8e1,stroke:#f57f17,stroke-width:2px
    classDef external fill:#f5f5f5,stroke:#424242,stroke-width:2px
    classDef gates fill:#efebe9,stroke:#3e2723,stroke-width:2px
    
    class CLI entryPoint
    class Core core
    class AgentTool,BashTool,FileTools,WebTool,NotebookTool,MiscTools tools
    class GitCommands,ConfigCommands,FeatureCommands,PlatformCommands tools
    class APIServices,MCPServices,AnalyticsServices,RemoteServices,AuthServices services
    class InkUI,InteractiveHelpers,DialogLaunchers,Screens ui
    class Coordinator,Assistant,Plugins,Skills,Voice,Remote advanced
    class ReactContext,History,CostTracker state
    class StartupProfiling,AsyncInit,KeychainPrefetch performance
    class GitHub,Slack,CloudProviders external
    class FeatureGates,CoordinatorMode,Kairos,Proactive,AgentTriggers gates
```

## Architecture Overview

### **1. Entry Point Layer**
- **CLI Entry Point** (`main.tsx`) - Main application bootstrap with startup profiling and initialization

### **2. Core Systems**
- **Tools System** - 30+ tools for file operations, terminal commands, web requests, and AI agent management
- **Commands System** - 40+ commands for Git, configuration, and platform-specific operations
- **Services Layer** - API, MCP, analytics, authentication, and remote management services
- **UI Framework** - React-based terminal interface using Ink.js

### **3. Advanced Features**
- **Coordinator Mode** - Multi-agent orchestration and coordination
- **Assistant Mode (KAIROS)** - AI companion with voice interaction and push notifications
- **Plugin System** - Extensible functionality architecture
- **Skills Framework** - Custom AI capabilities and learning
- **Remote Sessions** - Distributed development support

### **4. State Management**
- **React Context** - Global application state management
- **History Tracking** - Session persistence and recovery
- **Cost Tracking** - Usage monitoring and quota management

### **5. Performance Layer**
- **Startup Profiling** - Performance measurement and optimization
- **Async Initialization** - Parallel loading for faster startup
- **Keychain Prefetch** - Credential caching and authentication optimization

### **6. External Integrations**
- **GitHub** - App integration, webhooks, and PR management
- **Slack** - Notification system integration
- **Cloud Providers** - AWS and GCP credential management

### **7. Feature Gates**
- **Coordinator Mode** - Multi-agent coordination features
- **KAIROS** - Assistant mode capabilities
- **Proactive** - Proactive assistance features
- **Agent Triggers** - Cron-based automation and scheduling

## Data Flow

1. **Initialization**: CLI entry point → Core systems → Services → UI
2. **User Interaction**: UI → Commands → Tools → Services → External APIs
3. **AI Processing**: Tools → Agent coordination → Multi-agent workflows
4. **State Updates**: Actions → State management → UI re-render
5. **Persistence**: State → History tracking → Session recovery

## Key Design Patterns

- **Modular Architecture** - Clear separation of concerns
- **Plugin System** - Extensible tool and command framework
- **Feature Flags** - Conditional feature activation
- **Multi-Agent Coordination** - Distributed AI agent management
- **React-based UI** - Component-based terminal interface
- **Service Layer** - Abstracted external integrations

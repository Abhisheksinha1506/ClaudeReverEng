# Input System

## Introduction

Claude Code's input system provides sophisticated terminal input handling with support for multiple input modes, keyboard shortcuts, auto-completion, and advanced text editing features. The system is designed to provide a rich, interactive experience while maintaining terminal compatibility.

## Input Architecture

### Input Manager
```typescript
// Central input management system
export class InputManager {
  private activeInputs = new Map<string, InputInstance>();
  private inputHandlers = new Map<InputEventType, InputHandler[]>();
  private keyboardShortcuts = new KeyboardShortcutManager();
  private autoCompleteManager = new AutoCompleteManager();
  private inputValidator = new InputValidator();
  private eventEmitter = new EventEmitter();

  constructor(
    private config: InputConfig,
    private terminalManager: TerminalManager
  ) {
    this.initializeInputHandlers();
    this.setupKeyboardShortcuts();
    this.startInputProcessing();
  }

  private initializeInputHandlers(): void {
    // Register input event handlers
    this.registerHandler(InputEventType.KEY_PRESS, this.handleKeyPress.bind(this));
    this.registerHandler(InputEventType.KEY_DOWN, this.handleKeyDown.bind(this));
    this.registerHandler(InputEventType.KEY_UP, this.handleKeyUp.bind(this));
    this.registerHandler(InputEventType.MOUSE_CLICK, this.handleMouseClick.bind(this));
    this.registerHandler(InputEventType.MOUSE_SCROLL, this.handleMouseScroll.bind(this));
    this.registerHandler(InputEventType.PASTE, this.handlePaste.bind(this));
  }

  private setupKeyboardShortcuts(): void {
    // Register global keyboard shortcuts
    this.keyboardShortcuts.register('Ctrl+C', this.handleInterrupt.bind(this));
    this.keyboardShortcuts.register('Ctrl+Z', this.handleUndo.bind(this));
    this.keyboardShortcuts.register('Ctrl+Y', this.handleRedo.bind(this));
    this.keyboardShortcuts.register('Ctrl+L', this.handleClearScreen.bind(this));
    this.keyboardShortcuts.register('Ctrl+K', this.handleClearLine.bind(this));
    this.keyboardShortcuts.register('Ctrl+A', this.handleMoveToStart.bind(this));
    this.keyboardShortcuts.register('Ctrl+E', this.handleMoveToEnd.bind(this));
    this.keyboardShortcuts.register('Ctrl+F', this.handleForwardSearch.bind(this));
    this.keyboardShortcuts.register('Ctrl+R', this.handleReverseSearch.bind(this));
  }

  private startInputProcessing(): void {
    // Start processing input events
    this.terminalManager.on('data', this.processInput.bind(this));
    this.terminalManager.on('resize', this.handleTerminalResize.bind(this));
  }

  async createInput(config: InputConfig): Promise<InputInstance> {
    const inputId = generateInputId();
    
    const inputInstance: InputInstance = {
      id: inputId,
      type: config.type || 'text',
      value: config.value || '',
      cursorPosition: 0,
      selection: { start: 0, end: 0 },
      history: [],
      historyIndex: -1,
      suggestions: [],
      showSuggestions: false,
      suggestionIndex: 0,
      isValid: true,
      validationMessage: '',
      metadata: config.metadata || {},
      createdAt: new Date(),
      lastActivity: new Date()
    };

    // Register input instance
    this.activeInputs.set(inputId, inputInstance);

    // Setup input-specific handlers
    await this.setupInputHandlers(inputInstance, config);

    // Emit input created event
    this.eventEmitter.emit('input:created', inputInstance);

    return inputInstance;
  }

  private async setupInputHandlers(inputInstance: InputInstance, config: InputConfig): Promise<void> {
    // Setup type-specific handlers
    switch (inputInstance.type) {
      case 'text':
        await this.setupTextInputHandlers(inputInstance, config);
        break;
      case 'password':
        await this.setupPasswordInputHandlers(inputInstance, config);
        break;
      case 'multiline':
        await this.setupMultilineInputHandlers(inputInstance, config);
        break;
      case 'vim':
        await this.setupVimInputHandlers(inputInstance, config);
        break;
      case 'search':
        await this.setupSearchInputHandlers(inputInstance, config);
        break;
    }

    // Setup validation
    if (config.validator) {
      this.inputValidator.setValidator(inputInstance.id, config.validator);
    }

    // Setup auto-completion
    if (config.autoComplete) {
      this.autoCompleteManager.setProvider(inputInstance.id, config.autoComplete);
    }
  }

  private async setupTextInputHandlers(inputInstance: InputInstance, config: InputConfig): Promise<void> {
    // Text input specific handlers
    inputInstance.handlers = {
      onKeyPress: this.handleTextInputKeyPress.bind(this, inputInstance),
      onKeyDown: this.handleTextInputKeyDown.bind(this, inputInstance),
      onPaste: this.handleTextInputPaste.bind(this, inputInstance),
      onValidate: this.validateInput.bind(this, inputInstance)
    };
  }

  private async setupPasswordInputHandlers(inputInstance: InputInstance, config: InputConfig): Promise<void> {
    // Password input specific handlers (mask input)
    inputInstance.handlers = {
      onKeyPress: this.handlePasswordInputKeyPress.bind(this, inputInstance),
      onKeyDown: this.handlePasswordInputKeyDown.bind(this, inputInstance),
      onPaste: this.handlePasswordInputPaste.bind(this, inputInstance),
      onValidate: this.validateInput.bind(this, inputInstance)
    };
  }

  private async setupMultilineInputHandlers(inputInstance: InputInstance, config: InputConfig): Promise<void> {
    // Multiline input specific handlers
    inputInstance.handlers = {
      onKeyPress: this.handleMultilineInputKeyPress.bind(this, inputInstance),
      onKeyDown: this.handleMultilineInputKeyDown.bind(this, inputInstance),
      onPaste: this.handleMultilineInputPaste.bind(this, inputInstance),
      onValidate: this.validateInput.bind(this, inputInstance)
    };
  }

  private async setupVimInputHandlers(inputInstance: InputInstance, config: InputConfig): Promise<void> {
    // Vim input specific handlers
    inputInstance.handlers = {
      onKeyPress: this.handleVimInputKeyPress.bind(this, inputInstance),
      onKeyDown: this.handleVimInputKeyDown.bind(this, inputInstance),
      onPaste: this.handleVimInputPaste.bind(this, inputInstance),
      onValidate: this.validateInput.bind(this, inputInstance)
    };
  }

  private async setupSearchInputHandlers(inputInstance: InputInstance, config: InputConfig): Promise<void> {
    // Search input specific handlers
    inputInstance.handlers = {
      onKeyPress: this.handleSearchInputKeyPress.bind(this, inputInstance),
      onKeyDown: this.handleSearchInputKeyDown.bind(this, inputInstance),
      onPaste: this.handleSearchInputPaste.bind(this, inputInstance),
      onValidate: this.validateInput.bind(this, inputInstance)
    };
  }

  private processInput(data: Buffer): void {
    // Process terminal input data
    const input = this.parseInputData(data);
    
    // Find active input
    const activeInput = this.getActiveInput();
    if (!activeInput) return;

    // Handle input based on type
    this.handleInput(activeInput, input);
  }

  private parseInputData(data: Buffer): InputEvent {
    // Parse terminal input data into structured events
    const str = data.toString();
    const events: InputEvent[] = [];

    // Handle escape sequences
    if (str.startsWith('\x1b[')) {
      // CSI sequence
      const sequence = str.slice(2, -1);
      const code = str.charCodeAt(str.length - 1);
      
      events.push({
        type: InputEventType.KEY_DOWN,
        key: this.mapEscapeSequence(sequence, code),
        modifiers: this.parseModifiers(sequence),
        timestamp: new Date()
      });
    } else if (str === '\x1b') {
      // Escape key
      events.push({
        type: InputEventType.KEY_DOWN,
        key: 'Escape',
        modifiers: {},
        timestamp: new Date()
      });
    } else if (str.length === 1) {
      // Regular character
      events.push({
        type: InputEventType.KEY_PRESS,
        key: str,
        modifiers: {},
        timestamp: new Date()
      });
    } else {
      // Multiple characters
      for (let i = 0; i < str.length; i++) {
        events.push({
          type: InputEventType.KEY_PRESS,
          key: str[i],
          modifiers: {},
          timestamp: new Date()
        });
      }
    }

    return {
      events,
      raw: str
    };
  }

  private mapEscapeSequence(sequence: string, code: number): string {
    // Map escape sequences to key names
    const sequenceMap: Record<string, string> = {
      'A': 'ArrowUp',
      'B': 'ArrowDown',
      'C': 'ArrowRight',
      'D': 'ArrowLeft',
      'H': 'Home',
      'F': 'End',
      'Z': 'Tab',
      '[3~': 'Delete',
      '[2~': 'Insert',
      '[5~': 'PageUp',
      '[6~': 'PageDown'
    };

    return sequenceMap[sequence] || String.fromCharCode(code);
  }

  private parseModifiers(sequence: string): KeyboardModifiers {
    const modifiers: KeyboardModifiers = {
      ctrl: false,
      alt: false,
      shift: false,
      meta: false
    };

    if (sequence.includes('1;')) {
      // Modifier prefix
      const parts = sequence.split(';');
      const modifierCode = parseInt(parts[1]);
      
      modifiers.shift = !!(modifierCode & 1);
      modifiers.alt = !!(modifierCode & 2);
      modifiers.ctrl = !!(modifierCode & 4);
      modifiers.meta = !!(modifierCode & 8);
    }

    return modifiers;
  }

  private handleInput(inputInstance: InputInstance, inputEvent: InputEvent): void {
    // Update last activity
    inputInstance.lastActivity = new Date();

    // Process each event
    for (const event of inputEvent.events) {
      this.processInputEvent(inputInstance, event);
    }

    // Validate input
    if (inputInstance.handlers.onValidate) {
      const validation = inputInstance.handlers.onValidate(inputInstance.value);
      inputInstance.isValid = validation.isValid;
      inputInstance.validationMessage = validation.message || '';
    }

    // Emit input changed event
    this.eventEmitter.emit('input:changed', inputInstance);
  }

  private processInputEvent(inputInstance: InputInstance, event: KeyboardEvent): void {
    // Check keyboard shortcuts first
    if (this.keyboardShortcuts.handle(event)) {
      return;
    }

    // Handle based on event type
    switch (event.type) {
      case InputEventType.KEY_PRESS:
        if (inputInstance.handlers.onKeyPress) {
          inputInstance.handlers.onKeyPress(event);
        }
        break;
      case InputEventType.KEY_DOWN:
        if (inputInstance.handlers.onKeyDown) {
          inputInstance.handlers.onKeyDown(event);
        }
        break;
      case InputEventType.KEY_UP:
        if (inputInstance.handlers.onKeyUp) {
          inputInstance.handlers.onKeyUp(event);
        }
        break;
    }
  }

  private handleTextInputKeyPress(inputInstance: InputInstance, event: KeyboardEvent): void {
    const { key } = event;

    // Handle printable characters
    if (key.length === 1 && !event.modifiers.ctrl && !event.modifiers.alt) {
      this.insertText(inputInstance, key);
    }
  }

  private handleTextInputKeyDown(inputInstance: InputInstance, event: KeyboardEvent): void {
    const { key, modifiers } = event;

    switch (key) {
      case 'Backspace':
        this.deleteText(inputInstance, -1);
        break;
      case 'Delete':
        this.deleteText(inputInstance, 1);
        break;
      case 'ArrowLeft':
        this.moveCursor(inputInstance, -1, modifiers.shift);
        break;
      case 'ArrowRight':
        this.moveCursor(inputInstance, 1, modifiers.shift);
        break;
      case 'Home':
        this.moveCursorToStart(inputInstance, modifiers.shift);
        break;
      case 'End':
        this.moveCursorToEnd(inputInstance, modifiers.shift);
        break;
      case 'Enter':
        if (modifiers.ctrl) {
          this.submitInput(inputInstance);
        }
        break;
      case 'Tab':
        if (modifiers.shift) {
          this.handleShiftTab(inputInstance);
        } else {
          this.handleTab(inputInstance);
        }
        break;
      case 'Escape':
        this.handleEscape(inputInstance);
        break;
    }
  }

  private insertText(inputInstance: InputInstance, text: string): void {
    const { value, cursorPosition } = inputInstance;
    
    // Insert text at cursor position
    const newValue = value.slice(0, cursorPosition) + text + value.slice(cursorPosition);
    
    inputInstance.value = newValue;
    inputInstance.cursorPosition += text.length;
    
    // Clear selection
    inputInstance.selection = { start: inputInstance.cursorPosition, end: inputInstance.cursorPosition };
  }

  private deleteText(inputInstance: InputInstance, direction: number): void {
    const { value, cursorPosition, selection } = inputInstance;
    
    // Handle selection deletion
    if (selection.start !== selection.end) {
      const start = Math.min(selection.start, selection.end);
      const end = Math.max(selection.start, selection.end);
      
      inputInstance.value = value.slice(0, start) + value.slice(end);
      inputInstance.cursorPosition = start;
      inputInstance.selection = { start, end: start };
      return;
    }
    
    // Handle single character deletion
    if (direction === -1 && cursorPosition > 0) {
      // Backspace
      inputInstance.value = value.slice(0, cursorPosition - 1) + value.slice(cursorPosition);
      inputInstance.cursorPosition--;
    } else if (direction === 1 && cursorPosition < value.length) {
      // Delete
      inputInstance.value = value.slice(0, cursorPosition) + value.slice(cursorPosition + 1);
    }
  }

  private moveCursor(inputInstance: InputInstance, direction: number, shift: boolean): void {
    const { value, cursorPosition, selection } = inputInstance;
    
    let newPosition = cursorPosition + direction;
    newPosition = Math.max(0, Math.min(value.length, newPosition));
    
    if (shift) {
      // Extend selection
      const start = selection.start;
      const end = newPosition;
      
      inputInstance.selection = { start, end };
    } else {
      // Move cursor without selection
      inputInstance.cursorPosition = newPosition;
      inputInstance.selection = { start: newPosition, end: newPosition };
    }
  }

  private moveCursorToStart(inputInstance: InputInstance, shift: boolean): void {
    if (shift) {
      inputInstance.selection = { start: 0, end: inputInstance.cursorPosition };
    } else {
      inputInstance.cursorPosition = 0;
      inputInstance.selection = { start: 0, end: 0 };
    }
  }

  private moveCursorToEnd(inputInstance: InputInstance, shift: boolean): void {
    const endPosition = inputInstance.value.length;
    
    if (shift) {
      inputInstance.selection = { start: inputInstance.cursorPosition, end: endPosition };
    } else {
      inputInstance.cursorPosition = endPosition;
      inputInstance.selection = { start: endPosition, end: endPosition };
    }
  }

  private handleTab(inputInstance: InputInstance): void {
    // Handle tab completion
    const suggestions = this.autoCompleteManager.getSuggestions(inputInstance.id, inputInstance.value);
    
    if (suggestions.length > 0) {
      inputInstance.suggestions = suggestions;
      inputInstance.showSuggestions = true;
      inputInstance.suggestionIndex = 0;
    } else {
      // Insert tab character
      this.insertText(inputInstance, '\t');
    }
  }

  private handleShiftTab(inputInstance: InputInstance): void {
    // Navigate suggestions backward
    if (inputInstance.showSuggestions && inputInstance.suggestions.length > 0) {
      inputInstance.suggestionIndex = (inputInstance.suggestionIndex - 1 + inputInstance.suggestions.length) % inputInstance.suggestions.length;
    }
  }

  private handleEscape(inputInstance: InputInstance): void {
    // Clear suggestions and selection
    inputInstance.showSuggestions = false;
    inputInstance.suggestions = [];
    inputInstance.suggestionIndex = 0;
    inputInstance.selection = { start: inputInstance.cursorPosition, end: inputInstance.cursorPosition };
  }

  private submitInput(inputInstance: InputInstance): void {
    // Add to history
    inputInstance.history.push(inputInstance.value);
    inputInstance.historyIndex = inputInstance.history.length - 1;
    
    // Emit submit event
    this.eventEmitter.emit('input:submit', {
      inputId: inputInstance.id,
      value: inputInstance.value,
      timestamp: new Date()
    });
    
    // Clear input
    inputInstance.value = '';
    inputInstance.cursorPosition = 0;
    inputInstance.selection = { start: 0, end: 0 };
  }

  private validateInput(value: string): ValidationResult {
    // Get validator for input
    const validator = this.inputValidator.getValidator(this.getActiveInput()?.id);
    
    if (!validator) {
      return { isValid: true, message: '' };
    }
    
    return validator.validate(value);
  }

  private getActiveInput(): InputInstance | null {
    // Find the most recently active input
    const inputs = Array.from(this.activeInputs.values());
    return inputs.sort((a, b) => b.lastActivity.getTime() - a.lastActivity.getTime())[0] || null;
  }

  private handleInterrupt(): void {
    // Handle Ctrl+C interrupt
    this.eventEmitter.emit('input:interrupt', {
      timestamp: new Date()
    });
  }

  private handleUndo(): void {
    const activeInput = this.getActiveInput();
    if (!activeInput) return;
    
    if (activeInput.historyIndex > 0) {
      activeInput.historyIndex--;
      activeInput.value = activeInput.history[activeInput.historyIndex];
      activeInput.cursorPosition = activeInput.value.length;
    }
  }

  private handleRedo(): void {
    const activeInput = this.getActiveInput();
    if (!activeInput) return;
    
    if (activeInput.historyIndex < activeInput.history.length - 1) {
      activeInput.historyIndex++;
      activeInput.value = activeInput.history[activeInput.historyIndex];
      activeInput.cursorPosition = activeInput.value.length;
    }
  }

  private handleClearScreen(): void {
    // Clear terminal screen
    this.terminalManager.clear();
  }

  private handleClearLine(): void {
    const activeInput = this.getActiveInput();
    if (!activeInput) return;
    
    activeInput.value = '';
    activeInput.cursorPosition = 0;
    activeInput.selection = { start: 0, end: 0 };
  }

  private handleMoveToStart(): void {
    const activeInput = this.getActiveInput();
    if (!activeInput) return;
    
    this.moveCursorToStart(activeInput, false);
  }

  private handleMoveToEnd(): void {
    const activeInput = this.getActiveInput();
    if (!activeInput) return;
    
    this.moveCursorToEnd(activeInput, false);
  }

  private handleForwardSearch(): void {
    // Initiate forward search
    this.eventEmitter.emit('input:search', {
      direction: 'forward',
      timestamp: new Date()
    });
  }

  private handleReverseSearch(): void {
    // Initiate reverse search
    this.eventEmitter.emit('input:search', {
      direction: 'reverse',
      timestamp: new Date()
    });
  }

  private handleTerminalResize(): void {
    // Handle terminal resize
    this.eventEmitter.emit('terminal:resize', {
      size: this.terminalManager.getSize(),
      timestamp: new Date()
    });
  }

  registerHandler(eventType: InputEventType, handler: InputHandler): void {
    const handlers = this.inputHandlers.get(eventType) || [];
    handlers.push(handler);
    this.inputHandlers.set(eventType, handlers);
  }

  unregisterHandler(eventType: InputEventType, handler: InputHandler): void {
    const handlers = this.inputHandlers.get(eventType) || [];
    const index = handlers.indexOf(handler);
    if (index > -1) {
      handlers.splice(index, 1);
      this.inputHandlers.set(eventType, handlers);
    }
  }

  getInput(inputId: string): InputInstance | undefined {
    return this.activeInputs.get(inputId);
  }

  getAllInputs(): InputInstance[] {
    return Array.from(this.activeInputs.values());
  }

  async destroyInput(inputId: string): Promise<void> {
    const input = this.activeInputs.get(inputId);
    if (!input) return;

    // Cleanup auto-completion
    this.autoCompleteManager.removeProvider(inputId);

    // Cleanup validation
    this.inputValidator.removeValidator(inputId);

    // Remove from active inputs
    this.activeInputs.delete(inputId);

    // Emit input destroyed event
    this.eventEmitter.emit('input:destroyed', input);
  }
}
```

## Auto-Complete System

### Auto-Complete Manager
```typescript
// Auto-completion system for inputs
export class AutoCompleteManager {
  private providers = new Map<string, AutoCompleteProvider>();
  private suggestionCache = new Map<string, Suggestion[]>();
  private cacheTimeout = 300000; // 5 minutes

  constructor() {
    this.setupDefaultProviders();
  }

  private setupDefaultProviders(): void {
    // File path completion
    this.registerProvider('file', new FilePathProvider());
    
    // Command completion
    this.registerProvider('command', new CommandProvider());
    
    // Word completion
    this.registerProvider('word', new WordProvider());
    
    // Emoji completion
    this.registerProvider('emoji', new EmojiProvider());
  }

  registerProvider(name: string, provider: AutoCompleteProvider): void {
    this.providers.set(name, provider);
  }

  setProvider(inputId: string, config: AutoCompleteConfig): void {
    const provider = this.providers.get(config.type);
    if (!provider) {
      throw new Error(`Auto-complete provider not found: ${config.type}`);
    }

    this.providers.set(inputId, provider);
  }

  removeProvider(inputId: string): void {
    this.providers.delete(inputId);
  }

  getSuggestions(inputId: string, value: string): Suggestion[] {
    const provider = this.providers.get(inputId);
    if (!provider) return [];

    // Check cache first
    const cacheKey = `${inputId}:${value}`;
    const cached = this.suggestionCache.get(cacheKey);
    if (cached) {
      return cached;
    }

    // Get suggestions from provider
    const suggestions = provider.getSuggestions(value);
    
    // Cache suggestions
    this.suggestionCache.set(cacheKey, suggestions);
    
    // Set cache expiration
    setTimeout(() => {
      this.suggestionCache.delete(cacheKey);
    }, this.cacheTimeout);

    return suggestions;
  }

  applySuggestion(inputId: string, suggestion: Suggestion): string {
    const provider = this.providers.get(inputId);
    if (!provider) return '';

    return provider.applySuggestion(suggestion);
  }
}
```

### File Path Provider
```typescript
// File path auto-completion provider
export class FilePathProvider implements AutoCompleteProvider {
  private fileCache = new Map<string, FileInfo[]>();
  private cacheTimeout = 60000; // 1 minute

  getSuggestions(value: string): Suggestion[] {
    const suggestions: Suggestion[] = [];
    
    // Extract path from value
    const pathMatch = value.match(/([^\s]*\/[^\s]*)$/);
    if (!pathMatch) return suggestions;

    const currentPath = pathMatch[1];
    const directory = this.getDirectory(currentPath);
    const prefix = this.getPrefix(currentPath);

    // Get files in directory
    const files = this.getFiles(directory);
    
    // Filter files by prefix
    const matchingFiles = files.filter(file => 
      file.name.startsWith(prefix)
    );

    // Create suggestions
    for (const file of matchingFiles) {
      suggestions.push({
        text: file.name,
        description: file.isDirectory ? 'Directory' : 'File',
        type: file.isDirectory ? 'directory' : 'file',
        value: this.buildPath(directory, file.name),
        icon: file.isDirectory ? '📁' : '📄'
      });
    }

    // Sort suggestions
    suggestions.sort((a, b) => {
      // Directories first
      if (a.type === 'directory' && b.type !== 'directory') return -1;
      if (a.type !== 'directory' && b.type === 'directory') return 1;
      
      // Then alphabetically
      return a.text.localeCompare(b.text);
    });

    return suggestions.slice(0, 10); // Limit to 10 suggestions
  }

  applySuggestion(suggestion: Suggestion): string {
    return suggestion.value;
  }

  private getDirectory(path: string): string {
    // Extract directory from path
    const lastSlash = path.lastIndexOf('/');
    return lastSlash === -1 ? '.' : path.slice(0, lastSlash);
  }

  private getPrefix(path: string): string {
    // Extract prefix from path
    const lastSlash = path.lastIndexOf('/');
    return lastSlash === -1 ? path : path.slice(lastSlash + 1);
  }

  private getFiles(directory: string): FileInfo[] {
    // Check cache first
    const cached = this.fileCache.get(directory);
    if (cached) return cached;

    try {
      // Read directory
      const files = fs.readdirSync(directory, { withFileTypes: true });
      
      const fileInfos: FileInfo[] = files.map(file => ({
        name: file.name,
        isDirectory: file.isDirectory(),
        size: file.isFile() ? file.size : 0,
        modified: file.mtime
      }));

      // Cache results
      this.fileCache.set(directory, fileInfos);
      
      // Set cache expiration
      setTimeout(() => {
        this.fileCache.delete(directory);
      }, this.cacheTimeout);

      return fileInfos;
    } catch (error) {
      return [];
    }
  }

  private buildPath(directory: string, filename: string): string {
    if (directory === '.') {
      return filename;
    }
    return `${directory}/${filename}`;
  }
}

interface FileInfo {
  name: string;
  isDirectory: boolean;
  size: number;
  modified: Date;
}
```

### Command Provider
```typescript
// Command auto-completion provider
export class CommandProvider implements AutoCompleteProvider {
  private commands = new Map<string, CommandInfo>();
  private commandHistory = new Set<string>();

  constructor() {
    this.initializeCommands();
  }

  private initializeCommands(): void {
    // Register common commands
    this.registerCommand('ls', {
      name: 'ls',
      description: 'List directory contents',
      usage: 'ls [options] [directory]',
      options: [
        { name: '-a', description: 'Show all files' },
        { name: '-l', description: 'Long format' },
        { name: '-h', description: 'Human readable sizes' }
      ]
    });

    this.registerCommand('cd', {
      name: 'cd',
      description: 'Change directory',
      usage: 'cd [directory]',
      options: []
    });

    this.registerCommand('git', {
      name: 'git',
      description: 'Git version control',
      usage: 'git <command> [options]',
      options: [
        { name: 'status', description: 'Show repository status' },
        { name: 'add', description: 'Add files to staging' },
        { name: 'commit', description: 'Create commit' },
        { name: 'push', description: 'Push to remote' },
        { name: 'pull', description: 'Pull from remote' }
      ]
    });

    // Add more commands...
  }

  registerCommand(name: string, info: CommandInfo): void {
    this.commands.set(name, info);
  }

  getSuggestions(value: string): Suggestion[] {
    const suggestions: Suggestion[] = [];
    
    // Extract command from value
    const commandMatch = value.match(/^(\w+)/);
    if (!commandMatch) return suggestions;

    const currentCommand = commandMatch[1];
    const args = value.slice(currentCommand.length).trim();

    // Get matching commands
    const matchingCommands = Array.from(this.commands.keys())
      .filter(cmd => cmd.startsWith(currentCommand));

    for (const command of matchingCommands) {
      const info = this.commands.get(command)!;
      
      suggestions.push({
        text: command,
        description: info.description,
        type: 'command',
        value: command,
        icon: '⚡'
      });
    }

    // Add command suggestions if command is complete
    if (this.commands.has(currentCommand) && args) {
      const commandInfo = this.commands.get(currentCommand)!;
      
      // Add options
      for (const option of commandInfo.options) {
        if (option.name.startsWith(args)) {
          suggestions.push({
            text: option.name,
            description: option.description,
            type: 'option',
            value: `${currentCommand} ${option.name}`,
            icon: '⚙️'
          });
        }
      }
    }

    // Sort suggestions
    suggestions.sort((a, b) => {
      // Commands first
      if (a.type === 'command' && b.type !== 'command') return -1;
      if (a.type !== 'command' && b.type === 'command') return 1;
      
      // Then by relevance (history first)
      const aInHistory = this.commandHistory.has(a.text);
      const bInHistory = this.commandHistory.has(b.text);
      
      if (aInHistory && !bInHistory) return -1;
      if (!aInHistory && bInHistory) return 1;
      
      // Then alphabetically
      return a.text.localeCompare(b.text);
    });

    return suggestions.slice(0, 10);
  }

  applySuggestion(suggestion: Suggestion): string {
    // Add to history
    if (suggestion.type === 'command') {
      this.commandHistory.add(suggestion.text);
    }

    return suggestion.value;
  }
}

interface CommandInfo {
  name: string;
  description: string;
  usage: string;
  options: CommandOption[];
}

interface CommandOption {
  name: string;
  description: string;
}
```

## Input Validation

### Input Validator
```typescript
// Input validation system
export class InputValidator {
  private validators = new Map<string, ValidationRule[]>();
  private validationCache = new Map<string, ValidationResult>();

  setValidator(inputId: string, config: ValidationConfig): void {
    const rules: ValidationRule[] = [];

    // Convert validation config to rules
    if (config.required) {
      rules.push(new RequiredRule());
    }

    if (config.minLength) {
      rules.push(new MinLengthRule(config.minLength));
    }

    if (config.maxLength) {
      rules.push(new MaxLengthRule(config.maxLength));
    }

    if (config.pattern) {
      rules.push(new PatternRule(config.pattern));
    }

    if (config.custom) {
      rules.push(new CustomRule(config.custom));
    }

    this.validators.set(inputId, rules);
  }

  removeValidator(inputId: string): void {
    this.validators.delete(inputId);
  }

  validate(inputId: string, value: string): ValidationResult {
    // Check cache first
    const cacheKey = `${inputId}:${value}`;
    const cached = this.validationCache.get(cacheKey);
    if (cached) {
      return cached;
    }

    const rules = this.validators.get(inputId);
    if (!rules) {
      return { isValid: true, message: '' };
    }

    const result: ValidationResult = {
      isValid: true,
      message: '',
      errors: []
    };

    // Apply all rules
    for (const rule of rules) {
      const ruleResult = rule.validate(value);
      
      if (!ruleResult.isValid) {
        result.isValid = false;
        result.errors.push(ruleResult.message);
        
        if (!result.message) {
          result.message = ruleResult.message;
        }
      }
    }

    // Cache result
    this.validationCache.set(cacheKey, result);

    return result;
  }

  clearCache(): void {
    this.validationCache.clear();
  }
}

// Validation rules
export class RequiredRule implements ValidationRule {
  validate(value: string): ValidationResult {
    const isValid = value.trim().length > 0;
    return {
      isValid,
      message: isValid ? '' : 'This field is required'
    };
  }
}

export class MinLengthRule implements ValidationRule {
  constructor(private minLength: number) {}

  validate(value: string): ValidationResult {
    const isValid = value.length >= this.minLength;
    return {
      isValid,
      message: isValid ? '' : `Minimum length is ${this.minLength} characters`
    };
  }
}

export class MaxLengthRule implements ValidationRule {
  constructor(private maxLength: number) {}

  validate(value: string): ValidationResult {
    const isValid = value.length <= this.maxLength;
    return {
      isValid,
      message: isValid ? '' : `Maximum length is ${this.maxLength} characters`
    };
  }
}

export class PatternRule implements ValidationRule {
  constructor(private pattern: RegExp) {}

  validate(value: string): ValidationResult {
    const isValid = this.pattern.test(value);
    return {
      isValid,
      message: isValid ? '' : 'Invalid format'
    };
  }
}

export class CustomRule implements ValidationRule {
  constructor(private validator: (value: string) => ValidationResult) {}

  validate(value: string): ValidationResult {
    return this.validator(value);
  }
}

interface ValidationRule {
  validate(value: string): ValidationResult;
}
```

## Research Implications

### 1. Input Architecture
- **Multi-Modal Input**: Support for various input types and modes
- **Event-Driven Design**: Comprehensive event handling system
- **Keyboard Shortcuts**: Extensive keyboard shortcut support
- **Real-time Processing**: Efficient input processing and validation

### 2. Auto-Complete System
- **Provider-Based Architecture**: Modular auto-completion providers
- **Intelligent Caching**: Performance optimization through caching
- **Context-Aware Suggestions**: Context-sensitive completion
- **Extensible Framework**: Easy addition of new providers

### 3. Validation System
- **Rule-Based Validation**: Flexible validation rule system
- **Real-time Feedback**: Immediate validation feedback
- **Caching Optimization**: Validation result caching
- **Custom Validation**: Support for custom validation logic

---

**File Reference**: `restored-src/src/components/input/`, `restored-src/src/components/TextInput.tsx`  
**Analysis Confidence**: High (direct source observation)  
**Related Components**: `components/ink/`, `components/design-system/`, `utils/input/`

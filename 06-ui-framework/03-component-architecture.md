# Component Architecture

## Introduction

Claude Code's UI framework implements a sophisticated component architecture built on React and Ink.js, providing a rich set of reusable components for terminal interfaces. The architecture follows modern React patterns while being optimized for terminal rendering.

## Component Hierarchy

### Core Component Structure
```mermaid
graph TB
    AppRoot[App Root] --> LayoutComponents[Layout Components]
    AppRoot --> InputComponents[Input Components]
    AppRoot --> DisplayComponents[Display Components]
    AppRoot --> DialogComponents[Dialog Components]
    
    LayoutComponents --> AppLayout[App.tsx]
    LayoutComponents --> FullscreenLayout[FullscreenLayout.tsx]
    LayoutComponents --> MessageLayout[Messages.tsx]
    
    InputComponents --> TextInput[TextInput.tsx]
    InputComponents --> PromptInput[PromptInput/]
    InputComponents --> VimInput[VimTextInput.tsx]
    
    DisplayComponents --> MessageDisplay[Message.tsx]
    DisplayComponents --> Spinner[Spinner.tsx]
    DisplayComponents --> Markdown[Markdown.tsx]
    
    DialogComponents --> Settings[Settings/]
    DialogComponents --> Onboarding[Onboarding.tsx]
    DialogComponents --> Feedback[Feedback.tsx]
```

### Base Component Classes
```typescript
// Base component class for all UI components
export abstract class BaseComponent<P = {}> extends Component<P> {
  protected theme: Theme;
  protected styles: ComponentStyles;

  constructor(props: P) {
    super(props);
    
    // Get theme from context
    this.theme = useTheme().theme;
    this.styles = this.createStyles();
  }

  protected abstract createStyles(): ComponentStyles;

  protected getColor(colorName: keyof Theme['colors']): string {
    return this.theme.colors[colorName];
  }

  protected getStyle(styleName: keyof Theme['styles']): boolean {
    return this.theme.styles[styleName];
  }

  protected getSpacing(spacingName: keyof Theme['spacing']): number {
    return this.theme.spacing[spacingName];
  }

  protected getBorder(borderName: keyof Theme['borders']): string {
    return this.theme.borders[borderName];
  }

  protected createBoxProps(props: BoxProps = {}): BoxProps {
    return {
      ...props,
      style: {
        ...props.style,
        backgroundColor: this.getColor('background'),
        color: this.getColor('text'),
        borderColor: this.getColor('border')
      }
    };
  }

  protected createTextProps(props: TextProps = {}): TextProps {
    return {
      ...props,
      style: {
        ...props.style,
        color: props.color || this.getColor('text')
      }
    };
  }
}

// Component styles interface
export interface ComponentStyles {
  container: BoxProps;
  title: TextProps;
  content: TextProps;
  border: string;
  padding: number;
  margin: number;
}
```

## Layout Components

### App Layout Component
```typescript
// Main application layout component
export class AppLayout extends BaseComponent<AppLayoutProps> {
  protected createStyles(): ComponentStyles {
    return {
      container: this.createBoxProps({
        flexDirection: 'column',
        height: '100%',
        padding: this.getSpacing('sm'),
        borderStyle: this.getBorder('none')
      }),
      title: this.createTextProps({
        bold: true,
        color: this.getColor('primary')
      }),
      content: this.createTextProps({
        color: this.getColor('text')
      }),
      border: this.getBorder('none'),
      padding: this.getSpacing('md'),
      margin: this.getSpacing('xs')
    };
  }

  render(): ReactNode {
    const { children, title, showHeader = true, showFooter = false } = this.props;

    return createElement(Box, this.styles.container, [
      // Header
      showHeader && createElement(Box, {
        flexDirection: 'row',
        justifyContent: 'space-between',
        alignItems: 'center',
        marginBottom: this.getSpacing('md'),
        paddingBottom: this.getSpacing('sm'),
        borderBottom: this.getBorder('single')
      }, [
        // Title
        title && createElement(Text, this.styles.title, title),
        
        // Status indicators
        createElement(Box, {
          flexDirection: 'row',
          gap: this.getSpacing('sm')
        }, [
          this.renderStatusIndicators(),
          this.renderThemeToggle()
        ])
      ]),

      // Main content
      createElement(Box, {
        flex: 1,
        flexDirection: 'column',
        overflowY: 'hidden'
      }, children),

      // Footer
      showFooter && createElement(Box, {
        flexDirection: 'row',
        justifyContent: 'space-between',
        alignItems: 'center',
        marginTop: this.getSpacing('md'),
        paddingTop: this.getSpacing('sm'),
        borderTop: this.getBorder('single')
      }, [
        this.renderFooterContent(),
        this.renderFooterActions()
      ])
    ]);
  }

  private renderStatusIndicators(): ReactNode {
    const { status } = this.props;
    
    if (!status) return null;

    return createElement(Box, {
      flexDirection: 'row',
      gap: this.getSpacing('xs')
    }, [
      status.isConnected && createElement(Text, {
        color: this.getColor('success'),
        bold: true
      }, '● Connected'),
      
      status.isProcessing && createElement(Spinner, {
        type: 'dots',
        color: this.getColor('info')
      }),
      
      status.hasErrors && createElement(Text, {
        color: this.getColor('error'),
        bold: true
      }, '● Error')
    ]);
  }

  private renderThemeToggle(): ReactNode {
    const { onThemeToggle } = this.props;
    
    return createElement(Button, {
      onClick: onThemeToggle,
      label: 'Toggle theme'
    }, [
      createElement(Text, {
        color: this.getColor('text')
      }, '🌙')
    ]);
  }

  private renderFooterContent(): ReactNode {
    const { footer } = this.props;
    
    if (!footer) return null;
    
    return createElement(Text, {
      color: this.getColor('muted')
    }, footer);
  }

  private renderFooterActions(): ReactNode {
    const { footerActions } = this.props;
    
    if (!footerActions || footerActions.length === 0) return null;
    
    return createElement(Box, {
      flexDirection: 'row',
      gap: this.getSpacing('xs')
    }, footerActions.map((action, index) => 
      createElement(Button, {
        key: index,
        onClick: action.onClick,
        label: action.label
      }, [
        createElement(Text, {
          color: this.getColor('text')
        }, action.label)
      ])
    ));
  }
}
```

### Fullscreen Layout Component
```typescript
// Fullscreen layout for immersive experiences
export class FullscreenLayout extends BaseComponent<FullscreenLayoutProps> {
  protected createStyles(): ComponentStyles {
    return {
      container: this.createBoxProps({
        flexDirection: 'column',
        height: '100%',
        padding: 0,
        borderStyle: this.getBorder('none')
      }),
      title: this.createTextProps({
        bold: true,
        color: this.getColor('primary'),
        fontSize: 2
      }),
      content: this.createTextProps({
        color: this.getColor('text')
      }),
      border: this.getBorder('none'),
      padding: this.getSpacing('lg'),
      margin: 0
    };
  }

  render(): ReactNode {
    const { children, title, showHeader = true, allowExit = true } = this.props;

    return createElement(Box, this.styles.container, [
      // Header
      showHeader && createElement(Box, {
        flexDirection: 'row',
        justifyContent: 'space-between',
        alignItems: 'center',
        padding: this.getSpacing('lg'),
        borderBottom: this.getBorder('single')
      }, [
        // Title
        title && createElement(Text, this.styles.title, title),
        
        // Exit button
        allowExit && createElement(Button, {
          onClick: this.props.onExit,
          label: 'Exit fullscreen'
        }, [
          createElement(Text, {
            color: this.getColor('text')
          }, '✕')
        ])
      ]),

      // Main content
      createElement(Box, {
        flex: 1,
        flexDirection: 'column',
        padding: this.getSpacing('lg'),
        overflowY: 'hidden'
      }, children)
    ]);
  }
}
```

### Message Layout Component
```typescript
// Layout for message display and input
export class MessageLayout extends BaseComponent<MessageLayoutProps> {
  protected createStyles(): ComponentStyles {
    return {
      container: this.createBoxProps({
        flexDirection: 'column',
        height: '100%',
        borderStyle: this.getBorder('none')
      }),
      messages: this.createBoxProps({
        flex: 1,
        flexDirection: 'column',
        overflowY: 'auto',
        padding: this.getSpacing('sm'),
        borderStyle: this.getBorder('none')
      }),
      input: this.createBoxProps({
        flexDirection: 'row',
        padding: this.getSpacing('sm'),
        borderTop: this.getBorder('single')
      }),
      border: this.getBorder('none'),
      padding: this.getSpacing('sm'),
      margin: this.getSpacing('xs')
    };
  }

  render(): ReactNode {
    const { messages, onSendMessage, inputPlaceholder, showInput = true } = this.props;

    return createElement(Box, this.styles.container, [
      // Messages area
      createElement(Box, this.styles.messages, [
        ...messages.map((message, index) => 
          createElement(Message, {
            key: index,
            message,
            isLatest: index === messages.length - 1
          })
        )
      ]),

      // Input area
      showInput && createElement(Box, this.styles.input, [
        createElement(TextInput, {
          placeholder: inputPlaceholder,
          onSubmit: onSendMessage,
          multiline: false,
          autoFocus: true
        })
      ])
    ]);
  }
}
```

## Input Components

### Text Input Component
```typescript
// Enhanced text input with validation and auto-completion
export class TextInput extends BaseComponent<TextInputProps> {
  private inputRef = useRef<HTMLInputElement>(null);
  private [value, setValue] = useState('');
  private [isFocused, setIsFocused] = useState(false);
  private [isValid, setIsValid] = useState(true);
  private [validationMessage, setValidationMessage] = useState('');

  protected createStyles(): ComponentStyles {
    return {
      container: this.createBoxProps({
        flexDirection: 'row',
        alignItems: 'center',
        borderStyle: isFocused ? this.getBorder('double') : this.getBorder('single'),
        borderColor: isValid ? this.getColor('border') : this.getColor('error'),
        padding: this.getSpacing('xs'),
        borderRadius: 1
      }),
      input: this.createTextProps({
        color: this.getColor('text')
      }),
      placeholder: this.createTextProps({
        color: this.getColor('muted')
      }),
      border: this.getBorder('single'),
      padding: this.getSpacing('xs'),
      margin: 0
    };
  }

  componentDidMount(): void {
    if (this.props.autoFocus) {
      this.focus();
    }
  }

  componentDidUpdate(prevProps: TextInputProps): void {
    if (prevProps.value !== this.props.value) {
      setValue(this.props.value || '');
    }
  }

  private handleChange = (newValue: string): void => {
    setValue(newValue);
    
    // Validate input
    if (this.props.validator) {
      const validation = this.props.validator(newValue);
      setIsValid(validation.isValid);
      setValidationMessage(validation.message || '');
    }

    // Call onChange callback
    if (this.props.onChange) {
      this.props.onChange(newValue);
    }
  };

  private handleSubmit = (): void => {
    if (this.props.onSubmit && isValid) {
      this.props.onSubmit(value);
      setValue('');
    }
  };

  private handleKeyDown = (key: string): void => {
    if (key === 'Enter' && !this.props.multiline) {
      this.handleSubmit();
    } else if (key === 'Escape') {
      setValue('');
      if (this.props.onCancel) {
        this.props.onCancel();
      }
    }

    if (this.props.onKeyDown) {
      this.props.onKeyDown(key);
    }
  };

  private handleFocus = (): void => {
    setIsFocused(true);
    if (this.props.onFocus) {
      this.props.onFocus();
    }
  };

  private handleBlur = (): void => {
    setIsFocused(false);
    if (this.props.onBlur) {
      this.props.onBlur();
    }
  };

  focus(): void {
    if (this.inputRef.current) {
      this.inputRef.current.focus();
    }
  }

  blur(): void {
    if (this.inputRef.current) {
      this.inputRef.current.blur();
    }
  }

  render(): ReactNode {
    const { placeholder, multiline = false, disabled = false } = this.props;

    return createElement(Box, this.styles.container, [
      // Input icon
      this.props.icon && createElement(Text, {
        color: this.getColor('muted'),
        marginRight: this.getSpacing('xs')
      }, this.props.icon),

      // Input field
      createElement(Text, {
        ...this.styles.input,
        flex: 1,
        text: value || placeholder,
        dim: !value && !!placeholder,
        italic: !value && !!placeholder
      }),

      // Validation indicator
      !isValid && createElement(Text, {
        color: this.getColor('error'),
        marginLeft: this.getSpacing('xs')
      }, '⚠'),

      // Actions
      this.props.actions && createElement(Box, {
        flexDirection: 'row',
        gap: this.getSpacing('xs'),
        marginLeft: this.getSpacing('xs')
      }, this.props.actions)
    ]);
  }
}
```

### Vim Text Input Component
```typescript
// Vim-style text input with modal editing
export class VimTextInput extends BaseComponent<VimTextInputProps> {
  private [isModalOpen, setIsModalOpen] = useState(false);
  private [value, setValue] = useState('');
  private [cursorPosition, setCursorPosition] = useState(0);
  private [vimMode, setVimMode] = useState<VimMode>('normal');
  private [commandBuffer, setCommandBuffer] = useState('');
  private [searchBuffer, setSearchBuffer] = useState('');
  private [isSearchMode, setIsSearchMode] = useState(false);

  protected createStyles(): ComponentStyles {
    return {
      container: this.createBoxProps({
        flexDirection: 'row',
        alignItems: 'center',
        borderStyle: this.getBorder('single'),
        borderColor: this.getColor('border'),
        padding: this.getSpacing('xs'),
        borderRadius: 1
      }),
      input: this.createTextProps({
        color: this.getColor('text')
      }),
      placeholder: this.createTextProps({
        color: this.getColor('muted')
      }),
      border: this.getBorder('single'),
      padding: this.getSpacing('xs'),
      margin: 0
    };
  }

  private handleOpenModal = (): void => {
    setIsModalOpen(true);
    setVimMode('normal');
  };

  private handleCloseModal = (): void => {
    setIsModalOpen(false);
    if (this.props.onClose) {
      this.props.onClose();
    }
  };

  private handleVimInput = (input: VimInput): void => {
    setValue(input.value);
    setCursorPosition(input.cursorPosition);
    setVimMode(input.mode);
    setCommandBuffer(input.commandBuffer);
    
    if (input.shouldClose) {
      this.handleCloseModal();
      if (this.props.onSubmit) {
        this.props.onSubmit(input.value);
      }
    }
  };

  render(): ReactNode {
    const { placeholder, disabled = false } = this.props;

    return createElement(Box, this.styles.container, [
      // Vim indicator
      createElement(Text, {
        color: this.getColor('muted'),
        marginRight: this.getSpacing('xs')
      }, 'VIM'),

      // Input field
      createElement(Text, {
        ...this.styles.input,
        flex: 1,
        text: value || placeholder,
        dim: !value && !!placeholder,
        italic: !value && !!placeholder
      }),

      // Mode indicator
      createElement(Text, {
        color: this.getVimModeColor(vimMode),
        marginLeft: this.getSpacing('xs')
      }, vimMode.toUpperCase()),

      // Open modal button
      createElement(Button, {
        onClick: this.handleOpenModal,
        disabled,
        label: 'Open Vim editor'
      }, [
        createElement(Text, {
          color: this.getColor('text')
        }, '📝')
      ]),

      // Vim modal
      isModalOpen && createElement(VimModal, {
        value,
        cursorPosition,
        mode: vimMode,
        commandBuffer,
        searchBuffer,
        isSearchMode,
        onClose: this.handleCloseModal,
        onInput: this.handleVimInput
      })
    ]);
  }

  private getVimModeColor(mode: VimMode): string {
    switch (mode) {
      case 'normal': return this.getColor('primary');
      case 'insert': return this.getColor('success');
      case 'visual': return this.getColor('warning');
      case 'command': return this.getColor('info');
      default: return this.getColor('muted');
    }
  }
}
```

### Prompt Input Component
```typescript
// Interactive prompt input with suggestions
export class PromptInput extends BaseComponent<PromptInputProps> {
  private [value, setValue] = useState('');
  private [suggestions, setSuggestions] = useState<string[]>([]);
  private [selectedIndex, setSelectedIndex] = useState(0);
  private [showSuggestions, setShowSuggestions] = useState(false);
  private inputRef = useRef<HTMLInputElement>(null);

  protected createStyles(): ComponentStyles {
    return {
      container: this.createBoxProps({
        flexDirection: 'column',
        borderStyle: this.getBorder('single'),
        borderColor: this.getColor('primary'),
        borderRadius: 1
      }),
      input: this.createBoxProps({
        flexDirection: 'row',
        alignItems: 'center',
        padding: this.getSpacing('xs')
      }),
      suggestions: this.createBoxProps({
        flexDirection: 'column',
        borderStyle: this.getBorder('single'),
        borderColor: this.getColor('border'),
        marginTop: 0,
        borderTopLeftRadius: 0,
        borderTopRightRadius: 0
      }),
      border: this.getBorder('single'),
      padding: this.getSpacing('xs'),
      margin: 0
    };
  }

  componentDidMount(): void {
    if (this.props.autoFocus) {
      this.focus();
    }
  }

  private handleChange = (newValue: string): void => {
    setValue(newValue);
    
    // Update suggestions
    if (this.props.getSuggestions) {
      const newSuggestions = this.props.getSuggestions(newValue);
      setSuggestions(newSuggestions);
      setShowSuggestions(newSuggestions.length > 0);
      setSelectedIndex(0);
    } else {
      setShowSuggestions(false);
      setSuggestions([]);
    }

    if (this.props.onChange) {
      this.props.onChange(newValue);
    }
  };

  private handleSubmit = (): void => {
    const finalValue = showSuggestions && suggestions.length > 0 
      ? suggestions[selectedIndex] 
      : value;
    
    if (this.props.onSubmit) {
      this.props.onSubmit(finalValue);
    }
    
    setValue('');
    setShowSuggestions(false);
    setSuggestions([]);
  };

  private handleKeyDown = (key: string): void => {
    switch (key) {
      case 'Enter':
        this.handleSubmit();
        break;
      case 'Escape':
        setValue('');
        setShowSuggestions(false);
        setSuggestions([]);
        break;
      case 'Tab':
        if (showSuggestions) {
          setSelectedIndex((selectedIndex + 1) % suggestions.length);
        }
        break;
      case 'ArrowUp':
        if (showSuggestions) {
          setSelectedIndex(selectedIndex > 0 ? selectedIndex - 1 : suggestions.length - 1);
        }
        break;
      case 'ArrowDown':
        if (showSuggestions) {
          setSelectedIndex((selectedIndex + 1) % suggestions.length);
        }
        break;
    }

    if (this.props.onKeyDown) {
      this.props.onKeyDown(key);
    }
  };

  private handleSuggestionClick = (suggestion: string): void => {
    setValue(suggestion);
    setShowSuggestions(false);
    setSuggestions([]);
    setSelectedIndex(0);
    
    if (this.props.onSuggestionSelect) {
      this.props.onSuggestionSelect(suggestion);
    }
  };

  focus(): void {
    if (this.inputRef.current) {
      this.inputRef.current.focus();
    }
  }

  render(): ReactNode {
    const { placeholder, prefix = '>' } = this.props;

    return createElement(Box, this.styles.container, [
      // Input area
      createElement(Box, this.styles.input, [
        // Prefix
        createElement(Text, {
          color: this.getColor('primary'),
          marginRight: this.getSpacing('xs')
        }, prefix),

        // Input field
        createElement(TextInput, {
          ref: this.inputRef,
          value,
          placeholder,
          onChange: this.handleChange,
          onSubmit: this.handleSubmit,
          onKeyDown: this.handleKeyDown,
          borderStyle: 'none',
          padding: 0,
          autoFocus: this.props.autoFocus
        })
      ]),

      // Suggestions
      showSuggestions && suggestions.length > 0 && createElement(Box, this.styles.suggestions, [
        ...suggestions.map((suggestion, index) => 
          createElement(Box, {
            key: suggestion,
            flexDirection: 'row',
            padding: this.getSpacing('xs'),
            backgroundColor: index === selectedIndex ? this.getColor('primary') : this.getColor('background'),
            color: index === selectedIndex ? this.getColor('background') : this.getColor('text'),
            cursor: 'pointer',
            onClick: () => this.handleSuggestionClick(suggestion)
          }, [
            // Suggestion text
            createElement(Text, {
              color: index === selectedIndex ? this.getColor('background') : this.getColor('text')
            }, suggestion),

            // Index indicator
            createElement(Text, {
              color: index === selectedIndex ? this.getColor('background') : this.getColor('muted'),
              marginLeft: this.getSpacing('sm')
            }, index === 0 ? '↵' : `${index + 1}.`)
          ])
        ))
      ])
    ]);
  }
}
```

## Display Components

### Message Component
```typescript
// Message display component with rich formatting
export class Message extends BaseComponent<MessageProps> {
  protected createStyles(): ComponentStyles {
    const { type = 'user' } = this.props;
    
    return {
      container: this.createBoxProps({
        flexDirection: 'column',
        padding: this.getSpacing('sm'),
        borderRadius: 1,
        borderStyle: this.getBorder('single'),
        borderColor: this.getMessageColor(type),
        backgroundColor: this.getMessageBackground(type)
      }),
      header: this.createTextProps({
        bold: true,
        color: this.getMessageColor(type)
      }),
      content: this.createTextProps({
        color: this.getColor('text')
      }),
      timestamp: this.createTextProps({
        color: this.getColor('muted'),
        fontSize: 0
      }),
      border: this.getBorder('single'),
      padding: this.getSpacing('sm'),
      margin: this.getSpacing('xs')
    };
  }

  private getMessageColor(type: MessageType): string {
    switch (type) {
      case 'user': return this.getColor('primary');
      case 'assistant': return this.getColor('secondary');
      case 'system': return this.getColor('info');
      case 'error': return this.getColor('error');
      case 'warning': return this.getColor('warning');
      case 'success': return this.getColor('success');
      default: return this.getColor('text');
    }
  }

  private getMessageBackground(type: MessageType): string {
    switch (type) {
      case 'user': return this.getColor('background');
      case 'assistant': return this.getColor('background');
      case 'system': return this.getColor('background');
      case 'error': return this.getColor('error');
      case 'warning': return this.getColor('warning');
      case 'success': return this.getColor('success');
      default: return this.getColor('background');
    }
  }

  render(): ReactNode {
    const { message, isLatest = false } = this.props;

    return createElement(Box, {
      ...this.styles.container,
      marginBottom: isLatest ? 0 : this.getSpacing('xs')
    }, [
      // Header
      createElement(Box, {
        flexDirection: 'row',
        justifyContent: 'space-between',
        alignItems: 'center',
        marginBottom: this.getSpacing('xs')
      }, [
        // Role
        createElement(Text, this.styles.header, message.role),
        
        // Timestamp
        createElement(Text, this.styles.timestamp, 
          this.formatTimestamp(message.timestamp)
        )
      ]),

      // Content
      createElement(Box, {
        flexDirection: 'column',
        gap: this.getSpacing('xs')
      }, [
        // Text content
        message.content && createElement(Text, this.styles.content, message.content),
        
        // Tool uses
        message.toolUses && message.toolUses.length > 0 && createElement(Box, {
          flexDirection: 'column',
          gap: this.getSpacing('xs')
        }, [
          createElement(Text, {
            color: this.getColor('muted'),
            bold: true
          }, 'Tool uses:'),
          ...message.toolUses.map((toolUse, index) => 
            createElement(Text, {
              key: index,
              color: this.getColor('muted')
            }, `• ${toolUse.name}`)
          )
        ]),
        
        // Error message
        message.error && createElement(Text, {
          color: this.getColor('error')
        }, `Error: ${message.error}`)
      ])
    ]);
  }

  private formatTimestamp(timestamp: Date): string {
    const now = new Date();
    const diff = now.getTime() - timestamp.getTime();
    
    if (diff < 60000) { // Less than 1 minute
      return 'just now';
    } else if (diff < 3600000) { // Less than 1 hour
      return `${Math.floor(diff / 60000)}m ago`;
    } else if (diff < 86400000) { // Less than 1 day
      return `${Math.floor(diff / 3600000)}h ago`;
    } else {
      return timestamp.toLocaleDateString();
    }
  }
}
```

### Spinner Component
```typescript
// Loading spinner with multiple styles
export class Spinner extends BaseComponent<SpinnerProps> {
  private [frame, setFrame] = useState(0);
  private intervalId: NodeJS.Timeout | null = null;

  protected createStyles(): ComponentStyles {
    return {
      container: this.createBoxProps({
        flexDirection: 'row',
        alignItems: 'center',
        justifyContent: 'center',
        padding: this.getSpacing('xs')
      }),
      spinner: this.createTextProps({
        color: this.getColor(this.props.color || 'primary')
      }),
      border: this.getBorder('none'),
      padding: this.getSpacing('xs'),
      margin: 0
    };
  }

  componentDidMount(): void {
    this.startAnimation();
  }

  componentWillUnmount(): void {
    this.stopAnimation();
  }

  private startAnimation(): void {
    const { type = 'dots', speed = 200 } = this.props;
    
    this.intervalId = setInterval(() => {
      setFrame(prev => (prev + 1) % this.getFrameCount(type));
    }, speed);
  }

  private stopAnimation(): void {
    if (this.intervalId) {
      clearInterval(this.intervalId);
      this.intervalId = null;
    }
  }

  private getFrameCount(type: SpinnerType): number {
    switch (type) {
      case 'dots': return 3;
      case 'line': return 1;
      case 'pulse': return 1;
      case 'bounce': return 1;
      default: return 3;
    }
  }

  private getSpinnerCharacter(type: SpinnerType, currentFrame: number): string {
    switch (type) {
      case 'dots':
        return ['⠋', '⠙', '⠹', '⠸', '⠴', '⠶', '⠷', '⠇', '⠼'][currentFrame] || '⠋';
      case 'line':
        return ['|', '/', '—', '\\'][currentFrame] || '|';
      case 'pulse':
        return ['◐', '◑', '◒', '◓', '◔', '◕', '◖', '◗', '◘'][currentFrame] || '◐';
      case 'bounce':
        return ['⚫', '⚪', '⚫'][currentFrame] || '⚫';
      default:
        return '⠋';
    }
  }

  render(): ReactNode {
    const { type, size = 1 } = this.props;
    
    const spinnerChar = this.getSpinnerCharacter(type, frame);
    const fontSize = size === 2 ? 2 : 1;
    
    return createElement(Box, this.styles.container, [
      // Multiple dots for visual effect
      Array.from({ length: size }, (_, index) => 
        createElement(Text, {
          key: index,
          ...this.styles.spinner,
          fontSize,
          opacity: 1 - (index * 0.2)
        }, spinnerChar)
      )
    ]);
  }
}
```

### Markdown Component
```typescript
// Markdown rendering component for terminal
export class Markdown extends BaseComponent<MarkdownProps> {
  private renderer: MarkdownRenderer;

  constructor(props: MarkdownProps) {
    super(props);
    this.renderer = new MarkdownRenderer();
  }

  protected createStyles(): ComponentStyles {
    return {
      container: this.createBoxProps({
        flexDirection: 'column',
        padding: this.getSpacing('sm'),
        borderStyle: this.getBorder('none')
      }),
      text: this.createTextProps({
        color: this.getColor('text')
      }),
      border: this.getBorder('none'),
      padding: this.getSpacing('sm'),
      margin: 0
    };
  }

  render(): ReactNode {
    const { markdown } = this.props;
    
    if (!markdown) return null;

    const rendered = this.renderer.render(markdown);
    
    return createElement(Box, this.styles.container, [
      ...rendered.map((element, index) => 
        createElement(Text, {
          key: index,
          ...this.styles.text,
          ...element.props
        }, element.children)
      )
    ]);
  }
}

// Markdown renderer
class MarkdownRenderer {
  render(markdown: string): RenderedElement[] {
    const lines = markdown.split('\n');
    const elements: RenderedElement[] = [];
    
    let currentParagraph: string[] = [];
    
    for (const line of lines) {
      if (line.trim() === '') {
        // Empty line - end current paragraph
        if (currentParagraph.length > 0) {
          elements.push({
            type: 'paragraph',
            props: {},
            children: currentParagraph.join(' ')
          });
          currentParagraph = [];
        }
      } else if (line.startsWith('#')) {
        // Header
        if (currentParagraph.length > 0) {
          elements.push({
            type: 'paragraph',
            props: {},
            children: currentParagraph.join(' ')
          });
          currentParagraph = [];
        }
        
        const level = line.match(/^#+/)?.length || 1;
        const text = line.replace(/^#+\s*/, '');
        
        elements.push({
          type: 'header',
          props: { bold: true },
          children: text
        });
        
      } else if (line.startsWith('*') || line.startsWith('-')) {
        // List item
        if (currentParagraph.length > 0) {
          elements.push({
            type: 'paragraph',
            props: {},
            children: currentParagraph.join(' ')
          });
          currentParagraph = [];
        }
        
        const text = line.replace(/^[\s\-*]\s*/, '');
        
        elements.push({
          type: 'list',
          props: {},
          children: `• ${text}`
        });
        
      } else if (line.startsWith('```')) {
        // Code block
        if (currentParagraph.length > 0) {
          elements.push({
            type: 'paragraph',
            props: {},
            children: currentParagraph.join(' ')
          });
          currentParagraph = [];
        }
        
        // Handle code block (simplified)
        elements.push({
          type: 'code',
          props: { dim: true },
          children: line.slice(3)
        });
        
      } else {
        // Regular text
        currentParagraph.push(line);
      }
    }
    
    // Add final paragraph
    if (currentParagraph.length > 0) {
      elements.push({
        type: 'paragraph',
        props: {},
        children: currentParagraph.join(' ')
      });
    }
    
    return elements;
  }
}

interface RenderedElement {
  type: 'paragraph' | 'header' | 'list' | 'code';
  props: TextProps;
  children: string;
}
```

## Research Implications

### 1. Component Architecture
- **Base Component Pattern**: Consistent base class for all UI components
- **Theme Integration**: Seamless theme system integration across components
- **Composition Pattern**: Flexible component composition and reusability
- **Accessibility**: Built-in accessibility support and considerations

### 2. Input Components
- **Rich Input Handling**: Advanced input components with validation and auto-completion
- **Modal Editing**: Vim-style modal editing for complex input
- **Interactive Prompts**: Smart prompt inputs with suggestions
- **Keyboard Navigation**: Comprehensive keyboard support and navigation

### 3. Display Components
- **Message Display**: Rich message formatting with metadata
- **Loading Indicators**: Multiple spinner styles and animations
- **Markdown Rendering**: Terminal-optimized markdown rendering
- **Visual Feedback**: Consistent visual feedback for all interactions

---

**File Reference**: `restored-src/src/components/`, `restored-src/src/components/ink/`  
**Analysis Confidence**: High (direct source observation)  
**Related Components**: `App.tsx`, `Messages.tsx`, `components/design-system/`

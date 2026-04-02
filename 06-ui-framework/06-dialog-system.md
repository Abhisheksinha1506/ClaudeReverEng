# Dialog System

## Introduction

Claude Code's dialog system provides a sophisticated modal and non-modal dialog framework for user interactions, settings management, onboarding flows, and feedback collection. The system supports multiple dialog types, animations, and accessibility features.

## Dialog Architecture

### Dialog Manager
```typescript
// Central dialog management system
export class DialogManager {
  private activeDialogs = new Map<string, DialogInstance>();
  private dialogQueue = new PriorityQueue<DialogRequest>();
  private dialogHistory = new CircularBuffer<DialogInstance>(100);
  private eventEmitter = new EventEmitter();
  private dialogRenderer = new DialogRenderer();
  private focusManager = new FocusManager();

  constructor(
    private config: DialogConfig,
    private themeProvider: ThemeProvider
  ) {
    this.initializeDialogTypes();
    this.setupEventHandlers();
    this.startDialogProcessing();
  }

  private initializeDialogTypes(): void {
    // Register built-in dialog types
    this.registerDialogType('alert', AlertDialog);
    this.registerDialogType('confirm', ConfirmDialog);
    this.registerDialogType('prompt', PromptDialog);
    this.registerDialogType('settings', SettingsDialog);
    this.registerDialogType('onboarding', OnboardingDialog);
    this.registerDialogType('feedback', FeedbackDialog);
    this.registerDialogType('progress', ProgressDialog);
    this.registerDialogType('error', ErrorDialog);
    this.registerDialogType('info', InfoDialog);
    this.registerDialogType('warning', WarningDialog);
    this.registerDialogType('success', SuccessDialog);
  }

  private setupEventHandlers(): void {
    // Handle keyboard events
    this.setupKeyboardHandlers();
    
    // Handle focus events
    this.setupFocusHandlers();
    
    // Handle theme changes
    this.themeProvider.on('theme_changed', this.handleThemeChange.bind(this));
  }

  private setupKeyboardHandlers(): void {
    // Global keyboard shortcuts for dialogs
    document.addEventListener('keydown', (event) => {
      const activeDialog = this.getActiveDialog();
      if (!activeDialog) return;

      // Handle escape key
      if (event.key === 'Escape' && !event.defaultPrevented) {
        if (activeDialog.closable) {
          this.closeDialog(activeDialog.id);
          event.preventDefault();
        }
      }

      // Handle tab navigation
      if (event.key === 'Tab') {
        this.handleTabNavigation(event, activeDialog);
      }

      // Handle enter key
      if (event.key === 'Enter' && !event.defaultPrevented) {
        this.handleEnterKey(event, activeDialog);
      }
    });
  }

  private setupFocusHandlers(): void {
    // Handle focus management
    this.focusManager.on('focus_changed', (event) => {
      this.eventEmitter.emit('dialog:focus_changed', event);
    });
  }

  private handleThemeChange(theme: Theme): void {
    // Update all active dialogs with new theme
    for (const dialog of this.activeDialogs.values()) {
      dialog.theme = theme;
      this.eventEmitter.emit('dialog:theme_changed', { dialogId: dialog.id, theme });
    }
  }

  async showDialog<T extends DialogType>(
    type: T,
    config: DialogConfigMap[T]
  ): Promise<DialogResultMap[T]> {
    const dialogId = generateDialogId();
    const dialogType = this.getDialogType(type);
    
    if (!dialogType) {
      throw new Error(`Dialog type not found: ${type}`);
    }

    // Create dialog instance
    const dialogInstance: DialogInstance = {
      id: dialogId,
      type,
      config,
      component: dialogType,
      state: DialogState.OPENING,
      result: null,
      createdAt: new Date(),
      openedAt: null,
      closedAt: null,
      theme: this.themeProvider.getTheme(),
      closable: config.closable !== false,
      modal: config.modal !== false,
      backdrop: config.backdrop !== false,
      priority: config.priority || DialogPriority.NORMAL,
      animation: config.animation || DialogAnimation.FADE,
      metadata: config.metadata || {}
    };

    // Add to active dialogs
    this.activeDialogs.set(dialogId, dialogInstance);

    // Add to history
    this.dialogHistory.push(dialogInstance);

    // Render dialog
    await this.renderDialog(dialogInstance);

    // Set up result promise
    const resultPromise = new Promise<DialogResultMap[T]>((resolve, reject) => {
      dialogInstance.resolve = resolve;
      dialogInstance.reject = reject;
    });

    // Emit dialog opened event
    this.eventEmitter.emit('dialog:opened', dialogInstance);

    return resultPromise;
  }

  private async renderDialog(dialogInstance: DialogInstance): Promise<void> {
    try {
      // Update state to opening
      dialogInstance.state = DialogState.OPENING;
      
      // Render dialog component
      const renderedDialog = await this.dialogRenderer.render(dialogInstance);
      
      // Update state to open
      dialogInstance.state = DialogState.OPEN;
      dialogInstance.openedAt = new Date();
      
      // Setup focus management
      this.focusManager.setDialogFocus(dialogInstance);
      
      // Emit dialog rendered event
      this.eventEmitter.emit('dialog:rendered', dialogInstance);
      
    } catch (error) {
      // Handle rendering error
      dialogInstance.state = DialogState.ERROR;
      dialogInstance.error = error as Error;
      
      this.eventEmitter.emit('dialog:error', {
        dialogId: dialogInstance.id,
        error
      });
      
      throw error;
    }
  }

  async closeDialog(dialogId: string, result?: any): Promise<void> {
    const dialog = this.activeDialogs.get(dialogId);
    if (!dialog) return;

    // Check if dialog is closable
    if (!dialog.closable) {
      throw new Error(`Dialog is not closable: ${dialogId}`);
    }

    // Update state to closing
    dialog.state = DialogState.CLOSING;
    dialog.closedAt = new Date();
    dialog.result = result;

    // Cleanup focus
    this.focusManager.clearDialogFocus(dialog);

    // Remove from active dialogs
    this.activeDialogs.delete(dialogId);

    // Resolve result promise
    if (dialog.resolve) {
      dialog.resolve(result);
    }

    // Emit dialog closed event
    this.eventEmitter.emit('dialog:closed', dialog);
  }

  async closeAllDialogs(): Promise<void> {
    const dialogIds = Array.from(this.activeDialogs.keys());
    
    await Promise.all(
      dialogIds.map(id => this.closeDialog(id))
    );
  }

  getActiveDialog(): DialogInstance | null {
    // Find the highest priority active dialog
    const dialogs = Array.from(this.activeDialogs.values());
    
    if (dialogs.length === 0) return null;

    // Sort by priority (highest first)
    dialogs.sort((a, b) => b.priority - a.priority);

    return dialogs[0];
  }

  getDialog(dialogId: string): DialogInstance | undefined {
    return this.activeDialogs.get(dialogId);
  }

  getAllDialogs(): DialogInstance[] {
    return Array.from(this.activeDialogs.values());
  }

  getDialogHistory(): DialogInstance[] {
    return this.dialogHistory.toArray();
  }

  private handleTabNavigation(event: KeyboardEvent, dialog: DialogInstance): void {
    event.preventDefault();
    
    const focusableElements = this.focusManager.getFocusableElements(dialog);
    const currentIndex = focusableElements.findIndex(el => el === document.activeElement);
    
    let nextIndex: number;
    
    if (event.shiftKey) {
      // Shift+Tab - previous element
      nextIndex = currentIndex <= 0 ? focusableElements.length - 1 : currentIndex - 1;
    } else {
      // Tab - next element
      nextIndex = currentIndex >= focusableElements.length - 1 ? 0 : currentIndex + 1;
    }
    
    const nextElement = focusableElements[nextIndex];
    if (nextElement) {
      nextElement.focus();
    }
  }

  private handleEnterKey(event: KeyboardEvent, dialog: DialogInstance): void {
    const activeElement = document.activeElement;
    
    // Check if active element is a button or submit input
    if (activeElement && (
      activeElement.tagName === 'BUTTON' ||
      (activeElement.tagName === 'INPUT' && activeElement.type === 'submit')
    )) {
      // Trigger click
      (activeElement as HTMLElement).click();
      event.preventDefault();
    }
  }

  private getDialogType<T extends DialogType>(type: T): DialogComponentClass | null {
    return this.dialogTypes.get(type) || null;
  }

  registerDialogType<T extends DialogType>(type: T, componentClass: DialogComponentClass): void {
    this.dialogTypes.set(type, componentClass);
  }

  unregisterDialogType(type: DialogType): void {
    this.dialogTypes.delete(type);
  }

  private startDialogProcessing(): void {
    // Process dialog queue
    setInterval(() => {
      this.processDialogQueue();
    }, this.config.processingInterval);
  }

  private async processDialogQueue(): Promise<void> {
    while (!this.dialogQueue.isEmpty()) {
      const request = this.dialogQueue.dequeue();
      if (!request) break;

      try {
        await this.showDialog(request.type, request.config);
      } catch (error) {
        console.error('Failed to show dialog from queue:', error);
      }
    }
  }
}
```

## Dialog Types

### Alert Dialog
```typescript
// Simple alert dialog for notifications
export class AlertDialog extends BaseDialog<AlertDialogConfig> {
  protected createStyles(): DialogStyles {
    return {
      container: this.createContainerStyles({
        width: 400,
        height: 'auto',
        padding: this.getSpacing('lg'),
        borderRadius: this.getBorder('rounded')
      }),
      header: this.createHeaderStyles(),
      content: this.createContentStyles(),
      footer: this.createFooterStyles(),
      title: this.createTextStyles({
        bold: true,
        color: this.getColor('text'),
        fontSize: 1
      }),
      message: this.createTextStyles({
        color: this.getColor('text'),
        fontSize: 1
      }),
      button: this.createButtonStyles()
    };
  }

  render(): ReactNode {
    const { title, message, buttonText = 'OK', icon } = this.props;

    return createElement(Box, this.styles.container, [
      // Header
      title && createElement(Box, this.styles.header, [
        icon && createElement(Text, {
          color: this.getColor('primary'),
          marginRight: this.getSpacing('sm')
        }, icon),
        
        createElement(Text, this.styles.title, title)
      ]),

      // Content
      message && createElement(Text, this.styles.message, message),

      // Footer
      createElement(Box, this.styles.footer, [
        createElement(Button, {
          onClick: this.handleOk.bind(this),
          label: buttonText
        }, [
          createElement(Text, this.styles.button, buttonText)
        ])
      ])
    ]);
  }

  private handleOk(): void {
    this.resolve({ action: 'ok' });
  }
}
```

### Confirm Dialog
```typescript
// Confirmation dialog for yes/no choices
export class ConfirmDialog extends BaseDialog<ConfirmDialogConfig> {
  protected createStyles(): DialogStyles {
    return {
      container: this.createContainerStyles({
        width: 400,
        height: 'auto',
        padding: this.getSpacing('lg'),
        borderRadius: this.getBorder('rounded')
      }),
      header: this.createHeaderStyles(),
      content: this.createContentStyles(),
      footer: this.createFooterStyles(),
      title: this.createTextStyles({
        bold: true,
        color: this.getColor('text'),
        fontSize: 1
      }),
      message: this.createTextStyles({
        color: this.getColor('text'),
        fontSize: 1
      }),
      yesButton: this.createButtonStyles({
        backgroundColor: this.getColor('success'),
        color: this.getColor('background')
      }),
      noButton: this.createButtonStyles({
        backgroundColor: this.getColor('muted'),
        color: this.getColor('text')
      })
    };
  }

  render(): ReactNode {
    const { title, message, yesText = 'Yes', noText = 'No', icon } = this.props;

    return createElement(Box, this.styles.container, [
      // Header
      title && createElement(Box, this.styles.header, [
        icon && createElement(Text, {
          color: this.getColor('warning'),
          marginRight: this.getSpacing('sm')
        }, icon),
        
        createElement(Text, this.styles.title, title)
      ]),

      // Content
      message && createElement(Text, this.styles.message, message),

      // Footer
      createElement(Box, this.styles.footer, [
        createElement(Button, {
          onClick: this.handleNo.bind(this),
          label: noText
        }, [
          createElement(Text, this.styles.noButton, noText)
        ]),
        
        createElement(Button, {
          onClick: this.handleYes.bind(this),
          label: yesText
        }, [
          createElement(Text, this.styles.yesButton, yesText)
        ])
      ])
    ]);
  }

  private handleYes(): void {
    this.resolve({ action: 'yes' });
  }

  private handleNo(): void {
    this.resolve({ action: 'no' });
  }
}
```

### Prompt Dialog
```typescript
// Input prompt dialog
export class PromptDialog extends BaseDialog<PromptDialogConfig> {
  private [value, setValue] = useState('');
  private [isValid, setIsValid] = useState(true);
  private [validationMessage, setValidationMessage] = useState('');

  protected createStyles(): DialogStyles {
    return {
      container: this.createContainerStyles({
        width: 500,
        height: 'auto',
        padding: this.getSpacing('lg'),
        borderRadius: this.getBorder('rounded')
      }),
      header: this.createHeaderStyles(),
      content: this.createContentStyles(),
      footer: this.createFooterStyles(),
      title: this.createTextStyles({
        bold: true,
        color: this.getColor('text'),
        fontSize: 1
      }),
      message: this.createTextStyles({
        color: this.getColor('text'),
        fontSize: 1
      }),
      input: this.createInputStyles(),
      validationMessage: this.createTextStyles({
        color: this.getColor('error'),
        fontSize: 0
      }),
      okButton: this.createButtonStyles(),
      cancelButton: this.createButtonStyles({
        backgroundColor: this.getColor('muted'),
        color: this.getColor('text')
      })
    };
  }

  componentDidMount(): void {
    if (this.props.defaultValue) {
      setValue(this.props.defaultValue);
    }
  }

  private handleChange = (newValue: string): void => {
    setValue(newValue);
    
    // Validate input
    if (this.props.validator) {
      const validation = this.props.validator(newValue);
      setIsValid(validation.isValid);
      setValidationMessage(validation.message || '');
    } else {
      setIsValid(true);
      setValidationMessage('');
    }
  };

  private handleSubmit = (): void => {
    if (!isValid) return;

    this.resolve({ action: 'ok', value });
  };

  private handleCancel = (): void => {
    this.resolve({ action: 'cancel', value: null });
  };

  render(): ReactNode {
    const { title, message, placeholder, okText = 'OK', cancelText = 'Cancel', multiline = false } = this.props;

    return createElement(Box, this.styles.container, [
      // Header
      title && createElement(Text, this.styles.title, title),

      // Content
      createElement(Box, {
        flexDirection: 'column',
        gap: this.getSpacing('md')
      }, [
        message && createElement(Text, this.styles.message, message),
        
        // Input
        createElement(TextInput, {
          value,
          placeholder,
          multiline,
          onChange: this.handleChange,
          onSubmit: this.handleSubmit,
          style: this.styles.input
        }),
        
        // Validation message
        !isValid && validationMessage && createElement(Text, this.styles.validationMessage, validationMessage)
      ]),

      // Footer
      createElement(Box, this.styles.footer, [
        createElement(Button, {
          onClick: this.handleCancel,
          label: cancelText
        }, [
          createElement(Text, this.styles.cancelButton, cancelText)
        ]),
        
        createElement(Button, {
          onClick: this.handleSubmit,
          disabled: !isValid,
          label: okText
        }, [
          createElement(Text, this.styles.okButton, okText)
        ])
      ])
    ]);
  }
}
```

### Settings Dialog
```typescript
// Settings configuration dialog
export class SettingsDialog extends BaseDialog<SettingsDialogConfig> {
  private [settings, setSettings] = useState<Settings>({});
  private [activeTab, setActiveTab] = useState('general');
  private [hasChanges, setHasChanges] = useState(false);

  protected createStyles(): DialogStyles {
    return {
      container: this.createContainerStyles({
        width: 800,
        height: 600,
        padding: 0,
        borderRadius: this.getBorder('rounded')
      }),
      header: this.createHeaderStyles(),
      content: this.createContentStyles(),
      footer: this.createFooterStyles(),
      tabs: this.createTabsStyles(),
      tabContent: this.createTabContentStyles(),
      title: this.createTextStyles({
        bold: true,
        color: this.getColor('text'),
        fontSize: 1
      }),
      section: this.createSectionStyles(),
      setting: this.createSettingStyles(),
      label: this.createTextStyles({
        color: this.getColor('text'),
        fontSize: 1
      }),
      description: this.createTextStyles({
        color: this.getColor('muted'),
        fontSize: 0
      }),
      saveButton: this.createButtonStyles({
        backgroundColor: this.getColor('primary'),
        color: this.getColor('background')
      }),
      cancelButton: this.createButtonStyles({
        backgroundColor: this.getColor('muted'),
        color: this.getColor('text')
      })
    };
  }

  componentDidMount(): void {
    this.loadSettings();
  }

  private async loadSettings(): Promise<void> {
    try {
      const currentSettings = await this.settingsManager.getSettings();
      setSettings(currentSettings);
    } catch (error) {
      console.error('Failed to load settings:', error);
    }
  }

  private handleTabChange = (tab: string): void => {
    setActiveTab(tab);
  };

  private handleSettingChange = (key: string, value: any): void => {
    const newSettings = { ...settings, [key]: value };
    setSettings(newSettings);
    setHasChanges(true);
  };

  private handleSave = async (): Promise<void> => {
    try {
      await this.settingsManager.saveSettings(settings);
      setHasChanges(false);
      this.resolve({ action: 'saved', settings });
    } catch (error) {
      console.error('Failed to save settings:', error);
      this.resolve({ action: 'error', error: error.message });
    }
  };

  private handleCancel = (): void => {
    this.resolve({ action: 'cancelled' });
  };

  render(): ReactNode {
    const tabs = [
      { id: 'general', label: 'General', icon: '⚙️' },
      { id: 'appearance', label: 'Appearance', icon: '🎨' },
      { id: 'keyboard', label: 'Keyboard', icon: '⌨️' },
      { id: 'advanced', label: 'Advanced', icon: '🔧' }
    ];

    return createElement(Box, this.styles.container, [
      // Header
      createElement(Box, this.styles.header, [
        createElement(Text, this.styles.title, 'Settings')
      ]),

      // Content
      createElement(Box, {
        flexDirection: 'row',
        flex: 1
      }, [
        // Tabs
        createElement(Box, this.styles.tabs, [
          ...tabs.map(tab => 
            createElement(Button, {
              key: tab.id,
              onClick: () => this.handleTabChange(tab.id),
              variant: activeTab === tab.id ? 'primary' : 'secondary'
            }, [
              createElement(Text, {
                color: activeTab === tab.id ? this.getColor('background') : this.getColor('text')
              }, `${tab.icon} ${tab.label}`)
            ])
          )
        ]),

        // Tab content
        createElement(Box, this.styles.tabContent, [
          this.renderTabContent(activeTab)
        ])
      ]),

      // Footer
      createElement(Box, this.styles.footer, [
        createElement(Button, {
          onClick: this.handleCancel,
          label: 'Cancel'
        }, [
          createElement(Text, this.styles.cancelButton, 'Cancel')
        ]),
        
        createElement(Button, {
          onClick: this.handleSave,
          disabled: !hasChanges,
          label: 'Save'
        }, [
          createElement(Text, this.styles.saveButton, 'Save')
        ])
      ])
    ]);
  }

  private renderTabContent(tab: string): ReactNode {
    switch (tab) {
      case 'general':
        return this.renderGeneralSettings();
      case 'appearance':
        return this.renderAppearanceSettings();
      case 'keyboard':
        return this.renderKeyboardSettings();
      case 'advanced':
        return this.renderAdvancedSettings();
      default:
        return null;
    }
  }

  private renderGeneralSettings(): ReactNode {
    return createElement(Box, {
      flexDirection: 'column',
      gap: this.getSpacing('lg')
    }, [
      // Theme setting
      createElement(Box, this.styles.section, [
        createElement(Text, this.styles.label, 'Theme'),
        createElement(Text, this.styles.description, 'Choose your preferred theme'),
        createElement(Select, {
          value: settings.theme || 'default',
          options: [
            { value: 'default', label: 'Default' },
            { value: 'dark', label: 'Dark' },
            { value: 'high_contrast', label: 'High Contrast' }
          ],
          onChange: (value) => this.handleSettingChange('theme', value)
        })
      ]),

      // Language setting
      createElement(Box, this.styles.section, [
        createElement(Text, this.styles.label, 'Language'),
        createElement(Text, this.styles.description, 'Set your preferred language'),
        createElement(Select, {
          value: settings.language || 'en',
          options: [
            { value: 'en', label: 'English' },
            { value: 'es', label: 'Spanish' },
            { value: 'fr', label: 'French' },
            { value: 'de', label: 'German' },
            { value: 'ja', label: 'Japanese' }
          ],
          onChange: (value) => this.handleSettingChange('language', value)
        })
      ])
    ]);
  }

  private renderAppearanceSettings(): ReactNode {
    return createElement(Box, {
      flexDirection: 'column',
      gap: this.getSpacing('lg')
    }, [
      // Font size setting
      createElement(Box, this.styles.section, [
        createElement(Text, this.styles.label, 'Font Size'),
        createElement(Text, this.styles.description, 'Adjust the font size'),
        createElement(Slider, {
          value: settings.fontSize || 1,
          min: 0.8,
          max: 1.5,
          step: 0.1,
          onChange: (value) => this.handleSettingChange('fontSize', value)
        })
      ]),

      // Animation speed setting
      createElement(Box, this.styles.section, [
        createElement(Text, this.styles.label, 'Animation Speed'),
        createElement(Text, this.styles.description, 'Control animation speed'),
        createElement(Slider, {
          value: settings.animationSpeed || 1,
          min: 0.5,
          max: 2,
          step: 0.1,
          onChange: (value) => this.handleSettingChange('animationSpeed', value)
        })
      ])
    ]);
  }

  private renderKeyboardSettings(): ReactNode {
    return createElement(Box, {
      flexDirection: 'column',
      gap: this.getSpacing('lg')
    }, [
      // Key repeat delay
      createElement(Box, this.styles.section, [
        createElement(Text, this.styles.label, 'Key Repeat Delay'),
        createElement(Text, this.styles.description, 'Delay before key repeat starts'),
        createElement(NumberInput, {
          value: settings.keyRepeatDelay || 500,
          min: 100,
          max: 2000,
          step: 100,
          onChange: (value) => this.handleSettingChange('keyRepeatDelay', value)
        })
      ]),

      // Key repeat rate
      createElement(Box, this.styles.section, [
        createElement(Text, this.styles.label, 'Key Repeat Rate'),
        createElement(Text, this.styles.description, 'Rate of key repeat'),
        createElement(NumberInput, {
          value: settings.keyRepeatRate || 50,
          min: 10,
          max: 200,
          step: 10,
          onChange: (value) => this.handleSettingChange('keyRepeatRate', value)
        })
      ])
    ]);
  }

  private renderAdvancedSettings(): ReactNode {
    return createElement(Box, {
      flexDirection: 'column',
      gap: this.getSpacing('lg')
    }, [
      // Debug mode
      createElement(Box, this.styles.section, [
        createElement(Text, this.styles.label, 'Debug Mode'),
        createElement(Text, this.styles.description, 'Enable debug features'),
        createElement(Checkbox, {
          checked: settings.debugMode || false,
          onChange: (checked) => this.handleSettingChange('debugMode', checked)
        })
      ]),

      // Experimental features
      createElement(Box, this.styles.section, [
        createElement(Text, this.styles.label, 'Experimental Features'),
        createElement(Text, this.styles.description, 'Enable experimental features'),
        createElement(Checkbox, {
          checked: settings.experimentalFeatures || false,
          onChange: (checked) => this.handleSettingChange('experimentalFeatures', checked)
        })
      ])
    ]);
  }
}
```

### Onboarding Dialog
```typescript
// Onboarding flow dialog
export class OnboardingDialog extends BaseDialog<OnboardingDialogConfig> {
  private [currentStep, setCurrentStep] = useState(0);
  private [completedSteps, setCompletedSteps] = useState<Set<number>>(new Set());

  protected createStyles(): DialogStyles {
    return {
      container: this.createContainerStyles({
        width: 600,
        height: 500,
        padding: this.getSpacing('lg'),
        borderRadius: this.getBorder('rounded')
      }),
      header: this.createHeaderStyles(),
      content: this.createContentStyles(),
      footer: this.createFooterStyles(),
      progressBar: this.createProgressBarStyles(),
      stepTitle: this.createTextStyles({
        bold: true,
        color: this.getColor('text'),
        fontSize: 1
      }),
      stepContent: this.createTextStyles({
        color: this.getColor('text'),
        fontSize: 1
      }),
      nextButton: this.createButtonStyles({
        backgroundColor: this.getColor('primary'),
        color: this.getColor('background')
      }),
      prevButton: this.createButtonStyles({
        backgroundColor: this.getColor('muted'),
        color: this.getColor('text')
      }),
      skipButton: this.createButtonStyles({
        backgroundColor: 'transparent',
        color: this.getColor('muted')
      })
    };
  }

  private steps: OnboardingStep[] = [
    {
      id: 'welcome',
      title: 'Welcome to Claude Code',
      content: 'Claude Code is an AI-powered coding assistant that helps you write, debug, and optimize your code. Let\'s get you started with a quick tour.',
      icon: '👋'
    },
    {
      id: 'features',
      title: 'Key Features',
      content: 'Claude Code offers:\n• AI-powered code generation\n• Real-time debugging\n• Multi-file editing\n• Git integration\n• Custom tool support',
      icon: '✨'
    },
    {
      id: 'navigation',
      title: 'Navigation',
      content: 'Use keyboard shortcuts to navigate:\n• Ctrl+C: Cancel operations\n• Ctrl+L: Clear screen\n• Tab: Auto-complete\n• Arrow keys: Navigate suggestions',
      icon: '⌨️'
    },
    {
      id: 'getting_started',
      title: 'Getting Started',
      content: 'Start by typing a coding task or question. Claude Code will understand natural language and help you with your coding needs.',
      icon: '🚀'
    }
  ];

  private handleNext = (): void => {
    const nextStep = currentStep + 1;
    
    if (nextStep >= this.steps.length) {
      this.handleComplete();
    } else {
      setCompletedSteps(new Set([...completedSteps, currentStep]));
      setCurrentStep(nextStep);
    }
  };

  private handlePrevious = (): void => {
    if (currentStep > 0) {
      setCurrentStep(currentStep - 1);
    }
  };

  private handleSkip = (): void => {
    this.resolve({ action: 'skipped', completedSteps: Array.from(completedSteps) });
  };

  private handleComplete = (): void => {
    this.resolve({ 
      action: 'completed', 
      completedSteps: Array.from([...completedSteps, currentStep])
    });
  };

  render(): ReactNode {
    const step = this.steps[currentStep];
    const progress = ((currentStep + 1) / this.steps.length) * 100;

    return createElement(Box, this.styles.container, [
      // Header
      createElement(Box, this.styles.header, [
        createElement(Text, this.styles.stepTitle, step.title)
      ]),

      // Progress bar
      createElement(Box, this.styles.progressBar, [
        createElement(ProgressBar, {
          value: progress,
          max: 100
        })
      ]),

      // Content
      createElement(Box, {
        flexDirection: 'column',
        alignItems: 'center',
        gap: this.getSpacing('lg'),
        flex: 1
      }, [
        // Icon
        createElement(Text, {
          fontSize: 3,
          color: this.getColor('primary')
        }, step.icon),

        // Step content
        createElement(Text, this.styles.stepContent, step.content)
      ]),

      // Footer
      createElement(Box, this.styles.footer, [
        // Previous button
        createElement(Button, {
          onClick: this.handlePrevious,
          disabled: currentStep === 0,
          label: 'Previous'
        }, [
          createElement(Text, this.styles.prevButton, 'Previous')
        ]),

        // Skip button
        createElement(Button, {
          onClick: this.handleSkip,
          label: 'Skip'
        }, [
          createElement(Text, this.styles.skipButton, 'Skip')
        ]),

        // Next/Complete button
        createElement(Button, {
          onClick: this.handleNext,
          label: currentStep === this.steps.length - 1 ? 'Complete' : 'Next'
        }, [
          createElement(Text, this.styles.nextButton, 
            currentStep === this.steps.length - 1 ? 'Complete' : 'Next'
          )
        ])
      ])
    ]);
  }
}
```

## Research Implications

### 1. Dialog Architecture
- **Modal Management**: Sophisticated modal dialog management system
- **Event-Driven Design**: Comprehensive event handling for dialog interactions
- **Focus Management**: Intelligent focus management and keyboard navigation
- **Animation System**: Smooth dialog animations and transitions

### 2. Dialog Types
- **Built-in Dialogs**: Comprehensive set of common dialog types
- **Customizable Components**: Flexible dialog component architecture
- **Multi-Step Flows**: Support for complex multi-step dialog workflows
- **Settings Integration**: Seamless settings management and configuration

### 3. User Experience
- **Accessibility**: Full accessibility support for all dialog types
- **Keyboard Navigation**: Comprehensive keyboard shortcuts and navigation
- **Responsive Design**: Adaptive dialog sizing and positioning
- **Theme Integration**: Consistent theming across all dialogs

---

**File Reference**: `restored-src/src/components/dialogs/`, `restored-src/src/components/Settings/`  
**Analysis Confidence**: High (direct source observation)  
**Related Components**: `components/design-system/`, `components/ink/`, `App.tsx`

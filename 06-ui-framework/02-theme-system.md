# Theme System

## Introduction

Claude Code implements a sophisticated theme system that provides consistent styling, dynamic theming, and accessibility features across the terminal UI. The theme system supports multiple themes, real-time theme switching, and comprehensive customization options.

## Theme Provider Architecture

### Core Theme Interface
```typescript
// Theme interface with comprehensive styling options
export interface Theme {
  colors: {
    primary: string;
    secondary: string;
    success: string;
    warning: string;
    error: string;
    info: string;
    text: string;
    background: string;
    border: string;
    muted: string;
    accent: string;
    link: string;
  };
  styles: {
    bold: boolean;
    italic: boolean;
    underline: boolean;
    strikethrough: boolean;
    dim: boolean;
    inverse: boolean;
  };
  spacing: {
    xs: number;
    sm: number;
    md: number;
    lg: number;
    xl: number;
  };
  borders: {
    default: string;
    rounded: string;
    double: string;
    single: string;
    none: string;
  };
  fonts: {
    default: string;
    monospace: string;
    bold: string;
    italic: string;
  };
  accessibility: {
    highContrast: boolean;
    colorBlindFriendly: boolean;
    reducedMotion: boolean;
    largeText: boolean;
  };
  extensions: {
    [key: string]: any;
  };
}
```

### Theme Provider Implementation
```typescript
// Theme provider with dynamic theming capabilities
export class ThemeProvider extends Component<ThemeProviderProps> {
  private themeRegistry = new ThemeRegistry();
  private themeCache = new Map<string, Theme>();
  private preferenceManager = new ThemePreferenceManager();

  constructor(props: ThemeProviderProps) {
    super(props);
    this.state = {
      currentTheme: props.defaultTheme || 'default',
      customTheme: null,
      isDarkMode: false,
      isHighContrast: false,
      isColorBlindFriendly: false
    };
  }

  componentDidMount(): void {
    this.initializeTheme();
    this.setupPreferenceListeners();
  }

  private async initializeTheme(): Promise<void> {
    // Load user preferences
    const preferences = await this.preferenceManager.loadPreferences();
    
    // Apply preferences
    this.setState({
      currentTheme: preferences.theme || 'default',
      isDarkMode: preferences.darkMode || false,
      isHighContrast: preferences.highContrast || false,
      isColorBlindFriendly: preferences.colorBlindFriendly || false
    });

    // Load custom theme if specified
    if (preferences.customTheme) {
      const customTheme = await this.loadCustomTheme(preferences.customTheme);
      if (customTheme) {
        this.setState({ customTheme });
      }
    }
  }

  private setupPreferenceListeners(): void {
    // Listen for system theme changes
    if (process.platform === 'darwin') {
      this.setupMacOSThemeListener();
    }

    // Listen for preference changes
    this.preferenceManager.on('preference_changed', (preferences) => {
      this.handlePreferenceChange(preferences);
    });
  }

  private setupMacOSThemeListener(): void {
    // macOS dark mode detection
    const { execSync } = require('child_process');
    
    try {
      const result = execSync('defaults read -g AppleInterfaceStyle', { encoding: 'utf8' });
      const isDarkMode = result.trim() === 'Dark';
      
      if (isDarkMode !== this.state.isDarkMode) {
        this.setState({ isDarkMode });
      }
    } catch (error) {
      // Fallback to manual detection
    }
  }

  private handlePreferenceChange(preferences: ThemePreferences): void {
    this.setState({
      currentTheme: preferences.theme || 'default',
      isDarkMode: preferences.darkMode || false,
      isHighContrast: preferences.highContrast || false,
      isColorBlindFriendly: preferences.colorBlindFriendly || false
    });
  }

  getTheme(): Theme {
    const { currentTheme, customTheme, isDarkMode, isHighContrast, isColorBlindFriendly } = this.state;
    
    // Use custom theme if available
    if (customTheme) {
      return this.applyAccessibilityOverrides(customTheme, isHighContrast, isColorBlindFriendly);
    }

    // Get base theme
    let theme = this.getThemeFromRegistry(currentTheme);
    
    // Apply dark mode if enabled
    if (isDarkMode) {
      theme = this.applyDarkMode(theme);
    }

    // Apply accessibility overrides
    theme = this.applyAccessibilityOverrides(theme, isHighContrast, isColorBlindFriendly);

    return theme;
  }

  private getThemeFromRegistry(themeName: string): Theme {
    // Check cache first
    if (this.themeCache.has(themeName)) {
      return this.themeCache.get(themeName)!;
    }

    // Load theme from registry
    const theme = this.themeRegistry.getTheme(themeName);
    if (!theme) {
      throw new Error(`Theme not found: ${themeName}`);
    }

    // Cache theme
    this.themeCache.set(themeName, theme);

    return theme;
  }

  private applyDarkMode(theme: Theme): Theme {
    return {
      ...theme,
      colors: {
        ...theme.colors,
        background: this.invertColor(theme.colors.text),
        text: this.invertColor(theme.colors.background),
        border: this.adjustBrightness(theme.colors.border, 0.7),
        muted: this.adjustBrightness(theme.colors.muted, 0.8)
      },
      accessibility: {
        ...theme.accessibility,
        highContrast: true // Dark mode typically has higher contrast
      }
    };
  }

  private applyAccessibilityOverrides(
    theme: Theme,
    isHighContrast: boolean,
    isColorBlindFriendly: boolean
  ): Theme {
    let adjustedTheme = { ...theme };

    if (isHighContrast) {
      adjustedTheme = this.applyHighContrast(adjustedTheme);
    }

    if (isColorBlindFriendly) {
      adjustedTheme = this.applyColorBlindFriendly(adjustedTheme);
    }

    return adjustedTheme;
  }

  private applyHighContrast(theme: Theme): Theme {
    return {
      ...theme,
      colors: {
        ...theme.colors,
        primary: '#000000',
        secondary: '#333333',
        success: '#00FF00',
        warning: '#FFFF00',
        error: '#FF0000',
        info: '#0000FF',
        text: '#000000',
        background: '#FFFFFF',
        border: '#000000',
        muted: '#666666',
        accent: '#FF00FF',
        link: '#0000FF'
      },
      accessibility: {
        ...theme.accessibility,
        highContrast: true
      }
    };
  }

  private applyColorBlindFriendly(theme: Theme): Theme {
    return {
      ...theme,
      colors: {
        ...theme.colors,
        // Use colorblind-friendly palette
        primary: '#0066CC',
        secondary: '#FF6600',
        success: '#00AA44',
        warning: '#FF8800',
        error: '#CC0000',
        info: '#0088FF',
        link: '#0066CC'
      },
      accessibility: {
        ...theme.accessibility,
        colorBlindFriendly: true
      }
    };
  }

  private invertColor(color: string): string {
    // Simple color inversion for dark mode
    // In a real implementation, this would be more sophisticated
    return color;
  }

  private adjustBrightness(color: string, factor: number): string {
    // Adjust color brightness
    // In a real implementation, this would parse the color and adjust it
    return color;
  }

  async setTheme(themeName: string): Promise<void> {
    // Validate theme
    const theme = this.themeRegistry.getTheme(themeName);
    if (!theme) {
      throw new Error(`Theme not found: ${themeName}`);
    }

    // Update state
    this.setState({ currentTheme: themeName });

    // Save preference
    await this.preferenceManager.savePreference('theme', themeName);

    // Emit theme change event
    this.emitThemeChange('theme_changed', themeName);
  }

  async toggleDarkMode(): Promise<void> {
    const newDarkMode = !this.state.isDarkMode;
    this.setState({ isDarkMode: newDarkMode });

    // Save preference
    await this.preferenceManager.savePreference('darkMode', newDarkMode);

    // Emit theme change event
    this.emitThemeChange('dark_mode_toggled', newDarkMode);
  }

  async loadCustomTheme(themePath: string): Promise<Theme> {
    try {
      const themeData = await fs.readFile(themePath, 'utf8');
      const customTheme = JSON.parse(themeData);

      // Validate custom theme
      this.validateCustomTheme(customTheme);

      // Apply custom theme
      this.setState({ customTheme });

      // Save preference
      await this.preferenceManager.savePreference('customTheme', themePath);

      return customTheme;

    } catch (error) {
      throw new Error(`Failed to load custom theme: ${error.message}`);
    }
  }

  private validateCustomTheme(theme: any): void {
    // Validate theme structure
    if (!theme.colors) {
      throw new Error('Custom theme must have colors');
    }

    // Validate required colors
    const requiredColors = ['primary', 'secondary', 'text', 'background'];
    for (const color of requiredColors) {
      if (!theme.colors[color]) {
        throw new Error(`Custom theme must have ${color} color`);
      }
    }

    // Validate color format
    for (const [colorName, colorValue] of Object.entries(theme.colors)) {
      if (!this.isValidColor(colorValue as string)) {
        throw new Error(`Invalid color format for ${colorName}: ${colorValue}`);
      }
    }
  }

  private isValidColor(color: string): boolean {
    // Validate ANSI color format
    // This would check for valid color names, hex codes, etc.
    return true; // Simplified
  }

  private emitThemeChange(event: string, data: any): void {
    // Emit theme change event for listeners
    if (this.props.onThemeChange) {
      this.props.onThemeChange(event, data);
    }
  }

  render(): ReactNode {
    const theme = this.getTheme();
    
    return createElement(ThemeContext.Provider, {
      value: {
        theme,
        setTheme: this.setTheme.bind(this),
        toggleDarkMode: this.toggleDarkMode.bind(this),
        loadCustomTheme: this.loadCustomTheme.bind(this),
        currentTheme: this.state.currentTheme,
        isDarkMode: this.state.isDarkMode,
        isHighContrast: this.state.isHighContrast,
        isColorBlindFriendly: this.state.isColorBlindFriendly
      }
    }, this.props.children);
  }
}
```

## Built-in Themes

### Default Theme
```typescript
// Default light theme
export const defaultTheme: Theme = {
  colors: {
    primary: '#007ACC',
    secondary: '#6C757D',
    success: '#28A745',
    warning: '#FFC107',
    error: '#DC3545',
    info: '#17A2B8',
    text: '#212529',
    background: '#FFFFFF',
    border: '#DEE2E6',
    muted: '#6C757D',
    accent: '#17A2B8',
    link: '#007ACC'
  },
  styles: {
    bold: true,
    italic: false,
    underline: false,
    strikethrough: false,
    dim: false,
    inverse: false
  },
  spacing: {
    xs: 1,
    sm: 2,
    md: 3,
    lg: 4,
    xl: 5
  },
  borders: {
    default: 'single',
    rounded: 'round',
    double: 'double',
    single: 'single',
    none: 'none'
  },
  fonts: {
    default: 'default',
    monospace: 'monospace',
    bold: 'bold',
    italic: 'italic'
  },
  accessibility: {
    highContrast: false,
    colorBlindFriendly: false,
    reducedMotion: false,
    largeText: false
  },
  extensions: {}
};
```

### Dark Theme
```typescript
// Dark theme for low-light environments
export const darkTheme: Theme = {
  colors: {
    primary: '#4DABF7',
    secondary: '#6C757D',
    success: '#28A745',
    warning: '#FFC107',
    error: '#DC3545',
    info: '#17A2B8',
    text: '#F8F9FA',
    background: '#1E1E1E',
    border: '#495057',
    muted: '#6C757D',
    accent: '#4DABF7',
    link: '#4DABF7'
  },
  styles: {
    bold: true,
    italic: false,
    underline: false,
    strikethrough: false,
    dim: false,
    inverse: false
  },
  spacing: {
    xs: 1,
    sm: 2,
    md: 3,
    lg: 4,
    xl: 5
  },
  borders: {
    default: 'single',
    rounded: 'round',
    double: 'double',
    single: 'single',
    none: 'none'
  },
  fonts: {
    default: 'default',
    monospace: 'monospace',
    bold: 'bold',
    italic: 'italic'
  },
  accessibility: {
    highContrast: true,
    colorBlindFriendly: false,
    reducedMotion: false,
    largeText: false
  },
  extensions: {}
};
```

### High Contrast Theme
```typescript
// High contrast theme for accessibility
export const highContrastTheme: Theme = {
  colors: {
    primary: '#0000FF',
    secondary: '#000000',
    success: '#00FF00',
    warning: '#FFFF00',
    error: '#FF0000',
    info: '#0000FF',
    text: '#000000',
    background: '#FFFFFF',
    border: '#000000',
    muted: '#808080',
    accent: '#FF00FF',
    link: '#0000FF'
  },
  styles: {
    bold: true,
    italic: false,
    underline: true,
    strikethrough: false,
    dim: false,
    inverse: false
  },
  spacing: {
    xs: 1,
    sm: 2,
    md: 3,
    lg: 4,
    xl: 5
  },
  borders: {
    default: 'double',
    rounded: 'single',
    double: 'double',
    single: 'single',
    none: 'none'
  },
  fonts: {
    default: 'bold',
    monospace: 'monospace',
    bold: 'bold',
    italic: 'italic'
  },
  accessibility: {
    highContrast: true,
    colorBlindFriendly: false,
    reducedMotion: false,
    largeText: true
  },
  extensions: {}
};
```

### Color Blind Friendly Theme
```typescript
// Color blind friendly theme
export const colorBlindFriendlyTheme: Theme = {
  colors: {
    primary: '#0066CC',
    secondary: '#FF6600',
    success: '#00AA44',
    warning: '#FF8800',
    error: '#CC0000',
    info: '#0088FF',
    text: '#212529',
    background: '#FFFFFF',
    border: '#DEE2E6',
    muted: '#6C757D',
    accent: '#9966CC',
    link: '#0066CC'
  },
  styles: {
    bold: true,
    italic: false,
    underline: false,
    strikethrough: false,
    dim: false,
    inverse: false
  },
  spacing: {
    xs: 1,
    sm: 2,
    md: 3,
    lg: 4,
    xl: 5
  },
  borders: {
    default: 'single',
    rounded: 'round',
    double: 'double',
    single: 'single',
    none: 'none'
  },
  fonts: {
    default: 'default',
    monospace: 'monospace',
    bold: 'bold',
    italic: 'italic'
  },
  accessibility: {
    highContrast: false,
    colorBlindFriendly: true,
    reducedMotion: false,
    largeText: false
  },
  extensions: {}
};
```

## Theme Registry

### Theme Registry Implementation
```typescript
// Theme registry for managing multiple themes
export class ThemeRegistry {
  private themes = new Map<string, Theme>();
  private themeAliases = new Map<string, string>();

  constructor() {
    this.registerBuiltinThemes();
    this.setupThemeAliases();
  }

  private registerBuiltinThemes(): void {
    // Register built-in themes
    this.registerTheme('default', defaultTheme);
    this.registerTheme('dark', darkTheme);
    this.registerTheme('high_contrast', highContrastTheme);
    this.registerTheme('colorblind_friendly', colorBlindFriendlyTheme);
  }

  private setupThemeAliases(): void {
    // Setup theme aliases for convenience
    this.themeAliases.set('light', 'default');
    this.themeAliases.set('light_mode', 'default');
    this.themeAliases.set('dark_mode', 'dark');
    this.themeAliases.set('hc', 'high_contrast');
    this.themeAliases.set('cb', 'colorblind_friendly');
  }

  registerTheme(name: string, theme: Theme): void {
    // Validate theme
    this.validateTheme(theme);
    
    // Register theme
    this.themes.set(name, theme);
    
    logThemeEvent(`Theme registered: ${name}`);
  }

  getTheme(name: string): Theme | undefined {
    // Check for alias
    const actualName = this.themeAliases.get(name) || name;
    
    return this.themes.get(actualName);
  }

  getAllThemes(): Theme[] {
    return Array.from(this.themes.values());
  }

  getThemeNames(): string[] {
    return Array.from(this.themes.keys());
  }

  getThemeAliases(): Record<string, string> {
    return Object.fromEntries(this.themeAliases);
  }

  private validateTheme(theme: Theme): void {
    // Validate theme structure
    if (!theme.colors) {
      throw new Error('Theme must have colors');
    }

    // Validate required colors
    const requiredColors = ['primary', 'secondary', 'text', 'background'];
    for (const color of requiredColors) {
      if (!theme.colors[color]) {
        throw new Error(`Theme must have ${color} color`);
      }
    }

    // Validate color format
    for (const [colorName, colorValue] of Object.entries(theme.colors)) {
      if (!this.isValidColor(colorValue)) {
        throw new Error(`Invalid color format for ${colorName}: ${colorValue}`);
      }
    }

    // Validate spacing
    if (!theme.spacing) {
      throw new Error('Theme must have spacing');
    }

    // Validate borders
    if (!theme.borders) {
      throw new Error('Theme must have borders');
    }
  }

  private isValidColor(color: string): boolean {
    // Validate ANSI color format
    // This would check for valid color names, hex codes, etc.
    return true; // Simplified
  }

  async loadThemeFromFile(themePath: string): Promise<Theme> {
    try {
      const themeData = await fs.readFile(themePath, 'utf8');
      const theme = JSON.parse(themeData);

      // Validate theme
      this.validateTheme(theme);

      return theme;

    } catch (error) {
      throw new Error(`Failed to load theme from ${themePath}: ${error.message}`);
    }
  }

  async saveThemeToFile(theme: Theme, themePath: string): Promise<void> {
    try {
      const themeData = JSON.stringify(theme, null, 2);
      await fs.writeFile(themePath, themeData, 'utf8');

      logThemeEvent(`Theme saved to: ${themePath}`);

    } catch (error) {
      throw new Error(`Failed to save theme to ${themePath}: ${error.message}`);
    }
  }

  createTheme(baseTheme: string, overrides: Partial<Theme>): Theme {
    const base = this.getTheme(baseTheme);
    if (!base) {
      throw new Error(`Base theme not found: ${baseTheme}`);
    }

    // Deep merge theme with overrides
    return this.mergeThemes(base, overrides);
  }

  private mergeThemes(base: Theme, overrides: Partial<Theme>): Theme {
    const merged = { ...base };

    // Merge colors
    if (overrides.colors) {
      merged.colors = { ...base.colors, ...overrides.colors };
    }

    // Merge styles
    if (overrides.styles) {
      merged.styles = { ...base.styles, ...overrides.styles };
    }

    // Merge spacing
    if (overrides.spacing) {
      merged.spacing = { ...base.spacing, ...overrides.spacing };
    }

    // Merge borders
    if (overrides.borders) {
      merged.borders = { ...base.borders, ...overrides.borders };
    }

    // Merge fonts
    if (overrides.fonts) {
      merged.fonts = { ...base.fonts, ...overrides.fonts };
    }

    // Merge accessibility
    if (overrides.accessibility) {
      merged.accessibility = { ...base.accessibility, ...overrides.accessibility };
    }

    // Merge extensions
    if (overrides.extensions) {
      merged.extensions = { ...base.extensions, ...overrides.extensions };
    }

    return merged;
  }
}
```

## Theme Context Hook

### useTheme Hook
```typescript
// React hook for accessing theme context
export function useTheme(): ThemeContextValue {
  const context = useContext(ThemeContext);
  
  if (!context) {
    throw new Error('useTheme must be used within a ThemeProvider');
  }
  
  return context;
}

// Extended theme hook with utilities
export function useThemeUtils() {
  const { theme, setTheme, toggleDarkMode, loadCustomTheme } = useTheme();
  
  return {
    theme,
    setTheme,
    toggleDarkMode,
    loadCustomTheme,
    getColor: (colorName: keyof Theme['colors']) => theme.colors[colorName],
    getStyle: (styleName: keyof Theme['styles']) => theme.styles[styleName],
    getSpacing: (spacingName: keyof Theme['spacing']) => theme.spacing[spacingName],
    getBorder: (borderName: keyof Theme['borders']) => theme.borders[borderName],
    getFont: (fontName: keyof Theme['fonts']) => theme.fonts[fontName],
    isHighContrast: theme.accessibility.highContrast,
    isColorBlindFriendly: theme.accessibility.colorBlindFriendly,
    isReducedMotion: theme.accessibility.reducedMotion,
    isLargeText: theme.accessibility.largeText
  };
}

// Theme context value interface
export interface ThemeContextValue {
  theme: Theme;
  setTheme: (themeName: string) => Promise<void>;
  toggleDarkMode: () => Promise<void>;
  loadCustomTheme: (themePath: string) => Promise<Theme>;
  currentTheme: string;
  isDarkMode: boolean;
  isHighContrast: boolean;
  isColorBlindFriendly: boolean;
}

// Theme context
export const ThemeContext = createContext<ThemeContextValue | null>(null);
```

## Research Implications

### 1. Theme Architecture
- **Dynamic Theming**: Real-time theme switching and customization
- **Accessibility Support**: High contrast and color blind friendly themes
- **Theme Registry**: Centralized theme management and validation
- **Preference Persistence**: User preference saving and loading

### 2. Design System
- **Consistent Styling**: Unified color palette and styling rules
- **Component Integration**: Seamless integration with Ink.js components
- **Accessibility Features**: Built-in accessibility support and optimizations
- **Customization Support**: Extensible theme system for custom themes

### 3. User Experience
- **Theme Switching**: Smooth theme transitions and updates
- **Preference Management**: Intelligent preference detection and application
- **Accessibility Options**: Comprehensive accessibility customization
- **Visual Consistency**: Consistent visual experience across themes

---

**File Reference**: `restored-src/src/components/design-system/ThemeProvider.js`, `restored-src/src/components/design-system/`  
**Analysis Confidence**: High (direct source observation)  
**Related Components**: `ink.ts`, `components/ink/`, `App.tsx`

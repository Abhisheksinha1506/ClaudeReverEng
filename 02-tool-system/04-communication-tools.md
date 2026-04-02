# Communication Tools

## Introduction

Claude Code provides sophisticated communication tools that enable AI agents to interact with external systems, fetch web content, and integrate with various APIs. These tools expand the agent's capabilities beyond local file operations to include network communication and external data retrieval.

## WebFetchTool - HTTP/HTTPS Communication

### Core Architecture
```typescript
// WebFetchTool implementation for web requests
export class WebFetchTool implements Tool<WebFetchInput, WebFetchResult> {
  name = 'web_fetch';
  description = 'Fetch content from web URLs with comprehensive error handling';
  
  inputSchema = {
    type: 'object',
    properties: {
      url: {
        type: 'string',
        description: 'URL to fetch content from'
      },
      method: {
        type: 'string',
        enum: ['GET', 'POST', 'PUT', 'DELETE', 'PATCH'],
        description: 'HTTP method to use',
        default: 'GET'
      },
      headers: {
        type: 'object',
        description: 'HTTP headers to include',
        additionalProperties: { type: 'string' }
      },
      body: {
        type: 'string',
        description: 'Request body for POST/PUT requests'
      },
      timeout: {
        type: 'number',
        description: 'Request timeout in milliseconds',
        minimum: 1000,
        maximum: 60000,
        default: 30000
      },
      follow_redirects: {
        type: 'boolean',
        description: 'Follow HTTP redirects',
        default: true
      },
      max_response_size: {
        type: 'number',
        description: 'Maximum response size in bytes',
        default: 10485760 // 10MB
      }
    },
    required: ['url']
  };
  
  async execute(input: WebFetchInput, context: ToolUseContext): Promise<WebFetchResult> {
    // 1. Validate URL and permissions
    await this.validateUrlPermission(input.url, context);
    
    // 2. Parse and validate URL
    const parsedUrl = this.parseUrl(input.url);
    
    // 3. Setup request configuration
    const requestConfig = await this.setupRequest(input, parsedUrl);
    
    // 4. Execute HTTP request
    const response = await this.executeHttpRequest(requestConfig);
    
    // 5. Process and validate response
    return await this.processHttpResponse(response, requestConfig);
  }
}
```

### URL Validation and Security
```typescript
// Comprehensive URL validation and security checking
class UrlValidator {
  async validateUrlPermission(url: string, context: ToolUseContext): Promise<void> {
    // 1. Parse URL
    let parsedUrl: URL;
    try {
      parsedUrl = new URL(url);
    } catch (error) {
      throw new Error(`Invalid URL format: ${error.message}`);
    }
    
    // 2. Check protocol
    if (!this.isAllowedProtocol(parsedUrl.protocol)) {
      throw new Error(`Protocol not allowed: ${parsedUrl.protocol}`);
    }
    
    // 3. Check against deny list
    if (this.isDeniedDomain(parsedUrl.hostname)) {
      throw new Error(`Domain not allowed: ${parsedUrl.hostname}`);
    }
    
    // 4. Check for suspicious patterns
    if (this.hasSuspiciousPatterns(url)) {
      throw new Error('URL contains suspicious patterns');
    }
    
    // 5. Check network permission
    await this.checkNetworkPermission(parsedUrl, context);
  }
  
  private isAllowedProtocol(protocol: string): boolean {
    const allowedProtocols = ['http:', 'https:'];
    return allowedProtocols.includes(protocol);
  }
  
  private isDeniedDomain(hostname?: string): boolean {
    if (!hostname) return false;
    
    const deniedDomains = [
      'localhost',
      '127.0.0.1',
      '0.0.0.0',
      '::1',
      // Internal network ranges
      '10.0.0.0',
      '172.16.0.0',
      '192.168.0.0'
    ];
    
    return deniedDomains.some(domain => hostname.includes(domain));
  }
  
  private hasSuspiciousPatterns(url: string): boolean {
    const suspiciousPatterns = [
      /file:\/\//i,           // File protocol
      /ftp:\/\//i,            // FTP protocol
      /javascript:/i,         // JavaScript protocol
      /data:/i,               // Data protocol
      /localhost/i,           // Localhost
      /127\.0\.0\.1/,         // Localhost IP
      /192\.168\./,           // Private network
      /10\./,                 // Private network
      /172\.16\./,            // Private network
      /\.\.\//,               // Path traversal
      /%2e%2e\//i,           // URL encoded path traversal
    ];
    
    return suspiciousPatterns.some(pattern => pattern.test(url));
  }
  
  private async checkNetworkPermission(url: URL, context: ToolUseContext): Promise<void> {
    // Check if network access is allowed
    if (!context.canUseTool('web_fetch', { url: url.toString() })) {
      throw new Error('Network access not permitted');
    }
    
    // Check against user-defined allow/deny lists
    const userPermissions = await this.getUserNetworkPermissions(context);
    
    if (userPermissions.allowedDomains.length > 0) {
      if (!userPermissions.allowedDomains.some(domain => url.hostname?.includes(domain))) {
        throw new Error(`Domain not in allow list: ${url.hostname}`);
      }
    }
    
    if (userPermissions.deniedDomains.some(domain => url.hostname?.includes(domain))) {
      throw new Error(`Domain in deny list: ${url.hostname}`);
    }
  }
}
```

### HTTP Request Execution
```typescript
// HTTP request execution with comprehensive error handling
class HttpRequestExecutor {
  async executeRequest(config: HttpRequestConfig): Promise<HttpResponse> {
    const controller = new AbortController();
    const timeoutId = setTimeout(() => controller.abort(), config.timeout);
    
    try {
      const fetchOptions: RequestInit = {
        method: config.method,
        headers: config.headers,
        signal: controller.signal,
        body: config.body
      };
      
      const response = await fetch(config.url.toString(), fetchOptions);
      
      clearTimeout(timeoutId);
      
      // Check response status
      if (!response.ok) {
        throw new HttpError(response.status, response.statusText);
      }
      
      // Check response size
      const contentLength = response.headers.get('content-length');
      if (contentLength && parseInt(contentLength) > config.maxResponseSize) {
        throw new Error(`Response too large: ${contentLength} bytes`);
      }
      
      // Read response body
      const responseText = await this.readResponseBody(response, config.maxResponseSize);
      
      return {
        status: response.status,
        statusText: response.statusText,
        headers: this.parseHeaders(response.headers),
        url: response.url,
        content: responseText,
        size: responseText.length,
        contentType: response.headers.get('content-type') || 'unknown'
      };
      
    } catch (error) {
      clearTimeout(timeoutId);
      
      if (error.name === 'AbortError') {
        throw new Error(`Request timeout after ${config.timeout}ms`);
      }
      
      throw error;
    }
  }
  
  private async readResponseBody(
    response: Response,
    maxSize: number
  ): Promise<string> {
    const reader = response.body?.getReader();
    if (!reader) {
      throw new Error('No response body reader available');
    }
    
    let content = '';
    let totalSize = 0;
    
    while (true) {
      const { done, value } = await reader.read();
      
      if (done) break;
      
      totalSize += value.length;
      if (totalSize > maxSize) {
        reader.cancel();
        throw new Error(`Response exceeds maximum size: ${totalSize} bytes`);
      }
      
      content += new TextDecoder().decode(value);
    }
    
    return content;
  }
  
  private parseHeaders(headers: Headers): Record<string, string> {
    const result: Record<string, string> = {};
    
    headers.forEach((value, key) => {
      result[key.toLowerCase()] = value;
    });
    
    return result;
  }
}
```

### Response Processing and Content Handling
```typescript
// Response content processing and formatting
class ResponseProcessor {
  async processResponse(
    response: HttpResponse,
    config: HttpRequestConfig
  ): Promise<WebFetchResult> {
    const result: WebFetchResult = {
      success: true,
      url: response.url,
      status: response.status,
      statusText: response.statusText,
      headers: response.headers,
      content: response.content,
      contentType: response.contentType,
      size: response.size,
      requestMethod: config.method
    };
    
    // Process content based on type
    const contentInfo = await this.analyzeContent(response);
    result.contentInfo = contentInfo;
    
    // Extract metadata
    result.metadata = this.extractMetadata(response, contentInfo);
    
    // Check for security issues in content
    const securityIssues = await this.checkContentSecurity(response.content);
    if (securityIssues.length > 0) {
      result.securityWarnings = securityIssues;
    }
    
    return result;
  }
  
  private async analyzeContent(response: HttpResponse): Promise<ContentInfo> {
    const contentType = response.contentType;
    const content = response.content;
    
    const info: ContentInfo = {
      type: this.detectContentType(contentType),
      encoding: this.detectEncoding(contentType, content),
      language: this.detectLanguage(contentType, content),
      size: content.length,
      truncated: false
    };
    
    // Check if content was truncated
    if (content.length > this.getMaxDisplaySize()) {
      info.truncated = true;
      info.originalSize = content.length;
    }
    
    return info;
  }
  
  private detectContentType(contentType: string): string {
    if (contentType.includes('application/json')) return 'json';
    if (contentType.includes('text/html')) return 'html';
    if (contentType.includes('text/xml')) return 'xml';
    if (contentType.includes('text/plain')) return 'text';
    if (contentType.includes('application/octet-stream')) return 'binary';
    if (contentType.includes('image/')) return 'image';
    if (contentType.includes('text/css')) return 'css';
    if (contentType.includes('application/javascript')) return 'javascript';
    
    return 'unknown';
  }
  
  private async checkContentSecurity(content: string): Promise<SecurityWarning[]> {
    const warnings: SecurityWarning[] = [];
    
    // Check for potentially malicious content
    if (content.includes('<script') && content.includes('javascript:')) {
      warnings.push({
        type: 'malicious_script',
        message: 'Content contains potentially malicious JavaScript',
        severity: 'high'
      });
    }
    
    // Check for phishing indicators
    if (this.hasPhishingIndicators(content)) {
      warnings.push({
        type: 'phishing_indicators',
        message: 'Content contains potential phishing indicators',
        severity: 'medium'
      });
    }
    
    // Check for suspicious URLs
    const suspiciousUrls = this.extractSuspiciousUrls(content);
    if (suspiciousUrls.length > 0) {
      warnings.push({
        type: 'suspicious_urls',
        message: `Content contains ${suspiciousUrls.length} suspicious URLs`,
        severity: 'medium',
        details: suspiciousUrls
      });
    }
    
    return warnings;
  }
}
```

## Email Communication Tools

### Email Sending Tool
```typescript
// Email sending capabilities (feature-gated)
export class EmailTool implements Tool<EmailInput, EmailResult> {
  name = 'email_send';
  description = 'Send emails with attachments and formatting';
  
  inputSchema = {
    type: 'object',
    properties: {
      to: {
        type: 'array',
        items: { type: 'string' },
        description: 'Recipient email addresses'
      },
      cc: {
        type: 'array',
        items: { type: 'string' },
        description: 'CC recipients'
      },
      bcc: {
        type: 'array',
        items: { type: 'string' },
        description: 'BCC recipients'
      },
      subject: {
        type: 'string',
        description: 'Email subject'
      },
      body: {
        type: 'string',
        description: 'Email body content'
      },
      format: {
        type: 'string',
        enum: ['text', 'html'],
        description: 'Email format',
        default: 'text'
      },
      attachments: {
        type: 'array',
        items: {
          type: 'object',
          properties: {
            filename: { type: 'string' },
            content: { type: 'string' },
            contentType: { type: 'string' }
          }
        },
        description: 'Email attachments'
      }
    },
    required: ['to', 'subject', 'body']
  };
  
  async execute(input: EmailInput, context: ToolUseContext): Promise<EmailResult> {
    // Check if email is enabled
    if (!this.isEmailEnabled(context)) {
      throw new Error('Email functionality is not enabled');
    }
    
    // Validate email addresses
    await this.validateEmailAddresses(input);
    
    // Check content security
    await this.validateEmailContent(input);
    
    // Send email
    const result = await this.sendEmail(input, context);
    
    return result;
  }
  
  private async sendEmail(input: EmailInput, context: ToolUseContext): Promise<EmailResult> {
    const emailConfig = await this.getEmailConfig(context);
    
    try {
      // Create email message
      const message = this.createEmailMessage(input);
      
      // Send via configured provider
      const provider = this.getEmailProvider(emailConfig.provider);
      const sendResult = await provider.send(message, emailConfig);
      
      return {
        success: true,
        messageId: sendResult.messageId,
        recipients: input.to,
        sentAt: new Date(),
        provider: emailConfig.provider
      };
      
    } catch (error) {
      return {
        success: false,
        error: error.message,
        recipients: input.to,
        provider: emailConfig.provider
      };
    }
  }
}
```

## API Integration Tools

### Generic API Client Tool
```typescript
// Generic API communication tool
export class ApiClientTool implements Tool<ApiInput, ApiResult> {
  name = 'api_call';
  description = 'Make API calls to external services';
  
  inputSchema = {
    type: 'object',
    properties: {
      service: {
        type: 'string',
        description: 'API service name or URL'
      },
      endpoint: {
        type: 'string',
        description: 'API endpoint path'
      },
      method: {
        type: 'string',
        enum: ['GET', 'POST', 'PUT', 'DELETE', 'PATCH'],
        description: 'HTTP method'
      },
      headers: {
        type: 'object',
        description: 'API headers'
      },
      parameters: {
        type: 'object',
        description: 'API parameters'
      },
      body: {
        type: 'object',
        description: 'Request body for POST/PUT requests'
      },
      authentication: {
        type: 'object',
        description: 'Authentication configuration'
      }
    },
    required: ['service', 'endpoint', 'method']
  };
  
  async execute(input: ApiInput, context: ToolUseContext): Promise<ApiResult> {
    // 1. Resolve API configuration
    const apiConfig = await this.resolveApiConfig(input.service, context);
    
    // 2. Validate API access permission
    await this.validateApiAccess(apiConfig, context);
    
    // 3. Setup authentication
    const authHeaders = await this.setupAuthentication(input.authentication, apiConfig);
    
    // 4. Build request
    const request = await this.buildApiRequest(input, apiConfig, authHeaders);
    
    // 5. Execute API call
    const response = await this.executeApiCall(request);
    
    // 6. Process response
    return await this.processApiResponse(response, apiConfig);
  }
  
  private async resolveApiConfig(service: string, context: ToolUseContext): Promise<ApiConfig> {
    // Check if it's a predefined service
    const predefinedConfig = this.getPredefinedServiceConfig(service);
    if (predefinedConfig) {
      return predefinedConfig;
    }
    
    // Treat as custom URL
    if (service.startsWith('http://') || service.startsWith('https://')) {
      return {
        baseUrl: service,
        name: 'custom',
        authentication: null
      };
    }
    
    throw new Error(`Unknown API service: ${service}`);
  }
  
  private async setupAuthentication(
    authConfig: any,
    apiConfig: ApiConfig
  ): Promise<Record<string, string>> {
    const headers: Record<string, string> = {};
    
    if (!authConfig && !apiConfig.authentication) {
      return headers;
    }
    
    const auth = authConfig || apiConfig.authentication;
    
    switch (auth.type) {
      case 'bearer':
        headers['Authorization'] = `Bearer ${auth.token}`;
        break;
        
      case 'api_key':
        headers[auth.header || 'X-API-Key'] = auth.key;
        break;
        
      case 'basic':
        const credentials = Buffer(`${auth.username}:${auth.password}`).toString('base64');
        headers['Authorization'] = `Basic ${credentials}`;
        break;
        
      case 'oauth':
        const oauthToken = await this.getOAuthToken(auth);
        headers['Authorization'] = `Bearer ${oauthToken}`;
        break;
        
      default:
        throw new Error(`Unsupported authentication type: ${auth.type}`);
    }
    
    return headers;
  }
}
```

## Communication Security

### Content Security Validation
```typescript
// Communication content security framework
class CommunicationSecurityValidator {
  async validateWebContent(content: string, url: string): Promise<SecurityValidation> {
    const validation: SecurityValidation = {
      isSafe: true,
      warnings: [],
      blocked: false,
      reason: ''
    };
    
    // Check for malicious content patterns
    const maliciousPatterns = [
      /<script[^>]*>.*?<\/script>/gis,
      /javascript:/gi,
      /data:text\/html/gi,
      /on\w+\s*=/gi
    ];
    
    for (const pattern of maliciousPatterns) {
      if (pattern.test(content)) {
        validation.warnings.push({
          type: 'malicious_pattern',
          message: 'Content contains potentially malicious script patterns',
          severity: 'high'
        });
        validation.isSafe = false;
      }
    }
    
    // Check for phishing indicators
    const phishingIndicators = this.detectPhishingIndicators(content, url);
    if (phishingIndicators.length > 0) {
      validation.warnings.push({
        type: 'phishing',
        message: 'Content shows signs of phishing',
        severity: 'medium',
        details: phishingIndicators
      });
    }
    
    // Check for data exfiltration patterns
    const exfiltrationPatterns = this.detectDataExfiltration(content);
    if (exfiltrationPatterns.length > 0) {
      validation.warnings.push({
        type: 'data_exfiltration',
        message: 'Content may attempt data exfiltration',
        severity: 'high',
        details: exfiltrationPatterns
      });
      validation.isSafe = false;
    }
    
    return validation;
  }
  
  private detectPhishingIndicators(content: string, url: string): string[] {
    const indicators: string[] = [];
    
    // Check for brand impersonation
    const brands = ['paypal', 'amazon', 'google', 'microsoft', 'apple'];
    for (const brand of brands) {
      if (content.toLowerCase().includes(brand) && !url.toLowerCase().includes(brand)) {
        indicators.push(`Brand impersonation: ${brand}`);
      }
    }
    
    // Check for urgent action language
    const urgentLanguage = [
      'urgent',
      'immediate action required',
      'account suspended',
      'verify now',
      'click here immediately'
    ];
    
    for (const phrase of urgentLanguage) {
      if (content.toLowerCase().includes(phrase)) {
        indicators.push(`Urgent action language: ${phrase}`);
      }
    }
    
    return indicators;
  }
  
  private detectDataExfiltration(content: string): string[] {
    const patterns = [
      /document\.location/gi,
      /window\.location/gi,
      /fetch\s*\(/gi,
      /XMLHttpRequest/gi,
      /navigator\.sendBeacon/gi
    ];
    
    const found: string[] = [];
    for (const pattern of patterns) {
      if (pattern.test(content)) {
        found.push(pattern.source);
      }
    }
    
    return found;
  }
}
```

### Rate Limiting and Abuse Prevention
```typescript
// Rate limiting for communication tools
class CommunicationRateLimiter {
  private requestCounts = new Map<string, RequestCount>();
  private globalLimits = new Map<string, RateLimit>();
  
  constructor() {
    // Initialize default rate limits
    this.globalLimits.set('web_fetch', {
      requests: 100,
      window: 60000, // 1 minute
      burst: 10
    });
    
    this.globalLimits.set('api_call', {
      requests: 50,
      window: 60000,
      burst: 5
    });
    
    this.globalLimits.set('email_send', {
      requests: 10,
      window: 3600000, // 1 hour
      burst: 2
    });
  }
  
  async checkRateLimit(
    toolName: string,
    identifier: string = 'global'
  ): Promise<RateLimitResult> {
    const limit = this.globalLimits.get(toolName);
    if (!limit) {
      return { allowed: true };
    }
    
    const key = `${toolName}:${identifier}`;
    const count = this.requestCounts.get(key) || {
      requests: [],
      burstCount: 0
    };
    
    const now = Date.now();
    const windowStart = now - limit.window;
    
    // Clean old requests
    count.requests = count.requests.filter(time => time > windowStart);
    
    // Check rate limit
    if (count.requests.length >= limit.requests) {
      return {
        allowed: false,
        reason: 'Rate limit exceeded',
        resetTime: Math.min(...count.requests) + limit.window
      };
    }
    
    // Check burst limit
    const recentBurst = count.requests.filter(time => now - time < 1000); // Last 1 second
    if (recentBurst.length >= limit.burst) {
      return {
        allowed: false,
        reason: 'Burst limit exceeded',
        resetTime: now + 1000
      };
    }
    
    return { allowed: true };
  }
  
  async recordRequest(toolName: string, identifier: string = 'global'): Promise<void> {
    const key = `${toolName}:${identifier}`;
    const count = this.requestCounts.get(key) || {
      requests: [],
      burstCount: 0
    };
    
    count.requests.push(Date.now());
    this.requestCounts.set(key, count);
  }
}
```

## Research Implications

### 1. Network Security
- **URL Validation**: Comprehensive security checking for web requests
- **Content Analysis**: Malicious content detection and filtering
- **Rate Limiting**: Abuse prevention and resource protection
- **Authentication**: Multi-method authentication support

### 2. API Integration
- **Generic Framework**: Flexible API client supporting multiple services
- **Authentication Management**: OAuth, API keys, and basic auth support
- **Error Handling**: Comprehensive error recovery and reporting
- **Response Processing**: Intelligent content analysis and formatting

### 3. Communication Architecture
- **Modular Design**: Separate tools for different communication types
- **Security First**: Built-in security validation and monitoring
- **Extensible**: Easy addition of new communication providers
- **Performance Optimized**: Efficient request handling and response processing

---

**File Reference**: `restored-src/src/tools/WebFetchTool/`, `restored-src/src/utils/http.js`  
**Analysis Confidence**: High (direct source observation)  
**Related Components**: `services/api/`, `utils/security/`, `utils/rateLimiting/`

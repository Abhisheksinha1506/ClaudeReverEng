# Authentication and Security

## Introduction

Claude Code's MCP integration implements comprehensive authentication and security mechanisms to ensure secure communication with MCP servers while supporting various deployment scenarios and enterprise requirements.

## Authentication Architecture

### Authentication Configuration
```typescript
// MCP authentication configuration schema
export const McpAuthConfigSchema = z.object({
  type: z.enum(['none', 'basic', 'bearer', 'oauth2', 'apikey', 'xaa']),
  
  // Basic authentication
  username: z.string().optional(),
  password: z.string().optional(),
  
  // Bearer token authentication
  token: z.string().optional(),
  
  // API key authentication
  apiKey: z.string().optional(),
  headerName: z.string().optional(),
  
  // OAuth 2.0 authentication
  clientId: z.string().optional(),
  clientSecret: z.string().optional(),
  authorizationUrl: z.string().url().optional(),
  tokenUrl: z.string().url().optional(),
  scopes: z.array(z.string()).optional(),
  
  // XAA (Cross-App Access) authentication
  xaaToken: z.string().optional(),
  xaaProvider: z.string().optional(),
  
  // Certificate authentication
  certPath: z.string().optional(),
  keyPath: z.string().optional(),
  caPath: z.string().optional(),
  
  // Common settings
  timeout: z.number().default(30000),
  retries: z.number().default(3)
});
```

### Authentication Manager
```typescript
// Centralized authentication management
export class MCPAuthenticationManager {
  private authProviders = new Map<string, AuthProvider>();
  private tokenCache = new Map<string, TokenCache>();
  private credentialStore = new CredentialStore();

  constructor() {
    this.initializeProviders();
  }

  async authenticate(
    config: McpServerConfig,
    context: AuthContext
  ): Promise<AuthResult> {
    if (!config.auth) {
      return { success: true, credentials: null };
    }

    const provider = this.authProviders.get(config.auth.type);
    if (!provider) {
      throw new Error(`Unsupported auth type: ${config.auth.type}`);
    }

    try {
      // Check cache first
      const cacheKey = this.getCacheKey(config, context);
      const cached = this.tokenCache.get(cacheKey);
      
      if (cached && !this.isTokenExpired(cached)) {
        return {
          success: true,
          credentials: cached.credentials,
          fromCache: true
        };
      }

      // Authenticate with provider
      const result = await provider.authenticate(config.auth, context);
      
      if (result.success && result.credentials) {
        // Cache successful authentication
        this.tokenCache.set(cacheKey, {
          credentials: result.credentials,
          expiresAt: this.calculateExpiration(result.credentials),
          timestamp: new Date()
        });
      }

      return result;

    } catch (error) {
      throw new AuthenticationError(
        `Authentication failed for ${config.auth.type}`,
        error
      );
    }
  }

  private initializeProviders(): void {
    this.authProviders.set('none', new NoAuthProvider());
    this.authProviders.set('basic', new BasicAuthProvider());
    this.authProviders.set('bearer', new BearerAuthProvider());
    this.authProviders.set('apikey', new ApiKeyAuthProvider());
    this.authProviders.set('oauth2', new OAuth2Provider());
    this.authProviders.set('xaa', new XAAProvider());
  }
}
```

## OAuth 2.0 Implementation

### OAuth 2.0 Provider
```typescript
// OAuth 2.0 authentication provider
export class OAuth2Provider implements AuthProvider {
  async authenticate(
    config: McpAuthConfig,
    context: AuthContext
  ): Promise<AuthResult> {
    switch (config.grantType) {
      case 'authorization_code':
        return this.handleAuthorizationCodeFlow(config, context);
      case 'client_credentials':
        return this.handleClientCredentialsFlow(config);
      case 'refresh_token':
        return this.handleRefreshTokenFlow(config);
      default:
        throw new Error(`Unsupported grant type: ${config.grantType}`);
    }
  }

  private async handleAuthorizationCodeFlow(
    config: McpAuthConfig,
    context: AuthContext
  ): Promise<AuthResult> {
    // Generate PKCE verifier
    const codeVerifier = this.generateCodeVerifier();
    const codeChallenge = this.generateCodeChallenge(codeVerifier);

    // Build authorization URL
    const authUrl = new URL(config.authorizationUrl!);
    authUrl.searchParams.set('response_type', 'code');
    authUrl.searchParams.set('client_id', config.clientId!);
    authUrl.searchParams.set('redirect_uri', config.redirectUri!);
    authUrl.searchParams.set('scope', config.scopes?.join(' ') || '');
    authUrl.searchParams.set('code_challenge', codeChallenge);
    authUrl.searchParams.set('code_challenge_method', 'S256');
    authUrl.searchParams.set('state', this.generateState());

    // Initiate authorization flow
    if (context.interactive) {
      const authResult = await this.initiateInteractiveAuth(authUrl, context);
      
      if (authResult.success) {
        // Exchange authorization code for tokens
        const tokenResult = await this.exchangeCodeForTokens(
          authResult.code!,
          codeVerifier,
          config
        );
        
        return {
          success: true,
          credentials: {
            type: 'oauth2',
            accessToken: tokenResult.access_token,
            refreshToken: tokenResult.refresh_token,
            expiresAt: new Date(Date.now() + tokenResult.expires_in * 1000),
            scopes: tokenResult.scope?.split(' ') || []
          }
        };
      }
    }

    throw new Error('OAuth 2.0 authorization failed');
  }

  private async exchangeCodeForTokens(
    code: string,
    codeVerifier: string,
    config: McpAuthConfig
  ): Promise<TokenResponse> {
    const tokenResponse = await fetch(config.tokenUrl!, {
      method: 'POST',
      headers: {
        'Content-Type': 'application/x-www-form-urlencoded',
        'Accept': 'application/json'
      },
      body: new URLSearchParams({
        grant_type: 'authorization_code',
        client_id: config.clientId!,
        client_secret: config.clientSecret!,
        code,
        code_verifier: codeVerifier,
        redirect_uri: config.redirectUri!
      })
    });

    if (!tokenResponse.ok) {
      throw new Error(`Token exchange failed: ${tokenResponse.statusText}`);
    }

    return tokenResponse.json();
  }

  private generateCodeVerifier(): string {
    const array = new Uint8Array(32);
    crypto.getRandomValues(array);
    return base64url.encode(array);
  }

  private generateCodeChallenge(verifier: string): string {
    const encoder = new TextEncoder();
    const data = encoder.encode(verifier);
    return base64url.encode(crypto.subtle.digestSync('SHA-256', data));
  }
}
```

### PKCE (Proof Key for Code Exchange)
```typescript
// PKCE implementation for secure OAuth flows
export class PKCEManager {
  generateVerifier(): string {
    const array = new Uint8Array(128);
    crypto.getRandomValues(array);
    
    // Use URL-safe base64 without padding
    const verifier = base64url.encode(array);
    
    // Ensure minimum length (43-128 characters)
    if (verifier.length < 43) {
      return verifier.padEnd(43, 'A');
    }
    
    return verifier.slice(0, 128);
  }

  generateChallenge(verifier: string): string {
    const encoder = new TextEncoder();
    const data = encoder.encode(verifier);
    const hash = crypto.subtle.digestSync('SHA-256', data);
    return base64url.encode(hash);
  }

  validateChallenge(verifier: string, challenge: string): boolean {
    const expectedChallenge = this.generateChallenge(verifier);
    return expectedChallenge === challenge;
  }
}
```

## XAA (Cross-App Access) Authentication

### XAA Provider
```typescript
// XAA authentication provider for cross-app access
export class XAAProvider implements AuthProvider {
  async authenticate(
    config: McpAuthConfig,
    context: AuthContext
  ): Promise<AuthResult> {
    switch (config.xaaProvider) {
      case 'claudeai':
        return this.authenticateWithClaudeAI(config, context);
      case 'enterprise':
        return this.authenticateWithEnterprise(config, context);
      default:
        throw new Error(`Unsupported XAA provider: ${config.xaaProvider}`);
    }
  }

  private async authenticateWithClaudeAI(
    config: McpAuthConfig,
    context: AuthContext
  ): Promise<AuthResult> {
    // Validate XAA token
    const tokenValidation = await this.validateXAAToken(config.xaaToken!);
    
    if (!tokenValidation.valid) {
      throw new Error('Invalid XAA token');
    }

    // Exchange XAA token for MCP credentials
    const exchangeResult = await this.exchangeXAAForCredentials(
      config.xaaToken!,
      tokenValidation
    );

    return {
      success: true,
      credentials: {
        type: 'xaa',
        xaaToken: config.xaaToken,
        mcpToken: exchangeResult.mcpToken,
        expiresAt: exchangeResult.expiresAt,
        permissions: exchangeResult.permissions
      }
    };
  }

  private async validateXAAToken(token: string): Promise<TokenValidation> {
    try {
      // Decode JWT token
      const [headerB64, payloadB64, signatureB64] = token.split('.');
      const payload = JSON.parse(base64url.decode(payloadB64));

      // Validate token structure
      if (!payload.sub || !payload.exp || !payload.iss) {
        return { valid: false, error: 'Invalid token structure' };
      }

      // Validate expiration
      if (payload.exp < Date.now() / 1000) {
        return { valid: false, error: 'Token expired' };
      }

      // Validate issuer
      if (payload.iss !== 'https://claude.ai') {
        return { valid: false, error: 'Invalid issuer' };
      }

      // Validate signature (in production, verify against public key)
      const signatureValid = await this.verifyTokenSignature(
        `${headerB64}.${payloadB64}`,
        signatureB64
      );

      return {
        valid: signatureValid,
        payload,
        expiresAt: new Date(payload.exp * 1000)
      };

    } catch (error) {
      return { valid: false, error: 'Token parsing failed' };
    }
  }

  private async exchangeXAAForCredentials(
    xaaToken: string,
    tokenValidation: TokenValidation
  ): Promise<XAAExchangeResult> {
    const response = await fetch('https://api.claude.ai/mcp/exchange', {
      method: 'POST',
      headers: {
        'Authorization': `Bearer ${xaaToken}`,
        'Content-Type': 'application/json'
      },
      body: JSON.stringify({
        requestedScopes: ['tools', 'resources'],
        sessionId: tokenValidation.payload.session_id
      })
    });

    if (!response.ok) {
      throw new Error(`XAA exchange failed: ${response.statusText}`);
    }

    return response.json();
  }
}
```

## Certificate-Based Authentication

### Certificate Provider
```typescript
// Certificate-based authentication provider
export class CertificateAuthProvider implements AuthProvider {
  async authenticate(
    config: McpAuthConfig,
    context: AuthContext
  ): Promise<AuthResult> {
    // Load certificates
    const cert = await this.loadCertificate(config.certPath!);
    const key = await this.loadPrivateKey(config.keyPath!);
    const ca = await this.loadCACertificate(config.caPath!);

    // Create TLS options
    const tlsOptions = {
      cert,
      key,
      ca,
      rejectUnauthorized: true,
      checkServerIdentity: (servername: string, cert: any) => {
        // Custom server identity validation
        return this.validateServerIdentity(servername, cert);
      }
    };

    // Perform mutual TLS authentication
    const authResult = await this.performMutualTLSAuth(
      config,
      tlsOptions,
      context
    );

    return authResult;
  }

  private async loadCertificate(certPath: string): Promise<string> {
    try {
      const certData = await fs.readFile(certPath, 'utf-8');
      return certData;
    } catch (error) {
      throw new Error(`Failed to load certificate from ${certPath}`);
    }
  }

  private async loadPrivateKey(keyPath: string): Promise<string> {
    try {
      const keyData = await fs.readFile(keyPath, 'utf-8');
      return keyData;
    } catch (error) {
      throw new Error(`Failed to load private key from ${keyPath}`);
    }
  }

  private async performMutualTLSAuth(
    config: McpAuthConfig,
    tlsOptions: any,
    context: AuthContext
  ): Promise<AuthResult> {
    // Create HTTPS agent with custom TLS options
    const httpsAgent = new https.Agent({
      ...tlsOptions,
      keepAlive: true,
      maxSockets: 10
    });

    // Perform authenticated request
    const response = await fetch(config.tokenUrl!, {
      method: 'POST',
      agent: httpsAgent,
      headers: {
        'Content-Type': 'application/json',
        'X-Client-Cert-CN': this.extractCertCN(tlsOptions.cert)
      },
      body: JSON.stringify({
        client_id: config.clientId,
        timestamp: Date.now()
      })
    });

    if (!response.ok) {
      throw new Error(`Certificate auth failed: ${response.statusText}`);
    }

    const tokenData = await response.json();

    return {
      success: true,
      credentials: {
        type: 'certificate',
        accessToken: tokenData.access_token,
        expiresAt: new Date(Date.now() + tokenData.expires_in * 1000),
        certificateCN: this.extractCertCN(tlsOptions.cert)
      }
    };
  }
}
```

## Security Middleware

### Security Validation
```typescript
// Security validation middleware
export class MCPSecurityValidator {
  private securityPolicies = new Map<string, SecurityPolicy>();

  constructor() {
    this.initializeSecurityPolicies();
  }

  async validateConnection(
    config: McpServerConfig,
    context: SecurityContext
  ): Promise<SecurityValidationResult> {
    const result: SecurityValidationResult = {
      isValid: true,
      violations: [],
      warnings: [],
      riskLevel: 'low'
    };

    // 1. Validate URL security
    if (config.url) {
      const urlValidation = this.validateUrlSecurity(config.url);
      result.violations.push(...urlValidation.violations);
      result.warnings.push(...urlValidation.warnings);
    }

    // 2. Validate authentication security
    if (config.auth) {
      const authValidation = this.validateAuthSecurity(config.auth);
      result.violations.push(...authValidation.violations);
      result.warnings.push(...authValidation.warnings);
    }

    // 3. Validate transport security
    const transportValidation = this.validateTransportSecurity(config);
    result.violations.push(...transportValidation.violations);
    result.warnings.push(...transportValidation.warnings);

    // 4. Apply security policies
    const policyValidation = this.applySecurityPolicies(config, context);
    result.violations.push(...policyValidation.violations);
    result.warnings.push(...policyValidation.warnings);

    // 5. Calculate overall risk level
    result.riskLevel = this.calculateRiskLevel(result.violations, result.warnings);
    result.isValid = result.violations.length === 0;

    return result;
  }

  private validateUrlSecurity(url: string): SecurityValidationResult {
    const result: SecurityValidationResult = {
      isValid: true,
      violations: [],
      warnings: [],
      riskLevel: 'low'
    };

    const urlObj = new URL(url);

    // Check protocol security
    if (!['https:', 'wss:'].includes(urlObj.protocol)) {
      result.violations.push({
        type: 'insecure_protocol',
        severity: 'high',
        description: `Insecure protocol: ${urlObj.protocol}`,
        recommendation: 'Use HTTPS or WSS'
      });
    }

    // Check for suspicious URLs
    if (urlObj.hostname === 'localhost' || urlObj.hostname === '127.0.0.1') {
      result.warnings.push({
        type: 'localhost_url',
        severity: 'medium',
        description: 'Connecting to localhost',
        recommendation: 'Ensure this is intentional'
      });
    }

    // Check for non-standard ports
    if (urlObj.port && ![443, 8443].includes(parseInt(urlObj.port))) {
      result.warnings.push({
        type: 'nonstandard_port',
        severity: 'low',
        description: `Non-standard port: ${urlObj.port}`,
        recommendation: 'Verify port is intentional'
      });
    }

    return result;
  }

  private validateAuthSecurity(auth: McpAuthConfig): SecurityValidationResult {
    const result: SecurityValidationResult = {
      isValid: true,
      violations: [],
      warnings: [],
      riskLevel: 'low'
    };

    switch (auth.type) {
      case 'none':
        result.warnings.push({
          type: 'no_authentication',
          severity: 'medium',
          description: 'No authentication configured',
          recommendation: 'Configure authentication for security'
        });
        break;

      case 'basic':
        if (!auth.username || !auth.password) {
          result.violations.push({
            type: 'incomplete_basic_auth',
            severity: 'high',
            description: 'Basic auth missing credentials',
            recommendation: 'Provide username and password'
          });
        }
        break;

      case 'bearer':
      case 'apikey':
        if (!auth.token && !auth.apiKey) {
          result.violations.push({
            type: 'missing_token',
            severity: 'high',
            description: 'Token or API key not provided',
            recommendation: 'Provide valid token or API key'
          });
        }
        break;

      case 'oauth2':
        if (!auth.clientId || !auth.authorizationUrl) {
          result.violations.push({
            type: 'incomplete_oauth_config',
            severity: 'high',
            description: 'OAuth 2.0 configuration incomplete',
            recommendation: 'Provide client ID and authorization URL'
          });
        }
        break;
    }

    return result;
  }
}
```

## Token Management

### Token Cache
```typescript
// Token caching and management
export class TokenCache {
  private cache = new Map<string, CachedToken>();
  private maxSize = 100;
  private defaultTTL = 3600000; // 1 hour

  set(key: string, token: CachedToken): void {
    // Remove oldest entry if cache is full
    if (this.cache.size >= this.maxSize) {
      const oldestKey = this.cache.keys().next().value;
      this.cache.delete(oldestKey!);
    }

    this.cache.set(key, {
      ...token,
      cachedAt: new Date()
    });
  }

  get(key: string): CachedToken | null {
    const token = this.cache.get(key);
    
    if (!token) {
      return null;
    }

    // Check if token is expired
    if (this.isExpired(token)) {
      this.cache.delete(key);
      return null;
    }

    return token;
  }

  delete(key: string): boolean {
    return this.cache.delete(key);
  }

  clear(): void {
    this.cache.clear();
  }

  private isExpired(token: CachedToken): boolean {
    if (!token.expiresAt) {
      // Use default TTL if no expiration
      const age = Date.now() - token.cachedAt.getTime();
      return age > this.defaultTTL;
    }

    return token.expiresAt < new Date();
  }

  // Cleanup expired tokens
  cleanup(): number {
    let removed = 0;
    
    for (const [key, token] of this.cache.entries()) {
      if (this.isExpired(token)) {
        this.cache.delete(key);
        removed++;
      }
    }

    return removed;
  }
}

interface CachedToken {
  credentials: AuthCredentials;
  expiresAt?: Date;
  cachedAt: Date;
  metadata?: Record<string, any>;
}
```

### Token Refresh
```typescript
// Automatic token refresh
export class TokenRefreshManager {
  private refreshCallbacks = new Map<string, () => Promise<AuthCredentials>>();

  registerRefreshCallback(
    key: string,
    callback: () => Promise<AuthCredentials>
  ): void {
    this.refreshCallbacks.set(key, callback);
  }

  async refreshTokenIfNeeded(
    credentials: AuthCredentials,
    config: McpAuthConfig
  ): Promise<AuthCredentials> {
    // Check if token needs refresh
    if (!this.needsRefresh(credentials)) {
      return credentials;
    }

    // Get refresh callback
    const callback = this.refreshCallbacks.get(this.getRefreshKey(config));
    if (!callback) {
      throw new Error('No refresh callback registered');
    }

    try {
      const newCredentials = await callback();
      return newCredentials;
    } catch (error) {
      throw new TokenRefreshError('Token refresh failed', error);
    }
  }

  private needsRefresh(credentials: AuthCredentials): boolean {
    if (!credentials.expiresAt) {
      return false;
    }

    // Refresh 5 minutes before expiration
    const refreshThreshold = 5 * 60 * 1000;
    return credentials.expiresAt.getTime() - Date.now() < refreshThreshold;
  }

  private getRefreshKey(config: McpAuthConfig): string {
    return `${config.type}:${config.clientId || 'anonymous'}`;
  }
}
```

## Research Implications

### 1. Authentication Architecture
- **Multi-Provider Support**: Support for various authentication methods
- **Security Standards**: OAuth 2.0, PKCE, XAA compliance
- **Token Management**: Secure token caching and refresh
- **Certificate Security**: Mutual TLS authentication

### 2. Security Validation
- **Comprehensive Validation**: Multi-layered security checks
- **Risk Assessment**: Dynamic risk level calculation
- **Policy Enforcement**: Configurable security policies
- **Threat Detection**: Suspicious pattern identification

### 3. Enterprise Integration
- **Cross-App Access**: XAA for enterprise scenarios
- **Certificate Management**: PKI integration
- **Security Compliance**: Enterprise security standards
- **Audit Trail**: Complete authentication logging

---

**File Reference**: `restored-src/src/services/mcp/auth/`, `restored-src/src/utils/security/`  
**Analysis Confidence**: High (direct source observation)  
**Related Components**: `services/mcp/client.ts`, `utils/credentials/`

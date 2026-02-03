# Security & Authentication Plan

## Security Overview

This document outlines the security architecture, authentication flows, authorization strategy, and data protection measures for the KidsQuiz platform.

---

## Authentication Strategy

### Azure AD B2C Configuration

**Service**: Azure Active Directory B2C (Consumer Identity)

#### Identity Providers

**Social Providers** (Recommended for kids - no password management):

1. **Google**
    - OAuth 2.0 flow
    - Scopes: `openid`, `profile`, `email`
    - Preferred for widespread adoption among kids/families

2. **Microsoft Account**
    - OAuth 2.0 flow
    - Good for schools using Microsoft 365
    - Scopes: `openid`, `profile`, `email`

3. **Future**: Facebook (optional, based on user feedback)

**Local Accounts** (Optional, discouraged):

- Email + password
- Not recommended for kids (password management burden)
- May be needed for parental accounts in Phase 3

#### User Flow Configuration

**Sign-Up / Sign-In Combined Flow**:

```yaml
Flow Name: B2C_1_SignUpSignIn
Identity Providers:
    - Google
    - Microsoft Account
User Attributes Collected:
    - displayName (auto-filled from provider, editable)
    - gradeLevel (custom attribute, required)
    - avatarUrl (custom attribute, optional)
    - parentEmail (custom attribute, optional for under-13)
Token Configuration:
    - ID Token: 1 hour lifetime
    - Access Token: 1 hour lifetime
    - Refresh Token: 14 days lifetime (sliding window)
    - Include custom claims: userId, gradeLevel, displayName
Multi-Factor Authentication: Disabled (not appropriate for kids)
Age Verification: Optional custom policy for COPPA compliance
```

**Profile Edit Flow**:

```yaml
Flow Name: B2C_1_ProfileEdit
Editable Attributes:
    - displayName
    - gradeLevel
    - avatarUrl
    - parentEmail (if initially provided)
```

**Password Reset Flow** (if local accounts enabled):

```yaml
Flow Name: B2C_1_PasswordReset
Methods:
    - Email verification code
    - (Future) SMS code for parent accounts
```

#### Custom Policies (Advanced Scenarios)

**Age Verification Policy** (COPPA Compliance):

```xml
<!-- Custom policy to collect parent email for users under 13 -->
<TechnicalProfile Id="AAD-UserWriteUsingLogonEmail-CollectParentEmail">
  <InputClaims>
    <InputClaim ClaimTypeReferenceId="dateOfBirth" />
  </InputClaims>
  <ValidationTechnicalProfiles>
    <ValidationTechnicalProfile ReferenceId="CheckAge-Under13" />
  </ValidationTechnicalProfiles>
</TechnicalProfile>
```

**Display Name Validation**:

- Length: 3-20 characters
- Allowed: Letters, numbers, spaces, hyphens, underscores
- Prohibited: Special characters, profanity (filter via API)
- Uniqueness: Not enforced (multiple users can have same display name)

---

## Authentication Flow

### Sign-In Flow Diagram

```
┌─────────────┐
│   User      │
│ (Browser)   │
└──────┬──────┘
       │ 1. Click "Sign In"
       ▼
┌─────────────────────┐
│  React App          │
│  (Static Web App)   │
└──────┬──────────────┘
       │ 2. Redirect to Azure AD B2C
       ▼
┌─────────────────────────────────┐
│   Azure AD B2C                  │
│   (Sign-In Page)                │
│   - Google button               │
│   - Microsoft button            │
└──────┬──────────────────────────┘
       │ 3. User selects provider
       ▼
┌─────────────────────┐
│  Google / Microsoft │
│  (OAuth Consent)    │
└──────┬──────────────┘
       │ 4. User approves
       ▼
┌─────────────────────────────────┐
│   Azure AD B2C                  │
│   (Check if first-time user)    │
└──────┬──────────────────────────┘
       │ 5. If first-time: Profile setup
       │    If returning: Issue tokens
       ▼
┌─────────────────────┐
│  React App          │
│  (receives tokens)  │
└──────┬──────────────┘
       │ 6. Store tokens (secure storage)
       │ 7. Call API with access token
       ▼
┌─────────────────────┐
│  API (.NET)         │
│  (validates token)  │
└──────┬──────────────┘
       │ 8. Check user in DB
       │    If not exists: Create user record
       ▼
┌─────────────────────┐
│  Cosmos DB          │
│  (User record)      │
└─────────────────────┘
```

### Token Management

**Frontend (React)**:

```typescript
// Store tokens in memory (best security)
class AuthService {
    private accessToken: string | null = null;
    private refreshToken: string | null = null;
    private tokenExpiry: number | null = null;

    async signIn() {
        // Redirect to Azure AD B2C
        window.location.href = getB2CSignInUrl();
    }

    async handleCallback(code: string) {
        // Exchange code for tokens
        const tokens = await exchangeCodeForTokens(code);
        this.setTokens(tokens);
    }

    async getAccessToken(): Promise<string> {
        if (this.isTokenExpired()) {
            await this.refreshAccessToken();
        }
        return this.accessToken!;
    }

    private async refreshAccessToken() {
        // Use refresh token to get new access token
        const tokens = await refreshTokens(this.refreshToken!);
        this.setTokens(tokens);
    }
}
```

**Alternative**: Store refresh token in httpOnly cookie (for XSS protection)

**Backend (.NET)**:

```csharp
// Validate JWT token from Azure AD B2C
services.AddAuthentication(JwtBearerDefaults.AuthenticationScheme)
    .AddJwtBearer(options =>
    {
        options.Authority = $"https://{tenantName}.b2clogin.com/{tenantId}/{policyName}/v2.0/";
        options.Audience = clientId;
        options.TokenValidationParameters = new TokenValidationParameters
        {
            ValidateIssuer = true,
            ValidateAudience = true,
            ValidateLifetime = true,
            ValidateIssuerSigningKey = true,
            ClockSkew = TimeSpan.FromMinutes(5)
        };
    });
```

---

## Authorization Strategy

### Role-Based Access Control (RBAC)

**Roles**:

1. **Student** (default role for all users)
    - Take quizzes
    - View own statistics and quiz history
    - View leaderboards
    - Edit own profile
    - Earn achievements

2. **Teacher** (Phase 3)
    - All student permissions
    - Create custom quizzes
    - View class statistics
    - Manage class roster
    - Assign quizzes to students

3. **Parent** (Phase 3)
    - View child's progress (with consent)
    - Manage child's account settings
    - Download child's data (GDPR)

4. **Admin** (internal only)
    - Manage all users
    - Create/edit quizzes
    - View all statistics (anonymized)
    - Moderate content
    - Configure platform settings

**Role Assignment**:

- Default: All new users are `Student`
- Role stored in:
    - Azure AD B2C custom claim (for token-based checks)
    - Cosmos DB User record (for database queries)
- Role promotion: Via admin panel (Phase 3)

### Permission Matrix

| Action             | Student | Teacher | Parent | Admin |
| ------------------ | ------- | ------- | ------ | ----- |
| Take quiz          | ✓       | ✓       | ✗      | ✓     |
| View own stats     | ✓       | ✓       | ✗      | ✓     |
| View leaderboards  | ✓       | ✓       | ✓      | ✓     |
| Edit own profile   | ✓       | ✓       | ✓      | ✓     |
| Create quiz        | ✗       | ✓       | ✗      | ✓     |
| View class stats   | ✗       | ✓       | ✗      | ✓     |
| View child stats   | ✗       | ✗       | ✓      | ✓     |
| Manage users       | ✗       | ✗       | ✗      | ✓     |
| Configure platform | ✗       | ✗       | ✗      | ✓     |

### API Authorization

**Attribute-Based Authorization** (.NET):

```csharp
[Authorize(Roles = "Student")]
[HttpPost("quizzes/{id}/start")]
public async Task<IActionResult> StartQuiz(string id) { ... }

[Authorize(Roles = "Teacher,Admin")]
[HttpPost("quizzes")]
public async Task<IActionResult> CreateQuiz([FromBody] QuizDto quiz) { ... }

[Authorize] // Any authenticated user
[HttpGet("users/me")]
public async Task<IActionResult> GetMyProfile() { ... }
```

**Resource-Based Authorization** (user can only access their own data):

```csharp
[Authorize]
[HttpGet("users/{userId}/attempts")]
public async Task<IActionResult> GetUserAttempts(string userId)
{
    var currentUserId = User.FindFirst("userId")?.Value;

    // User can only access their own data (unless admin)
    if (userId != currentUserId && !User.IsInRole("Admin"))
    {
        return Forbid();
    }

    var attempts = await _quizService.GetUserAttemptsAsync(userId);
    return Ok(attempts);
}
```

---

## Data Protection

### Encryption

**At Rest**:

- **Cosmos DB**: Encrypted by default (Microsoft-managed keys)
- **Blob Storage**: Encrypted by default
- **Redis**: Encrypted by default
- **Sensitive Fields**: Consider client-side encryption for highly sensitive data (e.g., parent email)
    - Use Azure Key Vault for encryption keys
    - Encrypt before storing in database
    - Decrypt after retrieval

**In Transit**:

- **HTTPS**: TLS 1.2+ enforced on all endpoints
- **Certificate Management**: Azure App Service provides managed certificates
- **HSTS**: HTTP Strict Transport Security enabled

**Example**: Client-side field encryption

```csharp
public class EncryptionService
{
    private readonly KeyVaultClient _keyVault;

    public async Task<string> EncryptAsync(string plainText)
    {
        var key = await _keyVault.GetKeyAsync("kidsquiz-encryption-key");
        // Encrypt using AES-256
        return EncryptAES256(plainText, key);
    }

    public async Task<string> DecryptAsync(string cipherText)
    {
        var key = await _keyVault.GetKeyAsync("kidsquiz-encryption-key");
        return DecryptAES256(cipherText, key);
    }
}
```

### Data Privacy

**Personal Identifiable Information (PII)**:

- Email: Stored encrypted, not shown to other users
- Display Name: Public (shown in leaderboards)
- Auth Provider ID: Stored, never exposed in API
- Parent Email: Encrypted, only accessible by user/parent/admin

**Data Minimization**:

- Only collect essential data
- No tracking cookies (except functional)
- No third-party analytics (use Application Insights only)
- No ads or marketing pixels

**Anonymization**:

- Leaderboards show display name + avatar (no real name)
- Quiz attempts don't expose PII in logs
- Analytics aggregated (no individual user tracking)

### GDPR Compliance

**Right to Access**:

- API endpoint: `GET /api/users/me/data-export`
- Returns all user data in JSON format
- Includes: profile, quiz attempts, achievements, statistics

**Right to Deletion**:

- API endpoint: `DELETE /api/users/me`
- Soft delete user record (mark as deleted, anonymize display name)
- Hard delete after 30 days (GDPR grace period)
- Cascade delete: quiz attempts, achievements, leaderboard entries
- Retain anonymized aggregated statistics

**Right to Rectification**:

- Users can edit profile data via profile settings
- API enforces validation to prevent data corruption

**Data Portability**:

- Export user data in machine-readable JSON format
- Include all quiz attempts, scores, achievements

### COPPA Compliance (Children's Online Privacy Protection Act)

**Age Verification**:

- If user is under 13, require parent email
- Send verification email to parent
- Parent must consent before child can use platform fully

**Parental Consent Flow** (Phase 2):

```
1. User signs up, enters date of birth
2. If under 13, prompt for parent email
3. Send email to parent with consent link
4. Parent clicks link, reviews privacy policy, consents
5. User account activated
```

**No Data Collection Without Consent**:

- Under-13 users can only browse quizzes, not take them
- Quiz attempts not saved until parent consents

**Delete on Request**:

- Parents can request deletion of child's data at any time

---

## Anti-Cheat Measures

### Quiz Session Security

**Session Token**:

- Generated when quiz starts
- Stored in Redis with expiration (time limit + 5 minutes)
- Must be included in all answer submissions
- One-time use (invalidated after quiz submission)

```typescript
interface QuizSession {
    sessionToken: string; // Unique token (UUID)
    userId: string;
    quizId: string;
    startedAt: number; // Timestamp
    expiresAt: number; // startedAt + timeLimit
    questionsShown: string[]; // Track which questions were served
    answersSubmitted: number; // Count of answers
}
```

**Server-Side Validation**:

- All answers validated on server (never trust client)
- Correct answers stored securely in database
- Client never receives correct answers until after submission

### Detection Mechanisms

**Suspiciously Fast Completion**:

```csharp
public bool IsSuspiciouslyFast(QuizAttempt attempt)
{
    var averageTimePerQuestion = attempt.Duration / attempt.Answers.Count;
    var minimumReasonableTime = 5; // seconds per question

    return averageTimePerQuestion < minimumReasonableTime;
}
```

**Tab Switching Detection** (Frontend):

```typescript
let tabSwitches = 0;

document.addEventListener('visibilitychange', () => {
    if (document.hidden) {
        tabSwitches++;
        // Report to API
        reportTabSwitch();
    }
});
```

**Copy/Paste Detection**:

```typescript
inputElement.addEventListener('paste', (e) => {
    e.preventDefault(); // Block paste for fill-in-blank questions
    reportCopyPaste();
});
```

**Perfect Score Anomaly**:

```csharp
public bool IsSuspiciouslyPerfect(User user, QuizAttempt attempt)
{
    // Check if user has multiple perfect scores on hard quizzes
    var recentPerfectScores = await GetRecentPerfectScoresAsync(user.UserId, days: 7);

    return recentPerfectScores.Count(q => q.Difficulty == "hard") > 5;
}
```

### Response to Flags

**Soft Flags** (minor violations):

- Tab switches > 3: Flag but allow leaderboard
- Slightly fast completion: Flag for review

**Hard Flags** (major violations):

- Impossible completion time (< 1 sec per question): Exclude from leaderboard
- Multiple perfect scores in short time: Temporary ban, require manual review

**Action**:

```csharp
public async Task ProcessAntiCheatFlagsAsync(QuizAttempt attempt)
{
    if (attempt.Flags.TabSwitches > 10 || attempt.Flags.SuspiciouslyFast)
    {
        attempt.EligibleForLeaderboard = false;
        await NotifyAdminsAsync($"User {attempt.UserId} flagged for suspicious activity");
    }

    // Log all flags for analysis
    await LogAntiCheatEventAsync(attempt);
}
```

---

## Rate Limiting & Throttling

### API Rate Limits

**Per User** (authenticated):

- **Quizzes**: 20 starts per hour (prevent spam)
- **API Calls**: 1000 requests per hour
- **Profile Updates**: 10 per hour

**Anonymous** (unauthenticated):

- Sign-in attempts: 5 per minute (prevent brute force)
- Public endpoints (e.g., quiz list): 100 per minute

### Implementation

**Redis-Based Rate Limiting**:

```csharp
public class RateLimitingMiddleware
{
    private readonly IDistributedCache _cache;

    public async Task<bool> CheckRateLimitAsync(string key, int limit, TimeSpan window)
    {
        var currentCount = await _cache.GetStringAsync(key);
        var count = int.Parse(currentCount ?? "0");

        if (count >= limit)
        {
            return false; // Rate limit exceeded
        }

        count++;
        await _cache.SetStringAsync(key, count.ToString(), new DistributedCacheEntryOptions
        {
            AbsoluteExpirationRelativeToNow = window
        });

        return true;
    }
}

// Usage
var key = $"ratelimit:quiz:{userId}";
if (!await CheckRateLimitAsync(key, limit: 20, window: TimeSpan.FromHours(1)))
{
    return StatusCode(429, "Too many quiz attempts. Please try again later.");
}
```

**Azure API Management** (Phase 2):

- Centralized rate limiting
- Throttling policies per subscription tier
- Quota management

---

## Infrastructure Security

### Network Security

**Azure Front Door** (WAF - Web Application Firewall):

- Block common attacks: SQL injection, XSS, CSRF
- Rate limiting at edge
- DDoS protection
- Geo-filtering (if needed)

**Private Endpoints**:

- Cosmos DB accessible only via private network
- Redis cache not exposed to public internet
- App Service connects via VNet integration

**Network Security Groups (NSG)**:

```yaml
Inbound Rules:
    - Allow HTTPS (443) from anywhere
    - Allow HTTP (80) from anywhere (redirect to HTTPS)
    - Deny all other inbound traffic

Outbound Rules:
    - Allow outbound to Cosmos DB (private endpoint)
    - Allow outbound to Redis (private endpoint)
    - Allow outbound to Azure AD B2C (authentication)
```

### Secrets Management

**Azure Key Vault**:

- Store all sensitive configuration:
    - Cosmos DB connection string
    - Redis connection string
    - Azure AD B2C client secrets
    - Encryption keys
    - API keys (if any)

**Access Control**:

- App Service has Managed Identity
- Managed Identity granted Key Vault access (Get Secret permission)
- No secrets in code or config files

```csharp
// Access Key Vault via Managed Identity
var keyVaultUrl = "https://kidsquiz-keyvault.vault.azure.net/";
var client = new SecretClient(new Uri(keyVaultUrl), new DefaultAzureCredential());

var secret = await client.GetSecretAsync("CosmosDbConnectionString");
var connectionString = secret.Value.Value;
```

### Security Headers

**HSTS** (HTTP Strict Transport Security):

```
Strict-Transport-Security: max-age=31536000; includeSubDomains
```

**CSP** (Content Security Policy):

```
Content-Security-Policy: default-src 'self';
  script-src 'self' 'unsafe-inline' https://login.microsoftonline.com;
  style-src 'self' 'unsafe-inline';
  img-src 'self' data: https://kidsquiz.blob.core.windows.net;
  connect-src 'self' https://api.kidsquiz.com https://login.microsoftonline.com;
```

**X-Content-Type-Options**:

```
X-Content-Type-Options: nosniff
```

**X-Frame-Options**:

```
X-Frame-Options: DENY
```

**Referrer-Policy**:

```
Referrer-Policy: strict-origin-when-cross-origin
```

---

## Security Testing & Auditing

### Security Testing Plan

1. **Penetration Testing** (before launch):
    - Hire external security firm
    - Test for OWASP Top 10 vulnerabilities
    - Test authentication/authorization flows
    - Test anti-cheat measures

2. **Automated Scanning**:
    - GitHub Advanced Security (Dependabot, CodeQL)
    - Azure Security Center recommendations
    - OWASP ZAP for web app scanning

3. **Code Reviews**:
    - Security-focused code reviews for auth code
    - Peer review for all sensitive operations (user deletion, data export)

### Audit Logging

**Security Events to Log**:

- User sign-in/sign-out
- Failed authentication attempts
- Authorization failures (403 Forbidden)
- Profile changes (especially email, grade level)
- Account deletion requests
- Anti-cheat flag triggers
- Admin actions (user management, quiz creation)

**Log Storage**: Application Insights (retain for 90 days)

**Audit Log Format**:

```json
{
    "timestamp": "2026-02-03T12:00:00Z",
    "eventType": "UserSignIn",
    "userId": "user123",
    "ipAddress": "192.168.1.1",
    "userAgent": "Mozilla/5.0...",
    "success": true,
    "details": {
        "provider": "google",
        "firstTimeUser": false
    }
}
```

### Security Incident Response

**Incident Types**:

1. **Data Breach**: Unauthorized access to user data
2. **DDoS Attack**: Service disruption
3. **Authentication Bypass**: Vulnerability in auth flow
4. **Cheating Ring**: Organized attempt to manipulate leaderboards

**Response Plan**:

1. **Detect**: Automated alerts from Application Insights
2. **Assess**: Determine scope and severity
3. **Contain**: Block attack, disable compromised accounts
4. **Eradicate**: Fix vulnerability, deploy patch
5. **Recover**: Restore service, notify affected users
6. **Post-Mortem**: Document learnings, improve defenses

**Communication**:

- Status page for users
- Email notification for affected users
- Transparency report (if significant breach)

---

## Security Checklist (Pre-Launch)

- [ ] Azure AD B2C configured with social providers
- [ ] JWT token validation implemented in API
- [ ] RBAC enforced on all API endpoints
- [ ] HTTPS enforced on all endpoints
- [ ] Security headers configured
- [ ] Secrets stored in Azure Key Vault
- [ ] Rate limiting implemented
- [ ] Anti-cheat measures in place
- [ ] Audit logging configured
- [ ] GDPR compliance features implemented (data export, deletion)
- [ ] COPPA compliance features (age verification, parental consent)
- [ ] Penetration testing completed
- [ ] Security documentation reviewed
- [ ] Incident response plan documented

---

**Document Version**: 1.0  
**Last Updated**: 2026-02-03  
**Status**: Detailed Draft - Pending Security Review

**Questions for Review**:

1. Should we enforce COPPA age verification from MVP or add in Phase 2?
2. Is refresh token lifetime of 14 days appropriate for kids?
3. Should we implement 2FA for teacher/parent accounts in Phase 3?
4. What is acceptable rate limit for quiz starts (currently 20/hour)?

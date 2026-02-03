# Azure Architecture & Services

## Architecture Overview

```
┌─────────────────────────────────────────────────────────────────┐
│                         Users (Kids)                             │
│                    (Browser / Mobile Web)                        │
└────────────────┬────────────────────────────────────────────────┘
                 │
                 ▼
┌─────────────────────────────────────────────────────────────────┐
│                      Azure Front Door                            │
│              (Global Load Balancer + WAF)                        │
└────────────────┬────────────────────────────────────────────────┘
                 │
                 ▼
┌─────────────────────────────────────────────────────────────────┐
│                  Azure Static Web Apps                           │
│                    (React Frontend)                              │
│              - Built-in CDN + SSL                                │
│              - Automatic CI/CD from GitHub                       │
└────────────────┬────────────────────────────────────────────────┘
                 │
                 │ API Calls
                 ▼
┌─────────────────────────────────────────────────────────────────┐
│              Azure API Management (Optional)                     │
│          - Rate limiting, throttling                             │
│          - API versioning                                        │
│          - Request validation                                    │
└────────────────┬────────────────────────────────────────────────┘
                 │
                 ▼
┌─────────────────────────────────────────────────────────────────┐
│            Azure App Service / Container Apps                    │
│                  (.NET 8 Web API)                                │
│              - Auto-scaling based on load                        │
│              - Managed SSL certificates                          │
└─────┬───────────────┬────────────────┬─────────────────────┬────┘
      │               │                │                     │
      │               │                │                     │
      ▼               ▼                ▼                     ▼
┌──────────┐  ┌──────────────┐  ┌──────────────┐  ┌─────────────────┐
│  Azure   │  │    Azure     │  │    Azure     │  │     Azure       │
│ Entra ID │  │  Cosmos DB   │  │    Blob      │  │  Cache for      │
│   B2C    │  │   / SQL DB   │  │   Storage    │  │     Redis       │
│          │  │              │  │              │  │                 │
│ (Auth)   │  │  (Primary    │  │  (Images,    │  │ (Session,       │
│          │  │   Database)  │  │   Assets)    │  │  Leaderboards)  │
└──────────┘  └──────────────┘  └──────────────┘  └─────────────────┘

                ┌──────────────────────────────────┐
                │   Application Insights           │
                │   (Monitoring & Analytics)       │
                └──────────────────────────────────┘
```

## Azure Services Selection & Rationale

### 1. Frontend Hosting: Azure Static Web Apps

**Service**: Azure Static Web Apps (Standard tier)

**Why This Choice**:

- Built-in global CDN for fast content delivery
- Automatic HTTPS/SSL
- Native GitHub Actions integration
- Built-in authentication providers (can integrate with Azure AD B2C)
- Custom domains support
- Cost-effective for static content
- Excellent for React/SPA applications

**Configuration**:

```yaml
- Tier: Standard (for custom domains and enhanced features)
- Regions: Multi-region for low latency
- Build: GitHub Actions (automatic on push to main)
- Fallback routes: For React Router (SPA routing)
```

**Alternative Considered**: Azure App Service Static Sites, but Static Web Apps provides better DX and cost efficiency.

---

### 2. Backend API: Azure App Service or Container Apps

**Service**: Azure App Service (initially) with migration path to Container Apps

**Why This Choice**:

**Option A: Azure App Service** (Recommended for MVP)

- Fully managed .NET hosting
- Easy to set up and deploy
- Auto-scaling capabilities
- Built-in logging and monitoring
- No container overhead during development
- Great for .NET applications

**Option B: Azure Container Apps** (Future consideration)

- Microservices-ready if we need to split services later
- Better resource utilization
- More flexible scaling
- Good for eventual serverless architecture

**Recommendation**: Start with App Service for simplicity, evaluate Container Apps in Phase 2.

**Configuration**:

```yaml
- Tier: P1V3 (Production) or B2 (Dev/Test)
- Region: Same as primary database region
- Runtime: .NET 8
- Auto-scale: 2-10 instances based on CPU/memory
- Health checks: Enabled
- Always On: Enabled
```

---

### 3. Database: Azure Cosmos DB (NoSQL)

**Service**: Azure Cosmos DB (with SQL API)

**Why This Choice**:

- **Flexibility**: Schema-less design allows easy addition of new quiz types and subjects
- **Scalability**: Automatic scaling for growing user base
- **Global Distribution**: Can replicate to multiple regions
- **Performance**: Single-digit millisecond latency
- **JSON Documents**: Natural fit for quiz data, user profiles, leaderboards

**Data Model Fit**:

- Quizzes can have varying structures (different subjects, question types)
- Easy to add new fields without migrations
- Partition by userId or subjectId for efficient queries
- Good for time-series data (quiz attempts, scores)

**Configuration**:

```yaml
- API: Core (SQL)
- Consistency Level: Session (balance between performance and consistency)
- Provisioned Throughput: Autoscale (1000-10000 RU/s)
- Partition Strategy:
      - Users: /userId
      - Quizzes: /subjectId
      - Attempts: /userId
      - Leaderboards: /period (daily/weekly/monthly)
```

**Alternative**: Azure SQL Database

- Considered for relational benefits
- Cosmos DB chosen for flexibility and modern cloud-native architecture
- Can revisit if relational integrity becomes critical

---

### 4. Authentication: Azure AD B2C (Entra External ID)

**Service**: Azure Active Directory B2C / Entra External ID

**Why This Choice**:

- **Social Identity Providers**: Built-in support for Google, Microsoft, Facebook
- **Age-Appropriate**: Can configure consent and parental controls
- **Secure**: Enterprise-grade security for kids' data
- **Custom Policies**: Can add custom claims (grade level, school, etc.)
- **Self-Service**: Password reset, profile management
- **Compliance**: GDPR, COPPA-friendly with proper configuration

**User Flows**:

1. **Sign Up/Sign In**: Social providers (Google, Microsoft)
2. **Profile Edit**: Allow kids to update avatar, display name
3. **Password Reset**: For local accounts (if enabled)
4. **Age Verification**: Custom policy to verify appropriate age range

**Configuration**:

```yaml
- Identity Providers:
      - Google (preferred by kids)
      - Microsoft (school accounts)
      - (Optional) Facebook for wider reach
- Custom Attributes:
      - GradeLevel (4-6)
      - DisplayName (nickname)
      - AvatarUrl
      - ParentEmail (for consent if needed)
- Token Configuration:
      - Access Token: 1 hour
      - Refresh Token: 14 days (automatic re-auth for returning users)
      - Include custom claims in tokens
```

**Child Safety Considerations**:

- No email required (use social providers)
- Display names only (no real names shown to others)
- Optional: Require parental consent flow for under 13 (COPPA)
- Rate limiting to prevent account spam

---

### 5. Caching: Azure Cache for Redis

**Service**: Azure Cache for Redis (Standard tier)

**Why This Choice**:

- **Leaderboard Performance**: Redis sorted sets perfect for real-time leaderboards
- **Session Management**: Fast session storage
- **Quiz Data Caching**: Cache frequently accessed quiz questions
- **Rate Limiting**: Track API call rates per user
- **Pub/Sub**: Real-time notifications for leaderboard updates

**Use Cases**:

1. **Leaderboards**:
    - Sorted sets for rankings
    - TTL for daily/weekly/monthly boards
2. **Active Sessions**: Track active quiz sessions
3. **Quiz Cache**: Cache quiz questions to reduce DB hits
4. **Rate Limiting**: Prevent abuse (quiz spam, API flooding)
5. **Recent Scores**: Quick access to latest results

**Configuration**:

```yaml
- Tier: Standard C1 (1 GB) initially
- Clustering: Enabled for scaling
- Persistence: Enabled (RDB backup)
- Eviction Policy: LRU for quiz cache
- Data Structures:
      - Sorted Sets: Leaderboards
      - Hash: User sessions, cached quizzes
      - Strings: Rate limit counters
```

---

### 6. Storage: Azure Blob Storage

**Service**: Azure Blob Storage (Hot tier)

**Why This Choice**:

- **Static Assets**: Country flags, subject icons, achievement badges
- **Cost-Effective**: Very cheap for images and static content
- **CDN Integration**: Can be served via Azure CDN or Static Web Apps CDN
- **Scalable**: Unlimited storage capacity
- **Organized**: Blob containers for different asset types

**Container Structure**:

```
kidsquiz-assets/
├── flags/              # Country flags (SVG/PNG)
├── icons/              # Subject icons, UI icons
├── achievements/       # Achievement badges
├── avatars/            # User avatar options
└── backgrounds/        # Quiz background themes
```

**Configuration**:

```yaml
- Tier: Hot (frequently accessed)
- Redundancy: LRS (Locally Redundant Storage) for cost efficiency
- Access Tier: Anonymous read for public assets
- CDN: Enabled via Azure CDN or Static Web Apps
- Naming: Descriptive names (flag-usa.svg, icon-math.png)
```

---

### 7. Monitoring: Application Insights

**Service**: Application Insights (part of Azure Monitor)

**Why This Choice**:

- **Full-Stack Monitoring**: Frontend + Backend
- **Performance Tracking**: Page load times, API response times
- **Error Tracking**: Exceptions, failed requests
- **User Analytics**: User flows, engagement metrics
- **Custom Events**: Track quiz completions, scores, achievements
- **Alerts**: Notify on performance degradation or errors

**Key Metrics to Track**:

1. **Performance**:
    - Page load time
    - API response time
    - Database query duration
2. **User Behavior**:
    - Quiz starts vs completions
    - Popular subjects/game modes
    - Time spent on platform
3. **Errors**:
    - Frontend exceptions
    - API failures
    - Authentication issues
4. **Business Metrics**:
    - Daily Active Users (DAU)
    - Quiz completion rate
    - Average score improvements

**Configuration**:

```yaml
- Sampling: Adaptive (reduce costs at scale)
- Retention: 90 days
- Alerts:
      - Response time > 2 seconds
      - Error rate > 1%
      - Server CPU > 80%
- Custom Events:
      - QuizStarted
      - QuizCompleted
      - AchievementUnlocked
      - LeaderboardViewed
```

---

### 8. API Management (Optional - Phase 2)

**Service**: Azure API Management (Consumption tier initially)

**Why This Choice** (for later phases):

- **Rate Limiting**: Prevent abuse (e.g., quiz spam)
- **Request Throttling**: Protect backend from overload
- **API Versioning**: Smooth API evolution
- **Analytics**: API usage insights
- **Security**: Additional layer of protection

**When to Add**:

- Phase 1: Skip (use App Service built-in features)
- Phase 2: Add when scaling to hundreds/thousands of users
- Phase 3: Essential when opening APIs for teachers/parents

---

## Data Flow Diagrams

### User Authentication Flow

```
User → Static Web App → Azure AD B2C → Token → API (validates token) → Access Granted
```

### Quiz Taking Flow

```
1. User requests quiz list
   → API → Cosmos DB (get available quizzes) → Cache (Redis) → Return list

2. User starts quiz
   → API → Redis (create session, cache questions) → Return questions

3. User submits answers
   → API → Validate answers → Calculate score → Cosmos DB (save attempt)
   → Redis (update leaderboard) → Return results

4. Leaderboard update
   → SignalR → Push to connected clients (real-time update)
```

### Static Asset Flow

```
Request flag image → CDN (cache hit?)
  → Yes: Return from CDN
  → No: Fetch from Blob Storage → Cache in CDN → Return
```

---

## Scalability Strategy

### Auto-Scaling Rules

**App Service**:

- Scale out: CPU > 70% for 5 minutes → Add instance
- Scale in: CPU < 30% for 10 minutes → Remove instance
- Min instances: 2 (for high availability)
- Max instances: 10 (cost control)

**Cosmos DB**:

- Autoscale: 1000 RU/s minimum, 10000 RU/s maximum
- Monitor throttling (429 errors) and adjust

**Redis Cache**:

- Start with C1 (1 GB)
- Upgrade to C2/C3 based on memory usage
- Consider clustering for > 10GB data

### Expected Load (Estimates)

**Phase 1 (MVP)**:

- 100-500 concurrent users
- 1000-5000 daily active users
- 10,000-50,000 quiz attempts/day

**Phase 2**:

- 500-2000 concurrent users
- 5,000-20,000 daily active users
- 50,000-200,000 quiz attempts/day

**Phase 3**:

- 2000+ concurrent users
- 20,000+ daily active users
- 200,000+ quiz attempts/day

---

## Cost Estimation (Monthly - USD)

### Phase 1 (MVP)

- Static Web Apps (Standard): $9
- App Service (P1V3): $120
- Cosmos DB (Autoscale 1000-5000 RU/s): $50-250
- Azure Cache for Redis (C1): $140
- Blob Storage: $5
- Azure AD B2C: Free tier (up to 50k MAU)
- Application Insights: $20-50
- **Total**: ~$350-575/month

### Phase 2 (Growth)

- Static Web Apps: $9
- App Service (scale up or out): $200-400
- Cosmos DB: $200-500
- Redis (C2): $280
- Blob Storage: $10
- Azure AD B2C: $0.00325 per MAU > 50k
- Application Insights: $100-200
- API Management (Consumption): $0.035 per 10k calls
- **Total**: ~$800-1600/month

**Cost Optimization**:

- Use Azure Dev/Test pricing for non-production
- Reserved instances for predictable workloads (20-30% savings)
- Monitor and optimize Cosmos DB RU/s usage
- Use cool tier for infrequently accessed blobs
- Consider Azure Spot instances for non-critical workloads

---

## Security Architecture

### Network Security

- **Azure Front Door**: WAF rules to block malicious traffic
- **Private Endpoints**: Backend services not exposed to internet
- **VNet Integration**: App Service connects to Cosmos DB via private network
- **NSG Rules**: Restrict traffic to necessary ports/protocols

### Data Security

- **Encryption at Rest**: All Azure services encrypt data by default
- **Encryption in Transit**: HTTPS/TLS 1.2+ enforced everywhere
- **Key Management**: Azure Key Vault for sensitive configuration
- **Data Classification**:
    - Public: Quiz questions, leaderboards (anonymized)
    - Private: User profile, quiz history, personal bests

### Application Security

- **Authentication**: Azure AD B2C (OAuth 2.0 / OpenID Connect)
- **Authorization**: Role-based access control (RBAC)
    - Student: Take quizzes, view own data
    - (Future) Teacher: View class data, create custom quizzes
    - (Future) Parent: View child's progress
- **Input Validation**: All API inputs validated
- **Rate Limiting**: Prevent quiz spam, brute force
- **Anti-Cheat**:
    - Quiz session tokens (time-limited, one-time use)
    - Server-side answer validation
    - Anomaly detection (too fast completion, perfect scores repeatedly)

### Compliance

- **GDPR**: User data portability, right to deletion
- **COPPA**: No personal data collection from under 13 without consent
- **Data Residency**: Keep data in specific regions if required

---

## Disaster Recovery & High Availability

### Backup Strategy

- **Cosmos DB**: Automatic backups (continuous, 30-day retention)
- **Blob Storage**: Geo-redundant storage (GRS) for critical assets
- **Redis**: RDB snapshots every 6 hours
- **Configuration**: Store in Git + Azure Key Vault

### High Availability

- **Multi-Region**: Deploy to 2 regions (primary + secondary)
- **Failover**: Automatic failover for critical services
- **Health Checks**: Continuous monitoring with auto-healing
- **SLA Targets**:
    - Uptime: 99.9% (8.76 hours downtime/year)
    - Response Time: p95 < 500ms
    - Error Rate: < 0.1%

### Incident Response

1. **Detection**: Application Insights alerts → PagerDuty/email
2. **Diagnosis**: Check dashboards, logs, metrics
3. **Mitigation**: Scale up, rollback, failover
4. **Communication**: Status page for users (Azure Status Page)
5. **Post-Mortem**: Document learnings, improve

---

## Next Steps

1. **Review & Approve**: Confirm architecture decisions
2. **Set Up Azure Resources**: Create resource groups, provision services
3. **Infrastructure as Code**: Write Bicep templates for reproducible deployments
4. **Security Baseline**: Configure Azure AD B2C, Key Vault
5. **CI/CD Pipeline**: Set up GitHub Actions for automated deployments

---

**Document Version**: 1.0  
**Last Updated**: 2026-02-03  
**Status**: Detailed Draft - Pending Review  
**Questions for Review**:

- Cosmos DB vs Azure SQL: Confirm NoSQL preference?
- Budget: Is $350-575/month acceptable for MVP?
- Regions: Which Azure regions to target (e.g., US, EU, Asia)?

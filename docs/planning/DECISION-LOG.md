# Project Decision Log & Open Questions

## Purpose

This document tracks key decisions made during planning and lists open questions that require input before implementation.

---

## ✅ Key Decisions Made

### Architecture Decisions

| Decision                            | Rationale                                                                                         | Date       | Status      |
| ----------------------------------- | ------------------------------------------------------------------------------------------------- | ---------- | ----------- |
| Use Azure Cosmos DB over Azure SQL  | Need flexibility for varying quiz structures, better for NoSQL workloads, easier schema evolution | 2026-02-03 | ✅ Approved |
| Choose React over Vue/Angular       | Team familiarity, large ecosystem, excellent TypeScript support                                   | 2026-02-03 | ✅ Approved |
| .NET 10 for backend                 | Latest LTS (Nov 2025), support until Nov 2028, modern features                                    | 2026-02-03 | ✅ Approved |
| Azure Static Web Apps for frontend  | Built-in CDN, GitHub Actions integration, cost-effective                                          | 2026-02-03 | ✅ Approved |
| Azure AD B2C for auth               | Social providers, COPPA-ready, enterprise security                                                | 2026-02-03 | ✅ Approved |
| Tailwind CSS over styled-components | Utility-first, smaller bundle, faster development                                                 | 2026-02-03 | ✅ Approved |
| GitHub Actions over Azure DevOps    | Native GitHub integration, free for public repos, simpler                                         | 2026-02-03 | ✅ Approved |
| Bicep over Terraform                | Native Azure, simpler syntax, better VS Code integration                                          | 2026-02-03 | ✅ Approved |

### Feature Decisions

| Decision                                           | Rationale                                                                    | Date       | Status      |
| -------------------------------------------------- | ---------------------------------------------------------------------------- | ---------- | ----------- |
| Social sign-in only (no email/password)            | Simplifies auth for kids, no password management burden                      | 2026-02-03 | ✅ Approved |
| No real-time multiplayer in MVP                    | Too complex for Phase 1, add in Phase 3                                      | 2026-02-03 | ✅ Approved |
| Four subjects initially                            | Balanced scope: Math, Language, Geography, Science                           | 2026-02-03 | ✅ Approved |
| Display names only (no real names in leaderboards) | Privacy and safety for kids                                                  | 2026-02-03 | ✅ Approved |
| School-based invitation model                      | Domain validation, viral growth within schools, school vs school competition | 2026-02-03 | ✅ Approved |
| Cost minimization as core goal                     | Running on donations (~$150/month Azure credits), optimize for efficiency    | 2026-02-03 | ✅ Approved |
| Browser-session auth for public computers          | Clear choice after login, extended sessions on home devices                  | 2026-02-03 | ✅ Approved |

---

## ✅ Recently Decided Questions

### Critical Decisions

#### Q1: Child Privacy & School-Based Model ✅ DECIDED

**Decision**: School-based platform with South Africa-first approach

**Rationale**:

- Starting with South African local schools
- Comply with SA law (not US COPPA for Phase 1)
- Target ages 9-12 with school-assigned email addresses
- Kids already use Google Classroom/Microsoft 365 via school accounts
- School domain = social circle (inspired by early Facebook model)
- Invitation-only, viral growth within schools
- School vs school competition and rankings

**Session Management**:

- After login, kid-friendly choice: "Are you on a school computer?" → Browser session only
- "Are you on your home device?" → Extended session (14 days refresh token)
- Social sign-in makes re-login fast (already signed in to Google/MS in browser)

**Future Requirements** (Phase 2+ if expanding internationally):

- US: COPPA (parental consent for under-13)
- EU: GDPR-K (stricter children's privacy)
- UK: Age-appropriate design code
- Document compliance frameworks for future expansion

**Date**: 2026-02-03  
**Status**: ✅ Approved

---

#### Q2: Budget & Cost Optimization ✅ DECIDED

**Decision**: $150/month Azure credits budget, cost minimization as core project goal

**Rationale**:

- Running on donations and good will
- Low volume expected for MVP (single school initially)
- Must be smart about every dollar spent
- Start with minimal viable tiers, scale only when needed

**Implementation**:

- Cosmos DB: Start at 400 RU/s autoscale (minimum possible)
- App Service: B1 or B2 tier (not P1V3)
- Redis: Evaluate if needed, consider alternatives (app cache, self-hosted)
- Blob Storage: Hot tier (small footprint)
- Aggressive caching and optimization strategies
- Monitor costs closely, optimize continuously

**Services to Reconsider**:

- Azure SignalR ($50/month) → Self-hosted SignalR on App Service or polling
- Redis Standard ($140/month) → Start without, use app memory cache, add C0 Basic if needed

**Date**: 2026-02-03  
**Status**: ✅ Approved

---

#### Q3: Azure Region Selection ✅ DECIDED

**Decision**: South Africa North (primary), UK South (fallback), single region for Phase 1

**Rationale**:

- Target audience in South Africa
- SA North offers lowest latency for SA users
- UK South next closest if SA North doesn't support all required services
- Single region deployment for cost optimization (no redundancy/HA in Phase 1)

**Future Phases**:

- Multi-region deployment with Azure Front Door
- Global load balancing and regional failover
- Much later phase once budget allows ($2000+/month)

**Date**: 2026-02-03  
**Status**: ✅ Approved

---

#### Q4: Refresh Token Lifetime ✅ DECIDED

**Decision**: 14 days for home devices, browser-session only for public/school computers

**Rationale**:

- User chooses after login: "Are you on a school computer?"
- School/public: Browser session only (closed tab = logged out)
- Home device: 14-day refresh token (sliding window)
- Social sign-in makes re-auth nearly instant anyway
- Simple, kid-friendly language for choice

**Date**: 2026-02-03  
**Status**: ✅ Approved

---

### High Priority Decisions

#### Q5: Quiz Question Generation Strategy ✅ DECIDED

**Decision**: Hybrid approach with maximum randomization

**Rationale**:

- Randomize as far as possible from known combinations
- Reduces question memorization and cheating
- Keeps database size manageable
- Provides variety for repeated practice

**Implementation**:

- **Math**: Store templates, randomize numbers within valid ranges
    - Example: "What is {a} × {b}?" where a,b ∈ [1,12]
    - Virtually infinite question pool
- **Language**: Mix of static (curated) and variations
- **Geography**: Static with randomized order
- **Science**: Static (requires curation for accuracy)

**Date**: 2026-02-03  
**Status**: ✅ Approved

---

#### Q6: Data Retention Strategy ✅ DECIDED

**Decision**: Keep detailed attempts as long as possible, materialize aggregated stats indefinitely

**Rationale**:

- Raw attempt data: Keep until volume/cost forces optimization
- Never lose the learning journey story
- When deletion is needed, materialize first

**Implementation**:

- Raw attempts: Store indefinitely until cost becomes an issue
- Before deletion: Generate aggregated stats at multiple grains
    - Daily summaries per user/subject
    - Weekly/monthly rollups
    - Subject mastery milestones
    - Personal bests and achievements
- Aggregated stats: Optimized for reads, stored indefinitely (never delete)
- Archive old raw attempts to Blob Cool/Archive tier if needed
- TTL on Cosmos DB for very old data (after materialization)

**Date**: 2026-02-03  
**Status**: ✅ Approved

---

#### Q7: Real-time Updates Strategy ✅ DECIDED

**Decision**: Evaluate cost-effective alternatives to Azure SignalR Service

**Rationale**:

- Azure SignalR Service ($50/month minimum) exceeds budget constraint
- Need cheaper solutions that maximize existing resources
- Unless dev/test rates available, must find alternatives

**Options for MVP** (in preference order):

1. **Self-hosted SignalR**: Run on existing App Service (no extra cost)
2. **Polling with Redis cache**: Short polling intervals (30-60 seconds)
3. **Server-sent events (SSE)**: Simpler than WebSockets, built into HTTP
4. **Deferred real-time**: Updates every 30-60s, acceptable for leaderboards

**Recommendation**: Self-hosted SignalR on App Service for MVP

**Date**: 2026-02-03  
**Status**: ✅ Approved

---

### Medium Priority Decisions

#### Q8: Rate Limiting - Quiz Starts ✅ DECIDED

**Decision**: Keep current limit (20 quizzes/hour)

**Rationale**:

- Very short quizzes (2-10 minutes each), back-to-back is fine
- Kids unlikely to spend more than 1 hour/day anyway
- Serves multiple purposes:
    - **Cost control**: Limits volume and compute consumption
    - **Healthy boundaries**: Encourages breaks
    - **Anti-abuse**: Prevents spam while allowing legitimate use

**Implementation**:

- 20 quiz starts per hour (sliding window)
- Kid-friendly message when limit reached: "Great work! Time for a break. Come back in a bit! 🎉"
- Can be adjusted later based on usage patterns

**Date**: 2026-02-03  
**Status**: ✅ Approved

---

#### Q9: Teacher Accounts Priority ✅ DECIDED

**Decision**: Phase 3, special invitation-only by request

**Rationale**:

- Not core to MVP launch
- Focus on building student capabilities first
- Teacher reporting and observability is complex
- Need solid foundation before adding teacher features

**Phase 3 Approach**:

- Special teacher-only invites by request
- Teacher dashboard with class analytics
- Custom quiz creation
- Assignment features
- Document teacher feature ideas during MVP for future design

**Date**: 2026-02-03  
**Status**: ✅ Approved

---

#### Q10: Internationalization & Accessibility ✅ DECIDED

**Decision**: Build with global reach and full accessibility from the start

**Rationale**:

- Plan for global reach from day one, avoid costly refactors
- Best practices baked in throughout codebase
- High focus on both i18n AND accessibility early

**Phase 1 Requirements**:

- Set up i18n framework (react-i18next)
- Launch with English only, but structured for easy translation
- **Design with RTL (right-to-left) in mind**:
    - Use logical properties (`margin-inline-start` vs `margin-left`)
    - Flexbox with `flex-direction`
    - Avoid absolute positioning where possible
- **Full WCAG 2.1 AA compliance** from start
- Screen reader support
- Keyboard navigation
- High contrast support

**Documentation Needed**:

- i18n best practices guide
- RTL-friendly CSS patterns
- Accessibility checklist for all components

**Future**: Add languages as demand grows, test with RTL languages

**Date**: 2026-02-03  
**Status**: ✅ Approved

---

### Low Priority Decisions

#### Q11: Caching Strategy ✅ DECIDED

**Decision**: Architect's choice, prioritize budget and efficiency

**Guidance**:

- Every cache layer must justify its cost against $150 budget
- Maximize use of existing resources (avoid new services if possible)

**Recommended Approach**:

1. **Browser cache**: Free, use aggressively for static assets
2. **CDN**: Azure CDN included with Static Web Apps (free tier)
3. **Application memory cache**: Free, use for hot data in App Service
4. **Redis**: Evaluate carefully
    - Start without Redis if possible
    - Use application memory cache + browser cache + CDN
    - Add Redis only when multi-instance scaling is needed
    - If Redis: Smallest tier (C0 Basic, ~$15/month)

**Cost Optimization**:

- Static assets: CDN (included)
- Quiz data: Application cache with short TTL
- Leaderboards: Start with Cosmos DB queries, add Redis if performance issues
- User sessions: JWT tokens (stateless) preferred over Redis storage

**Cosmos DB Consistency Level**: Session consistency (default, good balance)

**Date**: 2026-02-03  
**Status**: ✅ Approved

---

#### Q12: Design Aesthetic ✅ DECIDED

**Decision**: Flat minimal but slightly fun

**Rationale**:

- Flat design is modern and clean
- Minimal reduces cognitive load for kids
- "Slightly fun" keeps it engaging without being childish
- Not overwhelming or patronizing

**Design Principles**:

- Flat design (no heavy shadows, gradients, or skeuomorphism)
- Minimal UI (focus on content, not chrome)
- Strategic use of color (subject-specific, purposeful)
- Subtle animations (delightful, not distracting)
- Clean typography
- Generous white space

**Fun Elements**:

- Colorful subject icons
- Celebration animations for achievements
- Friendly micro-interactions
- Kid-friendly language and tone
- Simple illustrations where helpful

**Avoid**:

- Cluttered interfaces
- Overwhelming colors or animations
- Childish mascots or characters
- Busy backgrounds
- Patronizing design

**Date**: 2026-02-03  
**Status**: ✅ Approved

---

## ❓ No Open Questions Remaining

All critical decisions have been made. Implementation can proceed.

Any new questions should be added here and marked with:

- ⏳ **Pending** - Awaiting decision
- ✅ **Decided** - Decision made (move to above section)

---

## 📋 Decision-Making Process

### How to Decide

1. **Review Options**: Read pros/cons above
2. **Discuss**: Team discussion or stakeholder meeting
3. **Document**: Update this file with decision
4. **Communicate**: Announce decision to team
5. **Track**: Move to "Decided" section

### Decision Criteria

- **User Value**: Does it benefit kids using the platform?
- **Cost**: Is it within budget?
- **Timeline**: Does it delay launch?
- **Maintainability**: Will it be easy to maintain?
- **Security**: Does it meet security requirements?
- **Scalability**: Will it scale to expected load?

---

## 📝 How to Update This Document

When a decision is made:

1. Update decision status to "✅ Decided"
2. Add date and decision maker
3. Move to "Key Decisions Made" section
4. Communicate to team via Slack/email

Example:

```markdown
| Decision      | Rationale        | Date       | Status     | Decided By |
| ------------- | ---------------- | ---------- | ---------- | ---------- |
| Use Cosmos DB | Need flexibility | 2026-02-03 | ✅ Decided | Team Lead  |
```

---

## 🔄 Review Schedule

This document should be reviewed:

- **Weekly** during planning phase
- **Bi-weekly** during development
- **As needed** when new questions arise

---

**Document Version**: 1.0  
**Last Updated**: 2026-02-03  
**Next Review**: 2026-02-10

**Note**: This is a living document. Add new questions as they arise, mark decisions as made, and keep it up to date.

# Data Architecture & Models

## Database Strategy

**Primary Database**: Azure Cosmos DB (SQL API)
**Caching Layer**: Azure Cache for Redis
**Static Assets**: Azure Blob Storage

## Cosmos DB Container Design

### Container 1: Users

**Partition Key**: `/userId`

**Purpose**: Store user profiles, preferences, and metadata

```typescript
interface User {
    // Identity
    id: string; // Cosmos DB id = userId (GUID)
    userId: string; // Partition key (same as id)
    authProvider: 'google' | 'microsoft' | 'local';
    externalId: string; // ID from auth provider

    // Profile
    displayName: string; // Nickname shown to others
    avatarUrl?: string; // Avatar image URL
    gradeLevel: 4 | 5 | 6; // Current grade

    // Privacy & Safety
    email?: string; // Optional, from social provider
    parentEmail?: string; // For under-13 consent
    showInLeaderboards: boolean; // Privacy setting (default: true)

    // Metadata
    createdAt: string; // ISO 8601 timestamp
    lastLoginAt: string;
    timezone: string; // For daily challenge timing
    locale: string; // Language/region (e.g., 'en-US')

    // Statistics (denormalized for quick access)
    stats: {
        totalQuizzes: number;
        totalPoints: number;
        currentStreak: number; // Days in a row
        longestStreak: number;
        favoriteSubject?: string;
        averageScore: number;
    };

    // Achievements (denormalized)
    achievements: Array<{
        achievementId: string;
        unlockedAt: string;
    }>;

    // Settings
    settings: {
        soundEnabled: boolean;
        animationsEnabled: boolean;
        difficulty: 'easy' | 'medium' | 'hard';
        colorTheme?: string; // For accessibility
    };

    // System
    version: number; // For optimistic concurrency
    _etag: string; // Cosmos DB etag
}
```

**Indexes**:

- Default (all properties)
- Composite index on `lastLoginAt` + `stats.totalPoints` for active user queries

---

### Container 2: Quizzes

**Partition Key**: `/subjectId`

**Purpose**: Store quiz templates and questions

```typescript
interface Quiz {
    // Identity
    id: string; // Unique quiz ID (GUID)
    subjectId: string; // Partition key: 'math', 'language', 'geography', 'science'

    // Metadata
    title: string; // "Multiplication Basics"
    description: string;
    difficulty: 'easy' | 'medium' | 'hard';
    gradeLevel: Array<4 | 5 | 6>; // Which grades this is appropriate for

    // Quiz Configuration
    gameMode: 'quick' | 'lightning' | 'marathon' | 'daily' | 'subject-master';
    timeLimit: number; // Seconds (120 for quick, 60 for lightning, etc.)
    questionCount: number; // 10, 20, 50

    // Questions
    questions: Question[]; // Array of questions (see Question type below)

    // Lifecycle
    isActive: boolean; // Can this quiz be played?
    isPublic: boolean; // Visible to all users (future: private/class quizzes)
    createdAt: string;
    updatedAt: string;
    createdBy?: string; // For future teacher-created quizzes

    // Analytics (aggregated)
    analytics: {
        totalAttempts: number;
        averageScore: number;
        completionRate: number; // % of users who finish vs abandon
    };

    // Tags for filtering/search
    tags: string[]; // ['multiplication', 'grade4', 'timed']
}

// Question Types

type Question =
    | MultipleChoiceQuestion
    | TrueFalseQuestion
    | FillInBlankQuestion
    | ImageIdentificationQuestion;

interface BaseQuestion {
    id: string; // Question ID within quiz
    type: 'multiple-choice' | 'true-false' | 'fill-blank' | 'image-id';
    points: number; // Point value (usually 1, higher for harder questions)
    timeLimit?: number; // Optional per-question time limit
    explanation?: string; // Shown after answer (educational)
}

interface MultipleChoiceQuestion extends BaseQuestion {
    type: 'multiple-choice';
    question: string; // "What is 7 × 8?"
    options: string[]; // ["54", "56", "58", "60"]
    correctIndex: number; // 1 (zero-indexed)
    imageUrl?: string; // Optional image for the question
}

interface TrueFalseQuestion extends BaseQuestion {
    type: 'true-false';
    statement: string; // "The capital of France is Paris"
    isTrue: boolean; // true
    imageUrl?: string;
}

interface FillInBlankQuestion extends BaseQuestion {
    type: 'fill-blank';
    question: string; // "15 + __ = 32"
    correctAnswer: string; // "17" (can be string or number)
    acceptedAnswers?: string[]; // Alternative correct answers
    caseSensitive: boolean; // For spelling/vocabulary
}

interface ImageIdentificationQuestion extends BaseQuestion {
    type: 'image-id';
    question: string; // "Which country does this flag represent?"
    imageUrl: string; // URL to flag image
    options: string[]; // ["USA", "UK", "France", "Canada"]
    correctIndex: number;
}
```

**Indexes**:

- Composite: `subjectId` + `gradeLevel` + `isActive`
- Range: `difficulty`, `gameMode`

**Question Generation Strategy**:

- **Static Questions**: Pre-defined in database
- **Dynamic Questions**: Generated at runtime (e.g., random math problems)
    - Store generator config in quiz, generate questions when quiz starts
    - Example: `{ type: 'multiplication', range: [1, 10] }` → generates random multiplication problems

---

### Container 3: QuizAttempts

**Partition Key**: `/userId`

**Purpose**: Store every quiz attempt and its results

```typescript
interface QuizAttempt {
    // Identity
    id: string; // Attempt ID (GUID)
    userId: string; // Partition key
    quizId: string; // Reference to Quiz

    // Context
    subjectId: string; // Denormalized for querying
    gameMode: string; // Denormalized
    difficulty: string;

    // Timing
    startedAt: string; // ISO 8601
    completedAt?: string; // Null if abandoned
    duration: number; // Seconds taken to complete

    // Results
    status: 'in-progress' | 'completed' | 'abandoned' | 'timeout';
    score: number; // Points earned
    maxScore: number; // Total possible points
    percentage: number; // (score / maxScore) * 100

    // Answers
    answers: Array<{
        questionId: string;
        userAnswer: string | number | boolean;
        isCorrect: boolean;
        timeSpent: number; // Seconds on this question
        pointsEarned: number;
    }>;

    // Performance Metrics
    metrics: {
        averageTimePerQuestion: number;
        fastestQuestion: number; // Time in seconds
        slowestQuestion: number;
        accuracyRate: number; // % correct
    };

    // Anti-Cheat Flags
    flags: {
        suspiciouslyFast: boolean; // Completed too quickly
        perfectScore: boolean; // 100% on hard quiz
        tabSwitches: number; // Left browser tab during quiz
        copyPaste: boolean; // Detected copy/paste
    };

    // Context
    device: {
        type: 'desktop' | 'tablet' | 'mobile';
        os: string;
        browser: string;
    };

    // Leaderboard Eligibility
    eligibleForLeaderboard: boolean; // False if flagged or abandoned
}
```

**Indexes**:

- Composite: `userId` + `completedAt` (for personal history)
- Composite: `subjectId` + `completedAt` + `score` (for leaderboards)
- Range: `score`, `percentage`, `completedAt`

**TTL**: Consider setting TTL on old attempts (e.g., delete after 1 year) to control costs

---

### Container 4: Leaderboards

**Partition Key**: `/period` (e.g., 'daily-2026-02-03', 'weekly-2026-W05', 'monthly-2026-02', 'all-time')

**Purpose**: Pre-aggregated leaderboards for fast retrieval

```typescript
interface Leaderboard {
    // Identity
    id: string; // Composite: {period}-{subjectId} or {period}-all
    period: string; // Partition key: 'daily-2026-02-03', 'weekly-2026-W05', etc.

    // Context
    subjectId?: string; // Null for all-subjects leaderboard
    gameMode?: string; // Null for all game modes

    // Rankings
    rankings: Array<{
        rank: number;
        userId: string;
        displayName: string;
        avatarUrl?: string;
        score: number; // Total points in this period
        quizzesTaken: number;
        averageScore: number;
        gradeLevel: number;
    }>;

    // Metadata
    generatedAt: string; // When this leaderboard was last updated
    participantCount: number; // Total users in this period

    // TTL
    ttl: number; // Cosmos DB TTL in seconds (auto-delete old leaderboards)
}
```

**TTL Strategy**:

- Daily: Keep for 7 days
- Weekly: Keep for 4 weeks
- Monthly: Keep for 12 months
- All-time: No TTL

**Update Strategy**:

- Real-time updates to Redis for live leaderboards
- Batch job runs hourly to sync Redis → Cosmos DB
- Cosmos DB is source of truth for historical leaderboards

---

### Container 5: Achievements

**Partition Key**: `/category` (e.g., 'streak', 'subject-master', 'speed', 'score')

**Purpose**: Define all available achievements

```typescript
interface Achievement {
    // Identity
    id: string; // Achievement ID (e.g., 'streak-7-days')
    category: string; // Partition key

    // Display
    name: string; // "Week Warrior"
    description: string; // "Complete quizzes 7 days in a row"
    iconUrl: string; // Badge image

    // Unlock Criteria
    criteria: {
        type:
            | 'streak'
            | 'total-quizzes'
            | 'perfect-score'
            | 'subject-mastery'
            | 'speed';
        condition: any; // Flexible condition object
        // Examples:
        // { type: 'streak', days: 7 }
        // { type: 'total-quizzes', count: 100 }
        // { type: 'perfect-score', subject: 'math', count: 10 }
    };

    // Gamification
    rarity: 'common' | 'rare' | 'epic' | 'legendary';
    points: number; // Bonus points for unlocking

    // Lifecycle
    isActive: boolean;
    createdAt: string;
}
```

---

### Container 6: DailyChallenges

**Partition Key**: `/date` (e.g., '2026-02-03')

**Purpose**: Store daily challenge quizzes

```typescript
interface DailyChallenge {
    // Identity
    id: string; // Same as date (partition key)
    date: string; // Partition key: 'YYYY-MM-DD'

    // Quiz Reference
    quizId: string; // Reference to a specific quiz in Quizzes container

    // Theme
    theme: string; // "Math Monday", "Geography Friday"
    description: string;

    // Participation
    participantCount: number; // Increment as users complete
    averageScore: number; // Recalculated periodically

    // Lifecycle
    expiresAt: string; // End of day (UTC)
    ttl: number; // Auto-delete after 30 days
}
```

---

## Redis Cache Schema

### Key Patterns

```typescript
// Leaderboards (Sorted Sets)
"leaderboard:daily:{date}"            // Daily leaderboard (sorted by score)
"leaderboard:weekly:{week}"           // Weekly
"leaderboard:monthly:{month}"         // Monthly
"leaderboard:subject:{subjectId}"     // Subject-specific

// Active Quiz Sessions (Hash)
"session:{userId}:{quizId}"           // Active quiz session data
  {
    startedAt: timestamp,
    questions: [...],                 // Cached questions
    answers: [...],                   // User's answers so far
    timeRemaining: seconds
  }

// Rate Limiting (String with TTL)
"ratelimit:quiz:{userId}"             // Max 20 quizzes per hour
"ratelimit:api:{userId}"              // Max 1000 API calls per hour

// Cached Quizzes (Hash with TTL)
"quiz:{quizId}"                       // Cached quiz data (15 min TTL)

// User Session (String with TTL)
"user:session:{userId}"               // Quick user profile cache (5 min TTL)

// Real-time Notifications (Pub/Sub)
"notifications:{userId}"              // Push notifications for achievements, leaderboard changes
```

### Leaderboard Management

**Adding a score**:

```redis
ZADD leaderboard:daily:2026-02-03 850 user123
```

**Getting top 10**:

```redis
ZREVRANGE leaderboard:daily:2026-02-03 0 9 WITHSCORES
```

**Getting user's rank**:

```redis
ZREVRANK leaderboard:daily:2026-02-03 user123
```

**Expiring old leaderboards**:

```redis
EXPIRE leaderboard:daily:2026-02-03 604800  # 7 days
```

---

## Blob Storage Structure

```
kidsquiz-assets/                     # Container name
├── flags/                            # Country flags
│   ├── usa.svg
│   ├── uk.svg
│   ├── france.svg
│   └── ...
├── icons/
│   ├── subjects/
│   │   ├── math.svg
│   │   ├── language.svg
│   │   ├── geography.svg
│   │   └── science.svg
│   ├── achievements/
│   │   ├── streak-7-days.png
│   │   ├── math-master.png
│   │   └── ...
│   └── ui/
│       ├── trophy.svg
│       ├── star.svg
│       └── ...
├── avatars/                          # Predefined avatar options
│   ├── avatar-1.svg
│   ├── avatar-2.svg
│   └── ...
└── backgrounds/                      # Quiz background themes
    ├── theme-ocean.jpg
    ├── theme-space.jpg
    └── ...
```

**Naming Convention**: `{category}-{identifier}.{ext}`
**CDN**: All assets served via CDN for fast loading
**Versioning**: Include version in filename for cache busting (e.g., `flag-usa-v2.svg`)

---

## Data Relationships

```
User (1) ──────> (N) QuizAttempts
User (N) ──────> (N) Achievements (via user.achievements array)
Quiz (1) ──────> (N) QuizAttempts
DailyChallenge (1) ──> (1) Quiz
Leaderboard ──aggregates──> QuizAttempts
```

**Denormalization Strategy**:

- Store frequently accessed data together to minimize joins
- Example: User's achievement list stored in User document, not separate container
- Trade-off: Some data duplication for better read performance

---

## Data Migration & Seeding

### Initial Seed Data

1. **Quizzes**: Create 20-30 quizzes across 4 subjects
    - Math: 8 quizzes (addition, subtraction, multiplication, division, fractions)
    - Language: 6 quizzes (vocabulary, spelling, grammar)
    - Geography: 8 quizzes (countries, capitals, flags, map skills)
    - Science: 6 quizzes (biology, physics, earth science)

2. **Achievements**: Define 30-40 achievements
    - Streaks: 3, 7, 14, 30, 60, 100 days
    - Total quizzes: 10, 50, 100, 500, 1000
    - Perfect scores: 5, 10, 25, 50, 100
    - Subject mastery: Complete all quizzes in a subject
    - Speed: Complete quiz in under X time

3. **Static Assets**: Upload all flags, icons, avatars to Blob Storage

### Seeding Script

```typescript
// seed-data.ts
import { CosmosClient } from '@azure/cosmos';

async function seedDatabase() {
    const client = new CosmosClient(process.env.COSMOS_CONNECTION_STRING);

    // Seed Quizzes
    await seedQuizzes(client);

    // Seed Achievements
    await seedAchievements(client);

    // Create indexes
    await createIndexes(client);
}
```

**Run via**: `npm run seed:database`

---

## Query Patterns

### Common Queries

**Get user's quiz history**:

```sql
SELECT * FROM c
WHERE c.userId = @userId
  AND c.completedAt != null
ORDER BY c.completedAt DESC
```

**Get available quizzes for a user**:

```sql
SELECT * FROM c
WHERE c.subjectId = @subjectId
  AND c.isActive = true
  AND ARRAY_CONTAINS(c.gradeLevel, @userGradeLevel)
```

**Get top 10 daily leaderboard**:

```sql
SELECT TOP 10 * FROM c
WHERE c.period = @period
ORDER BY c.rankings[0].score DESC
```

**User's achievement progress** (calculated in application):

```typescript
// Check if user has unlocked "7-day streak"
const recentAttempts = await getQuizAttempts(userId, last7Days);
const hasStreak = checkConsecutiveDays(recentAttempts, 7);
```

---

## Data Retention & Archival

### Retention Policies

| Data Type               | Retention    | Reason                             |
| ----------------------- | ------------ | ---------------------------------- |
| User profiles           | Indefinite   | Core data                          |
| Quiz attempts           | 1 year       | Historical analysis; archive older |
| Leaderboards (daily)    | 7 days       | Recent competition                 |
| Leaderboards (weekly)   | 4 weeks      | Monthly context                    |
| Leaderboards (monthly)  | 12 months    | Yearly trends                      |
| Leaderboards (all-time) | Indefinite   | Lifetime achievements              |
| Redis cache             | 5-60 minutes | Temporary performance boost        |

### Archival Strategy (Future)

- After 1 year, move old QuizAttempts to cold storage (Azure Blob cool tier)
- Keep aggregated statistics in Cosmos DB
- Provide "download my data" for GDPR compliance

---

## Data Privacy & Security

### Anonymization

- Display names only in leaderboards (no real names or emails)
- Quiz attempts don't expose PII
- Leaderboard rankings show `displayName`, not `email`

### Encryption

- **At Rest**: All Cosmos DB data encrypted by default (Microsoft-managed keys)
- **In Transit**: HTTPS/TLS 1.2+ enforced
- **Sensitive Fields**: Consider encrypting `email`, `parentEmail` at application level (future)

### Access Control

- Users can only access their own data (enforced via API authorization)
- Admin role (future) can view aggregated analytics, not individual user data
- No direct Cosmos DB access from frontend (all via API)

---

## Performance Optimization

### Indexing Strategy

- **Include**: High-cardinality fields (userId, quizId, timestamps)
- **Exclude**: Large text fields (descriptions, explanations)
- **Composite**: Common query patterns (userId + completedAt)

### Query Optimization

- Use partition keys in every query for efficiency
- Avoid cross-partition queries where possible
- Limit SELECT projections to needed fields only
- Use `TOP` for limited results

### Caching Strategy

- **Redis**: Leaderboards, active sessions, frequently accessed quizzes
- **CDN**: Static assets (flags, icons)
- **Application**: In-memory cache for configuration, lookup data

---

## Monitoring & Analytics

### Key Metrics

1. **Database Performance**:
    - RU/s consumption
    - Query latency (p50, p95, p99)
    - Throttling rate (429 errors)

2. **Cache Performance**:
    - Redis hit/miss ratio
    - Memory usage
    - Eviction rate

3. **Business Metrics**:
    - Quiz attempts per day
    - Average score by subject/grade
    - Completion rate
    - User retention (DAU/MAU ratio)

### Alerting

- RU/s > 80% of provisioned → Scale up or optimize queries
- Redis memory > 90% → Scale up or increase eviction
- Query latency p95 > 500ms → Investigate slow queries

---

**Document Version**: 1.0  
**Last Updated**: 2026-02-03  
**Status**: Detailed Draft - Pending Review

**Questions for Review**:

1. Cosmos DB containers: Are these partitioning strategies optimal?
2. Redis cache: Should we use Redis Cluster for high availability?
3. Quiz questions: Should we generate math problems dynamically or pre-create them?
4. Data retention: Is 1 year for quiz attempts too long or too short?

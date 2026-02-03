# Development Conventions & Coding Standards

## Overview

This document establishes coding standards, naming conventions, project structure, and best practices for the KidsQuiz platform to ensure consistency, maintainability, and code quality.

---

## General Principles

1. **Consistency**: Follow established patterns throughout the codebase
2. **Readability**: Code is read more often than written
3. **Simplicity**: Prefer simple solutions over clever ones
4. **DRY** (Don't Repeat Yourself): Extract common logic
5. **SOLID Principles**: Single Responsibility, Open/Closed, Liskov Substitution, Interface Segregation, Dependency Inversion
6. **YAGNI** (You Aren't Gonna Need It): Don't build features before they're needed
7. **Boy Scout Rule**: Leave code better than you found it

---

## Project Structure

### Frontend (React + TypeScript)

```
src/frontend/
├── public/                          # Static assets
│   ├── favicon.ico
│   ├── robots.txt
│   └── manifest.json
├── src/
│   ├── main.tsx                     # Entry point
│   ├── App.tsx                      # Root component
│   ├── routes.tsx                   # Route configuration
│   ├── components/                  # Reusable UI components
│   │   ├── ui/                      # Basic UI components (Button, Card, etc.)
│   │   │   ├── Button/
│   │   │   │   ├── Button.tsx
│   │   │   │   ├── Button.test.tsx
│   │   │   │   ├── Button.stories.tsx
│   │   │   │   └── index.ts
│   │   │   ├── Card/
│   │   │   └── ...
│   │   ├── layout/                  # Layout components (Header, Footer, etc.)
│   │   │   ├── Header/
│   │   │   ├── Footer/
│   │   │   ├── Sidebar/
│   │   │   └── MainLayout/
│   │   └── common/                  # Common shared components
│   │       ├── Avatar/
│   │       ├── ProgressBar/
│   │       ├── Timer/
│   │       └── ...
│   ├── features/                    # Feature-based modules
│   │   ├── auth/                    # Authentication feature
│   │   │   ├── components/
│   │   │   │   ├── SignInButton.tsx
│   │   │   │   └── ProfileSetup.tsx
│   │   │   ├── hooks/
│   │   │   │   ├── useAuth.ts
│   │   │   │   └── useProfile.ts
│   │   │   ├── services/
│   │   │   │   └── authService.ts
│   │   │   ├── types/
│   │   │   │   └── auth.types.ts
│   │   │   └── index.ts
│   │   ├── quiz/                    # Quiz feature
│   │   │   ├── components/
│   │   │   │   ├── QuizCard.tsx
│   │   │   │   ├── QuizSession.tsx
│   │   │   │   ├── QuestionDisplay.tsx
│   │   │   │   └── ResultsScreen.tsx
│   │   │   ├── hooks/
│   │   │   │   ├── useQuiz.ts
│   │   │   │   ├── useQuizSession.ts
│   │   │   │   └── useQuizResults.ts
│   │   │   ├── services/
│   │   │   │   └── quizService.ts
│   │   │   ├── types/
│   │   │   │   └── quiz.types.ts
│   │   │   └── index.ts
│   │   ├── leaderboard/             # Leaderboard feature
│   │   ├── statistics/              # Statistics dashboard
│   │   └── ...
│   ├── pages/                       # Page components (route handlers)
│   │   ├── HomePage.tsx
│   │   ├── QuizSelectionPage.tsx
│   │   ├── QuizPage.tsx
│   │   ├── LeaderboardPage.tsx
│   │   ├── ProfilePage.tsx
│   │   └── NotFoundPage.tsx
│   ├── hooks/                       # Global custom hooks
│   │   ├── useLocalStorage.ts
│   │   ├── useMediaQuery.ts
│   │   └── useDebounce.ts
│   ├── services/                    # Global services (API clients, etc.)
│   │   ├── api/
│   │   │   ├── client.ts            # Axios/Fetch client setup
│   │   │   ├── endpoints.ts         # API endpoint constants
│   │   │   └── interceptors.ts      # Request/response interceptors
│   │   └── analytics.ts             # Analytics service
│   ├── store/                       # State management (Zustand)
│   │   ├── authStore.ts
│   │   ├── quizStore.ts
│   │   └── ...
│   ├── types/                       # Global TypeScript types
│   │   ├── api.types.ts
│   │   ├── common.types.ts
│   │   └── ...
│   ├── utils/                       # Utility functions
│   │   ├── formatters.ts            # Date, number formatting
│   │   ├── validators.ts            # Input validation
│   │   ├── constants.ts             # App constants
│   │   └── helpers.ts               # General helpers
│   ├── styles/                      # Global styles
│   │   ├── globals.css              # Global CSS
│   │   ├── variables.css            # CSS variables (design tokens)
│   │   └── animations.css           # Keyframe animations
│   └── assets/                      # Local assets (if not in Blob Storage)
│       ├── images/
│       └── fonts/
├── .env.development                 # Dev environment variables
├── .env.production                  # Prod environment variables
├── vite.config.ts                   # Vite configuration
├── tsconfig.json                    # TypeScript configuration
├── tailwind.config.js               # Tailwind CSS configuration
├── eslint.config.js                 # ESLint configuration
├── package.json
└── README.md
```

### Backend (.NET + C#)

```
src/backend/
├── KidsQuiz.Api/                    # Web API project
│   ├── Controllers/
│   │   ├── AuthController.cs
│   │   ├── QuizzesController.cs
│   │   ├── UsersController.cs
│   │   ├── LeaderboardController.cs
│   │   └── ...
│   ├── Models/                      # DTOs (Data Transfer Objects)
│   │   ├── Requests/
│   │   │   ├── CreateQuizRequest.cs
│   │   │   ├── SubmitAnswerRequest.cs
│   │   │   └── ...
│   │   └── Responses/
│   │       ├── QuizResponse.cs
│   │       ├── UserResponse.cs
│   │       └── ...
│   ├── Middleware/
│   │   ├── ErrorHandlingMiddleware.cs
│   │   ├── RateLimitingMiddleware.cs
│   │   └── LoggingMiddleware.cs
│   ├── Filters/
│   │   ├── ValidateModelAttribute.cs
│   │   └── ApiExceptionFilter.cs
│   ├── Extensions/
│   │   ├── ServiceCollectionExtensions.cs
│   │   └── ApplicationBuilderExtensions.cs
│   ├── Program.cs                   # Application entry point
│   ├── appsettings.json
│   ├── appsettings.Development.json
│   └── appsettings.Production.json
├── KidsQuiz.Core/                   # Domain layer (business logic)
│   ├── Entities/
│   │   ├── User.cs
│   │   ├── Quiz.cs
│   │   ├── QuizAttempt.cs
│   │   ├── Leaderboard.cs
│   │   └── ...
│   ├── Interfaces/
│   │   ├── Repositories/
│   │   │   ├── IUserRepository.cs
│   │   │   ├── IQuizRepository.cs
│   │   │   └── ...
│   │   ├── Services/
│   │   │   ├── IQuizService.cs
│   │   │   ├── IAuthService.cs
│   │   │   └── ...
│   │   └── IUnitOfWork.cs
│   ├── Services/
│   │   ├── QuizService.cs
│   │   ├── AuthService.cs
│   │   ├── LeaderboardService.cs
│   │   ├── AchievementService.cs
│   │   └── ...
│   ├── Validators/                  # FluentValidation validators
│   │   ├── CreateQuizValidator.cs
│   │   └── SubmitAnswerValidator.cs
│   ├── Exceptions/
│   │   ├── NotFoundException.cs
│   │   ├── ValidationException.cs
│   │   └── ...
│   └── Constants/
│       └── ErrorCodes.cs
├── KidsQuiz.Infrastructure/         # Infrastructure layer (data access, external services)
│   ├── Data/
│   │   ├── CosmosDbContext.cs
│   │   ├── Repositories/
│   │   │   ├── UserRepository.cs
│   │   │   ├── QuizRepository.cs
│   │   │   └── ...
│   │   └── UnitOfWork.cs
│   ├── Caching/
│   │   ├── RedisCacheService.cs
│   │   └── ICacheService.cs
│   ├── Storage/
│   │   ├── BlobStorageService.cs
│   │   └── IStorageService.cs
│   ├── Authentication/
│   │   └── AzureAdB2CService.cs
│   └── Logging/
│       └── ApplicationInsightsLogger.cs
├── KidsQuiz.Tests/                  # Test project
│   ├── Unit/
│   │   ├── Services/
│   │   │   ├── QuizServiceTests.cs
│   │   │   └── ...
│   │   └── Controllers/
│   │       ├── QuizzesControllerTests.cs
│   │       └── ...
│   ├── Integration/
│   │   ├── QuizEndpointsTests.cs
│   │   └── ...
│   └── Helpers/
│       └── TestDataBuilder.cs
└── KidsQuiz.sln                     # Solution file
```

---

## Naming Conventions

### Frontend (TypeScript/React)

**Files and Folders**:

- **Components**: PascalCase (e.g., `QuizCard.tsx`, `ProgressBar.tsx`)
- **Hooks**: camelCase with `use` prefix (e.g., `useAuth.ts`, `useQuiz.ts`)
- **Services**: camelCase (e.g., `quizService.ts`, `authService.ts`)
- **Types**: camelCase with `.types.ts` suffix (e.g., `quiz.types.ts`)
- **Utils**: camelCase (e.g., `formatters.ts`, `validators.ts`)
- **Pages**: PascalCase with `Page` suffix (e.g., `HomePage.tsx`)
- **Folders**: kebab-case (e.g., `quiz-session`, `user-profile`)

**Variables and Functions**:

- **Variables**: camelCase (e.g., `userId`, `quizAttempts`)
- **Constants**: SCREAMING_SNAKE_CASE (e.g., `MAX_QUIZ_ATTEMPTS`, `API_BASE_URL`)
- **Functions**: camelCase (e.g., `fetchQuizzes`, `calculateScore`)
- **React Components**: PascalCase (e.g., `QuizCard`, `ProgressBar`)
- **Interfaces/Types**: PascalCase (e.g., `User`, `QuizAttempt`, `ApiResponse<T>`)
- **Enums**: PascalCase for enum name, SCREAMING_SNAKE_CASE for values
    ```typescript
    enum QuizDifficulty {
        EASY = 'easy',
        MEDIUM = 'medium',
        HARD = 'hard',
    }
    ```

**Props**:

- **Boolean props**: Prefix with `is`, `has`, `should`, `can`
    ```typescript
    interface ButtonProps {
        isDisabled?: boolean;
        hasIcon?: boolean;
        shouldAutoFocus?: boolean;
    }
    ```
- **Event handlers**: Prefix with `on`
    ```typescript
    interface QuizCardProps {
        onStartQuiz: (quizId: string) => void;
        onClickLeaderboard: () => void;
    }
    ```

### Backend (C#/.NET)

**Files and Folders**:

- **Classes**: PascalCase (e.g., `QuizService.cs`, `UserRepository.cs`)
- **Interfaces**: PascalCase with `I` prefix (e.g., `IQuizService.cs`, `IUserRepository.cs`)
- **Folders**: PascalCase (e.g., `Controllers`, `Services`, `Repositories`)

**Classes and Members**:

- **Classes**: PascalCase (e.g., `QuizService`, `User`)
- **Interfaces**: PascalCase with `I` prefix (e.g., `IQuizService`, `IUserRepository`)
- **Methods**: PascalCase (e.g., `GetQuizById`, `CalculateScore`)
- **Properties**: PascalCase (e.g., `UserId`, `QuizAttempts`)
- **Private fields**: camelCase with `_` prefix (e.g., `_context`, `_logger`)
- **Constants**: PascalCase (e.g., `MaxQuizAttempts`, `DefaultTimeLimit`)
- **Parameters**: camelCase (e.g., `userId`, `quizId`)

```csharp
public class QuizService : IQuizService
{
    private readonly IQuizRepository _quizRepository;
    private readonly ILogger<QuizService> _logger;
    private const int MaxQuizAttempts = 20;

    public QuizService(
        IQuizRepository quizRepository,
        ILogger<QuizService> logger)
    {
        _quizRepository = quizRepository;
        _logger = logger;
    }

    public async Task<Quiz> GetQuizByIdAsync(string quizId)
    {
        // Implementation
    }
}
```

---

## Code Style Guidelines

### TypeScript/React

**File Structure**:

```typescript
// 1. Imports (grouped and sorted)
import React, { useState, useEffect } from 'react';
import { useNavigate } from 'react-router-dom';

// 2. Types/Interfaces
interface QuizCardProps {
  quiz: Quiz;
  onStartQuiz: (quizId: string) => void;
}

// 3. Constants (if any)
const DEFAULT_TIME_LIMIT = 120;

// 4. Component
export const QuizCard: React.FC<QuizCardProps> = ({ quiz, onStartQuiz }) => {
  // 4a. Hooks
  const navigate = useNavigate();
  const [isHovered, setIsHovered] = useState(false);

  // 4b. Effects
  useEffect(() => {
    // Effect logic
  }, []);

  // 4c. Event handlers
  const handleStart = () => {
    onStartQuiz(quiz.id);
  };

  // 4d. Render helpers (if complex)
  const renderDifficultyBadge = () => {
    // Render logic
  };

  // 4e. Main render
  return (
    <div className="quiz-card">
      {/* JSX */}
    </div>
  );
};
```

**Best Practices**:

1. **Use functional components** with hooks (no class components)
2. **Destructure props** at the function parameter level
3. **Extract complex logic** into custom hooks
4. **Use early returns** for conditional rendering
    ```typescript
    if (!quiz) return <LoadingSkeleton />;
    if (error) return <ErrorMessage error={error} />;
    return <QuizCard quiz={quiz} />;
    ```
5. **Prefer explicit types** over `any`
6. **Use `const` by default**, `let` only when reassignment is needed
7. **Avoid inline functions** in JSX for performance (use `useCallback`)

    ```typescript
    // ❌ Bad (creates new function on every render)
    <button onClick={() => handleClick(id)}>Click</button>

    // ✅ Good
    const handleClick = useCallback(() => {
      handleClick(id);
    }, [id]);
    <button onClick={handleClick}>Click</button>
    ```

**Commenting**:

```typescript
// Short inline comment for single line

/**
 * Multi-line comment for functions/components
 * Describe what the function does, parameters, and return value
 *
 * @param userId - The ID of the user
 * @param quizId - The ID of the quiz
 * @returns The quiz attempt record
 */
export const submitQuizAttempt = async (
    userId: string,
    quizId: string,
): Promise<QuizAttempt> => {
    // Implementation
};
```

### C#/.NET

**File Structure**:

```csharp
// 1. Using statements (sorted)
using System;
using System.Collections.Generic;
using System.Threading.Tasks;
using KidsQuiz.Core.Entities;
using KidsQuiz.Core.Interfaces;
using Microsoft.Extensions.Logging;

// 2. Namespace
namespace KidsQuiz.Core.Services
{
    // 3. Class
    public class QuizService : IQuizService
    {
        // 3a. Fields
        private readonly IQuizRepository _quizRepository;
        private readonly ILogger<QuizService> _logger;

        // 3b. Constructor
        public QuizService(
            IQuizRepository quizRepository,
            ILogger<QuizService> logger)
        {
            _quizRepository = quizRepository;
            _logger = logger;
        }

        // 3c. Public methods
        public async Task<Quiz> GetQuizByIdAsync(string quizId)
        {
            // Implementation
        }

        // 3d. Private methods
        private int CalculateScore(List<Answer> answers)
        {
            // Implementation
        }
    }
}
```

**Best Practices**:

1. **Use async/await** for I/O operations
2. **Dependency Injection**: Constructor injection for dependencies
3. **SOLID principles**: Single responsibility per class
4. **Null checks**: Use null-conditional operators (`?.`, `??`)
    ```csharp
    var userName = user?.DisplayName ?? "Unknown";
    ```
5. **Guard clauses** for input validation

    ```csharp
    public async Task<Quiz> GetQuizByIdAsync(string quizId)
    {
        if (string.IsNullOrWhiteSpace(quizId))
            throw new ArgumentNullException(nameof(quizId));

        // Implementation
    }
    ```

6. **Use records** for DTOs (immutable data)
    ```csharp
    public record QuizResponse(
        string Id,
        string Title,
        string Description,
        int QuestionCount
    );
    ```
7. **Prefer `IEnumerable<T>`** over `List<T>` for method parameters (more flexible)
8. **Use `nameof`** for parameter names in exceptions
    ```csharp
    throw new ArgumentNullException(nameof(userId));
    ```

**Commenting**:

```csharp
// Short inline comment

/// <summary>
/// Submits a quiz attempt and calculates the score.
/// </summary>
/// <param name="userId">The ID of the user taking the quiz.</param>
/// <param name="quizId">The ID of the quiz being taken.</param>
/// <returns>The quiz attempt record with calculated score.</returns>
/// <exception cref="NotFoundException">Thrown when quiz is not found.</exception>
public async Task<QuizAttempt> SubmitQuizAttemptAsync(string userId, string quizId)
{
    // Implementation
}
```

---

## Error Handling

### Frontend

**Use Error Boundaries** for React component errors:

```typescript
class ErrorBoundary extends React.Component<Props, State> {
  componentDidCatch(error: Error, errorInfo: React.ErrorInfo) {
    console.error('Error caught by boundary:', error, errorInfo);
    // Log to Application Insights
    trackException(error);
  }

  render() {
    if (this.state.hasError) {
      return <ErrorFallback />;
    }
    return this.props.children;
  }
}
```

**API Error Handling**:

```typescript
try {
    const response = await api.get('/quizzes');
    return response.data;
} catch (error) {
    if (axios.isAxiosError(error)) {
        if (error.response?.status === 404) {
            throw new NotFoundError('Quiz not found');
        } else if (error.response?.status === 401) {
            // Redirect to login
            redirectToLogin();
        } else {
            throw new ApiError('Failed to fetch quizzes', error);
        }
    }
    throw error;
}
```

### Backend

**Global Error Handling Middleware**:

```csharp
public class ErrorHandlingMiddleware
{
    private readonly RequestDelegate _next;
    private readonly ILogger<ErrorHandlingMiddleware> _logger;

    public async Task InvokeAsync(HttpContext context)
    {
        try
        {
            await _next(context);
        }
        catch (NotFoundException ex)
        {
            _logger.LogWarning(ex, "Resource not found: {Message}", ex.Message);
            await HandleExceptionAsync(context, ex, StatusCodes.Status404NotFound);
        }
        catch (ValidationException ex)
        {
            _logger.LogWarning(ex, "Validation error: {Message}", ex.Message);
            await HandleExceptionAsync(context, ex, StatusCodes.Status400BadRequest);
        }
        catch (Exception ex)
        {
            _logger.LogError(ex, "Unhandled exception: {Message}", ex.Message);
            await HandleExceptionAsync(context, ex, StatusCodes.Status500InternalServerError);
        }
    }

    private static Task HandleExceptionAsync(HttpContext context, Exception exception, int statusCode)
    {
        context.Response.ContentType = "application/json";
        context.Response.StatusCode = statusCode;

        var response = new ErrorResponse
        {
            StatusCode = statusCode,
            Message = exception.Message,
            // Don't expose stack trace in production
            Details = Environment.GetEnvironmentVariable("ASPNETCORE_ENVIRONMENT") == "Development"
                ? exception.StackTrace
                : null
        };

        return context.Response.WriteAsJsonAsync(response);
    }
}
```

---

## Testing Standards

### Frontend Tests

**Structure**:

```
QuizCard.test.tsx
├── describe('QuizCard')
│   ├── it('should render quiz title and description')
│   ├── it('should display difficulty badge')
│   ├── it('should call onStartQuiz when Start button clicked')
│   ├── it('should show correct time and question count')
│   └── it('should handle missing quiz data gracefully')
```

**Example**:

```typescript
import { render, screen, fireEvent } from '@testing-library/react';
import { QuizCard } from './QuizCard';

describe('QuizCard', () => {
  const mockQuiz = {
    id: '1',
    title: 'Math Quiz',
    description: 'Test your math skills',
    difficulty: 'easy',
    questionCount: 10,
    timeLimit: 120
  };

  const mockOnStartQuiz = jest.fn();

  it('should render quiz title and description', () => {
    render(<QuizCard quiz={mockQuiz} onStartQuiz={mockOnStartQuiz} />);

    expect(screen.getByText('Math Quiz')).toBeInTheDocument();
    expect(screen.getByText('Test your math skills')).toBeInTheDocument();
  });

  it('should call onStartQuiz when Start button clicked', () => {
    render(<QuizCard quiz={mockQuiz} onStartQuiz={mockOnStartQuiz} />);

    const startButton = screen.getByRole('button', { name: /start/i });
    fireEvent.click(startButton);

    expect(mockOnStartQuiz).toHaveBeenCalledWith('1');
  });
});
```

### Backend Tests

**Structure**:

```
QuizServiceTests.cs
├── namespace KidsQuiz.Tests.Unit.Services
│   ├── public class QuizServiceTests
│   │   ├── [Fact] public async Task GetQuizByIdAsync_WithValidId_ReturnsQuiz()
│   │   ├── [Fact] public async Task GetQuizByIdAsync_WithInvalidId_ThrowsNotFoundException()
│   │   ├── [Fact] public async Task SubmitQuizAttempt_CalculatesScoreCorrectly()
│   │   └── ...
```

**Example**:

```csharp
using Xunit;
using Moq;
using FluentAssertions;
using KidsQuiz.Core.Services;
using KidsQuiz.Core.Interfaces;

namespace KidsQuiz.Tests.Unit.Services
{
    public class QuizServiceTests
    {
        private readonly Mock<IQuizRepository> _quizRepositoryMock;
        private readonly Mock<ILogger<QuizService>> _loggerMock;
        private readonly QuizService _sut; // System Under Test

        public QuizServiceTests()
        {
            _quizRepositoryMock = new Mock<IQuizRepository>();
            _loggerMock = new Mock<ILogger<QuizService>>();
            _sut = new QuizService(_quizRepositoryMock.Object, _loggerMock.Object);
        }

        [Fact]
        public async Task GetQuizByIdAsync_WithValidId_ReturnsQuiz()
        {
            // Arrange
            var quizId = "quiz-123";
            var expectedQuiz = new Quiz { Id = quizId, Title = "Math Quiz" };
            _quizRepositoryMock
                .Setup(x => x.GetByIdAsync(quizId))
                .ReturnsAsync(expectedQuiz);

            // Act
            var result = await _sut.GetQuizByIdAsync(quizId);

            // Assert
            result.Should().NotBeNull();
            result.Id.Should().Be(quizId);
            result.Title.Should().Be("Math Quiz");
        }

        [Fact]
        public async Task GetQuizByIdAsync_WithInvalidId_ThrowsNotFoundException()
        {
            // Arrange
            var quizId = "invalid-id";
            _quizRepositoryMock
                .Setup(x => x.GetByIdAsync(quizId))
                .ReturnsAsync((Quiz)null);

            // Act & Assert
            await Assert.ThrowsAsync<NotFoundException>(
                () => _sut.GetQuizByIdAsync(quizId)
            );
        }
    }
}
```

**Test Coverage Goals**:

- Unit tests: 80%+ coverage
- Critical paths (auth, quiz scoring): 95%+ coverage
- Integration tests for API endpoints
- E2E tests for critical user flows

---

## Git Workflow

### Branch Strategy

**Branching Model**: GitFlow

```
main                     # Production-ready code
  ├── develop            # Integration branch for features
  │   ├── feature/auth-social-signin
  │   ├── feature/quiz-taking
  │   ├── feature/leaderboards
  │   └── ...
  ├── release/v1.0       # Release preparation
  ├── hotfix/fix-leaderboard-bug
  └── ...
```

**Branch Naming**:

- Feature: `feature/short-description` (e.g., `feature/daily-challenge`)
- Bug Fix: `bugfix/issue-number-description` (e.g., `bugfix/123-quiz-timer`)
- Hotfix: `hotfix/critical-issue` (e.g., `hotfix/auth-token-expiry`)
- Release: `release/vX.Y` (e.g., `release/v1.0`)

### Commit Messages

**Format**: Follow Conventional Commits

```
<type>(<scope>): <subject>

<body>

<footer>
```

**Types**:

- `feat`: New feature
- `fix`: Bug fix
- `docs`: Documentation changes
- `style`: Code style changes (formatting, no logic change)
- `refactor`: Code refactoring
- `perf`: Performance improvement
- `test`: Adding or updating tests
- `chore`: Build process, dependencies, tooling

**Examples**:

```
feat(quiz): add timer countdown animation

Implement smooth countdown animation for quiz timer with color change
when time is running out (< 10 seconds).

Closes #42
```

```
fix(leaderboard): correct ranking calculation

Fixed bug where tied scores were not sorted correctly by secondary
criteria (number of quizzes taken).

Fixes #89
```

### Pull Request (PR) Guidelines

**PR Title**: Same format as commit messages

**PR Description Template**:

```markdown
## Description

Brief description of changes

## Type of Change

- [ ] Bug fix
- [ ] New feature
- [ ] Breaking change
- [ ] Documentation update

## Testing

- [ ] Unit tests added/updated
- [ ] Integration tests added/updated
- [ ] Manual testing completed

## Checklist

- [ ] Code follows style guidelines
- [ ] Self-review completed
- [ ] Comments added for complex logic
- [ ] Documentation updated
- [ ] No new warnings generated
- [ ] Tests pass locally
- [ ] Changes work on mobile

## Screenshots (if applicable)

[Add screenshots here]

## Related Issues

Closes #123
```

**PR Review Process**:

1. At least 2 approvals required
2. All CI checks must pass
3. No merge conflicts
4. Squash and merge to keep history clean

---

## Documentation Standards

### Code Comments

**When to Comment**:

- **Complex algorithms**: Explain the "why", not the "what"
- **Business logic**: Document business rules
- **Workarounds**: Explain why a workaround is needed
- **TODOs**: Mark areas needing improvement

**When NOT to Comment**:

- Self-explanatory code
- Redundant comments (e.g., `// Set userId` before `userId = 123`)

**Example**:

```typescript
// ❌ Bad: Obvious
// Set the user ID
const userId = user.id;

// ✅ Good: Explains why
// Use cached user ID to avoid extra DB call during high traffic
const userId = getCachedUserId() ?? user.id;

// ✅ Good: Complex logic
// Calculate weighted score: correct answers (70%) + speed bonus (30%)
// Speed bonus is inversely proportional to time taken (faster = higher bonus)
const weightedScore = correctAnswers * 0.7 + speedBonus * 0.3;
```

### README Files

**Every feature/module should have a README**:

```markdown
# Feature Name

## Overview

Brief description of the feature

## Architecture

How this feature fits into the overall system

## Usage

Code examples of how to use this feature

## API Endpoints

List of API endpoints (if applicable)

## Data Models

Description of data models used

## Testing

How to run tests for this feature

## Known Issues

List of known limitations or issues

## Future Improvements

Ideas for future enhancements
```

---

## Performance Best Practices

### Frontend

1. **Code Splitting**: Load only what's needed

    ```typescript
    const QuizPage = lazy(() => import('./pages/QuizPage'));
    ```

2. **Memoization**: Avoid unnecessary re-renders

    ```typescript
    const MemoizedQuizCard = React.memo(QuizCard);
    ```

3. **Debounce/Throttle**: For search, scroll, resize

    ```typescript
    const debouncedSearch = useDebounce(searchQuery, 300);
    ```

4. **Optimize Images**: Use WebP, lazy loading, srcset

5. **Virtual Scrolling**: For long lists (e.g., leaderboards)

### Backend

1. **Async/Await**: Never block threads
2. **Caching**: Use Redis for frequently accessed data
3. **Pagination**: Limit result sets (use `TOP` in Cosmos DB)
4. **Indexing**: Ensure proper indexes on Cosmos DB
5. **Connection Pooling**: Reuse connections
6. **Batch Operations**: Bulk read/write when possible

---

## Security Best Practices

1. **Never store secrets in code**: Use Key Vault
2. **Validate all inputs**: Both frontend and backend
3. **Sanitize user inputs**: Prevent XSS, SQL injection
4. **Use HTTPS everywhere**: No plain HTTP
5. **Rate limiting**: Prevent abuse
6. **CORS**: Restrict to known origins
7. **Content Security Policy**: Restrict script sources
8. **Regular dependency updates**: Fix known vulnerabilities

---

## Tool Configuration

### ESLint (Frontend)

```javascript
// eslint.config.js
export default [
    {
        rules: {
            'no-console': 'warn',
            'no-unused-vars': 'error',
            'react/prop-types': 'off', // Using TypeScript
            'react-hooks/rules-of-hooks': 'error',
            'react-hooks/exhaustive-deps': 'warn',
            '@typescript-eslint/no-explicit-any': 'warn',
            '@typescript-eslint/explicit-function-return-type': 'off',
        },
    },
];
```

### Prettier (Frontend)

```json
{
    "semi": true,
    "singleQuote": true,
    "tabWidth": 2,
    "trailingComma": "es5",
    "printWidth": 100,
    "arrowParens": "avoid"
}
```

### EditorConfig (Both)

```ini
# .editorconfig
root = true

[*]
charset = utf-8
indent_style = space
indent_size = 2
end_of_line = lf
insert_final_newline = true
trim_trailing_whitespace = true

[*.cs]
indent_size = 4

[*.md]
trim_trailing_whitespace = false
```

---

## Onboarding Checklist

**For New Developers**:

- [ ] Read all documentation in `docs/` folder
- [ ] Set up development environment (Node.js, .NET SDK, Azure CLI)
- [ ] Clone repository
- [ ] Install dependencies (frontend + backend)
- [ ] Configure local environment variables
- [ ] Run application locally
- [ ] Run tests (frontend + backend)
- [ ] Review coding standards (this document)
- [ ] Complete first "good first issue" PR
- [ ] Pair programming session with senior dev

---

**Document Version**: 1.0  
**Last Updated**: 2026-02-03  
**Status**: Detailed Draft - Pending Team Review

**Living Document**: This document should be updated as the team learns and evolves coding practices.

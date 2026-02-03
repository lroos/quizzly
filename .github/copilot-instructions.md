# GitHub Copilot Instructions for KidsQuiz Platform

## 🎯 Project Context

You are assisting with the development of **KidsQuiz**, an educational quiz platform for kids in grades 4-6. This is a clean, ad-free platform built with modern web technologies and Azure cloud services.

## 📚 Essential Reading

Before generating any code, you MUST be familiar with:

1. **[Project Overview](../docs/planning/00-PROJECT-OVERVIEW.md)** - Vision, features, tech stack
2. **[Coding Standards](../docs/planning/07-CODING-STANDARDS.md)** - Conventions, structure, style
3. **[Data Architecture](../docs/architecture/02-DATA-ARCHITECTURE.md)** - Data models, schemas, API patterns

For specific tasks, also reference:

- **Security**: [Security & Authentication](../docs/architecture/04-SECURITY-AUTHENTICATION.md)
- **UI Components**: [UI/UX Design](../docs/architecture/05-UI-UX-DESIGN.md)
- **Features**: [Feature Specifications](../docs/features/03-FEATURE-SPECIFICATIONS.md)

## 🏗️ Project Structure

```
quiz/
├── docs/                          # 📚 READ THESE FIRST
│   ├── planning/                  # Project overview, coding standards
│   ├── architecture/              # Architecture docs
│   └── features/                  # Feature specifications
├── src/
│   ├── frontend/                  # React + TypeScript
│   │   ├── src/
│   │   │   ├── components/        # Reusable UI components
│   │   │   ├── features/          # Feature-based modules
│   │   │   ├── pages/             # Page components
│   │   │   ├── hooks/             # Custom React hooks
│   │   │   ├── services/          # API clients
│   │   │   ├── types/             # TypeScript types
│   │   │   └── utils/             # Utility functions
│   └── backend/                   # .NET 8 API
│       ├── KidsQuiz.Api/          # Web API (Controllers, DTOs)
│       ├── KidsQuiz.Core/         # Business logic (Entities, Services)
│       ├── KidsQuiz.Infrastructure/ # Data access, external services
│       └── KidsQuiz.Tests/        # Tests
```

## 🎨 Naming Conventions

### Frontend (TypeScript/React)

- **Components**: PascalCase (e.g., `QuizCard.tsx`)
- **Hooks**: camelCase with `use` prefix (e.g., `useAuth.ts`)
- **Services**: camelCase (e.g., `quizService.ts`)
- **Variables**: camelCase (e.g., `userId`)
- **Constants**: SCREAMING_SNAKE_CASE (e.g., `MAX_ATTEMPTS`)
- **Boolean props**: Prefix with `is`, `has`, `should` (e.g., `isDisabled`)
- **Event handlers**: Prefix with `on` (e.g., `onStartQuiz`)

### Backend (C#/.NET)

- **Classes**: PascalCase (e.g., `QuizService`)
- **Interfaces**: PascalCase with `I` prefix (e.g., `IQuizService`)
- **Methods**: PascalCase (e.g., `GetQuizById`)
- **Properties**: PascalCase (e.g., `UserId`)
- **Private fields**: camelCase with `_` prefix (e.g., `_context`)
- **Parameters**: camelCase (e.g., `userId`)

## 📐 Code Style

### TypeScript/React

```typescript
// File structure order:
// 1. Imports
import React, { useState, useEffect } from 'react';

// 2. Types/Interfaces
interface QuizCardProps {
  quiz: Quiz;
  onStartQuiz: (id: string) => void;
}

// 3. Component
export const QuizCard: React.FC<QuizCardProps> = ({ quiz, onStartQuiz }) => {
  // Hooks
  const [isHovered, setIsHovered] = useState(false);

  // Effects
  useEffect(() => {
    // ...
  }, []);

  // Event handlers
  const handleStart = () => {
    onStartQuiz(quiz.id);
  };

  // Render
  return (
    <div className="quiz-card">
      {/* JSX */}
    </div>
  );
};
```

**Best Practices**:

- Use functional components with hooks (no class components)
- Destructure props
- Use early returns for conditional rendering
- Prefer `const` over `let`
- Use `useCallback` for event handlers to prevent unnecessary re-renders
- Always type props and state (no `any`)

### C#/.NET

```csharp
// File structure order:
using System;
using System.Collections.Generic;
using System.Threading.Tasks;

namespace KidsQuiz.Core.Services
{
    public class QuizService : IQuizService
    {
        // Fields
        private readonly IQuizRepository _quizRepository;
        private readonly ILogger<QuizService> _logger;

        // Constructor
        public QuizService(
            IQuizRepository quizRepository,
            ILogger<QuizService> logger)
        {
            _quizRepository = quizRepository;
            _logger = logger;
        }

        // Public methods
        public async Task<Quiz> GetQuizByIdAsync(string quizId)
        {
            if (string.IsNullOrWhiteSpace(quizId))
                throw new ArgumentNullException(nameof(quizId));

            // Implementation
        }

        // Private methods
        private int CalculateScore(List<Answer> answers)
        {
            // Implementation
        }
    }
}
```

**Best Practices**:

- Use async/await for I/O operations
- Constructor injection for dependencies
- Guard clauses for validation
- Use `nameof` for parameter names in exceptions
- Prefer records for DTOs
- SOLID principles

## 🗄️ Data Models

### Key Entities

**User**:

```typescript
interface User {
    id: string;
    userId: string; // Partition key
    displayName: string;
    gradeLevel: 4 | 5 | 6;
    avatarUrl?: string;
    stats: UserStats;
    achievements: Achievement[];
    settings: UserSettings;
}
```

**Quiz**:

```typescript
interface Quiz {
    id: string;
    subjectId: string; // Partition key: 'math', 'language', etc.
    title: string;
    difficulty: 'easy' | 'medium' | 'hard';
    questions: Question[];
    timeLimit: number;
}
```

**QuizAttempt**:

```typescript
interface QuizAttempt {
    id: string;
    userId: string; // Partition key
    quizId: string;
    score: number;
    completedAt: string;
    answers: Answer[];
}
```

See **[Data Architecture](../docs/architecture/02-DATA-ARCHITECTURE.md)** for complete schemas.

## 🔒 Security Guidelines

- **Never hardcode secrets**: Use environment variables or Azure Key Vault
- **Validate all inputs**: Both frontend and backend
- **Sanitize user inputs**: Prevent XSS and injection attacks
- **Use HTTPS everywhere**
- **Implement rate limiting**: Prevent abuse
- **Server-side validation**: Never trust client input

## 🎨 UI/UX Guidelines

### Design System

Use the defined design tokens:

```typescript
// Colors (Tailwind classes)
// Math: blue-500, Language: purple-500, Geography: green-500, Science: orange-500

// Spacing: space-{1-20} (4px increments)
// Border radius: rounded-{sm,md,lg,xl,2xl}
// Shadows: shadow-{sm,md,lg,xl,2xl}
```

### Component Patterns

```tsx
// Button
<button className="btn btn-primary">
  Start Quiz
</button>

// Card
<div className="card">
  <div className="card-header">
    <h3>Title</h3>
  </div>
  <div className="card-body">
    Content
  </div>
</div>
```

### Responsive Design

- Mobile-first approach
- Touch targets ≥ 44x44px
- Test on mobile, tablet, desktop
- Use breakpoints: sm (640px), md (768px), lg (1024px), xl (1280px)

### Accessibility

- Semantic HTML
- ARIA labels where needed
- Keyboard navigation support
- High contrast (4.5:1 minimum)
- Screen reader friendly

## 🧪 Testing

### Frontend Tests

```typescript
import { render, screen, fireEvent } from '@testing-library/react';

describe('QuizCard', () => {
  it('should call onStartQuiz when clicked', () => {
    const mockOnStart = jest.fn();
    render(<QuizCard quiz={mockQuiz} onStartQuiz={mockOnStart} />);

    fireEvent.click(screen.getByRole('button', { name: /start/i }));

    expect(mockOnStart).toHaveBeenCalledWith(mockQuiz.id);
  });
});
```

### Backend Tests

```csharp
[Fact]
public async Task GetQuizByIdAsync_WithValidId_ReturnsQuiz()
{
    // Arrange
    var quizId = "quiz-123";
    _quizRepositoryMock
        .Setup(x => x.GetByIdAsync(quizId))
        .ReturnsAsync(expectedQuiz);

    // Act
    var result = await _sut.GetQuizByIdAsync(quizId);

    // Assert
    result.Should().NotBeNull();
    result.Id.Should().Be(quizId);
}
```

## 🔄 API Patterns

### REST Endpoints

```
GET    /api/quizzes                # List quizzes
GET    /api/quizzes/:id            # Get quiz details
POST   /api/quizzes/:id/start      # Start quiz session
POST   /api/quizzes/:id/answer     # Submit answer
POST   /api/quizzes/:id/submit     # Submit quiz
GET    /api/users/me               # Get current user
PATCH  /api/users/me               # Update profile
GET    /api/leaderboards/daily     # Daily leaderboard
```

### Request/Response Format

```typescript
// Request
POST /api/quizzes/123/answer
{
  "questionId": "q1",
  "answer": "56",
  "timeSpent": 5
}

// Response
{
  "isCorrect": true,
  "pointsEarned": 10,
  "correctAnswer": "56",
  "explanation": "7 × 8 = 56"
}
```

## 📝 Documentation

### Code Comments

```typescript
/**
 * Submits a quiz attempt and calculates the score.
 *
 * @param userId - The ID of the user taking the quiz
 * @param quizId - The ID of the quiz being taken
 * @returns The quiz attempt record with calculated score
 */
export const submitQuizAttempt = async (
    userId: string,
    quizId: string,
): Promise<QuizAttempt> => {
    // Implementation
};
```

### Commit Messages

Follow Conventional Commits:

```
feat(quiz): add timer countdown animation
fix(leaderboard): correct ranking calculation
docs(readme): update setup instructions
test(quiz): add tests for score calculation
```

## 🚀 Deployment

- **Dev**: Auto-deploy on push to `develop`
- **Staging**: Manual approval required
- **Production**: Manual approval + smoke tests

## ⚠️ Common Pitfalls to Avoid

1. **Don't use `any` type**: Always use proper TypeScript types
2. **Don't skip validation**: Validate on both frontend and backend
3. **Don't hardcode values**: Use constants or environment variables
4. **Don't ignore errors**: Always handle errors gracefully
5. **Don't skip tests**: Write tests for new features
6. **Don't expose secrets**: Use Key Vault or environment variables
7. **Don't break mobile**: Always test responsive design

## 💡 Tips for Generating Code

When generating code:

1. **Check documentation first**: Look up the relevant doc for context
2. **Follow existing patterns**: Look at similar components/services
3. **Use TypeScript**: Always include types
4. **Add comments**: Explain complex logic
5. **Write tests**: Include unit tests for new code
6. **Consider accessibility**: Add ARIA labels, keyboard support
7. **Think mobile**: Ensure touch-friendly interactions
8. **Handle errors**: Include try-catch and error boundaries
9. **Optimize performance**: Use memoization, lazy loading
10. **Follow SOLID**: Single responsibility, dependency injection

## 🎓 Learning Resources

- TypeScript: https://www.typescriptlang.org/docs/
- React: https://react.dev/
- .NET: https://learn.microsoft.com/en-us/dotnet/
- Azure: https://learn.microsoft.com/en-us/azure/
- Tailwind CSS: https://tailwindcss.com/docs

## 🤖 How to Use These Instructions

When asked to:

- **Generate a component**: Check UI/UX Design doc, follow component patterns
- **Create an API endpoint**: Check Data Architecture, follow REST patterns
- **Add a feature**: Read Feature Specifications, understand requirements
- **Fix a bug**: Check related docs for context, follow coding standards
- **Write tests**: Follow testing patterns, aim for 80%+ coverage

---

**Remember**: These docs are the source of truth. When in doubt, refer back to the documentation in `docs/` folder.

**Last Updated**: 2026-02-03

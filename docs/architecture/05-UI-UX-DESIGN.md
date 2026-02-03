# UI/UX Design & Responsiveness Strategy

## Design Philosophy

### Core Principles

1. **Child-Friendly**: Age-appropriate design for 9-12 year olds
    - Large, touch-friendly buttons
    - Clear, simple language
    - Fun, colorful, but not overwhelming
    - Positive reinforcement

2. **Minimal & Clean**: No clutter, no distractions
    - White space is your friend
    - Focus on one primary action per screen
    - Hide complexity, reveal progressively

3. **Accessible**: WCAG 2.1 AA compliance
    - High contrast ratios (4.5:1 minimum)
    - Keyboard navigation support
    - Screen reader friendly
    - Touch targets ≥ 44x44px

4. **Responsive**: Mobile-first design
    - Works on phones, tablets, laptops, desktops
    - Touch and mouse/keyboard interactions
    - Adaptive layouts, not just responsive

5. **Fast & Smooth**: Performance is UX
    - Page loads < 2 seconds
    - Smooth 60fps animations
    - Instant feedback on interactions
    - Optimistic UI updates

---

## Design System

### Color Palette

**Primary Colors** (subject-specific):

```css
/* Math - Blue */
--color-math: #3b82f6; /* Blue 500 */
--color-math-light: #dbeafe; /* Blue 100 */
--color-math-dark: #1e40af; /* Blue 800 */

/* Language - Purple */
--color-language: #a855f7; /* Purple 500 */
--color-language-light: #f3e8ff; /* Purple 100 */
--color-language-dark: #6b21a8; /* Purple 800 */

/* Geography - Green */
--color-geography: #10b981; /* Green 500 */
--color-geography-light: #d1fae5; /* Green 100 */
--color-geography-dark: #065f46; /* Green 800 */

/* Science - Orange */
--color-science: #f59e0b; /* Orange 500 */
--color-science-light: #fef3c7; /* Orange 100 */
--color-science-dark: #b45309; /* Orange 800 */
```

**Semantic Colors**:

```css
/* Success */
--color-success: #10b981; /* Green 500 */
--color-success-light: #d1fae5;

/* Error */
--color-error: #ef4444; /* Red 500 */
--color-error-light: #fee2e2;

/* Warning */
--color-warning: #f59e0b; /* Orange 500 */
--color-warning-light: #fef3c7;

/* Info */
--color-info: #3b82f6; /* Blue 500 */
--color-info-light: #dbeafe;
```

**Neutral Colors**:

```css
--color-white: #ffffff;
--color-gray-50: #f9fafb;
--color-gray-100: #f3f4f6;
--color-gray-200: #e5e7eb;
--color-gray-300: #d1d5db;
--color-gray-400: #9ca3af;
--color-gray-500: #6b7280;
--color-gray-600: #4b5563;
--color-gray-700: #374151;
--color-gray-800: #1f2937;
--color-gray-900: #111827;
```

**Gradients** (for accents):

```css
--gradient-primary: linear-gradient(135deg, #3b82f6 0%, #8b5cf6 100%);
--gradient-success: linear-gradient(135deg, #10b981 0%, #3b82f6 100%);
```

### Typography

**Font Families**:

```css
/* Primary Font (UI, body text) */
--font-primary:
    'Inter', -apple-system, BlinkMacSystemFont, 'Segoe UI', sans-serif;

/* Display Font (headings, emphasis) */
--font-display: 'Poppins', -apple-system, BlinkMacSystemFont, sans-serif;

/* Monospace (code, quiz answers) */
--font-mono: 'Fira Code', 'Courier New', monospace;
```

**Type Scale**:

```css
/* Headings */
--text-xs: 0.75rem; /* 12px */
--text-sm: 0.875rem; /* 14px */
--text-base: 1rem; /* 16px */
--text-lg: 1.125rem; /* 18px */
--text-xl: 1.25rem; /* 20px */
--text-2xl: 1.5rem; /* 24px */
--text-3xl: 1.875rem; /* 30px */
--text-4xl: 2.25rem; /* 36px */
--text-5xl: 3rem; /* 48px */

/* Line Heights */
--leading-tight: 1.25;
--leading-normal: 1.5;
--leading-relaxed: 1.75;
```

**Font Weights**:

```css
--font-normal: 400;
--font-medium: 500;
--font-semibold: 600;
--font-bold: 700;
--font-extrabold: 800;
```

### Spacing

**Spacing Scale** (based on 4px):

```css
--space-0: 0;
--space-1: 0.25rem; /* 4px */
--space-2: 0.5rem; /* 8px */
--space-3: 0.75rem; /* 12px */
--space-4: 1rem; /* 16px */
--space-5: 1.25rem; /* 20px */
--space-6: 1.5rem; /* 24px */
--space-8: 2rem; /* 32px */
--space-10: 2.5rem; /* 40px */
--space-12: 3rem; /* 48px */
--space-16: 4rem; /* 64px */
--space-20: 5rem; /* 80px */
```

### Border Radius

```css
--radius-sm: 0.25rem; /* 4px */
--radius-md: 0.5rem; /* 8px */
--radius-lg: 0.75rem; /* 12px */
--radius-xl: 1rem; /* 16px */
--radius-2xl: 1.5rem; /* 24px */
--radius-full: 9999px; /* Fully rounded */
```

### Shadows

```css
--shadow-sm: 0 1px 2px 0 rgb(0 0 0 / 0.05);
--shadow-md: 0 4px 6px -1px rgb(0 0 0 / 0.1);
--shadow-lg: 0 10px 15px -3px rgb(0 0 0 / 0.1);
--shadow-xl: 0 20px 25px -5px rgb(0 0 0 / 0.1);
--shadow-2xl: 0 25px 50px -12px rgb(0 0 0 / 0.25);
```

### Animations

**Durations**:

```css
--duration-fast: 150ms;
--duration-normal: 300ms;
--duration-slow: 500ms;
```

**Easings**:

```css
--ease-in: cubic-bezier(0.4, 0, 1, 1);
--ease-out: cubic-bezier(0, 0, 0.2, 1);
--ease-in-out: cubic-bezier(0.4, 0, 0.2, 1);
--ease-bounce: cubic-bezier(0.68, -0.55, 0.265, 1.55);
```

**Common Animations**:

```css
/* Fade In */
@keyframes fadeIn {
    from {
        opacity: 0;
    }
    to {
        opacity: 1;
    }
}

/* Slide Up */
@keyframes slideUp {
    from {
        opacity: 0;
        transform: translateY(20px);
    }
    to {
        opacity: 1;
        transform: translateY(0);
    }
}

/* Scale In */
@keyframes scaleIn {
    from {
        opacity: 0;
        transform: scale(0.9);
    }
    to {
        opacity: 1;
        transform: scale(1);
    }
}

/* Bounce */
@keyframes bounce {
    0%,
    100% {
        transform: translateY(0);
    }
    50% {
        transform: translateY(-10px);
    }
}

/* Confetti (for celebrations) */
@keyframes confetti {
    0% {
        transform: translateY(0) rotate(0deg);
        opacity: 1;
    }
    100% {
        transform: translateY(100vh) rotate(720deg);
        opacity: 0;
    }
}
```

---

## Component Library

### Buttons

**Primary Button**:

```tsx
<button className="btn btn-primary">Start Quiz</button>
```

```css
.btn {
    padding: var(--space-3) var(--space-6);
    border-radius: var(--radius-lg);
    font-weight: var(--font-semibold);
    font-size: var(--text-base);
    transition: all var(--duration-normal) var(--ease-out);
    cursor: pointer;
    border: none;

    /* Touch-friendly */
    min-height: 44px;
    min-width: 44px;

    /* Hover effect */
    &:hover {
        transform: translateY(-2px);
        box-shadow: var(--shadow-lg);
    }

    /* Active effect */
    &:active {
        transform: translateY(0);
    }

    /* Disabled */
    &:disabled {
        opacity: 0.5;
        cursor: not-allowed;
        transform: none;
    }
}

.btn-primary {
    background: var(--gradient-primary);
    color: white;
}

.btn-secondary {
    background: var(--color-gray-200);
    color: var(--color-gray-900);
}

.btn-large {
    padding: var(--space-4) var(--space-8);
    font-size: var(--text-lg);
    min-height: 56px;
}
```

### Cards

```tsx
<div className="card">
    <div className="card-header">
        <h3>Multiplication Basics</h3>
    </div>
    <div className="card-body">
        <p>Practice your times tables!</p>
    </div>
    <div className="card-footer">
        <button className="btn btn-primary">Start</button>
    </div>
</div>
```

```css
.card {
    background: white;
    border-radius: var(--radius-xl);
    box-shadow: var(--shadow-md);
    overflow: hidden;
    transition: all var(--duration-normal) var(--ease-out);

    &:hover {
        box-shadow: var(--shadow-xl);
        transform: translateY(-4px);
    }
}

.card-header {
    padding: var(--space-4) var(--space-6);
    border-bottom: 1px solid var(--color-gray-200);
}

.card-body {
    padding: var(--space-6);
}

.card-footer {
    padding: var(--space-4) var(--space-6);
    background: var(--color-gray-50);
    border-top: 1px solid var(--color-gray-200);
}
```

### Progress Bar

```tsx
<div className="progress-bar">
    <div className="progress-bar-fill" style={{ width: '65%' }}>
        <span className="progress-bar-label">Question 13 / 20</span>
    </div>
</div>
```

```css
.progress-bar {
    width: 100%;
    height: 8px;
    background: var(--color-gray-200);
    border-radius: var(--radius-full);
    overflow: hidden;
    position: relative;
}

.progress-bar-fill {
    height: 100%;
    background: var(--gradient-primary);
    transition: width var(--duration-normal) var(--ease-out);
    border-radius: var(--radius-full);
    display: flex;
    align-items: center;
    justify-content: flex-end;
    padding-right: var(--space-2);
}

.progress-bar-label {
    position: absolute;
    top: 12px;
    right: 0;
    font-size: var(--text-sm);
    font-weight: var(--font-semibold);
    color: var(--color-gray-600);
}
```

### Timer

```tsx
<div className="timer" data-warning={timeRemaining < 10}>
    <svg className="timer-circle">
        <circle className="timer-track" />
        <circle className="timer-progress" style={{ strokeDashoffset }} />
    </svg>
    <span className="timer-text">{formatTime(timeRemaining)}</span>
</div>
```

```css
.timer {
    position: relative;
    width: 80px;
    height: 80px;

    &[data-warning='true'] {
        animation: pulse 1s infinite;
    }
}

.timer-circle {
    width: 100%;
    height: 100%;
    transform: rotate(-90deg);
}

.timer-track {
    fill: none;
    stroke: var(--color-gray-200);
    stroke-width: 6;
}

.timer-progress {
    fill: none;
    stroke: var(--color-info);
    stroke-width: 6;
    stroke-linecap: round;
    transition: stroke-dashoffset 1s linear;

    [data-warning='true'] & {
        stroke: var(--color-error);
    }
}

.timer-text {
    position: absolute;
    top: 50%;
    left: 50%;
    transform: translate(-50%, -50%);
    font-size: var(--text-xl);
    font-weight: var(--font-bold);
    font-family: var(--font-mono);
}

@keyframes pulse {
    0%,
    100% {
        transform: scale(1);
    }
    50% {
        transform: scale(1.05);
    }
}
```

### Badges

```tsx
<span className="badge badge-success">Easy</span>
<span className="badge badge-warning">Medium</span>
<span className="badge badge-error">Hard</span>
```

```css
.badge {
    display: inline-flex;
    align-items: center;
    padding: var(--space-1) var(--space-3);
    border-radius: var(--radius-full);
    font-size: var(--text-sm);
    font-weight: var(--font-semibold);
    text-transform: uppercase;
    letter-spacing: 0.05em;
}

.badge-success {
    background: var(--color-success-light);
    color: var(--color-success-dark);
}

.badge-warning {
    background: var(--color-warning-light);
    color: var(--color-warning-dark);
}

.badge-error {
    background: var(--color-error-light);
    color: var(--color-error-dark);
}
```

---

## Responsive Design Strategy

### Breakpoints

```css
/* Mobile-first approach */
--breakpoint-sm: 640px; /* Small tablets */
--breakpoint-md: 768px; /* Tablets */
--breakpoint-lg: 1024px; /* Small laptops */
--breakpoint-xl: 1280px; /* Desktops */
--breakpoint-2xl: 1536px; /* Large desktops */
```

### Layout Patterns

**Quiz Selection (Grid)**:

```css
.quiz-grid {
    display: grid;
    gap: var(--space-6);

    /* Mobile: 1 column */
    grid-template-columns: 1fr;

    /* Tablet: 2 columns */
    @media (min-width: 768px) {
        grid-template-columns: repeat(2, 1fr);
    }

    /* Desktop: 3 columns */
    @media (min-width: 1024px) {
        grid-template-columns: repeat(3, 1fr);
    }
}
```

**Quiz Taking (Full-Screen Modal)**:

```css
.quiz-container {
    /* Mobile: Full screen */
    position: fixed;
    inset: 0;
    display: flex;
    flex-direction: column;

    /* Desktop: Centered modal */
    @media (min-width: 1024px) {
        position: relative;
        max-width: 800px;
        margin: 0 auto;
        border-radius: var(--radius-2xl);
        box-shadow: var(--shadow-2xl);
    }
}
```

**Leaderboard (Stacked to Side-by-Side)**:

```css
.leaderboard-layout {
    /* Mobile: Stacked */
    display: flex;
    flex-direction: column;
    gap: var(--space-6);

    /* Desktop: Sidebar + Main */
    @media (min-width: 1024px) {
        flex-direction: row;

        .leaderboard-filters {
            width: 250px;
            flex-shrink: 0;
        }

        .leaderboard-list {
            flex: 1;
        }
    }
}
```

### Touch Interactions

**Touch Targets**: Minimum 44x44px (Apple HIG standard)

```css
.touch-target {
    min-height: 44px;
    min-width: 44px;

    /* Add padding to increase hit area if visual size is smaller */
    padding: var(--space-2);
}
```

**Touch Feedback**:

```css
.interactive {
    -webkit-tap-highlight-color: transparent;

    &:active {
        transform: scale(0.98);
        opacity: 0.8;
    }
}
```

**Swipe Gestures** (for mobile quiz navigation):

```typescript
// Use Hammer.js or React Swipeable
import { useSwipeable } from 'react-swipeable';

const handlers = useSwipeable({
  onSwipedLeft: () => nextQuestion(),
  onSwipedRight: () => previousQuestion(),
  preventDefaultTouchmoveEvent: true,
  trackMouse: true
});

<div {...handlers}>
  {/* Quiz content */}
</div>
```

### Responsive Images

```html
<!-- Flags with multiple resolutions -->
<img
    src="/assets/flags/usa-small.svg"
    srcset="
        /assets/flags/usa-small.svg  1x,
        /assets/flags/usa-medium.svg 2x,
        /assets/flags/usa-large.svg  3x
    "
    alt="USA Flag"
    loading="lazy"
/>
```

---

## Key Screen Designs

### 1. Home Screen

**Layout**:

```
┌─────────────────────────────────────┐
│  Header                             │
│  [Logo] KidsQuiz      [Profile] 👤 │
├─────────────────────────────────────┤
│  Welcome Back, SuperKid! 👋         │
│  You're on a 5-day streak! 🔥      │
├─────────────────────────────────────┤
│  Daily Challenge                    │
│  [Card: Math Monday - 10 min]      │
├─────────────────────────────────────┤
│  Quick Play                         │
│  [Math] [Language] [Geography]     │
│  [Science]                          │
├─────────────────────────────────────┤
│  Your Stats                         │
│  [Total Quizzes] [Avg Score]       │
│  [Current Rank]                     │
└─────────────────────────────────────┘
```

**Features**:

- Personalized greeting
- Streak indicator (gamification)
- Featured daily challenge
- Quick access to subjects
- Stats overview
- Clear call-to-action

### 2. Quiz Selection Screen

**Layout**:

```
┌─────────────────────────────────────┐
│  ← Back          Math Quizzes       │
├─────────────────────────────────────┤
│  [Search] 🔍                        │
│  Filters: [All] [Easy] [Med] [Hard]│
├─────────────────────────────────────┤
│  ┌─────────────┐  ┌─────────────┐  │
│  │ Quiz Card 1 │  │ Quiz Card 2 │  │
│  │ [Image]     │  │ [Image]     │  │
│  │ Title       │  │ Title       │  │
│  │ 10Q • 2min  │  │ 20Q • 5min  │  │
│  │ Easy        │  │ Medium      │  │
│  │ [Start]     │  │ [Start]     │  │
│  └─────────────┘  └─────────────┘  │
│  ┌─────────────┐  ┌─────────────┐  │
│  │ Quiz Card 3 │  │ Quiz Card 4 │  │
│  └─────────────┘  └─────────────┘  │
└─────────────────────────────────────┘
```

**Features**:

- Search and filters
- Grid of quiz cards
- Clear metadata (time, difficulty, question count)
- Visual subject association (color coding)

### 3. Quiz Taking Screen

**Layout**:

```
┌─────────────────────────────────────┐
│  [X]  ▓▓▓▓▓▓░░░░  5/10  [⏱ 1:23]  │
├─────────────────────────────────────┤
│                                     │
│          What is 7 × 8?             │
│                                     │
│    ┌─────────────────────────┐     │
│    │    A. 54                │     │
│    └─────────────────────────┘     │
│    ┌─────────────────────────┐     │
│    │    B. 56  ✓             │     │
│    └─────────────────────────┘     │
│    ┌─────────────────────────┐     │
│    │    C. 58                │     │
│    └─────────────────────────┘     │
│    ┌─────────────────────────┐     │
│    │    D. 60                │     │
│    └─────────────────────────┘     │
│                                     │
│         [Submit Answer]             │
│                                     │
└─────────────────────────────────────┘
```

**Features**:

- Exit button (with confirmation)
- Progress bar
- Question counter
- Timer (changes color when low)
- Large, touch-friendly answer options
- Clear submit button

**Feedback After Answer**:

```
┌─────────────────────────────────────┐
│        ✅ Correct! +10 points       │
│                                     │
│          What is 7 × 8?             │
│                                     │
│    ┌─────────────────────────┐     │
│    │    A. 54                │     │
│    └─────────────────────────┘     │
│    ┌─────────────────────────┐     │
│    │    B. 56  ✓ 🌟          │  ← Selected & Correct
│    └─────────────────────────┘     │
│    ┌─────────────────────────┐     │
│    │    C. 58                │     │
│    └─────────────────────────┘     │
│    ┌─────────────────────────┐     │
│    │    D. 60                │     │
│    └─────────────────────────┘     │
│                                     │
│   Explanation: 7 × 8 = 56           │
│                                     │
│   ⏱ Next question in 3...          │
│                                     │
└─────────────────────────────────────┘
```

### 4. Results Screen

**Layout**:

```
┌─────────────────────────────────────┐
│         🎉 Great Job! 🎉            │
│                                     │
│            85%                      │
│         ━━━━━━━━━━                 │
│         85 / 100 points             │
│                                     │
│    ⏱ Time: 1m 45s                  │
│    ✅ Correct: 17/20                │
│    🏆 Personal Best! (+5 points)   │
│                                     │
│    You ranked #12 today!            │
│                                     │
│    ┌─────────────────────────┐     │
│    │   View Leaderboard      │     │
│    └─────────────────────────┘     │
│    ┌─────────────────────────┐     │
│    │   Take Another Quiz     │     │
│    └─────────────────────────┘     │
│    ┌─────────────────────────┐     │
│    │   Back to Home          │     │
│    └─────────────────────────┘     │
│                                     │
└─────────────────────────────────────┘
```

**Animations**:

- Score counter animates from 0 to final score
- Confetti animation for scores > 80%
- Badge "pops in" for personal best
- Rank number bounces

### 5. Leaderboard Screen

**Layout**:

```
┌─────────────────────────────────────┐
│  Leaderboard                        │
│  [Daily] [Weekly] [Monthly] [All]  │
│  Subject: [All ▼]                   │
├─────────────────────────────────────┤
│  🥇  1st   [👤] TopKid        1250  │
│  🥈  2nd   [👤] MathWhiz      1180  │
│  🥉  3rd   [👤] BrainBox      1150  │
│  ────────────────────────────────   │
│      4th   [👤] QuizMaster    1100  │
│      5th   [👤] StudyStar     1050  │
│  ...                                │
│  ════════════════════════════════   │
│     12th   [👤] SuperKid  ⭐   850  │ ← You
│  ════════════════════════════════   │
│  ...                                │
└─────────────────────────────────────┘
```

**Features**:

- Tabs for different time periods
- Subject filter
- Trophy icons for top 3
- Highlighted current user
- "You" indicator
- Scroll to user's position

### 6. Profile / Stats Screen

**Layout**:

```
┌─────────────────────────────────────┐
│  [Edit] Your Profile                │
├─────────────────────────────────────┤
│         [Large Avatar]              │
│         SuperKid                    │
│         Grade 5                     │
├─────────────────────────────────────┤
│  Stats                              │
│  ┌───────┐ ┌───────┐ ┌───────┐    │
│  │ 125   │ │ 85%   │ │ 🔥 5  │    │
│  │Quizzes│ │ Avg   │ │Streak │    │
│  └───────┘ └───────┘ └───────┘    │
├─────────────────────────────────────┤
│  Subject Breakdown                  │
│  Math       ▓▓▓▓▓▓▓▓░░  85%        │
│  Language   ▓▓▓▓▓▓▓░░░  75%        │
│  Geography  ▓▓▓▓▓▓▓▓▓░  90%        │
│  Science    ▓▓▓▓▓▓▓▓░░  80%        │
├─────────────────────────────────────┤
│  Recent Activity                    │
│  [List of recent quizzes]           │
└─────────────────────────────────────┘
```

---

## Accessibility Guidelines

### Keyboard Navigation

**Tab Order**:

- Logical flow (top to bottom, left to right)
- Skip to content link
- Focus visible on all interactive elements

**Keyboard Shortcuts**:

- Quiz taking: 1-4 for multiple choice, Enter to submit
- Navigation: Tab, Shift+Tab, Enter, Escape
- Leaderboard: Arrow keys to scroll

### Screen Reader Support

**ARIA Labels**:

```html
<button aria-label="Start math quiz">Start</button>
<div role="timer" aria-live="polite">1:23 remaining</div>
<div
    role="progressbar"
    aria-valuenow="50"
    aria-valuemin="0"
    aria-valuemax="100"
>
    Question 5 of 10
</div>
```

**Semantic HTML**:

```html
<nav aria-label="Main navigation">
    <ul>
        <li><a href="/">Home</a></li>
        <li><a href="/quizzes">Quizzes</a></li>
        <li><a href="/leaderboard">Leaderboard</a></li>
    </ul>
</nav>
```

### Color Contrast

**WCAG AA Requirements**:

- Normal text: 4.5:1 contrast ratio
- Large text (18px+): 3:1 contrast ratio
- Interactive elements: 3:1 against background

**Testing Tools**:

- Chrome DevTools Lighthouse
- axe DevTools
- WAVE browser extension

### Focus Indicators

```css
/* Clear focus styles */
*:focus-visible {
    outline: 3px solid var(--color-info);
    outline-offset: 2px;
}

/* Remove outline for mouse users */
*:focus:not(:focus-visible) {
    outline: none;
}
```

---

## Performance Optimization

### Image Optimization

- **Format**: WebP with PNG fallback
- **Sizing**: Multiple resolutions via srcset
- **Lazy Loading**: `loading="lazy"` for below-fold images
- **CDN**: Serve from Azure CDN

### Code Splitting

```typescript
// Route-based splitting
const Home = lazy(() => import('./pages/Home'));
const Quiz = lazy(() => import('./pages/Quiz'));
const Leaderboard = lazy(() => import('./pages/Leaderboard'));
```

### Bundle Optimization

- Tree shaking (remove unused code)
- Minification (UglifyJS / Terser)
- Gzip compression
- Target modern browsers (reduce polyfills)

### Loading States

**Skeleton Screens** (better than spinners):

```tsx
<div className="skeleton">
    <div className="skeleton-avatar"></div>
    <div className="skeleton-text"></div>
    <div className="skeleton-text short"></div>
</div>
```

```css
.skeleton {
    animation: pulse 2s cubic-bezier(0.4, 0, 0.6, 1) infinite;
}

@keyframes pulse {
    0%,
    100% {
        opacity: 1;
    }
    50% {
        opacity: 0.5;
    }
}
```

---

**Document Version**: 1.0  
**Last Updated**: 2026-02-03  
**Status**: Detailed Draft - Pending Design Review

**Next Steps**:

1. Create high-fidelity mockups in Figma
2. Build component library in Storybook
3. Conduct usability testing with target age group (9-12 year olds)
4. Refine based on feedback

# Design System: LifeBook AI

## Design Philosophy

LifeBook AI verkörpert eine Balance zwischen **Ruhe und Inspiration**, **Funktionalität und Ästhetik**. Das Design soll Nutzer dazu einladen, sich zu öffnen und ihre persönliche Geschichte zu teilen, während es gleichzeitig professionell und vertrauenswürdig wirkt.

### Core Principles

1. **Clarity First**: Informationen sind klar strukturiert und leicht zugänglich
2. **Emotional Resonance**: Design unterstützt persönliche, emotionale Inhalte
3. **Progressive Disclosure**: Komplexität wird graduell enthüllt
4. **Delightful Interactions**: Subtile Animationen belohnen Nutzerinteraktionen
5. **Accessibility**: WCAG 2.1 AA Standard

### Design Keywords
- **Warm & Inviting**: Einladend, aber nicht zu verspielt
- **Elegant & Modern**: Zeitgenössisch ohne steril zu wirken
- **Calm & Focused**: Unterstützt konzentriertes Arbeiten
- **Trustworthy**: Vermittelt Sicherheit für persönliche Inhalte

## Color System

### Primary Palette

```css
/* Main Brand Colors */
--primary-50:  #f0f9ff;   /* Lightest blue */
--primary-100: #e0f2fe;
--primary-200: #bae6fd;
--primary-300: #7dd3fc;
--primary-400: #38bdf8;
--primary-500: #0ea5e9;   /* Main brand color */
--primary-600: #0284c7;
--primary-700: #0369a1;
--primary-800: #075985;
--primary-900: #0c4a6e;   /* Darkest blue */
```

**Rationale**: Blau vermittelt Vertrauen, Stabilität und Kreativität. Der helle Cyan-Ton wirkt modern und optimistisch.

### Secondary Palette (Accent)

```css
/* Warm Accent for CTAs and highlights */
--accent-50:  #fef3c7;
--accent-100: #fde68a;
--accent-200: #fcd34d;
--accent-300: #fbbf24;
--accent-400: #f59e0b;   /* Main accent */
--accent-500: #d97706;
--accent-600: #b45309;
--accent-700: #92400e;
```

**Usage**: Call-to-actions, success states, highlights

### Semantic Colors

```css
/* Success */
--success-50:  #f0fdf4;
--success-500: #22c55e;
--success-700: #15803d;

/* Warning */
--warning-50:  #fffbeb;
--warning-500: #f59e0b;
--warning-700: #b45309;

/* Error */
--error-50:  #fef2f2;
--error-500: #ef4444;
--error-700: #b91c1c;

/* Info */
--info-50:  #eff6ff;
--info-500: #3b82f6;
--info-700: #1d4ed8;
```

### Neutral Palette

```css
/* Grays for text, borders, backgrounds */
--neutral-50:  #fafafa;
--neutral-100: #f5f5f5;
--neutral-200: #e5e5e5;
--neutral-300: #d4d4d4;
--neutral-400: #a3a3a3;
--neutral-500: #737373;
--neutral-600: #525252;
--neutral-700: #404040;
--neutral-800: #262626;
--neutral-900: #171717;
--neutral-950: #0a0a0a;
```

### Dark Mode Palette

```css
/* Dark mode specific colors */
--dark-bg-primary:   #0f1419;
--dark-bg-secondary: #1a1f2e;
--dark-bg-tertiary:  #252b3b;
--dark-text-primary: #e4e6eb;
--dark-text-secondary: #b0b3b8;
--dark-border: #2d3748;
```

### Color Usage Guidelines

| Element | Light Mode | Dark Mode |
|---------|-----------|-----------|
| Background | --neutral-50 | --dark-bg-primary |
| Surface | white | --dark-bg-secondary |
| Text Primary | --neutral-900 | --dark-text-primary |
| Text Secondary | --neutral-600 | --dark-text-secondary |
| Borders | --neutral-200 | --dark-border |
| Primary Action | --primary-600 | --primary-500 |
| Accent | --accent-400 | --accent-500 |

## Typography

### Font Families

```css
/* Primary Font (UI & Body) */
--font-sans: 'Inter', -apple-system, BlinkMacSystemFont, 'Segoe UI', sans-serif;

/* Headings (Optional distinction) */
--font-heading: 'Cal Sans', 'Inter', sans-serif;

/* Monospace (Code, metadata) */
--font-mono: 'JetBrains Mono', 'Fira Code', monospace;

/* Serif (Book content) */
--font-serif: 'Merriweather', 'Georgia', serif;
```

**Font Loading**: Use `next/font` for optimal loading

```typescript
// app/layout.tsx
import { Inter, Merriweather, JetBrains_Mono } from 'next/font/google';

const inter = Inter({ subsets: ['latin'], variable: '--font-sans' });
const merriweather = Merriweather({
  weight: ['300', '400', '700'],
  subsets: ['latin'],
  variable: '--font-serif'
});
```

### Type Scale

```css
/* Font Sizes */
--text-xs:   0.75rem;   /* 12px */
--text-sm:   0.875rem;  /* 14px */
--text-base: 1rem;      /* 16px */
--text-lg:   1.125rem;  /* 18px */
--text-xl:   1.25rem;   /* 20px */
--text-2xl:  1.5rem;    /* 24px */
--text-3xl:  1.875rem;  /* 30px */
--text-4xl:  2.25rem;   /* 36px */
--text-5xl:  3rem;      /* 48px */
--text-6xl:  3.75rem;   /* 60px */

/* Line Heights */
--leading-tight:  1.25;
--leading-normal: 1.5;
--leading-relaxed: 1.75;

/* Font Weights */
--font-light:     300;
--font-normal:    400;
--font-medium:    500;
--font-semibold:  600;
--font-bold:      700;
```

### Typography Hierarchy

```css
/* Headings */
.h1 {
  font-size: var(--text-5xl);
  font-weight: var(--font-bold);
  line-height: var(--leading-tight);
  letter-spacing: -0.02em;
}

.h2 {
  font-size: var(--text-4xl);
  font-weight: var(--font-bold);
  line-height: var(--leading-tight);
}

.h3 {
  font-size: var(--text-3xl);
  font-weight: var(--font-semibold);
  line-height: var(--leading-normal);
}

/* Body Text */
.body-lg {
  font-size: var(--text-lg);
  line-height: var(--leading-relaxed);
}

.body {
  font-size: var(--text-base);
  line-height: var(--leading-normal);
}

.body-sm {
  font-size: var(--text-sm);
  line-height: var(--leading-normal);
}

/* Book Content (Special styling) */
.book-content {
  font-family: var(--font-serif);
  font-size: 1.125rem;
  line-height: 1.8;
  color: var(--neutral-800);
  max-width: 65ch; /* Optimal reading width */
}
```

## Spacing System

### Base Unit: 4px

```css
--space-0:  0;
--space-1:  0.25rem;  /* 4px */
--space-2:  0.5rem;   /* 8px */
--space-3:  0.75rem;  /* 12px */
--space-4:  1rem;     /* 16px */
--space-5:  1.25rem;  /* 20px */
--space-6:  1.5rem;   /* 24px */
--space-8:  2rem;     /* 32px */
--space-10: 2.5rem;   /* 40px */
--space-12: 3rem;     /* 48px */
--space-16: 4rem;     /* 64px */
--space-20: 5rem;     /* 80px */
--space-24: 6rem;     /* 96px */
```

### Component Spacing

| Component | Padding | Gap |
|-----------|---------|-----|
| Button Small | 8px 16px | - |
| Button Medium | 12px 24px | - |
| Button Large | 16px 32px | - |
| Card | 24px | - |
| Dialog | 32px | - |
| Section | 64px | 24px |

## Layout & Grid

### Container Widths

```css
--container-sm:  640px;
--container-md:  768px;
--container-lg:  1024px;
--container-xl:  1280px;
--container-2xl: 1536px;
```

### Breakpoints

```css
--screen-sm:  640px;
--screen-md:  768px;
--screen-lg:  1024px;
--screen-xl:  1280px;
--screen-2xl: 1536px;
```

### Grid System

```css
/* Main Dashboard Layout */
.dashboard-grid {
  display: grid;
  grid-template-columns: 280px 1fr; /* Sidebar + Main */
  gap: 0;
  min-height: 100vh;
}

/* Responsive Grid */
@media (max-width: 1024px) {
  .dashboard-grid {
    grid-template-columns: 1fr;
  }
}
```

## Components

### Buttons

#### Primary Button
```css
.btn-primary {
  background: var(--primary-600);
  color: white;
  padding: 12px 24px;
  border-radius: 8px;
  font-weight: 500;
  transition: all 150ms ease;
  box-shadow: 0 1px 2px rgba(0, 0, 0, 0.05);
}

.btn-primary:hover {
  background: var(--primary-700);
  box-shadow: 0 4px 6px rgba(0, 0, 0, 0.1);
  transform: translateY(-1px);
}

.btn-primary:active {
  transform: translateY(0);
  box-shadow: 0 1px 2px rgba(0, 0, 0, 0.05);
}
```

#### Secondary Button
```css
.btn-secondary {
  background: transparent;
  color: var(--primary-600);
  border: 1px solid var(--neutral-300);
  padding: 12px 24px;
  border-radius: 8px;
}

.btn-secondary:hover {
  background: var(--primary-50);
  border-color: var(--primary-600);
}
```

#### Ghost Button
```css
.btn-ghost {
  background: transparent;
  color: var(--neutral-700);
  padding: 12px 24px;
  border-radius: 8px;
}

.btn-ghost:hover {
  background: var(--neutral-100);
}
```

### Cards

```css
.card {
  background: white;
  border: 1px solid var(--neutral-200);
  border-radius: 12px;
  padding: 24px;
  box-shadow: 0 1px 3px rgba(0, 0, 0, 0.05);
  transition: all 200ms ease;
}

.card:hover {
  box-shadow: 0 4px 12px rgba(0, 0, 0, 0.08);
  transform: translateY(-2px);
}

.card-interactive {
  cursor: pointer;
}

.card-interactive:hover {
  border-color: var(--primary-300);
}
```

### Input Fields

```css
.input {
  width: 100%;
  padding: 12px 16px;
  border: 1px solid var(--neutral-300);
  border-radius: 8px;
  font-size: var(--text-base);
  transition: all 150ms ease;
  background: white;
}

.input:focus {
  outline: none;
  border-color: var(--primary-500);
  box-shadow: 0 0 0 3px rgba(14, 165, 233, 0.1);
}

.input:disabled {
  background: var(--neutral-100);
  cursor: not-allowed;
}

.input-error {
  border-color: var(--error-500);
}

.input-error:focus {
  box-shadow: 0 0 0 3px rgba(239, 68, 68, 0.1);
}
```

### Textarea (Entry Editor)

```css
.textarea-entry {
  min-height: 200px;
  font-family: var(--font-sans);
  font-size: 1.0625rem;
  line-height: 1.7;
  padding: 20px;
  border: 1px solid var(--neutral-200);
  border-radius: 12px;
  resize: vertical;
}

.textarea-entry:focus {
  border-color: var(--primary-400);
  box-shadow: 0 0 0 4px rgba(14, 165, 233, 0.08);
}
```

### Dialogs/Modals

```css
.dialog-overlay {
  background: rgba(0, 0, 0, 0.5);
  backdrop-filter: blur(4px);
  position: fixed;
  inset: 0;
  z-index: 50;
}

.dialog-content {
  background: white;
  border-radius: 16px;
  padding: 32px;
  max-width: 600px;
  width: 90%;
  max-height: 85vh;
  overflow-y: auto;
  box-shadow: 0 20px 25px -5px rgba(0, 0, 0, 0.1),
              0 10px 10px -5px rgba(0, 0, 0, 0.04);
}
```

### Sidebar

```css
.sidebar {
  width: 280px;
  background: var(--neutral-50);
  border-right: 1px solid var(--neutral-200);
  height: 100vh;
  position: sticky;
  top: 0;
  overflow-y: auto;
}

.sidebar-item {
  display: flex;
  align-items: center;
  gap: 12px;
  padding: 12px 16px;
  border-radius: 8px;
  color: var(--neutral-700);
  transition: all 150ms ease;
}

.sidebar-item:hover {
  background: var(--neutral-100);
  color: var(--neutral-900);
}

.sidebar-item-active {
  background: var(--primary-50);
  color: var(--primary-700);
  font-weight: 500;
}
```

## Animations & Transitions

### Transition Durations

```css
--duration-fast:   150ms;
--duration-normal: 200ms;
--duration-slow:   300ms;
--duration-slower: 500ms;
```

### Easing Functions

```css
--ease-linear:     cubic-bezier(0, 0, 1, 1);
--ease-in:         cubic-bezier(0.4, 0, 1, 1);
--ease-out:        cubic-bezier(0, 0, 0.2, 1);
--ease-in-out:     cubic-bezier(0.4, 0, 0.2, 1);
--ease-spring:     cubic-bezier(0.34, 1.56, 0.64, 1);
```

### Common Animations (Framer Motion)

#### Fade In
```typescript
const fadeIn = {
  initial: { opacity: 0 },
  animate: { opacity: 1 },
  exit: { opacity: 0 },
  transition: { duration: 0.2 }
};
```

#### Slide Up
```typescript
const slideUp = {
  initial: { opacity: 0, y: 20 },
  animate: { opacity: 1, y: 0 },
  exit: { opacity: 0, y: -20 },
  transition: { duration: 0.3, ease: [0.4, 0, 0.2, 1] }
};
```

#### Scale
```typescript
const scale = {
  initial: { opacity: 0, scale: 0.95 },
  animate: { opacity: 1, scale: 1 },
  exit: { opacity: 0, scale: 0.95 },
  transition: { duration: 0.2 }
};
```

#### Stagger Children
```typescript
const staggerContainer = {
  animate: {
    transition: {
      staggerChildren: 0.1
    }
  }
};

const staggerItem = {
  initial: { opacity: 0, y: 10 },
  animate: { opacity: 1, y: 0 }
};
```

### Page Transitions

```typescript
// app/(dashboard)/layout.tsx
<motion.div
  initial={{ opacity: 0, x: -20 }}
  animate={{ opacity: 1, x: 0 }}
  exit={{ opacity: 0, x: 20 }}
  transition={{ duration: 0.3 }}
>
  {children}
</motion.div>
```

### Loading States

#### Skeleton
```css
.skeleton {
  background: linear-gradient(
    90deg,
    var(--neutral-200) 25%,
    var(--neutral-100) 50%,
    var(--neutral-200) 75%
  );
  background-size: 200% 100%;
  animation: skeleton-loading 1.5s ease-in-out infinite;
  border-radius: 4px;
}

@keyframes skeleton-loading {
  0% { background-position: 200% 0; }
  100% { background-position: -200% 0; }
}
```

#### Spinner
```typescript
<motion.div
  animate={{ rotate: 360 }}
  transition={{ duration: 1, repeat: Infinity, ease: "linear" }}
>
  <Loader2 className="w-6 h-6" />
</motion.div>
```

### Micro-interactions

#### Button Press
```typescript
<motion.button
  whileHover={{ scale: 1.02 }}
  whileTap={{ scale: 0.98 }}
  transition={{ duration: 0.15 }}
>
  Save Entry
</motion.button>
```

#### Entry Saved Success
```typescript
const successAnimation = {
  initial: { scale: 0, opacity: 0 },
  animate: {
    scale: [0, 1.2, 1],
    opacity: [0, 1, 1]
  },
  transition: {
    duration: 0.5,
    times: [0, 0.6, 1]
  }
};

// Show checkmark with bounce effect
```

#### AI Typing Indicator
```typescript
const typingDots = {
  animate: {
    y: [0, -10, 0],
    transition: {
      duration: 0.6,
      repeat: Infinity,
      ease: "easeInOut"
    }
  }
};

// Apply to 3 dots with stagger
```

## Effects & Special Elements

### Glassmorphism (AI Chat Interface)

```css
.glass-card {
  background: rgba(255, 255, 255, 0.7);
  backdrop-filter: blur(10px) saturate(180%);
  border: 1px solid rgba(255, 255, 255, 0.3);
  box-shadow: 0 8px 32px rgba(0, 0, 0, 0.1);
}
```

### Gradient Backgrounds

```css
/* Hero Section */
.gradient-hero {
  background: linear-gradient(
    135deg,
    var(--primary-50) 0%,
    var(--accent-50) 100%
  );
}

/* AI-generated content highlight */
.gradient-ai {
  background: linear-gradient(
    90deg,
    var(--primary-100),
    var(--accent-100)
  );
  background-clip: text;
  -webkit-background-clip: text;
  -webkit-text-fill-color: transparent;
}
```

### Shadows

```css
/* Shadow Scale */
--shadow-xs: 0 1px 2px rgba(0, 0, 0, 0.05);
--shadow-sm: 0 1px 3px rgba(0, 0, 0, 0.1);
--shadow-md: 0 4px 6px rgba(0, 0, 0, 0.1);
--shadow-lg: 0 10px 15px rgba(0, 0, 0, 0.1);
--shadow-xl: 0 20px 25px rgba(0, 0, 0, 0.1);
--shadow-2xl: 0 25px 50px rgba(0, 0, 0, 0.15);

/* Colored Shadows (for emphasis) */
--shadow-primary: 0 10px 30px rgba(14, 165, 233, 0.2);
--shadow-accent: 0 10px 30px rgba(245, 158, 11, 0.2);
```

### Focus Rings

```css
/* Accessible focus indicator */
*:focus-visible {
  outline: 2px solid var(--primary-500);
  outline-offset: 2px;
  border-radius: 4px;
}

/* Custom focus for specific elements */
.focus-ring {
  transition: box-shadow 150ms ease;
}

.focus-ring:focus {
  box-shadow: 0 0 0 3px rgba(14, 165, 233, 0.15);
}
```

## Iconography

### Icon Library: Lucide React

```typescript
import {
  Plus, Edit3, Trash2, BookOpen, MessageSquare,
  Mic, Download, Settings, User, LogOut,
  ChevronRight, Check, X, AlertCircle
} from 'lucide-react';
```

### Icon Sizes

```css
--icon-xs: 12px;
--icon-sm: 16px;
--icon-md: 20px;
--icon-lg: 24px;
--icon-xl: 32px;
```

### Icon Usage
- Always include aria-label for standalone icons
- Use consistent sizing within contexts
- Maintain 16px minimum for touch targets

## Dark Mode Implementation

### Toggle Strategy

```typescript
// Using next-themes
import { ThemeProvider } from 'next-themes';

// Automatic system preference detection
// Manual toggle available in settings
```

### Dark Mode Specific Adjustments

```css
@media (prefers-color-scheme: dark) {
  .card {
    background: var(--dark-bg-secondary);
    border-color: var(--dark-border);
    box-shadow: 0 1px 3px rgba(0, 0, 0, 0.3);
  }

  .book-content {
    color: var(--dark-text-primary);
    font-weight: 300; /* Slightly lighter in dark mode */
  }

  /* Reduce contrast for better readability */
  .input {
    background: var(--dark-bg-tertiary);
    border-color: var(--dark-border);
    color: var(--dark-text-primary);
  }
}
```

## Responsive Design

### Mobile-First Approach

```css
/* Base styles (mobile) */
.container {
  padding: 16px;
}

/* Tablet */
@media (min-width: 768px) {
  .container {
    padding: 24px;
  }
}

/* Desktop */
@media (min-width: 1024px) {
  .container {
    padding: 32px;
  }
}
```

### Component Adaptations

#### Navigation
- **Mobile**: Bottom tab bar
- **Tablet**: Collapsible sidebar
- **Desktop**: Persistent sidebar

#### Entry Editor
- **Mobile**: Full-screen focus mode
- **Desktop**: Split view with preview

#### Book View
- **Mobile**: Single column, chapter navigation drawer
- **Desktop**: Two-column layout (TOC + content)

## Accessibility

### WCAG 2.1 AA Compliance

#### Color Contrast
- Text: Minimum 4.5:1 contrast ratio
- Large text (18px+): Minimum 3:1
- UI components: Minimum 3:1

#### Keyboard Navigation
- All interactive elements keyboard accessible
- Visible focus indicators
- Logical tab order
- Skip navigation links

#### Screen Readers
```tsx
// Example: Button with proper aria labels
<button
  aria-label="Create new journal entry"
  aria-describedby="entry-help-text"
>
  <Plus className="w-5 h-5" />
  <span className="sr-only">Create Entry</span>
</button>
```

#### Motion Preferences
```css
@media (prefers-reduced-motion: reduce) {
  * {
    animation-duration: 0.01ms !important;
    animation-iteration-count: 1 !important;
    transition-duration: 0.01ms !important;
  }
}
```

## Voice & Tone (UI Copy)

### Writing Guidelines

**Encouraging & Supportive**
- ✅ "Great job! Your entry has been saved."
- ❌ "Entry saved successfully."

**Clear & Concise**
- ✅ "Record your thoughts"
- ❌ "Click here to initiate the audio recording process"

**Personal & Human**
- ✅ "Let's create your first chapter"
- ❌ "Chapter generation is now available"

### Error Messages

**Helpful & Actionable**
```
❌ "Error 500"

✅ "We couldn't save your entry. Please check your internet connection and try again."
```

### Empty States

```tsx
<EmptyState
  icon={<BookOpen />}
  title="No entries yet"
  description="Start your journey by creating your first entry. Your thoughts matter."
  action={<Button>Create Entry</Button>}
/>
```

## Component Examples

### Entry Card

```tsx
<motion.div
  className="entry-card"
  whileHover={{ y: -4 }}
  transition={{ duration: 0.2 }}
>
  <div className="flex items-start justify-between">
    <div className="flex-1">
      <div className="flex items-center gap-2 mb-2">
        <Badge variant="outline">{entry.category}</Badge>
        <span className="text-sm text-neutral-500">
          {formatDate(entry.createdAt)}
        </span>
      </div>
      <p className="text-neutral-700 line-clamp-3">
        {entry.content}
      </p>
    </div>
    <DropdownMenu>
      <DropdownMenuTrigger>
        <MoreVertical className="w-5 h-5" />
      </DropdownMenuTrigger>
    </DropdownMenu>
  </div>

  {entry.tags.length > 0 && (
    <div className="flex gap-2 mt-3">
      {entry.tags.map(tag => (
        <span key={tag} className="tag">#{tag}</span>
      ))}
    </div>
  )}
</motion.div>
```

### AI Chat Message

```tsx
<motion.div
  initial={{ opacity: 0, y: 10 }}
  animate={{ opacity: 1, y: 0 }}
  className={cn(
    "chat-message",
    message.role === "ai" && "chat-message-ai",
    message.role === "user" && "chat-message-user"
  )}
>
  <Avatar>
    {message.role === "ai" ? <Sparkles /> : <User />}
  </Avatar>
  <div className="chat-bubble">
    <p>{message.content}</p>
    {message.role === "ai" && message.suggestion && (
      <Button variant="ghost" size="sm" className="mt-2">
        {message.suggestion}
      </Button>
    )}
  </div>
</motion.div>
```

### Chapter Preview

```tsx
<div className="chapter-preview">
  <div className="chapter-header">
    <h3 className="text-2xl font-semibold mb-2">
      {chapter.title}
    </h3>
    {chapter.subtitle && (
      <p className="text-neutral-600">{chapter.subtitle}</p>
    )}
  </div>

  <div className="chapter-content book-content">
    {chapter.userEditedContent || chapter.generatedContent}
  </div>

  <div className="chapter-meta">
    <div className="flex items-center gap-4 text-sm text-neutral-500">
      <span>{chapter.wordCount} words</span>
      <span>{chapter.relatedEntryIds.length} entries</span>
      <Badge variant={chapter.status === "final" ? "success" : "secondary"}>
        {chapter.status}
      </Badge>
    </div>
  </div>
</div>
```

## Design Tokens (Tailwind Config)

```typescript
// tailwind.config.ts
import type { Config } from 'tailwindcss';

const config: Config = {
  darkMode: 'class',
  content: [
    './src/**/*.{js,ts,jsx,tsx,mdx}',
  ],
  theme: {
    extend: {
      colors: {
        primary: {
          50: '#f0f9ff',
          100: '#e0f2fe',
          200: '#bae6fd',
          300: '#7dd3fc',
          400: '#38bdf8',
          500: '#0ea5e9',
          600: '#0284c7',
          700: '#0369a1',
          800: '#075985',
          900: '#0c4a6e',
        },
        accent: {
          50: '#fef3c7',
          400: '#f59e0b',
          500: '#d97706',
          600: '#b45309',
        },
      },
      fontFamily: {
        sans: ['var(--font-sans)'],
        serif: ['var(--font-serif)'],
        mono: ['var(--font-mono)'],
      },
      animation: {
        'skeleton-loading': 'skeleton-loading 1.5s ease-in-out infinite',
        'fade-in': 'fade-in 0.3s ease-out',
        'slide-up': 'slide-up 0.3s ease-out',
      },
      keyframes: {
        'skeleton-loading': {
          '0%': { backgroundPosition: '200% 0' },
          '100%': { backgroundPosition: '-200% 0' },
        },
        'fade-in': {
          '0%': { opacity: '0' },
          '100%': { opacity: '1' },
        },
        'slide-up': {
          '0%': { opacity: '0', transform: 'translateY(10px)' },
          '100%': { opacity: '1', transform: 'translateY(0)' },
        },
      },
    },
  },
  plugins: [
    require('@tailwindcss/typography'),
    require('@tailwindcss/forms'),
  ],
};

export default config;
```

## Assets & Resources

### Required Assets

- **Logo**: SVG format, light & dark variants
- **Favicon**: 32x32, 192x192, 512x512
- **OG Image**: 1200x630 for social sharing
- **App Icons**: iOS and Android if mobile app

### Illustrations

**Style**: Minimal, line-based illustrations with primary color accents

**Use Cases**:
- Empty states
- Onboarding flow
- Error pages
- Success confirmations

**Recommended**: Use Undraw or create custom illustrations in Figma

## Design Tools & Workflow

### Design Tool: Figma

**File Structure**:
```
LifeBook-AI-Design
├── 🎨 Design System
│   ├── Colors
│   ├── Typography
│   ├── Components
│   └── Icons
├── 📱 Screens
│   ├── Landing
│   ├── Auth
│   ├── Dashboard
│   ├── Project Detail
│   └── Book View
└── 🔄 Prototypes
```

### Handoff

- Use Figma Dev Mode for component specs
- Export design tokens to Tailwind config
- Maintain component library in sync with code

---

**Version**: 1.0
**Last Updated**: 2025-10-28
**Status**: Ready for Development

## Next Steps

1. ✅ Design system documented
2. ⏳ Create Figma component library
3. ⏳ Implement base Shadcn components
4. ⏳ Set up Tailwind configuration
5. ⏳ Build and test key UI components

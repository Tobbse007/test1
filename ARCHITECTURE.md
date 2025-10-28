# System Architecture: LifeBook AI

## Übersicht

LifeBook AI ist eine moderne, Cloud-native Web-Anwendung basierend auf einer serverless Architecture mit Real-time Capabilities. Die Architektur ist darauf ausgelegt, skalierbar, wartbar und kosteneffizient zu sein.

## High-Level Architecture

```
┌─────────────────────────────────────────────────────────────────┐
│                         Client Layer                             │
│  ┌──────────────────────────────────────────────────────────┐  │
│  │  Next.js 14 (App Router) + React 18 + TypeScript        │  │
│  │  - Server Components (default)                            │  │
│  │  - Client Components (interactive UI)                     │  │
│  │  - Streaming & Suspense                                   │  │
│  └──────────────────────────────────────────────────────────┘  │
│  ┌──────────────────────────────────────────────────────────┐  │
│  │  UI Layer (Shadcn + Tailwind)                            │  │
│  │  - Radix UI Primitives                                    │  │
│  │  - Framer Motion (Animations)                            │  │
│  │  - React Hook Form (Forms)                               │  │
│  └──────────────────────────────────────────────────────────┘  │
└─────────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────────┐
│                      Authentication Layer                        │
│  ┌──────────────────────────────────────────────────────────┐  │
│  │  Clerk Authentication                                     │  │
│  │  - Social Login (Google, GitHub)                         │  │
│  │  - Email/Password                                        │  │
│  │  - JWT Token Management                                  │  │
│  │  - User Metadata                                         │  │
│  └──────────────────────────────────────────────────────────┘  │
└─────────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────────┐
│                      Backend Layer (Convex)                      │
│  ┌──────────────────────────────────────────────────────────┐  │
│  │  Convex Serverless Functions                             │  │
│  │  - Queries (Read Operations)                             │  │
│  │  - Mutations (Write Operations)                          │  │
│  │  - Actions (External API Calls)                          │  │
│  │  - Real-time Subscriptions                               │  │
│  └──────────────────────────────────────────────────────────┘  │
│  ┌──────────────────────────────────────────────────────────┐  │
│  │  Convex Database (Document Store)                        │  │
│  │  - Auto-indexed                                          │  │
│  │  - ACID Transactions                                     │  │
│  │  - Real-time Sync                                        │  │
│  └──────────────────────────────────────────────────────────┘  │
└─────────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────────┐
│                      External Services                           │
│  ┌─────────────────┐  ┌─────────────────┐  ┌────────────────┐ │
│  │  OpenAI GPT-4   │  │ OpenAI Whisper  │  │ Vercel Hosting │ │
│  │  - Text Gen     │  │ - Transcription │  │ - Edge Network │ │
│  │  - Analysis     │  │ - Multi-lang    │  │ - CDN          │ │
│  │  - Summarization│  │                 │  │ - Analytics    │ │
│  └─────────────────┘  └─────────────────┘  └────────────────┘ │
└─────────────────────────────────────────────────────────────────┘
```

## Technology Stack

### Frontend
| Technology | Version | Purpose |
|------------|---------|---------|
| Next.js | 14.x | React Framework, App Router |
| React | 18.x | UI Library |
| TypeScript | 5.x | Type Safety |
| Tailwind CSS | 3.x | Utility-First CSS |
| Shadcn/ui | Latest | Component Library |
| Framer Motion | 11.x | Animations |
| React Hook Form | 7.x | Form Management |
| Zod | 3.x | Schema Validation |

### Backend & Database
| Technology | Version | Purpose |
|------------|---------|---------|
| Convex | Latest | Backend-as-a-Service |
| Node.js | 20.x | Runtime (Convex Functions) |

### Authentication & Authorization
| Technology | Version | Purpose |
|------------|---------|---------|
| Clerk | Latest | Authentication Service |
| JWT | - | Token-based Auth |

### AI & ML
| Service | Purpose |
|---------|---------|
| OpenAI GPT-4 | Text Generation, Analysis, Summarization |
| OpenAI GPT-3.5-Turbo | Cost-effective operations |
| Whisper API | Speech-to-Text Transcription |

### Development & Deployment
| Tool | Purpose |
|------|---------|
| Vercel | Hosting & Deployment |
| Git/GitHub | Version Control |
| ESLint | Code Linting |
| Prettier | Code Formatting |
| Husky | Git Hooks |

## Data Model

### Database Schema (Convex)

```typescript
// convex/schema.ts

import { defineSchema, defineTable } from "convex/server";
import { v } from "convex/values";

export default defineSchema({
  // Users Table (synced with Clerk)
  users: defineTable({
    clerkId: v.string(),
    email: v.string(),
    name: v.optional(v.string()),
    imageUrl: v.optional(v.string()),
    createdAt: v.number(),
    lastActiveAt: v.number(),
    preferences: v.optional(v.object({
      language: v.string(), // "de" | "en"
      theme: v.string(), // "light" | "dark" | "system"
      aiVoice: v.string(), // "empathetic" | "professional" | "casual"
    })),
  })
    .index("by_clerk_id", ["clerkId"])
    .index("by_email", ["email"]),

  // Projects Table
  projects: defineTable({
    userId: v.id("users"),
    title: v.string(),
    description: v.optional(v.string()),
    goal: v.optional(v.string()), // Main goal/theme
    status: v.string(), // "active" | "archived" | "draft"
    coverImage: v.optional(v.string()),
    metadata: v.optional(v.object({
      targetWordCount: v.optional(v.number()),
      genre: v.optional(v.string()),
      startDate: v.optional(v.number()),
      targetEndDate: v.optional(v.number()),
    })),
    createdAt: v.number(),
    updatedAt: v.number(),
  })
    .index("by_user", ["userId"])
    .index("by_user_status", ["userId", "status"]),

  // Entries Table (Journal Entries)
  entries: defineTable({
    projectId: v.id("projects"),
    userId: v.id("users"),
    type: v.string(), // "text" | "audio" | "ai_chat"
    content: v.string(), // Main text content
    transcription: v.optional(v.string()), // For audio entries
    audioUrl: v.optional(v.string()), // Stored audio file
    category: v.string(), // "goal" | "progress" | "reflection" | "challenge"
    tags: v.array(v.string()),
    sentiment: v.optional(v.object({
      score: v.number(), // -1 to 1
      label: v.string(), // "positive" | "neutral" | "negative"
    })),
    wordCount: v.number(),
    metadata: v.optional(v.object({
      location: v.optional(v.string()),
      mood: v.optional(v.string()),
      energy: v.optional(v.number()), // 1-10
    })),
    createdAt: v.number(),
    updatedAt: v.number(),
  })
    .index("by_project", ["projectId"])
    .index("by_user", ["userId"])
    .index("by_project_created", ["projectId", "createdAt"])
    .index("by_category", ["projectId", "category"]),

  // Chapters Table (AI-Generated Book Structure)
  chapters: defineTable({
    projectId: v.id("projects"),
    title: v.string(),
    subtitle: v.optional(v.string()),
    order: v.number(), // For sorting
    generatedContent: v.string(), // AI-generated chapter text
    userEditedContent: v.optional(v.string()), // User-modified version
    summary: v.optional(v.string()),
    relatedEntryIds: v.array(v.id("entries")),
    themes: v.array(v.string()), // Identified themes
    wordCount: v.number(),
    status: v.string(), // "draft" | "ai_generated" | "user_edited" | "final"
    metadata: v.optional(v.object({
      aiModel: v.optional(v.string()),
      generatedAt: v.optional(v.number()),
      confidence: v.optional(v.number()), // AI confidence score
    })),
    createdAt: v.number(),
    updatedAt: v.number(),
  })
    .index("by_project", ["projectId"])
    .index("by_project_order", ["projectId", "order"]),

  // AI Interactions Table (Chat History)
  aiInteractions: defineTable({
    projectId: v.id("projects"),
    userId: v.id("users"),
    entryId: v.optional(v.id("entries")),
    type: v.string(), // "chat" | "suggestion" | "question" | "analysis"
    userMessage: v.string(),
    aiResponse: v.string(),
    context: v.optional(v.object({
      relatedChapters: v.optional(v.array(v.id("chapters"))),
      relatedEntries: v.optional(v.array(v.id("entries"))),
    })),
    metadata: v.optional(v.object({
      model: v.string(),
      tokensUsed: v.number(),
      responseTime: v.number(), // milliseconds
    })),
    createdAt: v.number(),
  })
    .index("by_project", ["projectId"])
    .index("by_user", ["userId"])
    .index("by_entry", ["entryId"]),

  // Exports Table (Generated Books/PDFs)
  exports: defineTable({
    projectId: v.id("projects"),
    userId: v.id("users"),
    format: v.string(), // "pdf" | "docx" | "txt" | "markdown"
    fileUrl: v.string(), // Storage URL
    fileSize: v.number(), // bytes
    status: v.string(), // "processing" | "completed" | "failed"
    metadata: v.optional(v.object({
      pageCount: v.optional(v.number()),
      includeChapters: v.optional(v.array(v.id("chapters"))),
      settings: v.optional(v.object({
        fontSize: v.optional(v.number()),
        font: v.optional(v.string()),
        includeEntries: v.optional(v.boolean()),
      })),
    })),
    createdAt: v.number(),
  })
    .index("by_project", ["projectId"])
    .index("by_user", ["userId"]),

  // Analytics Table (Usage Tracking)
  analytics: defineTable({
    userId: v.id("users"),
    projectId: v.optional(v.id("projects")),
    eventType: v.string(), // "entry_created" | "chapter_generated" | "export" | "login"
    eventData: v.optional(v.any()),
    sessionId: v.string(),
    timestamp: v.number(),
  })
    .index("by_user", ["userId"])
    .index("by_event", ["eventType"])
    .index("by_timestamp", ["timestamp"]),
});
```

## API Structure

### Convex Functions Organization

```
convex/
├── schema.ts                 # Database schema
├── auth.config.ts           # Clerk auth configuration
├── users/
│   ├── mutations.ts         # User CRUD operations
│   └── queries.ts           # User queries
├── projects/
│   ├── mutations.ts         # Create, update, delete projects
│   ├── queries.ts           # Get projects, stats
│   └── actions.ts           # AI-related project actions
├── entries/
│   ├── mutations.ts         # Create, update entries
│   ├── queries.ts           # Get entries by project
│   └── actions.ts           # Transcription, AI analysis
├── chapters/
│   ├── mutations.ts         # Update chapter content
│   ├── queries.ts           # Get chapters by project
│   └── actions.ts           # Generate chapters with AI
├── ai/
│   ├── chat.ts              # AI chat interactions
│   ├── analysis.ts          # Content analysis
│   ├── generation.ts        # Text generation
│   └── transcription.ts     # Speech-to-text
└── exports/
    ├── mutations.ts         # Create export records
    └── actions.ts           # Generate PDF/exports
```

### Example API Functions

```typescript
// convex/entries/mutations.ts
import { v } from "convex/values";
import { mutation } from "../_generated/server";

export const create = mutation({
  args: {
    projectId: v.id("projects"),
    type: v.string(),
    content: v.string(),
    category: v.string(),
    tags: v.array(v.string()),
  },
  handler: async (ctx, args) => {
    const identity = await ctx.auth.getUserIdentity();
    if (!identity) throw new Error("Not authenticated");

    const user = await ctx.db
      .query("users")
      .withIndex("by_clerk_id", (q) => q.eq("clerkId", identity.subject))
      .first();

    if (!user) throw new Error("User not found");

    const entryId = await ctx.db.insert("entries", {
      ...args,
      userId: user._id,
      wordCount: args.content.split(/\s+/).length,
      createdAt: Date.now(),
      updatedAt: Date.now(),
    });

    return entryId;
  },
});

// convex/ai/actions.ts
import { action } from "../_generated/server";
import { v } from "convex/values";
import OpenAI from "openai";

const openai = new OpenAI({ apiKey: process.env.OPENAI_API_KEY });

export const analyzeEntry = action({
  args: {
    entryId: v.id("entries"),
  },
  handler: async (ctx, args) => {
    const entry = await ctx.runQuery(/* get entry */);

    const analysis = await openai.chat.completions.create({
      model: "gpt-4",
      messages: [
        {
          role: "system",
          content: "Analyze this journal entry for themes, sentiment, and key insights.",
        },
        {
          role: "user",
          content: entry.content,
        },
      ],
    });

    // Process and return analysis
    return analysis;
  },
});
```

## Frontend Architecture

### Folder Structure

```
src/
├── app/                      # Next.js App Router
│   ├── (auth)/              # Auth-related pages (grouped route)
│   │   ├── sign-in/
│   │   └── sign-up/
│   ├── (dashboard)/         # Protected dashboard routes
│   │   ├── layout.tsx       # Shared dashboard layout
│   │   ├── projects/
│   │   │   ├── page.tsx     # Projects overview
│   │   │   └── [id]/
│   │   │       ├── page.tsx           # Project detail
│   │   │       ├── entries/           # Entries view
│   │   │       ├── book/              # Book view
│   │   │       └── chat/              # AI chat
│   │   └── settings/
│   ├── api/                 # API routes (if needed)
│   ├── layout.tsx           # Root layout
│   └── page.tsx             # Landing page
├── components/
│   ├── ui/                  # Shadcn components
│   │   ├── button.tsx
│   │   ├── dialog.tsx
│   │   └── ...
│   ├── layouts/
│   │   ├── dashboard-layout.tsx
│   │   └── sidebar.tsx
│   ├── projects/
│   │   ├── project-card.tsx
│   │   ├── create-project-dialog.tsx
│   │   └── project-settings.tsx
│   ├── entries/
│   │   ├── entry-editor.tsx
│   │   ├── entry-list.tsx
│   │   └── audio-recorder.tsx
│   ├── book/
│   │   ├── chapter-view.tsx
│   │   ├── chapter-editor.tsx
│   │   └── table-of-contents.tsx
│   └── ai/
│       ├── chat-interface.tsx
│       ├── ai-suggestion.tsx
│       └── analysis-display.tsx
├── lib/
│   ├── convex/              # Convex client setup
│   ├── utils.ts             # Utility functions
│   ├── hooks/               # Custom React hooks
│   │   ├── use-project.ts
│   │   ├── use-entries.ts
│   │   └── use-ai-chat.ts
│   └── types/               # TypeScript types
├── styles/
│   └── globals.css          # Global styles
└── public/
    ├── fonts/
    └── images/
```

### State Management

- **Server State**: Convex Real-time Queries
- **Client State**: React hooks (useState, useReducer)
- **Form State**: React Hook Form
- **URL State**: Next.js searchParams

```typescript
// Example: Using Convex for real-time data
import { useQuery } from "convex/react";
import { api } from "@/convex/_generated/api";

export function ProjectEntries({ projectId }) {
  const entries = useQuery(api.entries.queries.byProject, { projectId });

  if (entries === undefined) return <Loading />;

  return <EntriesList entries={entries} />;
}
```

## Authentication Flow

```mermaid
sequenceDiagram
    participant User
    participant NextJS
    participant Clerk
    participant Convex

    User->>NextJS: Access protected route
    NextJS->>Clerk: Check auth status

    alt Not authenticated
        Clerk-->>NextJS: Redirect to sign-in
        NextJS-->>User: Show sign-in page
        User->>Clerk: Sign in
        Clerk->>Clerk: Validate credentials
        Clerk-->>NextJS: JWT Token
    else Authenticated
        Clerk-->>NextJS: Valid session
    end

    NextJS->>Convex: Request with JWT
    Convex->>Clerk: Validate JWT
    Clerk-->>Convex: User identity
    Convex->>Convex: Check user in DB

    alt User not in DB
        Convex->>Convex: Create user record
    end

    Convex-->>NextJS: Protected data
    NextJS-->>User: Render page
```

## AI Processing Flow

```mermaid
graph TD
    A[User creates entry] --> B[Store in Convex DB]
    B --> C[Trigger AI analysis action]
    C --> D[OpenAI API Call]
    D --> E{Analysis Type}

    E -->|Sentiment| F[Update entry.sentiment]
    E -->|Themes| G[Extract themes/tags]
    E -->|Structure| H[Update/Create chapters]

    F --> I[Update database]
    G --> I
    H --> I

    I --> J[Real-time UI update]

    K[User requests book generation] --> L[Gather all entries]
    L --> M[GPT-4: Generate chapters]
    M --> N[Store chapter content]
    N --> O[User reviews/edits]
```

## Security Architecture

### Authentication & Authorization

```typescript
// Convex auth middleware
export const requireAuth = async (ctx: QueryCtx | MutationCtx) => {
  const identity = await ctx.auth.getUserIdentity();
  if (!identity) throw new Error("Unauthenticated");

  const user = await ctx.db
    .query("users")
    .withIndex("by_clerk_id", (q) => q.eq("clerkId", identity.subject))
    .first();

  if (!user) throw new Error("User not found");

  return user;
};

// Usage in mutations
export const updateProject = mutation({
  handler: async (ctx, args) => {
    const user = await requireAuth(ctx);

    // Verify ownership
    const project = await ctx.db.get(args.projectId);
    if (project.userId !== user._id) {
      throw new Error("Unauthorized");
    }

    // Proceed with update
  },
});
```

### Data Privacy

- User data isolated by userId
- All queries filtered by user context
- Clerk handles PII (Personal Identifiable Information)
- Audio files stored securely (Convex file storage)
- API keys stored in environment variables
- No client-side exposure of sensitive data

### Rate Limiting

```typescript
// Implement rate limiting for expensive operations
import { RateLimiter } from "limiter";

const aiRateLimiter = new RateLimiter({
  tokensPerInterval: 10,
  interval: "minute",
});

export const generateChapter = action({
  handler: async (ctx, args) => {
    await aiRateLimiter.removeTokens(1);
    // Proceed with AI generation
  },
});
```

## Performance Optimization

### Frontend Optimization

1. **Code Splitting**
   - Lazy load heavy components
   - Dynamic imports for routes
   - Suspense boundaries

2. **Image Optimization**
   - Next.js Image component
   - WebP format with fallbacks
   - Lazy loading

3. **Caching Strategy**
   - Convex optimistic updates
   - React Query for client cache
   - Service Worker (future)

### Backend Optimization

1. **Database Indexing**
   - Index frequently queried fields
   - Compound indexes for complex queries

2. **AI Cost Optimization**
   - Use GPT-3.5-turbo for simple tasks
   - Cache AI responses when possible
   - Batch operations

3. **Real-time Updates**
   - Convex subscriptions (efficient)
   - Only subscribe to needed data

## Deployment Architecture

```
┌─────────────────────────────────────────────┐
│              Vercel Edge Network             │
│  ┌─────────────────────────────────────┐   │
│  │  Next.js App (Server Components)    │   │
│  │  - Static pages cached globally     │   │
│  │  - Dynamic pages rendered on-demand │   │
│  └─────────────────────────────────────┘   │
└─────────────────────────────────────────────┘
                      │
                      ▼
┌─────────────────────────────────────────────┐
│           Convex Cloud (Backend)             │
│  - Database hosted                           │
│  - Serverless functions                      │
│  - File storage                              │
│  - Real-time sync                            │
└─────────────────────────────────────────────┘
                      │
                      ▼
┌─────────────────────────────────────────────┐
│          External Services (Global)          │
│  - OpenAI API (Multi-region)                │
│  - Clerk Auth (Global CDN)                  │
└─────────────────────────────────────────────┘
```

### Environment Configuration

```bash
# .env.local (Development)
NEXT_PUBLIC_CONVEX_URL=https://your-deployment.convex.cloud
NEXT_PUBLIC_CLERK_PUBLISHABLE_KEY=pk_test_...
CLERK_SECRET_KEY=sk_test_...

# Convex environment variables (Production)
OPENAI_API_KEY=sk-...
CLERK_WEBHOOK_SECRET=whsec_...
```

## Monitoring & Analytics

### Application Monitoring
- Vercel Analytics (Performance)
- Sentry (Error Tracking)
- Convex Dashboard (Database metrics)

### Business Analytics
- Custom analytics table in Convex
- Track:
  - User engagement (entries/week)
  - AI usage (API calls, costs)
  - Export frequency
  - Retention metrics

## Scalability Considerations

### Current Limits (MVP)
- Max 1000 concurrent users
- Max 10,000 entries per project
- Max 100MB per audio file

### Future Scaling Strategies
1. **Database**: Convex scales automatically
2. **File Storage**: Move to S3 for large files
3. **AI Processing**: Queue system for batch operations
4. **CDN**: Already handled by Vercel
5. **Caching**: Redis for frequently accessed data

## Backup & Disaster Recovery

- Convex provides automatic backups
- Point-in-time recovery available
- Export user data regularly (GDPR compliance)
- Version control for code (GitHub)

## Testing Strategy

### Unit Tests
- Component testing (Vitest + React Testing Library)
- Utility function tests

### Integration Tests
- Convex function tests
- API endpoint tests

### E2E Tests
- Critical user flows (Playwright)
- Auth flow
- Entry creation → Book generation → Export

### Performance Tests
- Lighthouse CI
- Load testing (Artillery)

## Migration Path (Future)

### Mobile App Integration
```
Current: Next.js Web App
   ↓
Future:
   - Keep Next.js for Web
   - Add React Native for iOS/Android
   - Shared Convex backend
   - Shared business logic
```

### Multi-language Support
- i18n setup with next-intl
- Language-specific AI prompts
- RTL support for Arabic, Hebrew

## Documentation Requirements

- API documentation (auto-generated from Convex)
- Component Storybook
- Architecture decision records (ADRs)
- Deployment runbook
- User documentation

---

## Key Decisions & Rationale

### Why Convex?
- Real-time updates out of the box
- TypeScript-first
- No separate API layer needed
- Built-in authentication integration
- Excellent DX

### Why Shadcn over Material-UI?
- Lighter bundle size
- Full control over components
- Better accessibility (Radix UI)
- Tailwind integration
- Modern aesthetic

### Why Next.js App Router?
- Server Components for better performance
- Streaming and Suspense
- Modern React patterns
- Better SEO
- Simplified data fetching

### Why OpenAI over open-source LLMs?
- Best quality for MVP
- Reliable API
- Whisper for transcription
- Can switch to cheaper alternatives later
- Good documentation

---

**Version**: 1.0
**Last Updated**: 2025-10-28
**Status**: Draft for Review

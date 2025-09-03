# Tech Stack

This document outlines the selected technology stack for the GramAI project - a Grammarly clone with AI-enhanced writing assistance, including best practices, limitations, and conventions.

---

## Frontend Framework
### Next.js 14+ (App Router)

**Benefits:**
- React-based with server-side rendering
- Built-in API routes for backend functionality
- Excellent performance optimization
- Perfect integration with Vercel AI SDK
- Great for SEO and initial load times

**Best Practices:**
- Use `app/` directory structure for all new routes
- Implement Server Components by default, Client Components only when needed
- Use `loading.tsx`, `error.tsx`, and `not-found.tsx` for proper UX
- Leverage `generateMetadata()` for dynamic SEO
- Use `revalidatePath()` and `revalidateTag()` for cache invalidation
- Implement proper error boundaries with `error.tsx`

**Conventions:**
- File-based routing: `app/dashboard/page.tsx`
- Server Actions in separate files: `lib/actions.ts`
- API routes: `app/api/route.ts` (not `pages/api`)
- Middleware: `middleware.ts` in root directory
- Use `use client` directive sparingly and at component boundaries

**Limitations & Pitfalls:**
- App Router is still evolving - some features may change
- Server Components can't use browser APIs or event handlers
- Hydration mismatches between server and client rendering
- Complex state management across Server/Client boundary
- Route handlers don't support all HTTP methods in some scenarios

**Performance Considerations:**
- Use `next/image` for automatic image optimization
- Implement `loading.tsx` for instant loading states
- Use Suspense boundaries for streaming content
- Avoid large client-side bundles with Server Components

---

## UI Component Library
### Shadcn/ui + Radix UI

**Benefits:**
- Headless, accessible components
- Highly customizable with Tailwind CSS
- Copy-paste components (no dependency bloat)
- Perfect for clean, professional interfaces
- Excellent accessibility out of the box

**Best Practices:**
- Copy components into `components/ui/` directory
- Customize via `components.json` configuration
- Use compound components for complex UI patterns
- Implement proper ARIA attributes and keyboard navigation
- Create variants using `class-variance-authority`

**Conventions:**
- Component naming: `Button`, `Dialog`, `DropdownMenu`
- Use `cn()` utility for conditional classes
- Props interface: `ButtonProps extends React.ButtonHTMLAttributes`
- Forward refs for all interactive components
- Use `asChild` prop for composition patterns

**Limitations & Pitfalls:**
- Manual updates required for component changes
- No built-in theming system (relies on CSS variables)
- Some components require additional setup (icons, animations)
- Potential conflicts with existing CSS frameworks
- Bundle size can grow with unused component code

**Customization Guidelines:**
- Modify CSS variables in `globals.css` for theming
- Use Tailwind config for consistent design tokens
- Create component variants in separate files
- Document custom modifications for team consistency

---

## Styling
### Tailwind CSS

**Benefits:**
- Utility-first CSS framework
- Excellent for responsive design
- Great developer experience
- Perfect match with Shadcn/ui
- Consistent design system

**Best Practices:**
- Use `@apply` sparingly - prefer utilities in templates
- Create custom utilities in `tailwind.config.js`
- Use design tokens for consistent spacing/colors
- Implement responsive design with mobile-first approach
- Use `group` and `peer` for complex interactions

**Conventions:**
- Class order: layout → spacing → colors → typography → effects
- Use semantic color names: `primary`, `secondary`, `muted`
- Responsive prefixes: `sm:`, `md:`, `lg:`, `xl:`, `2xl:`
- State prefixes: `hover:`, `focus:`, `active:`, `disabled:`
- Dark mode: `dark:` prefix for dark theme variants

**Limitations & Pitfalls:**
- Large HTML class lists can reduce readability
- Purging can remove needed classes if not configured properly
- Specificity issues with component libraries
- Performance impact with unused CSS (mitigated by JIT)
- Learning curve for developers used to traditional CSS

**Configuration for GramAI:**
```javascript
// tailwind.config.js
module.exports = {
  content: ['./app/**/*.{js,ts,jsx,tsx}'],
  theme: {
    extend: {
      colors: {
        primary: 'hsl(var(--primary))',
        secondary: 'hsl(var(--secondary))',
        muted: 'hsl(var(--muted))',
      },
      fontFamily: {
        sans: ['Inter', 'sans-serif'],
        mono: ['JetBrains Mono', 'monospace'],
      },
    },
  },
}
```

---

## Database & ORM
### Supabase

**Benefits:**
- PostgreSQL-based backend-as-a-service
- Built-in real-time capabilities
- Type-safe client libraries
- Excellent for document management
- Built-in row-level security (RLS)

**Best Practices:**
- Enable Row Level Security (RLS) on all tables
- Use TypeScript types generated from database schema
- Implement proper indexes for query performance
- Use transactions for complex operations
- Store large text content in separate tables for performance

**Conventions:**
- Table naming: `documents`, `users`, `folders` (plural, lowercase)
- Column naming: `snake_case` (e.g., `created_at`, `user_id`)
- Primary keys: `id` (UUID type recommended)
- Foreign keys: `table_name_id` (e.g., `user_id`, `folder_id`)
- Timestamps: `created_at`, `updated_at` (with triggers)

**Database Schema for GramAI:**
```sql
-- Users table (managed by Supabase Auth)
-- Documents table
CREATE TABLE documents (
  id UUID DEFAULT gen_random_uuid() PRIMARY KEY,
  title TEXT NOT NULL,
  content TEXT,
  user_id UUID REFERENCES auth.users(id) ON DELETE CASCADE,
  folder_id UUID REFERENCES folders(id) ON DELETE SET NULL,
  created_at TIMESTAMP WITH TIME ZONE DEFAULT NOW(),
  updated_at TIMESTAMP WITH TIME ZONE DEFAULT NOW()
);

-- Folders table
CREATE TABLE folders (
  id UUID DEFAULT gen_random_uuid() PRIMARY KEY,
  name TEXT NOT NULL,
  user_id UUID REFERENCES auth.users(id) ON DELETE CASCADE,
  parent_id UUID REFERENCES folders(id) ON DELETE CASCADE,
  created_at TIMESTAMP WITH TIME ZONE DEFAULT NOW()
);
```

**Limitations & Pitfalls:**
- 500MB database limit on free tier
- Real-time subscriptions count toward limits
- Complex queries may require custom functions
- Backup/restore requires paid plan
- Regional limitations for data compliance

**Performance Optimization:**
- Use `select()` to limit returned columns
- Implement pagination with `range()`
- Use indexes on frequently queried columns
- Consider materialized views for complex queries
- Monitor query performance with `explain`

---

## Authentication
### Supabase Auth

**Benefits:**
- Complete authentication solution
- Email/password authentication
- Built-in user management
- Session management included
- Integrates seamlessly with Supabase database

**Best Practices:**
- Implement proper session management with middleware
- Use server-side session validation for protected routes
- Handle authentication state properly in components
- Implement proper logout functionality
- Use RLS policies for data security

**Conventions:**
- Auth context: `AuthProvider` wrapping app
- Session checking: Server Components for initial state
- Client-side auth: `useAuth()` hook for reactive updates
- Route protection: Middleware for auth checks
- Error handling: Proper error states for auth failures

**Security Considerations:**
- Enable email confirmation for new accounts
- Implement rate limiting for auth endpoints
- Use HTTPS only for production
- Store JWT secrets securely
- Implement proper CSRF protection

**Implementation Pattern:**
```typescript
// middleware.ts
import { createMiddlewareClient } from '@supabase/auth-helpers-nextjs'
import { NextResponse } from 'next/server'

export async function middleware(req) {
  const res = NextResponse.next()
  const supabase = createMiddlewareClient({ req, res })
  const { data: { session } } = await supabase.auth.getSession()
  
  if (!session && req.nextUrl.pathname.startsWith('/dashboard')) {
    return NextResponse.redirect(new URL('/auth/signin', req.url))
  }
  
  return res
}
```

**Limitations & Pitfalls:**
- Limited customization of auth UI
- Email provider configuration required for production
- Session management complexity with SSR
- Rate limiting on auth endpoints
- Limited social provider options on free tier

---

## File Storage & Processing
### Supabase Storage (Primary) + Uploadthing (Fallback)

**Supabase Storage Best Practices:**
- Organize files in logical bucket structure
- Implement proper file type validation
- Use RLS policies for file access control
- Generate signed URLs for secure file access
- Implement file size limits and validation

**Conventions:**
- Bucket naming: `documents`, `avatars`, `exports`
- File paths: `user_id/document_id/filename.ext`
- File naming: Include timestamps to avoid conflicts
- Metadata: Store file info in database tables
- Access control: RLS policies matching data permissions

**Uploadthing Fallback:**
- Use for complex file processing needs
- Better integration with Next.js App Router
- Built-in file type validation
- Automatic file optimization
- Simpler upload UI components

**Limitations & Pitfalls:**
- Supabase: 1GB storage limit on free tier
- File size limits (50MB per file on free tier)
- No automatic file processing/optimization
- Limited CDN capabilities compared to dedicated services
- Uploadthing: Requires separate service management

**File Processing Strategy:**
```typescript
// Document upload flow
1. Client uploads .docx to Supabase Storage
2. Generate signed URL for processing
3. Use Mammoth.js to convert to HTML
4. Store processed content in database
5. Keep original file for export purposes
```

---

## Real-time Grammar & Spell Checking
### LanguageTool API

**Benefits:**
- Open-source grammar checker
- Multiple language support
- Comprehensive rule engine
- RESTful API integration
- Excellent accuracy for academic writing

**Best Practices:**
- Implement debouncing for API calls (300-500ms)
- Cache results to reduce API usage
- Handle API rate limits gracefully
- Provide offline fallback for basic checks
- Use batch processing for large documents

**API Integration Pattern:**
```typescript
// Debounced grammar checking
const checkGrammar = useMemo(
  () => debounce(async (text: string) => {
    const response = await fetch('/api/grammar-check', {
      method: 'POST',
      body: JSON.stringify({ text }),
    })
    return response.json()
  }, 300),
  []
)
```

**Conventions:**
- Error types: `spelling`, `grammar`, `style`
- Suggestion format: `{ original, suggestions, explanation }`
- Highlight colors: Red (spelling), Blue (grammar), Yellow (style)
- User actions: `accept`, `reject`, `ignore`
- Cache keys: Hash of text content for efficient lookups

**Limitations & Pitfalls:**
- API rate limits (requests per minute/day)
- Latency for real-time checking
- Cost scaling with usage
- Limited context understanding vs. AI models
- May flag technical/domain-specific terms incorrectly

**Performance Optimization:**
- Process only changed text segments
- Implement intelligent caching strategy
- Use Web Workers for processing
- Batch multiple small changes
- Provide instant feedback with local checks first

---

## AI Integration
### Vercel AI SDK

**Benefits:**
- Excellent React integration
- Multiple LLM provider support (OpenAI, Anthropic, etc.)
- Streaming responses for real-time suggestions
- Built-in UI components for chat interfaces
- Perfect for Phase 2 AI enhancements

**Best Practices:**
- Use streaming for better user experience
- Implement proper error handling and fallbacks
- Cache AI responses when appropriate
- Use Edge Runtime for better performance
- Implement rate limiting and usage tracking

**Conventions:**
- Hook naming: `useChat`, `useCompletion`, `useAssistant`
- API routes: `app/api/ai/route.ts`
- Streaming: Always use streaming for long responses
- Error handling: Graceful degradation to basic features
- Context management: Maintain conversation context efficiently

**Implementation Patterns:**
```typescript
// AI-powered writing suggestions
import { useCompletion } from 'ai/react'

export function WritingSuggestions({ content }: { content: string }) {
  const { completion, complete, isLoading } = useCompletion({
    api: '/api/ai/suggestions',
  })
  
  const getSuggestions = useCallback(async () => {
    await complete(content)
  }, [content, complete])
  
  return (
    <div>
      {isLoading ? <Spinner /> : <Suggestions data={completion} />}
    </div>
  )
}
```

**Limitations & Pitfalls:**
- API costs can scale quickly with usage
- Rate limits from LLM providers
- Response quality varies by provider/model
- Context window limitations for long documents
- Potential for inappropriate or biased responses

**Cost Management:**
- Implement user usage limits
- Use cheaper models for simple tasks
- Cache common responses
- Optimize prompts for efficiency
- Monitor usage with analytics

---

## Document Processing
### Mammoth.js

**Benefits:**
- .docx import and processing
- Client-side document conversion
- Preserves document formatting
- No server dependencies
- Converts to HTML for editor integration

**Best Practices:**
- Validate file types before processing
- Handle conversion errors gracefully
- Preserve formatting where possible
- Clean up generated HTML for security
- Provide progress feedback for large files

**Conventions:**
- File processing: Client-side only
- Output format: Clean HTML for TipTap editor
- Error handling: User-friendly error messages
- Progress indicators: For files > 1MB
- Fallback: Plain text extraction if formatting fails

**Processing Pipeline:**
```typescript
// Document import flow
1. File upload validation (.docx only)
2. Mammoth.js conversion to HTML
3. HTML sanitization and cleaning
4. TipTap editor content insertion
5. Auto-save to database
```

**Limitations & Pitfalls:**
- Limited to .docx format (not .doc)
- Complex formatting may not convert perfectly
- Large files can cause browser performance issues
- No support for embedded objects/images
- Client-side processing limits file size

**Error Handling Strategy:**
- File type validation before processing
- Size limits (recommend < 10MB)
- Graceful degradation to plain text
- Clear error messages for users
- Retry mechanisms for temporary failures

---

## State Management
### Redux Toolkit

**Benefits:**
- Predictable state management
- Excellent developer tools
- Great for complex document editor state
- Time-travel debugging capabilities
- Mature ecosystem

**Best Practices:**
- Use RTK Query for server state management
- Keep editor state separate from app state
- Implement optimistic updates for better UX
- Use normalized state structure for documents
- Implement proper action naming conventions

**Conventions:**
- Slice naming: `documentsSlice`, `editorSlice`, `authSlice`
- Action naming: `addDocument`, `updateContent`, `selectDocument`
- State structure: Normalized with entities and IDs
- Async actions: Use `createAsyncThunk`
- Selectors: Memoized with `createSelector`

**State Structure for GramAI:**
```typescript
interface RootState {
  auth: AuthState
  documents: {
    entities: Record<string, Document>
    ids: string[]
    selectedId: string | null
    loading: boolean
  }
  editor: {
    content: string
    suggestions: Suggestion[]
    mode: 'general' | 'creative' | 'scholar' | 'professional'
    isAutoSaving: boolean
  }
  ui: {
    sidebarOpen: boolean
    theme: 'light' | 'dark'
  }
}
```

**Limitations & Pitfalls:**
- Boilerplate overhead for simple state
- Learning curve for new developers
- Performance issues with large state trees
- Potential for over-engineering simple features
- Complex async flow management

**Performance Optimization:**
- Use `createEntityAdapter` for normalized data
- Implement proper memoization with selectors
- Avoid deep nesting in state structure
- Use `RTK Query` for server state caching
- Implement state persistence selectively

---

## Text Editor Core
### TipTap (ProseMirror)

**Benefits:**
- Rich text editing framework
- Extensible plugin system
- Real-time collaboration ready
- Professional-grade editor
- Excellent React integration

**Best Practices:**
- Use extensions for all functionality
- Implement proper schema validation
- Handle editor state changes efficiently
- Use transactions for complex operations
- Implement proper undo/redo functionality

**Conventions:**
- Editor setup: Single editor instance per document
- Extensions: Import only needed functionality
- Content format: JSON for storage, HTML for export
- Commands: Use editor.commands for all operations
- Events: Handle via editor.on() methods

**Essential Extensions for GramAI:**
```typescript
import { Editor } from '@tiptap/react'
import StarterKit from '@tiptap/starter-kit'
import Placeholder from '@tiptap/extension-placeholder'
import CharacterCount from '@tiptap/extension-character-count'
import Highlight from '@tiptap/extension-highlight'

const editor = new Editor({
  extensions: [
    StarterKit,
    Placeholder.configure({
      placeholder: 'Start writing your document...',
    }),
    CharacterCount,
    Highlight.configure({
      multicolor: true, // For different suggestion types
    }),
  ],
})
```

**Limitations & Pitfalls:**
- Steep learning curve for ProseMirror concepts
- Complex schema management
- Performance issues with very large documents
- Mobile editing challenges
- Plugin compatibility issues

**Performance Considerations:**
- Implement virtual scrolling for long documents
- Debounce content change handlers
- Use editor.isDestroyed checks
- Optimize re-renders with React.memo
- Handle large paste operations carefully

---

## Deployment & Hosting
### Vercel

**Benefits:**
- Perfect Next.js integration
- Edge functions support
- Built-in CI/CD pipeline
- Excellent developer experience
- Global CDN distribution

**Best Practices:**
- Use environment variables for all secrets
- Implement proper build optimizations
- Configure edge functions for better performance
- Set up proper domain and SSL configuration
- Monitor build times and bundle sizes

**Conventions:**
- Environment files: `.env.local`, `.env.production`
- Build commands: Default Next.js build process
- Deployment: Automatic on git push to main
- Preview deployments: For all pull requests
- Analytics: Enable Vercel Analytics and Web Vitals

**Configuration:**
```json
// vercel.json
{
  "functions": {
    "app/api/**/*.ts": {
      "maxDuration": 30
    }
  },
  "env": {
    "SUPABASE_URL": "@supabase-url",
    "SUPABASE_ANON_KEY": "@supabase-anon-key"
  }
}
```

**Limitations & Pitfalls:**
- Function timeout limits (10s hobby, 60s pro)
- Build time limits
- Bandwidth limits on free tier
- Edge function size limitations
- Cold start latency for infrequent functions

**Performance Optimization:**
- Use Edge Runtime where possible
- Optimize images with next/image
- Implement proper caching strategies
- Monitor Core Web Vitals
- Use Vercel Analytics for insights

---

## Monitoring & Analytics
### Vercel Analytics

**Benefits:**
- Performance monitoring
- User analytics
- Built-in Next.js integration
- Privacy-focused analytics
- Real-time insights

**Implementation:**
```typescript
// app/layout.tsx
import { Analytics } from '@vercel/analytics/react'

export default function RootLayout({ children }) {
  return (
    <html>
      <body>
        {children}
        <Analytics />
      </body>
    </html>
  )
}
```

**Key Metrics to Track:**
- Core Web Vitals (LCP, FID, CLS)
- User engagement (session duration, page views)
- Feature usage (AI suggestions accepted/rejected)
- Document creation and editing patterns
- Error rates and performance issues

**Limitations & Pitfalls:**
- Limited customization compared to Google Analytics
- Data retention limits
- No funnel analysis on free tier
- Limited segmentation capabilities
- GDPR compliance considerations

---

## Development Tools

### Package Manager: pnpm
**Best Practices:**
- Use `.npmrc` for consistent configuration
- Lock dependencies with `pnpm-lock.yaml`
- Use workspaces for monorepo structure if needed
- Regular dependency audits with `pnpm audit`

**Conventions:**
- Scripts in `package.json`: `dev`, `build`, `start`, `lint`, `test`
- Use exact versions for critical dependencies
- Group dependencies logically (dev, peer, optional)

### Type Safety: TypeScript
**Best Practices:**
- Enable strict mode in `tsconfig.json`
- Use proper type definitions for all external libraries
- Implement proper error handling with typed errors
- Use utility types for better code reuse

**Configuration for GramAI:**
```json
// tsconfig.json
{
  "compilerOptions": {
    "strict": true,
    "noUncheckedIndexedAccess": true,
    "exactOptionalPropertyTypes": true,
    "noImplicitReturns": true,
    "noFallthroughCasesInSwitch": true
  }
}
```

**Common Pitfalls:**
- Overusing `any` type
- Not defining proper interfaces for API responses
- Missing null checks with strict mode
- Complex generic types that reduce readability

### Code Quality Tools

**ESLint Configuration:**
- Use `@next/eslint-config-next` as base
- Add TypeScript-specific rules
- Configure import ordering and unused imports
- Implement accessibility linting with `eslint-plugin-jsx-a11y`

**Prettier Setup:**
- Consistent formatting across team
- Integration with ESLint via `eslint-config-prettier`
- Pre-commit hooks for automatic formatting

**Husky Git Hooks:**
```json
// .husky/pre-commit
#!/bin/sh
npx lint-staged
npx tsc --noEmit
```

### Testing Strategy (Future Implementation)

**Vitest for Unit Testing:**
- Fast test execution with native ES modules
- TypeScript support out of the box
- Mock Supabase client for database operations
- Test Redux slices and selectors

**Playwright for E2E Testing:**
- Cross-browser testing capabilities
- Real user interaction simulation
- Visual regression testing
- CI/CD integration with Vercel

---

## Architecture Patterns & Best Practices

### Project Structure
```
app/
├── (auth)/              # Auth route group
├── dashboard/           # Main app routes
├── api/                 # API routes
├── globals.css          # Global styles
└── layout.tsx           # Root layout

components/
├── ui/                  # Shadcn/ui components
├── editor/              # TipTap editor components
├── dashboard/           # Dashboard-specific components
└── shared/              # Reusable components

lib/
├── supabase/            # Database client and types
├── redux/               # Store configuration and slices
├── utils/               # Utility functions
└── validations/         # Zod schemas for validation
```

### Performance Optimization Strategies

**Code Splitting:**
- Use dynamic imports for large components
- Implement route-based code splitting
- Lazy load TipTap extensions
- Split vendor bundles appropriately

**Caching Strategy:**
- Redis for session storage (if needed)
- Browser caching for static assets
- Database query result caching
- AI response caching for common requests

**Bundle Optimization:**
- Tree shaking for unused code elimination
- Webpack bundle analyzer for size monitoring
- Optimize third-party library imports
- Use next/dynamic for component lazy loading

### Security Considerations

**Data Protection:**
- Implement proper RLS policies in Supabase
- Validate all user inputs with Zod schemas
- Sanitize HTML content from document imports
- Use HTTPS only in production

**Authentication Security:**
- Implement proper session management
- Use secure HTTP-only cookies
- Implement rate limiting on auth endpoints
- Regular security audits of dependencies

**API Security:**
- Input validation on all API routes
- Proper error handling without information leakage
- Rate limiting on expensive operations (AI calls)
- CORS configuration for production

### Scalability Patterns

**Database Optimization:**
- Implement proper indexing strategy
- Use connection pooling
- Consider read replicas for heavy read operations
- Monitor query performance regularly

**Frontend Scaling:**
- Implement virtual scrolling for large documents
- Use React.memo and useMemo for expensive computations
- Optimize re-renders with proper state structure
- Consider service workers for offline functionality

**AI Integration Scaling:**
- Implement request queuing for AI operations
- Use streaming for better perceived performance
- Cache common AI responses
- Implement fallback strategies for API failures

### Error Handling & Monitoring

**Error Boundaries:**
- Implement global error boundary
- Component-level error boundaries for critical features
- Proper error logging and reporting
- User-friendly error messages

**Monitoring Strategy:**
- Performance monitoring with Vercel Analytics
- Error tracking with Sentry (if needed)
- User behavior analytics
- API response time monitoring

**Logging Conventions:**
```typescript
// Structured logging pattern
const logger = {
  info: (message: string, context?: object) => {
    console.log(JSON.stringify({ level: 'info', message, ...context }))
  },
  error: (message: string, error?: Error, context?: object) => {
    console.error(JSON.stringify({ 
      level: 'error', 
      message, 
      error: error?.message,
      stack: error?.stack,
      ...context 
    }))
  }
}
```

### Development Workflow

**Git Workflow:**
- Feature branches from main
- Pull request reviews required
- Automated testing on PR creation
- Semantic commit messages

**Environment Management:**
- Local development with `.env.local`
- Staging environment for testing
- Production environment with proper secrets management
- Environment-specific configurations

**Code Review Guidelines:**
- Security review for authentication/authorization changes
- Performance review for database queries
- Accessibility review for UI components
- TypeScript compliance verification

---

## Common Pitfalls & Solutions

### Next.js App Router Issues
- **Problem**: Hydration mismatches
- **Solution**: Ensure server and client render the same content initially

### Supabase Integration Issues  
- **Problem**: RLS policy conflicts
- **Solution**: Test policies thoroughly in development environment

### TipTap Editor Issues
- **Problem**: Performance with large documents
- **Solution**: Implement virtual scrolling and content pagination

### Redux State Management Issues
- **Problem**: Over-engineering simple state
- **Solution**: Use local component state for UI-only concerns

### AI Integration Issues
- **Problem**: High API costs and rate limits
- **Solution**: Implement intelligent caching and usage monitoring

---

*This comprehensive tech stack guide ensures consistent development practices and helps avoid common pitfalls while building the AI-enhanced writing assistant.*

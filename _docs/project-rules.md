# Project Rules & AI-First Codebase Standards

This document establishes the comprehensive rules, conventions, and architectural patterns for building GramAI as an AI-first, modular, and scalable codebase optimized for modern development tools and semantic understanding.

---

## AI-First Development Principles

### Core Philosophy
- **Modular Architecture**: Every component, function, and file serves a single, clear purpose
- **Semantic Clarity**: Code structure and naming should be immediately understandable by both humans and AI tools
- **Scalable Patterns**: Architecture supports growth from MVP to enterprise-scale application
- **Documentation-Driven**: All code is self-documenting with comprehensive inline documentation

### File Size Constraints
- **Maximum 500 lines per file**: Ensures optimal AI tool compatibility and human readability
- **Logical separation**: Break large files into focused, single-responsibility modules
- **Progressive disclosure**: Complex functionality split across multiple well-named files

---

## Directory Structure

### Root Level Organization
```
GramAI/
├── _docs/                    # Project documentation
├── app/                      # Next.js 14 App Router pages and layouts
├── components/               # Reusable UI components
├── lib/                      # Core utilities and configurations
├── hooks/                    # Custom React hooks
├── types/                    # TypeScript type definitions
├── styles/                   # Global styles and theme files
├── public/                   # Static assets
├── __tests__/               # Test files
├── .env.local               # Environment variables
├── next.config.js           # Next.js configuration
├── tailwind.config.js       # Tailwind CSS configuration
├── tsconfig.json            # TypeScript configuration
└── package.json             # Dependencies and scripts
```

### App Directory Structure (Next.js 14 App Router)
```
app/
├── globals.css              # Global styles and CSS variables
├── layout.tsx               # Root layout component
├── page.tsx                 # Landing page
├── loading.tsx              # Global loading UI
├── error.tsx                # Global error boundary
├── not-found.tsx            # 404 page
├── (auth)/                  # Auth route group
│   ├── layout.tsx           # Auth-specific layout
│   ├── signin/
│   │   └── page.tsx         # Sign-in page
│   ├── signup/
│   │   └── page.tsx         # Sign-up page
│   └── forgot-password/
│       └── page.tsx         # Password reset page
├── dashboard/               # Main application routes
│   ├── layout.tsx           # Dashboard layout with sidebar
│   ├── page.tsx             # Dashboard home page
│   ├── loading.tsx          # Dashboard loading state
│   ├── error.tsx            # Dashboard error boundary
│   ├── documents/           # Document management routes
│   │   ├── page.tsx         # Documents list page
│   │   ├── [id]/            # Dynamic document routes
│   │   │   ├── page.tsx     # Document view/edit page
│   │   │   ├── edit/        # Document editor
│   │   │   │   └── page.tsx # Full editor interface
│   │   │   └── settings/    # Document settings
│   │   │       └── page.tsx # Document configuration
│   │   └── new/
│   │       └── page.tsx     # New document creation
│   ├── folders/             # Folder management
│   │   ├── page.tsx         # Folders overview
│   │   └── [id]/
│   │       └── page.tsx     # Individual folder view
│   └── settings/            # User settings
│       ├── page.tsx         # Settings overview
│       ├── profile/
│       │   └── page.tsx     # Profile settings
│       ├── preferences/
│       │   └── page.tsx     # Writing preferences
│       └── account/
│           └── page.tsx     # Account management
├── api/                     # API routes
│   ├── auth/                # Authentication endpoints
│   │   ├── signin/
│   │   │   └── route.ts     # Sign-in API endpoint
│   │   ├── signup/
│   │   │   └── route.ts     # Sign-up API endpoint
│   │   └── signout/
│   │       └── route.ts     # Sign-out API endpoint
│   ├── documents/           # Document CRUD operations
│   │   ├── route.ts         # List/create documents
│   │   ├── [id]/
│   │   │   └── route.ts     # Document operations
│   │   └── import/
│   │       └── route.ts     # Document import endpoint
│   ├── folders/             # Folder operations
│   │   ├── route.ts         # Folder CRUD
│   │   └── [id]/
│   │       └── route.ts     # Individual folder operations
│   ├── grammar-check/       # LanguageTool integration
│   │   └── route.ts         # Grammar checking endpoint
│   ├── ai/                  # AI-powered features
│   │   ├── suggestions/
│   │   │   └── route.ts     # AI writing suggestions
│   │   ├── completion/
│   │   │   └── route.ts     # Text completion
│   │   └── analysis/
│   │       └── route.ts     # Writing analysis
│   └── export/              # Document export
│       ├── pdf/
│       │   └── route.ts     # PDF export
│       └── docx/
│           └── route.ts     # DOCX export
└── middleware.ts            # Route protection and auth
```

### Components Directory Structure
```
components/
├── ui/                      # Shadcn/ui base components
│   ├── button.tsx           # Button component variants
│   ├── input.tsx            # Input field components
│   ├── card.tsx             # Card component
│   ├── dialog.tsx           # Modal/dialog components
│   ├── dropdown-menu.tsx    # Dropdown menu component
│   └── ...                  # Other Shadcn/ui components
├── layout/                  # Layout-specific components
│   ├── Header.tsx           # Main application header
│   ├── Sidebar.tsx          # Dashboard sidebar navigation
│   ├── Footer.tsx           # Application footer
│   └── Navigation.tsx       # Navigation components
├── auth/                    # Authentication components
│   ├── SignInForm.tsx       # Sign-in form component
│   ├── SignUpForm.tsx       # Sign-up form component
│   ├── ForgotPasswordForm.tsx # Password reset form
│   └── AuthProvider.tsx     # Authentication context provider
├── dashboard/               # Dashboard-specific components
│   ├── DocumentGrid.tsx     # Document grid layout
│   ├── DocumentCard.tsx     # Individual document card
│   ├── FolderTree.tsx       # Folder navigation tree
│   ├── SearchBar.tsx        # Document search functionality
│   ├── QuickActions.tsx     # New document/import buttons
│   └── RecentDocuments.tsx  # Recent documents widget
├── editor/                  # Text editor components
│   ├── TipTapEditor.tsx     # Main editor component
│   ├── EditorToolbar.tsx    # Editor toolbar
│   ├── EditorSidebar.tsx    # Editor sidebar panel
│   ├── SuggestionHighlight.tsx # Grammar/style highlights
│   ├── SuggestionPanel.tsx  # Suggestion details panel
│   ├── WordCount.tsx        # Word count display
│   ├── AutoSaveIndicator.tsx # Auto-save status
│   └── ExportMenu.tsx       # Export options menu
├── ai/                      # AI-powered components
│   ├── AIModeSelector.tsx   # AI mode toggle (General/Scholar/Creative/Professional)
│   ├── AISuggestionPanel.tsx # AI writing suggestions
│   ├── AILoadingState.tsx   # AI processing indicators
│   ├── ContentGeneration.tsx # AI content generation
│   └── WritingAnalysis.tsx  # AI writing analysis
├── forms/                   # Form-related components
│   ├── FormField.tsx        # Reusable form field
│   ├── FormError.tsx        # Form error display
│   ├── FormLabel.tsx        # Form label component
│   └── FormValidation.tsx   # Form validation helpers
├── shared/                  # Shared utility components
│   ├── LoadingSpinner.tsx   # Loading indicator
│   ├── ErrorBoundary.tsx    # Error boundary component
│   ├── ConfirmDialog.tsx    # Confirmation dialogs
│   ├── Toast.tsx            # Toast notifications
│   ├── ProgressBar.tsx      # Progress indicators
│   └── EmptyState.tsx       # Empty state illustrations
└── providers/               # Context providers
    ├── ThemeProvider.tsx    # Theme context (light/dark mode)
    ├── ReduxProvider.tsx    # Redux store provider
    └── SupabaseProvider.tsx # Supabase client provider
```

### Lib Directory Structure
```
lib/
├── supabase/                # Supabase integration
│   ├── client.ts            # Supabase client configuration
│   ├── server.ts            # Server-side Supabase client
│   ├── middleware.ts        # Supabase middleware helpers
│   ├── auth.ts              # Authentication utilities
│   ├── database.ts          # Database operation helpers
│   └── types.ts             # Supabase-generated types
├── redux/                   # Redux Toolkit setup
│   ├── store.ts             # Store configuration
│   ├── slices/              # Redux slices
│   │   ├── authSlice.ts     # Authentication state
│   │   ├── documentsSlice.ts # Documents state
│   │   ├── editorSlice.ts   # Editor state
│   │   ├── foldersSlice.ts  # Folders state
│   │   └── uiSlice.ts       # UI state (sidebar, theme, etc.)
│   └── middleware.ts        # Custom Redux middleware
├── ai/                      # AI integration utilities
│   ├── vercel-ai.ts         # Vercel AI SDK configuration
│   ├── prompt-templates.ts  # AI prompt templates
│   ├── suggestion-parser.ts # AI response parsing
│   └── usage-tracker.ts     # AI usage monitoring
├── grammar/                 # Grammar checking utilities
│   ├── languagetool.ts      # LanguageTool API integration
│   ├── suggestion-types.ts  # Grammar suggestion types
│   ├── cache.ts             # Grammar check caching
│   └── offline-fallback.ts  # Offline grammar checking
├── document/                # Document processing utilities
│   ├── mammoth.ts           # DOCX import processing
│   ├── pdf-export.ts        # PDF generation utilities
│   ├── docx-export.ts       # DOCX export utilities
│   ├── content-sanitizer.ts # HTML content sanitization
│   └── format-converter.ts  # Content format conversion
├── utils/                   # General utilities
│   ├── cn.ts                # Class name utility (clsx + tailwind-merge)
│   ├── debounce.ts          # Debouncing utility
│   ├── validation.ts        # Input validation schemas (Zod)
│   ├── date-formatter.ts    # Date formatting utilities
│   ├── file-utils.ts        # File handling utilities
│   ├── constants.ts         # Application constants
│   └── logger.ts            # Logging utilities
└── hooks/                   # Custom hooks (if needed in lib)
    ├── useDebounce.ts       # Debounce hook
    ├── useLocalStorage.ts   # Local storage hook
    └── useMediaQuery.ts     # Media query hook
```

### Hooks Directory Structure
```
hooks/
├── auth/                    # Authentication hooks
│   ├── useAuth.ts           # Authentication state hook
│   ├── useSession.ts        # Session management hook
│   └── useSignOut.ts        # Sign-out functionality hook
├── documents/               # Document management hooks
│   ├── useDocuments.ts      # Documents CRUD operations
│   ├── useDocument.ts       # Single document operations
│   ├── useDocumentImport.ts # Document import functionality
│   └── useDocumentExport.ts # Document export functionality
├── editor/                  # Editor-specific hooks
│   ├── useEditor.ts         # TipTap editor management
│   ├── useAutoSave.ts       # Auto-save functionality
│   ├── useGrammarCheck.ts   # Grammar checking integration
│   └── useEditorShortcuts.ts # Keyboard shortcuts
├── ai/                      # AI-powered hooks
│   ├── useAISuggestions.ts  # AI writing suggestions
│   ├── useAICompletion.ts   # Text completion
│   ├── useAIAnalysis.ts     # Writing analysis
│   └── useAIMode.ts         # AI mode management
├── ui/                      # UI-related hooks
│   ├── useTheme.ts          # Theme management
│   ├── useResponsive.ts     # Responsive design utilities
│   ├── useToast.ts          # Toast notifications
│   └── useConfirm.ts        # Confirmation dialogs
└── shared/                  # Shared utility hooks
    ├── useDebounce.ts       # Debouncing hook
    ├── useLocalStorage.ts   # Local storage management
    ├── useOnlineStatus.ts   # Online/offline detection
    └── useKeyboardShortcuts.ts # Global keyboard shortcuts
```

### Types Directory Structure
```
types/
├── auth.ts                  # Authentication-related types
├── document.ts              # Document and content types
├── folder.ts                # Folder structure types
├── user.ts                  # User profile types
├── editor.ts                # Editor state and configuration types
├── grammar.ts               # Grammar checking types
├── ai.ts                    # AI suggestion and analysis types
├── api.ts                   # API request/response types
├── ui.ts                    # UI component prop types
├── database.ts              # Database schema types
└── global.ts                # Global type definitions
```

---

## File Naming Conventions

### General Rules
- **PascalCase**: React components (`DocumentCard.tsx`, `AISuggestionPanel.tsx`)
- **camelCase**: Functions, variables, hooks (`useDocuments.ts`, `grammarCheck.ts`)
- **kebab-case**: Pages, routes, and static files (`forgot-password/page.tsx`, `user-avatar.png`)
- **SCREAMING_SNAKE_CASE**: Constants and environment variables (`API_BASE_URL`, `MAX_FILE_SIZE`)

### Component Naming
```typescript
// ✅ Good: Descriptive, purpose-clear names
DocumentCard.tsx              // Individual document display card
AISuggestionPanel.tsx         // AI-powered suggestion interface
GrammarHighlight.tsx          // Grammar error highlighting
DashboardSidebar.tsx          // Dashboard navigation sidebar

// ❌ Avoid: Generic or unclear names
Card.tsx                      // Too generic
Panel.tsx                     // Unclear purpose
Component.tsx                 // Meaningless name
```

### Hook Naming
```typescript
// ✅ Good: Action-oriented, specific purpose
useDocumentAutoSave.ts        // Auto-save document functionality
useGrammarSuggestions.ts      // Grammar checking integration
useAIWritingAnalysis.ts       // AI-powered writing analysis
useResponsiveLayout.ts        // Responsive design utilities

// ❌ Avoid: Generic or unclear purpose
useData.ts                    // Too generic
useStuff.ts                   // Meaningless
useHelper.ts                  // Unclear purpose
```

### Utility Function Naming
```typescript
// ✅ Good: Action-oriented, descriptive
sanitizeDocumentContent.ts   // HTML content sanitization
formatRelativeDate.ts        # Date formatting utility
validateDocumentTitle.ts     // Document title validation
debounceGrammarCheck.ts      // Debounced grammar checking

// ❌ Avoid: Generic names
utils.ts                     // Too broad
helpers.ts                   // Unclear purpose
functions.ts                 // Meaningless
```

---

## Code Documentation Standards

### File Header Documentation
Every file must include a comprehensive header comment:

```typescript
/**
 * @fileoverview Document card component for displaying individual documents in the dashboard grid.
 * Implements soft neumorphic design with hover states and context menu actions.
 * 
 * Features:
 * - Document preview with title, content snippet, and metadata
 * - Hover effects with neumorphic shadow transitions
 * - Right-click context menu for document actions
 * - Drag and drop support for folder organization
 * - Responsive design for mobile and desktop layouts
 * 
 * @author GramAI Team
 * @since 2024-01-01
 * @version 1.0.0
 */

import React from 'react';
import { Document } from '@/types/document';
// ... rest of imports
```

### Function Documentation
All functions require comprehensive JSDoc comments:

```typescript
/**
 * Sanitizes HTML content from imported documents to prevent XSS attacks
 * and ensure compatibility with the TipTap editor.
 * 
 * @param htmlContent - Raw HTML content from document import
 * @param options - Sanitization configuration options
 * @param options.allowedTags - Array of allowed HTML tags (default: standard text formatting)
 * @param options.allowedAttributes - Object mapping tags to allowed attributes
 * @param options.stripScripts - Whether to remove all script tags (default: true)
 * 
 * @returns Sanitized HTML content safe for editor insertion
 * 
 * @throws {ValidationError} When HTML content contains malicious scripts
 * @throws {ProcessingError} When sanitization fails due to malformed HTML
 * 
 * @example
 * ```typescript
 * const safeContent = sanitizeDocumentContent(
 *   '<p>Hello <script>alert("xss")</script>world</p>',
 *   { stripScripts: true }
 * );
 * // Returns: '<p>Hello world</p>'
 * ```
 */
export async function sanitizeDocumentContent(
  htmlContent: string,
  options: SanitizationOptions = {}
): Promise<string> {
  // Implementation...
}
```

### Component Documentation
React components require detailed prop documentation:

```typescript
/**
 * AI-powered writing suggestion panel that displays context-aware recommendations.
 * Implements glassmorphic design with backdrop blur effects.
 * 
 * @component
 * @example
 * ```tsx
 * <AISuggestionPanel
 *   suggestions={aiSuggestions}
 *   onAccept={handleAcceptSuggestion}
 *   onReject={handleRejectSuggestion}
 *   position={{ x: 100, y: 200 }}
 *   isVisible={showSuggestions}
 * />
 * ```
 */
interface AISuggestionPanelProps {
  /** Array of AI-generated writing suggestions */
  suggestions: AISuggestion[];
  
  /** Callback fired when user accepts a suggestion */
  onAccept: (suggestion: AISuggestion) => void;
  
  /** Callback fired when user rejects a suggestion */
  onReject: (suggestion: AISuggestion) => void;
  
  /** Panel position relative to the editor */
  position: { x: number; y: number };
  
  /** Controls panel visibility with smooth transitions */
  isVisible: boolean;
  
  /** Optional CSS class name for custom styling */
  className?: string;
  
  /** AI mode context for suggestion relevance */
  aiMode?: 'general' | 'creative' | 'scholar' | 'professional';
}

export function AISuggestionPanel({
  suggestions,
  onAccept,
  onReject,
  position,
  isVisible,
  className,
  aiMode = 'general'
}: AISuggestionPanelProps) {
  // Implementation...
}
```

### Type Documentation
TypeScript types and interfaces require comprehensive documentation:

```typescript
/**
 * Represents a document in the GramAI system with all associated metadata
 * and content information.
 * 
 * @interface Document
 * @since 1.0.0
 */
export interface Document {
  /** Unique identifier for the document (UUID format) */
  id: string;
  
  /** Human-readable document title (max 255 characters) */
  title: string;
  
  /** Document content in TipTap JSON format for rich text editing */
  content: JSONContent;
  
  /** Raw HTML content for export and external processing */
  htmlContent?: string;
  
  /** Plain text version for search indexing and analysis */
  plainText?: string;
  
  /** Document owner's user ID (references auth.users.id) */
  userId: string;
  
  /** Optional folder ID for organization (references folders.id) */
  folderId?: string;
  
  /** Document creation timestamp in ISO 8601 format */
  createdAt: string;
  
  /** Last modification timestamp in ISO 8601 format */
  updatedAt: string;
  
  /** Word count for writing progress tracking */
  wordCount: number;
  
  /** Character count including spaces */
  characterCount: number;
  
  /** Estimated reading time in minutes */
  readingTime: number;
  
  /** Document sharing settings and permissions */
  sharing: DocumentSharingSettings;
  
  /** Writing analysis metadata from AI processing */
  analysis?: DocumentAnalysis;
}
```

---

## Component Architecture Patterns

### Component Composition Rules

#### Single Responsibility Principle
Each component serves exactly one purpose:

```typescript
// ✅ Good: Single, clear responsibility
export function DocumentTitle({ title, onTitleChange, isEditing }: DocumentTitleProps) {
  // Handles only document title display and editing
}

export function DocumentMetadata({ createdAt, updatedAt, wordCount }: DocumentMetadataProps) {
  // Handles only metadata display
}

// ❌ Avoid: Multiple responsibilities
export function DocumentHeader({ 
  title, 
  onTitleChange, 
  createdAt, 
  wordCount, 
  onSave, 
  onExport,
  userAvatar,
  notifications
}: DocumentHeaderProps) {
  // Too many concerns in one component
}
```

#### Composition Over Inheritance
Build complex components by composing simpler ones:

```typescript
/**
 * @fileoverview Document card component built through composition of smaller,
 * focused components for maximum reusability and maintainability.
 */

export function DocumentCard({ document, onSelect, onContextMenu }: DocumentCardProps) {
  return (
    <Card className="document-card">
      <DocumentCardHeader>
        <DocumentTitle title={document.title} />
        <DocumentActions onContextMenu={onContextMenu} />
      </DocumentCardHeader>
      
      <DocumentCardContent>
        <DocumentPreview content={document.plainText} />
        <DocumentMetadata 
          createdAt={document.createdAt}
          wordCount={document.wordCount}
        />
      </DocumentCardContent>
      
      <DocumentCardFooter>
        <DocumentTags tags={document.tags} />
        <DocumentStatus status={document.status} />
      </DocumentCardFooter>
    </Card>
  );
}
```

### State Management Patterns

#### Redux Slice Organization
Each domain gets its own focused slice:

```typescript
/**
 * @fileoverview Documents Redux slice managing all document-related state
 * including CRUD operations, selection, and loading states.
 */

interface DocumentsState {
  /** Normalized document entities keyed by ID */
  entities: Record<string, Document>;
  
  /** Array of document IDs for ordered display */
  ids: string[];
  
  /** Currently selected document ID */
  selectedId: string | null;
  
  /** Loading state for async operations */
  loading: 'idle' | 'pending' | 'succeeded' | 'failed';
  
  /** Error message for failed operations */
  error: string | null;
  
  /** Search and filtering state */
  filters: DocumentFilters;
}

export const documentsSlice = createSlice({
  name: 'documents',
  initialState,
  reducers: {
    // Document CRUD operations
    addDocument: (state, action: PayloadAction<Document>) => {
      // Implementation...
    },
    
    updateDocument: (state, action: PayloadAction<{ id: string; changes: Partial<Document> }>) => {
      // Implementation...
    },
    
    removeDocument: (state, action: PayloadAction<string>) => {
      // Implementation...
    },
    
    // Selection management
    selectDocument: (state, action: PayloadAction<string>) => {
      state.selectedId = action.payload;
    },
    
    // Filter and search
    setFilters: (state, action: PayloadAction<Partial<DocumentFilters>>) => {
      state.filters = { ...state.filters, ...action.payload };
    }
  },
  
  extraReducers: (builder) => {
    // Async thunk handling...
  }
});
```

### Hook Patterns

#### Custom Hook Composition
Build complex functionality through hook composition:

```typescript
/**
 * @fileoverview Document management hook combining CRUD operations, caching,
 * and real-time synchronization with Supabase.
 */

export function useDocuments() {
  const dispatch = useAppDispatch();
  const documents = useAppSelector(selectAllDocuments);
  const loading = useAppSelector(selectDocumentsLoading);
  const error = useAppSelector(selectDocumentsError);
  
  // Real-time subscription
  const { data: realtimeDocuments } = useSupabaseRealtime('documents');
  
  // Auto-sync with real-time updates
  useEffect(() => {
    if (realtimeDocuments) {
      dispatch(syncDocuments(realtimeDocuments));
    }
  }, [realtimeDocuments, dispatch]);
  
  /**
   * Creates a new document with the specified title and content
   * 
   * @param documentData - Initial document data
   * @returns Promise resolving to the created document
   */
  const createDocument = useCallback(async (documentData: CreateDocumentData) => {
    try {
      const result = await dispatch(createDocumentThunk(documentData));
      return unwrapResult(result);
    } catch (error) {
      throw new Error(`Failed to create document: ${error.message}`);
    }
  }, [dispatch]);
  
  /**
   * Updates an existing document with partial data
   * 
   * @param id - Document ID to update
   * @param changes - Partial document data to apply
   * @returns Promise resolving to the updated document
   */
  const updateDocument = useCallback(async (id: string, changes: Partial<Document>) => {
    try {
      const result = await dispatch(updateDocumentThunk({ id, changes }));
      return unwrapResult(result);
    } catch (error) {
      throw new Error(`Failed to update document: ${error.message}`);
    }
  }, [dispatch]);
  
  return {
    documents,
    loading,
    error,
    createDocument,
    updateDocument,
    deleteDocument,
    refreshDocuments
  };
}
```

---

## API Route Patterns

### Route Handler Structure
All API routes follow consistent patterns:

```typescript
/**
 * @fileoverview Document CRUD API endpoints handling document creation, retrieval,
 * updating, and deletion with proper authentication and validation.
 * 
 * Endpoints:
 * - GET /api/documents - List user documents with pagination and filtering
 * - POST /api/documents - Create new document with validation
 * - PUT /api/documents/[id] - Update existing document
 * - DELETE /api/documents/[id] - Delete document (soft delete)
 */

import { NextRequest, NextResponse } from 'next/server';
import { createRouteHandlerClient } from '@supabase/auth-helpers-nextjs';
import { z } from 'zod';
import { validateRequest } from '@/lib/utils/validation';
import { logger } from '@/lib/utils/logger';

// Request validation schemas
const CreateDocumentSchema = z.object({
  title: z.string().min(1).max(255),
  content: z.object({}).optional(),
  folderId: z.string().uuid().optional()
});

const UpdateDocumentSchema = z.object({
  title: z.string().min(1).max(255).optional(),
  content: z.object({}).optional(),
  folderId: z.string().uuid().nullable().optional()
});

/**
 * GET /api/documents
 * Retrieves paginated list of user documents with optional filtering
 */
export async function GET(request: NextRequest) {
  try {
    const supabase = createRouteHandlerClient({ cookies });
    const { data: { session }, error: authError } = await supabase.auth.getSession();
    
    if (authError || !session) {
      return NextResponse.json({ error: 'Unauthorized' }, { status: 401 });
    }
    
    // Parse query parameters
    const { searchParams } = new URL(request.url);
    const page = parseInt(searchParams.get('page') || '1');
    const limit = Math.min(parseInt(searchParams.get('limit') || '20'), 100);
    const search = searchParams.get('search') || '';
    const folderId = searchParams.get('folderId');
    
    // Build query with filters
    let query = supabase
      .from('documents')
      .select('*', { count: 'exact' })
      .eq('user_id', session.user.id)
      .order('updated_at', { ascending: false });
    
    if (search) {
      query = query.or(`title.ilike.%${search}%,plain_text.ilike.%${search}%`);
    }
    
    if (folderId) {
      query = query.eq('folder_id', folderId);
    }
    
    // Apply pagination
    const from = (page - 1) * limit;
    const to = from + limit - 1;
    query = query.range(from, to);
    
    const { data: documents, error, count } = await query;
    
    if (error) {
      logger.error('Failed to fetch documents', { error, userId: session.user.id });
      return NextResponse.json({ error: 'Failed to fetch documents' }, { status: 500 });
    }
    
    return NextResponse.json({
      documents,
      pagination: {
        page,
        limit,
        total: count || 0,
        totalPages: Math.ceil((count || 0) / limit)
      }
    });
    
  } catch (error) {
    logger.error('Unexpected error in GET /api/documents', { error });
    return NextResponse.json({ error: 'Internal server error' }, { status: 500 });
  }
}

/**
 * POST /api/documents
 * Creates a new document for the authenticated user
 */
export async function POST(request: NextRequest) {
  try {
    const supabase = createRouteHandlerClient({ cookies });
    const { data: { session }, error: authError } = await supabase.auth.getSession();
    
    if (authError || !session) {
      return NextResponse.json({ error: 'Unauthorized' }, { status: 401 });
    }
    
    // Validate request body
    const body = await request.json();
    const validationResult = CreateDocumentSchema.safeParse(body);
    
    if (!validationResult.success) {
      return NextResponse.json(
        { error: 'Invalid request data', details: validationResult.error.issues },
        { status: 400 }
      );
    }
    
    const { title, content, folderId } = validationResult.data;
    
    // Create document in database
    const { data: document, error } = await supabase
      .from('documents')
      .insert({
        title,
        content: content || {},
        user_id: session.user.id,
        folder_id: folderId || null,
        word_count: 0,
        character_count: 0
      })
      .select()
      .single();
    
    if (error) {
      logger.error('Failed to create document', { error, userId: session.user.id });
      return NextResponse.json({ error: 'Failed to create document' }, { status: 500 });
    }
    
    logger.info('Document created successfully', { 
      documentId: document.id, 
      userId: session.user.id 
    });
    
    return NextResponse.json({ document }, { status: 201 });
    
  } catch (error) {
    logger.error('Unexpected error in POST /api/documents', { error });
    return NextResponse.json({ error: 'Internal server error' }, { status: 500 });
  }
}
```

---

## Error Handling Patterns

### Error Boundary Implementation
Comprehensive error boundaries at multiple levels:

```typescript
/**
 * @fileoverview Global error boundary component providing graceful error handling
 * and recovery options for unexpected application failures.
 */

interface ErrorBoundaryState {
  hasError: boolean;
  error: Error | null;
  errorInfo: ErrorInfo | null;
}

export class GlobalErrorBoundary extends Component<
  PropsWithChildren<{}>,
  ErrorBoundaryState
> {
  constructor(props: PropsWithChildren<{}>) {
    super(props);
    this.state = {
      hasError: false,
      error: null,
      errorInfo: null
    };
  }
  
  static getDerivedStateFromError(error: Error): Partial<ErrorBoundaryState> {
    return {
      hasError: true,
      error
    };
  }
  
  componentDidCatch(error: Error, errorInfo: ErrorInfo) {
    this.setState({
      error,
      errorInfo
    });
    
    // Log error to monitoring service
    logger.error('Global error boundary caught error', {
      error: error.message,
      stack: error.stack,
      componentStack: errorInfo.componentStack
    });
  }
  
  /**
   * Resets error boundary state to allow retry
   */
  private handleReset = () => {
    this.setState({
      hasError: false,
      error: null,
      errorInfo: null
    });
  };
  
  render() {
    if (this.state.hasError) {
      return (
        <ErrorFallback
          error={this.state.error}
          resetError={this.handleReset}
        />
      );
    }
    
    return this.props.children;
  }
}
```

---

## Testing Patterns

### Component Testing Structure
Comprehensive testing for all components:

```typescript
/**
 * @fileoverview Test suite for DocumentCard component covering all user interactions,
 * state changes, and edge cases with proper mocking and accessibility testing.
 */

import { render, screen, fireEvent, waitFor } from '@testing-library/react';
import userEvent from '@testing-library/user-event';
import { axe, toHaveNoViolations } from 'jest-axe';
import { DocumentCard } from './DocumentCard';
import { mockDocument } from '@/__tests__/mocks/document';

expect.extend(toHaveNoViolations);

describe('DocumentCard', () => {
  const mockProps = {
    document: mockDocument,
    onSelect: jest.fn(),
    onContextMenu: jest.fn(),
    onDrop: jest.fn()
  };
  
  beforeEach(() => {
    jest.clearAllMocks();
  });
  
  /**
   * Tests basic rendering and content display
   */
  describe('Rendering', () => {
    it('displays document title and preview content', () => {
      render(<DocumentCard {...mockProps} />);
      
      expect(screen.getByText(mockDocument.title)).toBeInTheDocument();
      expect(screen.getByText(mockDocument.plainText.substring(0, 100))).toBeInTheDocument();
    });
    
    it('shows document metadata including word count and date', () => {
      render(<DocumentCard {...mockProps} />);
      
      expect(screen.getByText(`${mockDocument.wordCount} words`)).toBeInTheDocument();
      expect(screen.getByText(/Updated/)).toBeInTheDocument();
    });
    
    it('applies correct CSS classes for neumorphic styling', () => {
      render(<DocumentCard {...mockProps} />);
      
      const card = screen.getByRole('article');
      expect(card).toHaveClass('document-card');
    });
  });
  
  /**
   * Tests user interactions and event handling
   */
  describe('Interactions', () => {
    it('calls onSelect when card is clicked', async () => {
      const user = userEvent.setup();
      render(<DocumentCard {...mockProps} />);
      
      const card = screen.getByRole('article');
      await user.click(card);
      
      expect(mockProps.onSelect).toHaveBeenCalledWith(mockDocument.id);
    });
    
    it('calls onContextMenu when right-clicked', async () => {
      const user = userEvent.setup();
      render(<DocumentCard {...mockProps} />);
      
      const card = screen.getByRole('article');
      await user.pointer({ keys: '[MouseRight]', target: card });
      
      expect(mockProps.onContextMenu).toHaveBeenCalledWith(
        expect.objectContaining({
          documentId: mockDocument.id
        })
      );
    });
    
    it('supports keyboard navigation with Enter key', async () => {
      const user = userEvent.setup();
      render(<DocumentCard {...mockProps} />);
      
      const card = screen.getByRole('article');
      card.focus();
      await user.keyboard('{Enter}');
      
      expect(mockProps.onSelect).toHaveBeenCalledWith(mockDocument.id);
    });
  });
  
  /**
   * Tests accessibility compliance
   */
  describe('Accessibility', () => {
    it('has no accessibility violations', async () => {
      const { container } = render(<DocumentCard {...mockProps} />);
      const results = await axe(container);
      
      expect(results).toHaveNoViolations();
    });
    
    it('provides proper ARIA labels for screen readers', () => {
      render(<DocumentCard {...mockProps} />);
      
      const card = screen.getByRole('article');
      expect(card).toHaveAttribute('aria-label', 
        expect.stringContaining(mockDocument.title)
      );
    });
    
    it('supports keyboard navigation', () => {
      render(<DocumentCard {...mockProps} />);
      
      const card = screen.getByRole('article');
      expect(card).toHaveAttribute('tabIndex', '0');
    });
  });
});
```

---

## Performance Optimization Rules

### Code Splitting Strategy
Implement strategic code splitting for optimal loading:

```typescript
/**
 * @fileoverview Dynamic imports and lazy loading configuration for optimal
 * performance and reduced initial bundle size.
 */

// Lazy load heavy editor components
const TipTapEditor = lazy(() => 
  import('@/components/editor/TipTapEditor').then(module => ({
    default: module.TipTapEditor
  }))
);

const AISuggestionPanel = lazy(() => 
  import('@/components/ai/AISuggestionPanel').then(module => ({
    default: module.AISuggestionPanel
  }))
);

// Route-based code splitting
const DashboardPage = lazy(() => import('@/app/dashboard/page'));
const EditorPage = lazy(() => import('@/app/dashboard/documents/[id]/edit/page'));

/**
 * Editor component with lazy-loaded dependencies and loading fallbacks
 */
export function EditorContainer({ documentId }: EditorContainerProps) {
  return (
    <div className="editor-container">
      <Suspense fallback={<EditorSkeleton />}>
        <TipTapEditor documentId={documentId} />
      </Suspense>
      
      <Suspense fallback={<div className="ai-panel-skeleton" />}>
        <AISuggestionPanel documentId={documentId} />
      </Suspense>
    </div>
  );
}
```

### Memoization Patterns
Strategic use of React memoization:

```typescript
/**
 * @fileoverview Optimized document list component with proper memoization
 * to prevent unnecessary re-renders during document updates.
 */

interface DocumentListProps {
  documents: Document[];
  selectedId: string | null;
  onSelect: (id: string) => void;
  searchTerm: string;
}

/**
 * Memoized document list component that only re-renders when documents,
 * selection, or search term changes.
 */
export const DocumentList = memo(function DocumentList({
  documents,
  selectedId,
  onSelect,
  searchTerm
}: DocumentListProps) {
  // Memoize filtered documents to avoid recalculation on every render
  const filteredDocuments = useMemo(() => {
    if (!searchTerm) return documents;
    
    return documents.filter(doc => 
      doc.title.toLowerCase().includes(searchTerm.toLowerCase()) ||
      doc.plainText.toLowerCase().includes(searchTerm.toLowerCase())
    );
  }, [documents, searchTerm]);
  
  // Memoize selection handler to prevent child re-renders
  const handleSelect = useCallback((id: string) => {
    onSelect(id);
  }, [onSelect]);
  
  return (
    <div className="document-list">
      {filteredDocuments.map(document => (
        <DocumentCard
          key={document.id}
          document={document}
          isSelected={selectedId === document.id}
          onSelect={handleSelect}
        />
      ))}
    </div>
  );
});
```

---

## Security Guidelines

### Input Validation and Sanitization
Comprehensive validation at all entry points:

```typescript
/**
 * @fileoverview Input validation schemas and sanitization utilities for
 * securing user inputs and preventing XSS attacks.
 */

import { z } from 'zod';
import DOMPurify from 'dompurify';

// Document validation schemas
export const DocumentTitleSchema = z
  .string()
  .min(1, 'Title cannot be empty')
  .max(255, 'Title must be less than 255 characters')
  .refine(title => !title.includes('<script'), 'Title cannot contain script tags');

export const DocumentContentSchema = z
  .object({
    type: z.literal('doc'),
    content: z.array(z.unknown()).optional()
  })
  .refine(content => {
    // Validate TipTap JSON structure
    return true; // Implement TipTap schema validation
  }, 'Invalid document content format');

/**
 * Sanitizes HTML content to prevent XSS attacks while preserving
 * safe formatting elements for document display.
 * 
 * @param htmlContent - Raw HTML content to sanitize
 * @param options - Sanitization configuration
 * @returns Safe HTML content
 */
export function sanitizeHtmlContent(
  htmlContent: string,
  options: SanitizationOptions = {}
): string {
  const config = {
    ALLOWED_TAGS: [
      'p', 'br', 'strong', 'em', 'u', 's', 'h1', 'h2', 'h3', 
      'ul', 'ol', 'li', 'blockquote', 'a'
    ],
    ALLOWED_ATTR: {
      'a': ['href', 'title'],
      '*': ['class']
    },
    FORBID_TAGS: ['script', 'object', 'embed', 'form', 'input'],
    FORBID_ATTR: ['onerror', 'onload', 'onclick', 'onmouseover'],
    ...options
  };
  
  return DOMPurify.sanitize(htmlContent, config);
}

/**
 * Validates and sanitizes document import data from uploaded files
 * 
 * @param importData - Raw import data from file processing
 * @returns Validated and sanitized document data
 * @throws {ValidationError} When data fails validation
 */
export async function validateDocumentImport(
  importData: unknown
): Promise<ValidatedDocumentImport> {
  // Implement comprehensive validation for document imports
  const schema = z.object({
    title: DocumentTitleSchema,
    htmlContent: z.string().transform(sanitizeHtmlContent),
    plainText: z.string().max(1000000), // 1MB text limit
    wordCount: z.number().min(0),
    characterCount: z.number().min(0)
  });
  
  return schema.parse(importData);
}
```

---

*This comprehensive project rules document establishes the foundation for building GramAI as a maintainable, scalable, and AI-tool-optimized codebase that supports rapid development while maintaining high code quality standards.*

# UI Rules & Design Principles

This document outlines the comprehensive UI rules and design principles for GramAI, ensuring consistent, accessible, and responsive design across all components and interfaces.

---

## Core Design Philosophy

### Content-First Approach
- **Primary Goal**: Text content and writing experience take absolute priority
- **Supporting Elements**: All UI components should enhance, never distract from writing
- **Visual Hierarchy**: Clear distinction between document content and interface elements
- **Minimalism**: Remove unnecessary visual elements that compete for attention

### Student-Focused Design
- **Academic Context**: Professional appearance suitable for academic environments
- **Trust Indicators**: Clear feedback for AI suggestions and system states
- **Learning Support**: UI should help students understand and learn from corrections
- **Efficiency**: Streamlined workflows for common student tasks

---

## Responsive Design System

### Breakpoint Strategy
```css
/* Mobile-first responsive breakpoints */
--breakpoint-sm: 640px;   /* Small tablets, large phones */
--breakpoint-md: 768px;   /* Tablets */
--breakpoint-lg: 1024px;  /* Small laptops */
--breakpoint-xl: 1280px;  /* Large laptops, desktops */
--breakpoint-2xl: 1536px; /* Large desktops */
```

### Layout Patterns

#### **Mobile (320px - 639px)**
- **Navigation**: Bottom tab bar or hamburger menu
- **Dashboard**: Single column document grid
- **Editor**: Full-width with collapsible toolbar
- **Sidebar**: Overlay modal instead of persistent sidebar
- **Typography**: Larger touch targets, readable font sizes

#### **Tablet (640px - 1023px)**
- **Navigation**: Top header with condensed navigation
- **Dashboard**: 2-column document grid
- **Editor**: Split layout with collapsible sidebar
- **Sidebar**: Slide-over panel with backdrop
- **Typography**: Optimized for touch interaction

#### **Desktop (1024px+)**
- **Navigation**: Full header with all navigation items
- **Dashboard**: 3-4 column document grid with persistent sidebar
- **Editor**: Three-panel layout (sidebar, editor, suggestions)
- **Sidebar**: Persistent panel with full functionality
- **Typography**: Dense information display

### Component Responsiveness Rules

#### **Adaptive Components**
```typescript
// Example responsive component pattern
interface ResponsiveProps {
  mobile?: ReactNode;
  tablet?: ReactNode;
  desktop?: ReactNode;
}

const ResponsiveComponent = ({ mobile, tablet, desktop }: ResponsiveProps) => (
  <>
    <div className="sm:hidden">{mobile}</div>
    <div className="hidden sm:block lg:hidden">{tablet}</div>
    <div className="hidden lg:block">{desktop}</div>
  </>
);
```

#### **Flexible Grid System**
- **Dashboard Cards**: `grid-cols-1 sm:grid-cols-2 lg:grid-cols-3 xl:grid-cols-4`
- **Form Layouts**: `flex-col md:flex-row` for side-by-side inputs
- **Content Areas**: `max-w-prose` for optimal reading width

---

## Component Design Patterns

### Dashboard Components

#### **Document Cards (Soft Neumorphism)**
```css
.document-card {
  @apply bg-white dark:bg-gray-900;
  @apply rounded-xl p-6;
  @apply shadow-[8px_8px_16px_#d1d9e6,-8px_-8px_16px_#ffffff];
  @apply dark:shadow-[8px_8px_16px_#1a1a1a,-8px_-8px_16px_#2a2a2a];
  @apply hover:shadow-[4px_4px_8px_#d1d9e6,-4px_-4px_8px_#ffffff];
  @apply transition-shadow duration-200;
}
```

**Design Rules:**
- **Elevation**: Subtle raised appearance with soft shadows
- **Hover States**: Reduced shadow depth to simulate "pressing"
- **Content Layout**: Title, preview text, metadata in clear hierarchy
- **Actions**: Hidden until hover, positioned consistently

#### **Sidebar Navigation (Clean Minimalism)**
```css
.sidebar-nav {
  @apply bg-gray-50 dark:bg-gray-800;
  @apply border-r border-gray-200 dark:border-gray-700;
  @apply w-64 h-full flex flex-col;
}

.nav-item {
  @apply px-4 py-2 text-sm font-medium;
  @apply text-gray-700 dark:text-gray-300;
  @apply hover:bg-gray-100 dark:hover:bg-gray-700;
  @apply transition-colors duration-150;
}
```

**Design Rules:**
- **Background**: Subtle contrast from main content area
- **Items**: Clear touch targets with consistent spacing
- **Active States**: Distinct visual indication of current location
- **Icons**: Consistent size and alignment with text

### Editor Components

#### **Text Editor (Pure Minimalism)**
```css
.editor-container {
  @apply bg-white dark:bg-gray-900;
  @apply min-h-screen p-8;
  @apply max-w-4xl mx-auto;
}

.editor-content {
  @apply prose prose-lg dark:prose-invert;
  @apply focus:outline-none;
  @apply leading-relaxed;
}
```

**Design Rules:**
- **Background**: Pure, distraction-free writing environment
- **Typography**: Optimized for long-form reading and writing
- **Margins**: Generous spacing for comfortable reading
- **Focus**: No visible focus rings, content is always "focused"

#### **Suggestion Highlights**
```css
.suggestion-spelling {
  @apply underline decoration-red-500 decoration-2 decoration-wavy;
}

.suggestion-grammar {
  @apply underline decoration-blue-500 decoration-2;
}

.suggestion-style {
  @apply bg-yellow-100 dark:bg-yellow-900/20;
  @apply border-b-2 border-yellow-500;
}
```

**Design Rules:**
- **Color Coding**: Consistent across all suggestion types
- **Subtlety**: Noticeable but not overwhelming
- **Accessibility**: High contrast ratios in both light and dark modes
- **Interaction**: Clear hover and click states

### AI Enhancement Components

#### **AI Panels (Glassmorphism)**
```css
.ai-suggestion-panel {
  @apply backdrop-blur-md bg-white/80 dark:bg-gray-900/80;
  @apply border border-white/20 dark:border-gray-700/50;
  @apply rounded-lg p-4;
  @apply shadow-lg;
}

.ai-mode-selector {
  @apply backdrop-blur-sm bg-white/60 dark:bg-gray-800/60;
  @apply border border-white/30 dark:border-gray-600/30;
  @apply rounded-full px-4 py-2;
  @apply transition-all duration-200;
}
```

**Design Rules:**
- **Transparency**: Semi-transparent to maintain content visibility
- **Layering**: Clear visual hierarchy through opacity levels
- **Borders**: Subtle, often gradient borders for definition
- **Animation**: Smooth transitions for state changes

---

## Accessibility Guidelines

### WCAG 2.1 AA Compliance

#### **Color & Contrast**
- **Text Contrast**: Minimum 4.5:1 ratio for normal text
- **Large Text**: Minimum 3:1 ratio for text 18px+ or 14px+ bold
- **Interactive Elements**: 3:1 ratio for UI components and graphics
- **Color Independence**: Never rely solely on color to convey information

#### **Keyboard Navigation**
- **Tab Order**: Logical, predictable tab sequence
- **Focus Indicators**: Clear, high-contrast focus rings
- **Skip Links**: "Skip to main content" for screen readers
- **Keyboard Shortcuts**: Standard shortcuts (Ctrl+S, Ctrl+Z, etc.)

#### **Screen Reader Support**
```typescript
// Example accessible component
const DocumentCard = ({ title, preview, lastModified }: DocumentCardProps) => (
  <article
    className="document-card"
    role="button"
    tabIndex={0}
    aria-label={`Document: ${title}, last modified ${lastModified}`}
    onKeyDown={(e) => e.key === 'Enter' && handleOpen()}
  >
    <h3 className="sr-only">{title}</h3>
    <p className="sr-only">Preview: {preview}</p>
    {/* Visual content */}
  </article>
);
```

**ARIA Guidelines:**
- **Labels**: Descriptive aria-labels for all interactive elements
- **Roles**: Proper ARIA roles for custom components
- **States**: aria-expanded, aria-selected, aria-disabled as needed
- **Descriptions**: aria-describedby for additional context

### Inclusive Design Patterns

#### **Motor Accessibility**
- **Touch Targets**: Minimum 44x44px for mobile interactions
- **Spacing**: Adequate space between interactive elements
- **Drag & Drop**: Keyboard alternatives for all drag operations
- **Hover States**: Not required for functionality (touch devices)

#### **Cognitive Accessibility**
- **Clear Language**: Simple, direct instructions and labels
- **Error Prevention**: Validation before form submission
- **Error Recovery**: Clear error messages with correction guidance
- **Consistent Patterns**: Same interactions work the same way throughout

---

## Interaction Design Rules

### Animation & Transitions

#### **Performance-First Animations**
```css
/* Preferred properties for smooth animations */
.smooth-transition {
  @apply transition-[transform,opacity] duration-200 ease-out;
}

/* Avoid animating layout properties */
.avoid-layout-animations {
  /* Don't animate: width, height, padding, margin, border */
  /* Prefer: transform, opacity, filter */
}
```

#### **Animation Guidelines**
- **Duration**: 150-300ms for UI transitions, 200ms default
- **Easing**: `ease-out` for entering, `ease-in` for exiting
- **Reduce Motion**: Respect `prefers-reduced-motion` setting
- **Purpose**: Animations should provide feedback or guide attention

### Loading States

#### **Progressive Loading**
```typescript
const DocumentCard = ({ document, isLoading }: DocumentCardProps) => {
  if (isLoading) {
    return (
      <div className="document-card animate-pulse">
        <div className="h-4 bg-gray-300 rounded w-3/4 mb-2"></div>
        <div className="h-3 bg-gray-300 rounded w-1/2"></div>
      </div>
    );
  }
  // ... actual content
};
```

**Loading Patterns:**
- **Skeleton Screens**: Show content structure while loading
- **Progressive Enhancement**: Show basic content first, enhance with details
- **Optimistic Updates**: Show expected result immediately, sync later
- **Error States**: Clear recovery options for failed operations

### Micro-Interactions

#### **Button States**
```css
.primary-button {
  @apply bg-blue-600 hover:bg-blue-700 active:bg-blue-800;
  @apply transform hover:scale-[1.02] active:scale-[0.98];
  @apply transition-all duration-150;
}

.neumorphic-button {
  @apply bg-gray-100 dark:bg-gray-800;
  @apply shadow-[4px_4px_8px_#d1d9e6,-4px_-4px_8px_#ffffff];
  @apply hover:shadow-[2px_2px_4px_#d1d9e6,-2px_-2px_4px_#ffffff];
  @apply active:shadow-[inset_2px_2px_4px_#d1d9e6,inset_-2px_-2px_4px_#ffffff];
}
```

**Interaction Feedback:**
- **Immediate Response**: Visual feedback within 100ms
- **State Communication**: Clear indication of system status
- **Action Confirmation**: Subtle animations confirm user actions
- **Error Prevention**: Disabled states for invalid actions

---

## Form Design Patterns

### Input Components

#### **Standard Form Fields**
```css
.form-input {
  @apply w-full px-4 py-3 rounded-lg border;
  @apply border-gray-300 dark:border-gray-600;
  @apply bg-white dark:bg-gray-800;
  @apply focus:ring-2 focus:ring-blue-500 focus:border-transparent;
  @apply transition-all duration-150;
}

.form-label {
  @apply block text-sm font-medium mb-2;
  @apply text-gray-700 dark:text-gray-300;
}
```

#### **Validation States**
```css
.input-error {
  @apply border-red-500 focus:ring-red-500;
}

.input-success {
  @apply border-green-500 focus:ring-green-500;
}

.error-message {
  @apply text-red-600 dark:text-red-400 text-sm mt-1;
}
```

**Form Guidelines:**
- **Labels**: Always visible, positioned above inputs
- **Placeholders**: Supplementary, never replace labels
- **Validation**: Real-time for format, on submit for business logic
- **Error Messages**: Specific, actionable guidance

### Authentication Forms

#### **Sign-in/Sign-up Layout**
- **Single Column**: Stack fields vertically for clarity
- **Visual Hierarchy**: Primary action button most prominent
- **Progressive Disclosure**: Show additional options only when needed
- **Security Indicators**: Clear password requirements and strength

---

## Performance Considerations

### Rendering Optimization

#### **Component Lazy Loading**
```typescript
// Lazy load heavy components
const TipTapEditor = lazy(() => import('./components/TipTapEditor'));
const AIPanel = lazy(() => import('./components/AIPanel'));

// Usage with loading fallback
<Suspense fallback={<EditorSkeleton />}>
  <TipTapEditor />
</Suspense>
```

#### **Virtual Scrolling**
- **Document Lists**: Virtualize when >100 documents
- **Long Documents**: Implement virtual scrolling for >10k words
- **Suggestion Lists**: Virtualize grammar/style suggestion panels

### Image Optimization

#### **Next.js Image Component**
```typescript
import Image from 'next/image';

// Always use Next.js Image for optimization
<Image
  src="/avatar.jpg"
  alt="User avatar"
  width={40}
  height={40}
  className="rounded-full"
  priority={false} // Only true for above-fold images
/>
```

---

## Error Handling UI Patterns

### Error Boundaries

#### **Global Error Boundary**
```typescript
const ErrorFallback = ({ error, resetError }: ErrorFallbackProps) => (
  <div className="min-h-screen flex items-center justify-center">
    <div className="text-center">
      <h2 className="text-xl font-semibold mb-4">Something went wrong</h2>
      <p className="text-gray-600 mb-4">
        We're sorry for the inconvenience. Please try again.
      </p>
      <button onClick={resetError} className="primary-button">
        Try Again
      </button>
    </div>
  </div>
);
```

#### **Component-Level Errors**
- **Graceful Degradation**: Show simplified version if component fails
- **User Communication**: Clear, non-technical error messages
- **Recovery Options**: Always provide a way to retry or continue
- **Context Preservation**: Maintain user's work when possible

---

## Testing UI Components

### Visual Regression Testing

#### **Component Testing Strategy**
```typescript
// Example Storybook story for visual testing
export const DocumentCardStates = {
  render: () => (
    <div className="grid grid-cols-2 gap-4">
      <DocumentCard {...defaultProps} />
      <DocumentCard {...defaultProps} isLoading />
      <DocumentCard {...defaultProps} hasError />
      <DocumentCard {...defaultProps} isSelected />
    </div>
  ),
};
```

### Accessibility Testing

#### **Automated Testing**
- **axe-core**: Automated accessibility testing in CI/CD
- **Lighthouse**: Performance and accessibility audits
- **Screen Reader Testing**: Manual testing with NVDA/JAWS
- **Keyboard Navigation**: Ensure all functionality is keyboard accessible

---

*These UI rules ensure consistent, accessible, and performant design across all GramAI interfaces while maintaining focus on the core writing experience.*

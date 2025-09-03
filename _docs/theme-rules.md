# Theme Rules & Design System

This document defines the complete visual design system for GramAI, including colors, typography, spacing, and component styling rules for both soft neumorphic dashboard elements and glassmorphic AI panels.

---

## Design System Overview

### Visual Style Hierarchy
1. **Dashboard & Navigation**: Soft Neumorphism
2. **Text Editor**: Clean Minimalism  
3. **AI Enhancement Features**: Glassmorphism
4. **Forms & Authentication**: Clean Minimalism with subtle neumorphic accents

### Theme Modes
- **Light Mode**: Primary theme for academic environments
- **Dark Mode**: Reduced eye strain for extended writing sessions
- **System**: Automatically follows user's system preference

---

## Color System

### Base Color Palette

#### **Light Mode Colors**
```css
:root {
  /* Neutral Base Colors */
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
  
  /* Semantic Colors */
  --color-background: var(--color-white);
  --color-foreground: var(--color-gray-900);
  --color-muted: var(--color-gray-100);
  --color-muted-foreground: var(--color-gray-500);
  --color-border: var(--color-gray-200);
  --color-input: var(--color-white);
  
  /* Primary Brand Colors */
  --color-primary: #2563eb;      /* Blue-600 */
  --color-primary-hover: #1d4ed8; /* Blue-700 */
  --color-primary-active: #1e40af; /* Blue-800 */
  --color-primary-foreground: var(--color-white);
  
  /* Secondary Colors */
  --color-secondary: var(--color-gray-100);
  --color-secondary-hover: var(--color-gray-200);
  --color-secondary-foreground: var(--color-gray-900);
}
```

#### **Dark Mode Colors**
```css
[data-theme="dark"] {
  /* Neutral Base Colors */
  --color-background: #0f0f0f;
  --color-foreground: #fafafa;
  --color-muted: #1a1a1a;
  --color-muted-foreground: #a1a1aa;
  --color-border: #2a2a2a;
  --color-input: #1a1a1a;
  
  /* Primary Brand Colors */
  --color-primary: #3b82f6;      /* Blue-500 */
  --color-primary-hover: #2563eb; /* Blue-600 */
  --color-primary-active: #1d4ed8; /* Blue-700 */
  --color-primary-foreground: var(--color-white);
  
  /* Secondary Colors */
  --color-secondary: #1a1a1a;
  --color-secondary-hover: #2a2a2a;
  --color-secondary-foreground: var(--color-foreground);
}
```

### Semantic Color System

#### **Writing Assistance Colors**
```css
:root {
  /* Grammar & Spell Check Colors */
  --color-error-spelling: #ef4444;    /* Red-500 */
  --color-error-grammar: #3b82f6;     /* Blue-500 */
  --color-suggestion-style: #f59e0b;  /* Amber-500 */
  --color-ai-enhancement: #8b5cf6;    /* Violet-500 */
  --color-success-accepted: #10b981;  /* Emerald-500 */
  
  /* State Colors */
  --color-success: #10b981;           /* Emerald-500 */
  --color-warning: #f59e0b;           /* Amber-500 */
  --color-error: #ef4444;             /* Red-500 */
  --color-info: #3b82f6;              /* Blue-500 */
}

[data-theme="dark"] {
  /* Adjusted for dark mode contrast */
  --color-error-spelling: #f87171;    /* Red-400 */
  --color-error-grammar: #60a5fa;     /* Blue-400 */
  --color-suggestion-style: #fbbf24;  /* Amber-400 */
  --color-ai-enhancement: #a78bfa;    /* Violet-400 */
  --color-success-accepted: #34d399;  /* Emerald-400 */
  
  --color-success: #34d399;
  --color-warning: #fbbf24;
  --color-error: #f87171;
  --color-info: #60a5fa;
}
```

### Neumorphic Shadow System

#### **Light Mode Shadows**
```css
:root {
  /* Neumorphic Shadows for Light Mode */
  --shadow-neumorphic-raised: 8px 8px 16px #d1d9e6, -8px -8px 16px #ffffff;
  --shadow-neumorphic-pressed: inset 8px 8px 16px #d1d9e6, inset -8px -8px 16px #ffffff;
  --shadow-neumorphic-hover: 4px 4px 8px #d1d9e6, -4px -4px 8px #ffffff;
  --shadow-neumorphic-subtle: 2px 2px 4px #d1d9e6, -2px -2px 4px #ffffff;
  
  /* Standard Shadows */
  --shadow-sm: 0 1px 2px 0 rgb(0 0 0 / 0.05);
  --shadow-md: 0 4px 6px -1px rgb(0 0 0 / 0.1), 0 2px 4px -2px rgb(0 0 0 / 0.1);
  --shadow-lg: 0 10px 15px -3px rgb(0 0 0 / 0.1), 0 4px 6px -4px rgb(0 0 0 / 0.1);
  --shadow-xl: 0 20px 25px -5px rgb(0 0 0 / 0.1), 0 8px 10px -6px rgb(0 0 0 / 0.1);
}
```

#### **Dark Mode Shadows**
```css
[data-theme="dark"] {
  /* Neumorphic Shadows for Dark Mode */
  --shadow-neumorphic-raised: 8px 8px 16px #0a0a0a, -8px -8px 16px #2a2a2a;
  --shadow-neumorphic-pressed: inset 8px 8px 16px #0a0a0a, inset -8px -8px 16px #2a2a2a;
  --shadow-neumorphic-hover: 4px 4px 8px #0a0a0a, -4px -4px 8px #2a2a2a;
  --shadow-neumorphic-subtle: 2px 2px 4px #0a0a0a, -2px -2px 4px #2a2a2a;
  
  /* Standard Shadows - Enhanced for dark mode */
  --shadow-sm: 0 1px 2px 0 rgb(0 0 0 / 0.3);
  --shadow-md: 0 4px 6px -1px rgb(0 0 0 / 0.3), 0 2px 4px -2px rgb(0 0 0 / 0.3);
  --shadow-lg: 0 10px 15px -3px rgb(0 0 0 / 0.3), 0 4px 6px -4px rgb(0 0 0 / 0.3);
  --shadow-xl: 0 20px 25px -5px rgb(0 0 0 / 0.3), 0 8px 10px -6px rgb(0 0 0 / 0.3);
}
```

### Glassmorphic Effect System

#### **Glassmorphic Backgrounds**
```css
:root {
  /* Glassmorphic Backgrounds */
  --glass-primary: rgba(255, 255, 255, 0.8);
  --glass-secondary: rgba(255, 255, 255, 0.6);
  --glass-tertiary: rgba(255, 255, 255, 0.4);
  
  /* Glassmorphic Borders */
  --glass-border-primary: rgba(255, 255, 255, 0.3);
  --glass-border-secondary: rgba(255, 255, 255, 0.2);
  
  /* Backdrop Blur */
  --blur-sm: blur(4px);
  --blur-md: blur(8px);
  --blur-lg: blur(16px);
  --blur-xl: blur(24px);
}

[data-theme="dark"] {
  /* Dark Mode Glassmorphic Backgrounds */
  --glass-primary: rgba(15, 15, 15, 0.8);
  --glass-secondary: rgba(15, 15, 15, 0.6);
  --glass-tertiary: rgba(15, 15, 15, 0.4);
  
  /* Dark Mode Glassmorphic Borders */
  --glass-border-primary: rgba(255, 255, 255, 0.1);
  --glass-border-secondary: rgba(255, 255, 255, 0.05);
}
```

---

## Typography System

### Font Stack
```css
:root {
  /* Primary Font Stack */
  --font-sans: 'Inter', -apple-system, BlinkMacSystemFont, 'Segoe UI', 
               Roboto, 'Helvetica Neue', Arial, sans-serif;
  
  /* Document Content Font */
  --font-serif: 'Crimson Text', Georgia, 'Times New Roman', serif;
  
  /* Code Font */
  --font-mono: 'JetBrains Mono', 'Fira Code', 'SF Mono', Monaco, 
               'Cascadia Code', 'Roboto Mono', Consolas, 
               'Liberation Mono', monospace;
}
```

### Type Scale
```css
:root {
  /* Font Sizes */
  --text-xs: 0.75rem;     /* 12px */
  --text-sm: 0.875rem;    /* 14px */
  --text-base: 1rem;      /* 16px */
  --text-lg: 1.125rem;    /* 18px */
  --text-xl: 1.25rem;     /* 20px */
  --text-2xl: 1.5rem;     /* 24px */
  --text-3xl: 1.875rem;   /* 30px */
  --text-4xl: 2.25rem;    /* 36px */
  --text-5xl: 3rem;       /* 48px */
  
  /* Line Heights */
  --leading-tight: 1.25;
  --leading-snug: 1.375;
  --leading-normal: 1.5;
  --leading-relaxed: 1.625;
  --leading-loose: 2;
  
  /* Font Weights */
  --font-light: 300;
  --font-normal: 400;
  --font-medium: 500;
  --font-semibold: 600;
  --font-bold: 700;
  --font-extrabold: 800;
}
```

### Typography Classes
```css
/* Heading Styles */
.heading-1 {
  font-size: var(--text-4xl);
  font-weight: var(--font-bold);
  line-height: var(--leading-tight);
  letter-spacing: -0.025em;
}

.heading-2 {
  font-size: var(--text-3xl);
  font-weight: var(--font-semibold);
  line-height: var(--leading-tight);
  letter-spacing: -0.025em;
}

.heading-3 {
  font-size: var(--text-2xl);
  font-weight: var(--font-semibold);
  line-height: var(--leading-snug);
}

/* Body Text Styles */
.body-large {
  font-size: var(--text-lg);
  line-height: var(--leading-relaxed);
}

.body-base {
  font-size: var(--text-base);
  line-height: var(--leading-normal);
}

.body-small {
  font-size: var(--text-sm);
  line-height: var(--leading-normal);
}

/* UI Text Styles */
.ui-label {
  font-size: var(--text-sm);
  font-weight: var(--font-medium);
  line-height: var(--leading-normal);
}

.ui-caption {
  font-size: var(--text-xs);
  line-height: var(--leading-normal);
  color: var(--color-muted-foreground);
}
```

---

## Spacing System

### Space Scale
```css
:root {
  /* Spacing Scale */
  --space-0: 0;
  --space-px: 1px;
  --space-0-5: 0.125rem;  /* 2px */
  --space-1: 0.25rem;     /* 4px */
  --space-1-5: 0.375rem;  /* 6px */
  --space-2: 0.5rem;      /* 8px */
  --space-2-5: 0.625rem;  /* 10px */
  --space-3: 0.75rem;     /* 12px */
  --space-3-5: 0.875rem;  /* 14px */
  --space-4: 1rem;        /* 16px */
  --space-5: 1.25rem;     /* 20px */
  --space-6: 1.5rem;      /* 24px */
  --space-7: 1.75rem;     /* 28px */
  --space-8: 2rem;        /* 32px */
  --space-9: 2.25rem;     /* 36px */
  --space-10: 2.5rem;     /* 40px */
  --space-11: 2.75rem;    /* 44px */
  --space-12: 3rem;       /* 48px */
  --space-14: 3.5rem;     /* 56px */
  --space-16: 4rem;       /* 64px */
  --space-20: 5rem;       /* 80px */
  --space-24: 6rem;       /* 96px */
  --space-32: 8rem;       /* 128px */
}
```

### Layout Spacing Rules
```css
/* Component Spacing */
.component-padding {
  padding: var(--space-6); /* 24px standard component padding */
}

.component-margin {
  margin-bottom: var(--space-6); /* 24px standard component margin */
}

/* Section Spacing */
.section-padding {
  padding: var(--space-12) var(--space-6); /* 48px vertical, 24px horizontal */
}

.section-margin {
  margin-bottom: var(--space-16); /* 64px between major sections */
}

/* Content Spacing */
.content-spacing > * + * {
  margin-top: var(--space-4); /* 16px between content elements */
}

.tight-spacing > * + * {
  margin-top: var(--space-2); /* 8px for tight layouts */
}

.loose-spacing > * + * {
  margin-top: var(--space-8); /* 32px for loose layouts */
}
```

---

## Component Style Definitions

### Dashboard Components (Soft Neumorphism)

#### **Document Cards**
```css
.document-card {
  background: var(--color-background);
  border-radius: 16px;
  padding: var(--space-6);
  box-shadow: var(--shadow-neumorphic-raised);
  transition: all 200ms ease-out;
  border: 1px solid var(--color-border);
}

.document-card:hover {
  box-shadow: var(--shadow-neumorphic-hover);
  transform: translateY(-1px);
}

.document-card:active {
  box-shadow: var(--shadow-neumorphic-pressed);
  transform: translateY(0);
}

.document-card-selected {
  box-shadow: var(--shadow-neumorphic-pressed);
  border-color: var(--color-primary);
}
```

#### **Navigation Buttons**
```css
.nav-button {
  background: var(--color-muted);
  border: none;
  border-radius: 12px;
  padding: var(--space-3) var(--space-4);
  box-shadow: var(--shadow-neumorphic-subtle);
  transition: all 150ms ease-out;
  color: var(--color-foreground);
}

.nav-button:hover {
  box-shadow: var(--shadow-neumorphic-hover);
}

.nav-button:active {
  box-shadow: var(--shadow-neumorphic-pressed);
}

.nav-button-active {
  background: var(--color-primary);
  color: var(--color-primary-foreground);
  box-shadow: var(--shadow-neumorphic-pressed);
}
```

#### **Sidebar Container**
```css
.sidebar {
  background: var(--color-muted);
  border-right: 1px solid var(--color-border);
  box-shadow: var(--shadow-neumorphic-raised);
  width: 256px;
  height: 100vh;
  overflow-y: auto;
}

.sidebar-section {
  padding: var(--space-4);
  border-bottom: 1px solid var(--color-border);
}

.sidebar-item {
  padding: var(--space-2) var(--space-3);
  border-radius: 8px;
  margin-bottom: var(--space-1);
  transition: all 150ms ease-out;
}

.sidebar-item:hover {
  background: var(--color-secondary-hover);
}

.sidebar-item-active {
  background: var(--color-primary);
  color: var(--color-primary-foreground);
  box-shadow: var(--shadow-neumorphic-subtle);
}
```

### Editor Components (Clean Minimalism)

#### **Editor Container**
```css
.editor-container {
  background: var(--color-background);
  min-height: 100vh;
  padding: var(--space-8);
  max-width: 1024px;
  margin: 0 auto;
}

.editor-header {
  display: flex;
  align-items: center;
  justify-content: between;
  margin-bottom: var(--space-8);
  padding-bottom: var(--space-4);
  border-bottom: 1px solid var(--color-border);
}

.editor-title {
  font-size: var(--text-2xl);
  font-weight: var(--font-semibold);
  color: var(--color-foreground);
  background: transparent;
  border: none;
  outline: none;
  width: 100%;
}

.editor-title:focus {
  color: var(--color-primary);
}
```

#### **Editor Content Area**
```css
.editor-content {
  font-family: var(--font-serif);
  font-size: var(--text-lg);
  line-height: var(--leading-relaxed);
  color: var(--color-foreground);
  outline: none;
  min-height: 60vh;
}

.editor-content p {
  margin-bottom: var(--space-4);
}

.editor-content h1,
.editor-content h2,
.editor-content h3 {
  font-family: var(--font-sans);
  font-weight: var(--font-semibold);
  margin-top: var(--space-8);
  margin-bottom: var(--space-4);
}

/* Suggestion Highlights */
.suggestion-spelling {
  text-decoration: underline;
  text-decoration-color: var(--color-error-spelling);
  text-decoration-style: wavy;
  text-decoration-thickness: 2px;
  text-underline-offset: 2px;
}

.suggestion-grammar {
  text-decoration: underline;
  text-decoration-color: var(--color-error-grammar);
  text-decoration-thickness: 2px;
  text-underline-offset: 2px;
}

.suggestion-style {
  background: color-mix(in srgb, var(--color-suggestion-style) 20%, transparent);
  border-bottom: 2px solid var(--color-suggestion-style);
  border-radius: 2px;
  padding: 0 2px;
}
```

### AI Enhancement Components (Glassmorphism)

#### **AI Suggestion Panel**
```css
.ai-suggestion-panel {
  background: var(--glass-primary);
  backdrop-filter: var(--blur-md);
  border: 1px solid var(--glass-border-primary);
  border-radius: 12px;
  padding: var(--space-4);
  box-shadow: var(--shadow-lg);
  position: fixed;
  z-index: 50;
  max-width: 320px;
}

.ai-suggestion-header {
  display: flex;
  align-items: center;
  justify-content: between;
  margin-bottom: var(--space-3);
}

.ai-suggestion-title {
  font-size: var(--text-sm);
  font-weight: var(--font-semibold);
  color: var(--color-foreground);
}

.ai-suggestion-content {
  font-size: var(--text-sm);
  line-height: var(--leading-normal);
  color: var(--color-muted-foreground);
  margin-bottom: var(--space-4);
}

.ai-suggestion-actions {
  display: flex;
  gap: var(--space-2);
}
```

#### **AI Mode Selector**
```css
.ai-mode-selector {
  display: flex;
  background: var(--glass-secondary);
  backdrop-filter: var(--blur-sm);
  border: 1px solid var(--glass-border-secondary);
  border-radius: 24px;
  padding: var(--space-1);
  gap: var(--space-1);
}

.ai-mode-button {
  background: transparent;
  border: none;
  border-radius: 20px;
  padding: var(--space-2) var(--space-4);
  font-size: var(--text-sm);
  font-weight: var(--font-medium);
  color: var(--color-muted-foreground);
  transition: all 200ms ease-out;
  cursor: pointer;
}

.ai-mode-button:hover {
  background: var(--glass-tertiary);
  color: var(--color-foreground);
}

.ai-mode-button-active {
  background: var(--color-primary);
  color: var(--color-primary-foreground);
  box-shadow: var(--shadow-sm);
}
```

#### **AI Loading States**
```css
.ai-loading-indicator {
  background: var(--glass-primary);
  backdrop-filter: var(--blur-md);
  border: 1px solid var(--glass-border-primary);
  border-radius: 8px;
  padding: var(--space-3);
  display: flex;
  align-items: center;
  gap: var(--space-2);
}

.ai-loading-spinner {
  width: 16px;
  height: 16px;
  border: 2px solid var(--color-muted-foreground);
  border-top-color: var(--color-primary);
  border-radius: 50%;
  animation: spin 1s linear infinite;
}

@keyframes spin {
  to { transform: rotate(360deg); }
}

.ai-loading-text {
  font-size: var(--text-sm);
  color: var(--color-muted-foreground);
}
```

---

## Button System

### Button Variants

#### **Primary Buttons**
```css
.button-primary {
  background: var(--color-primary);
  color: var(--color-primary-foreground);
  border: none;
  border-radius: 8px;
  padding: var(--space-3) var(--space-6);
  font-size: var(--text-sm);
  font-weight: var(--font-medium);
  transition: all 150ms ease-out;
  cursor: pointer;
  display: inline-flex;
  align-items: center;
  justify-content: center;
  gap: var(--space-2);
}

.button-primary:hover {
  background: var(--color-primary-hover);
  transform: translateY(-1px);
  box-shadow: var(--shadow-md);
}

.button-primary:active {
  background: var(--color-primary-active);
  transform: translateY(0);
  box-shadow: var(--shadow-sm);
}

.button-primary:disabled {
  background: var(--color-muted);
  color: var(--color-muted-foreground);
  cursor: not-allowed;
  transform: none;
  box-shadow: none;
}
```

#### **Secondary Buttons (Neumorphic)**
```css
.button-secondary {
  background: var(--color-muted);
  color: var(--color-foreground);
  border: 1px solid var(--color-border);
  border-radius: 8px;
  padding: var(--space-3) var(--space-6);
  font-size: var(--text-sm);
  font-weight: var(--font-medium);
  box-shadow: var(--shadow-neumorphic-subtle);
  transition: all 150ms ease-out;
  cursor: pointer;
}

.button-secondary:hover {
  background: var(--color-secondary-hover);
  box-shadow: var(--shadow-neumorphic-hover);
}

.button-secondary:active {
  box-shadow: var(--shadow-neumorphic-pressed);
}
```

#### **Ghost Buttons (Glassmorphic)**
```css
.button-ghost {
  background: var(--glass-tertiary);
  backdrop-filter: var(--blur-sm);
  color: var(--color-foreground);
  border: 1px solid var(--glass-border-secondary);
  border-radius: 8px;
  padding: var(--space-3) var(--space-6);
  font-size: var(--text-sm);
  font-weight: var(--font-medium);
  transition: all 150ms ease-out;
  cursor: pointer;
}

.button-ghost:hover {
  background: var(--glass-secondary);
  border-color: var(--glass-border-primary);
}
```

### Button Sizes
```css
.button-sm {
  padding: var(--space-2) var(--space-4);
  font-size: var(--text-xs);
}

.button-base {
  padding: var(--space-3) var(--space-6);
  font-size: var(--text-sm);
}

.button-lg {
  padding: var(--space-4) var(--space-8);
  font-size: var(--text-base);
}
```

---

## Form Components

### Input Fields
```css
.input-field {
  background: var(--color-input);
  border: 1px solid var(--color-border);
  border-radius: 8px;
  padding: var(--space-3) var(--space-4);
  font-size: var(--text-base);
  color: var(--color-foreground);
  transition: all 150ms ease-out;
  width: 100%;
}

.input-field:focus {
  outline: none;
  border-color: var(--color-primary);
  box-shadow: 0 0 0 3px color-mix(in srgb, var(--color-primary) 20%, transparent);
}

.input-field::placeholder {
  color: var(--color-muted-foreground);
}

/* Neumorphic Input Variant */
.input-neumorphic {
  background: var(--color-muted);
  border: none;
  box-shadow: var(--shadow-neumorphic-pressed);
}

.input-neumorphic:focus {
  box-shadow: var(--shadow-neumorphic-pressed), 
              0 0 0 3px color-mix(in srgb, var(--color-primary) 20%, transparent);
}
```

### Form Labels
```css
.form-label {
  display: block;
  font-size: var(--text-sm);
  font-weight: var(--font-medium);
  color: var(--color-foreground);
  margin-bottom: var(--space-2);
}

.form-label-required::after {
  content: " *";
  color: var(--color-error);
}
```

---

## Animation & Transition System

### Transition Durations
```css
:root {
  --duration-fast: 100ms;
  --duration-normal: 150ms;
  --duration-slow: 200ms;
  --duration-slower: 300ms;
  
  --easing-ease-out: cubic-bezier(0, 0, 0.2, 1);
  --easing-ease-in: cubic-bezier(0.4, 0, 1, 1);
  --easing-ease-in-out: cubic-bezier(0.4, 0, 0.2, 1);
}
```

### Common Animations
```css
/* Fade In Animation */
@keyframes fadeIn {
  from { opacity: 0; }
  to { opacity: 1; }
}

.animate-fade-in {
  animation: fadeIn var(--duration-normal) var(--easing-ease-out);
}

/* Slide In Animation */
@keyframes slideInUp {
  from { 
    opacity: 0; 
    transform: translateY(16px); 
  }
  to { 
    opacity: 1; 
    transform: translateY(0); 
  }
}

.animate-slide-in-up {
  animation: slideInUp var(--duration-slow) var(--easing-ease-out);
}

/* Pulse Animation for Loading States */
@keyframes pulse {
  0%, 100% { opacity: 1; }
  50% { opacity: 0.5; }
}

.animate-pulse {
  animation: pulse 2s var(--easing-ease-in-out) infinite;
}
```

---

## Responsive Design Tokens

### Breakpoint-Specific Values
```css
/* Mobile First Responsive Spacing */
.responsive-padding {
  padding: var(--space-4);
}

@media (min-width: 640px) {
  .responsive-padding {
    padding: var(--space-6);
  }
}

@media (min-width: 1024px) {
  .responsive-padding {
    padding: var(--space-8);
  }
}

/* Responsive Typography */
.responsive-heading {
  font-size: var(--text-2xl);
  line-height: var(--leading-tight);
}

@media (min-width: 640px) {
  .responsive-heading {
    font-size: var(--text-3xl);
  }
}

@media (min-width: 1024px) {
  .responsive-heading {
    font-size: var(--text-4xl);
  }
}
```

---

## Implementation Guidelines

### CSS Custom Properties Usage
```css
/* Always use CSS custom properties for theme values */
.component {
  background: var(--color-background);
  color: var(--color-foreground);
  padding: var(--space-4);
  border-radius: var(--radius-md);
}

/* Use color-mix for transparent variations */
.component-hover {
  background: color-mix(in srgb, var(--color-primary) 10%, transparent);
}
```

### Tailwind CSS Integration
```javascript
// tailwind.config.js
module.exports = {
  theme: {
    extend: {
      colors: {
        primary: 'hsl(var(--color-primary))',
        secondary: 'hsl(var(--color-secondary))',
        // ... other colors
      },
      fontFamily: {
        sans: 'var(--font-sans)',
        serif: 'var(--font-serif)',
        mono: 'var(--font-mono)',
      },
      spacing: {
        '0.5': 'var(--space-0-5)',
        '1': 'var(--space-1)',
        // ... other spacing values
      },
      boxShadow: {
        'neumorphic-raised': 'var(--shadow-neumorphic-raised)',
        'neumorphic-pressed': 'var(--shadow-neumorphic-pressed)',
        // ... other shadows
      },
    },
  },
};
```

---

*This comprehensive theme system ensures consistent visual design across all GramAI components while supporting both soft neumorphic dashboard elements and glassmorphic AI enhancement features.*

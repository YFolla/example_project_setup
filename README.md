# GramAI - Next-Generation AI Writing Assistant

> **A modern, AI-powered writing assistant designed specifically for students, built with cutting-edge technology and AI-first principles.**

GramAI transforms the traditional writing experience by combining real-time grammar checking with advanced AI-driven suggestions, intelligent content generation, and personalized writing recommendations that adapt to academic writing standards.

---

## 🎯 Project Overview

GramAI is a **speed build challenge** to create a fully functional Grammarly clone, then enhance it with advanced AI-driven features that surpass existing writing tools. The project leverages modern AI development tools and methodologies to deliver a next-generation writing assistant.

### Development Phases

**🔧 Phase 1: Core Clone**
- Real-time grammar and spell checking
- Basic style suggestions and readability analysis
- Clean, responsive text editor interface
- User authentication and document management

**🤖 Phase 2: AI Enhancement**
- Context-aware suggestions powered by large language models
- Personalized writing recommendations based on user goals
- Advanced style analysis beyond rule-based corrections
- Intelligent content generation and improvement suggestions

### Target Users
- **Primary**: Students (academic writing focus)
- **Platform**: Web-based application
- **Access Model**: Free for all core features

---

## ✨ Key Features

### 📝 Writing Assistance
- **Real-time Grammar & Spell Checking** with LanguageTool integration
- **AI-Powered Suggestions** with context-aware recommendations
- **Multiple Writing Modes**: General, Creative, Scholar, Professional
- **Style Analysis** with academic writing standards
- **Content Generation** for essays, research papers, and creative writing

### 🗂️ Document Management
- **Smart Organization** with folders and tagging system
- **Document Import/Export** supporting .docx and PDF formats
- **Auto-save Functionality** with version history
- **Advanced Search** with content and metadata filtering
- **Document Templates** for common academic formats

### 🎨 User Experience
- **Clean, Distraction-Free Editor** optimized for long-form writing
- **Responsive Design** with mobile and desktop optimization
- **Dark/Light Theme** with automatic system detection
- **Accessibility Compliant** (WCAG 2.1 AA standards)
- **Progressive Web App** with offline writing capabilities

---

## 🛠️ Technology Stack

### **Frontend**
- **Framework**: Next.js 14+ (App Router)
- **Language**: TypeScript
- **Styling**: Tailwind CSS
- **Components**: Shadcn/ui + Radix UI
- **Editor**: TipTap (ProseMirror)
- **State Management**: Redux Toolkit

### **Backend & Infrastructure**
- **Database**: Supabase (PostgreSQL)
- **Authentication**: Supabase Auth
- **File Storage**: Supabase Storage + Uploadthing
- **AI Integration**: Vercel AI SDK
- **Grammar Checking**: LanguageTool API

### **Development & Deployment**
- **Package Manager**: pnpm
- **Deployment**: Vercel
- **Analytics**: Vercel Analytics
- **Testing**: Vitest + Playwright
- **Code Quality**: ESLint + Prettier + Husky

---

## 🏗️ Project Architecture

### Directory Structure
```
GramAI/
├── _docs/                    # Project documentation
├── app/                      # Next.js 14 App Router
│   ├── (auth)/              # Authentication routes
│   ├── dashboard/           # Main application
│   └── api/                 # API endpoints
├── components/              # React components
│   ├── ui/                  # Shadcn/ui components
│   ├── editor/              # Text editor components
│   ├── dashboard/           # Dashboard components
│   └── ai/                  # AI feature components
├── lib/                     # Core utilities
│   ├── supabase/           # Database client
│   ├── ai/                 # AI integration
│   └── utils/              # Helper functions
├── hooks/                   # Custom React hooks
├── types/                   # TypeScript definitions
└── styles/                  # Global styles
```

### AI-First Design Principles
- **Modular Architecture**: Single-responsibility components and functions
- **Semantic Clarity**: Code readable by both humans and AI tools
- **File Size Limit**: Maximum 500 lines per file for optimal AI compatibility
- **Documentation-Driven**: Comprehensive inline documentation with JSDoc

---

## 🚀 Getting Started

### Prerequisites
- **Node.js** 18+ 
- **pnpm** package manager
- **Supabase** account for database and authentication
- **Vercel** account for deployment
- **LanguageTool API** access for grammar checking

### Environment Setup
```bash
# Clone the repository
git clone <repository-url>
cd GramAI

# Install dependencies
pnpm install

# Set up environment variables
cp .env.example .env.local
# Edit .env.local with your API keys and database URLs

# Set up database
pnpm run db:setup

# Start development server
pnpm run dev
```

### Environment Variables
```bash
# Supabase Configuration
NEXT_PUBLIC_SUPABASE_URL=your_supabase_url
NEXT_PUBLIC_SUPABASE_ANON_KEY=your_supabase_anon_key
SUPABASE_SERVICE_ROLE_KEY=your_service_role_key

# AI Services
OPENAI_API_KEY=your_openai_api_key
LANGUAGETOOL_API_URL=https://api.languagetool.org

# Optional: Uploadthing for file storage
UPLOADTHING_SECRET=your_uploadthing_secret
UPLOADTHING_APP_ID=your_uploadthing_app_id
```

---

## 📋 Development Workflow

### Code Standards
- **TypeScript**: Strict mode enabled with comprehensive type safety
- **ESLint**: Next.js config with custom rules for accessibility and performance
- **Prettier**: Consistent code formatting across the project
- **Husky**: Pre-commit hooks for code quality enforcement

### Naming Conventions
- **Components**: PascalCase (`DocumentCard.tsx`)
- **Hooks**: camelCase with `use` prefix (`useDocuments.ts`)
- **Routes**: kebab-case (`forgot-password/page.tsx`)
- **Constants**: SCREAMING_SNAKE_CASE (`MAX_FILE_SIZE`)

### File Organization
```typescript
/**
 * @fileoverview Document card component for displaying individual documents
 * in the dashboard grid with neumorphic design and interactive features.
 * 
 * Features:
 * - Document preview with metadata
 * - Hover effects and animations
 * - Context menu for document actions
 * - Drag and drop support
 */

import React from 'react';
// Component implementation...
```

### Testing Strategy
- **Unit Tests**: Vitest for component and utility testing
- **Integration Tests**: API routes and database operations
- **E2E Tests**: Playwright for critical user journeys
- **Accessibility Tests**: Automated a11y validation with axe-core

---

## 🎨 Design System

### Theme Architecture
- **Dashboard**: Soft neumorphism with subtle shadows and depth
- **Editor**: Clean minimalism for distraction-free writing
- **AI Features**: Glassmorphism with backdrop blur effects
- **Responsive**: Mobile-first design with touch-friendly interactions

### Color System
```css
/* Semantic Colors */
--color-primary: #2563eb;         /* Primary brand color */
--color-secondary: #64748b;       /* Secondary elements */
--color-success: #10b981;         /* Success states */
--color-warning: #f59e0b;         /* Warning states */
--color-error: #ef4444;           /* Error states */

/* Writing Assistance Colors */
--color-spelling-error: #ef4444;  /* Red for spelling */
--color-grammar-error: #3b82f6;   /* Blue for grammar */
--color-style-suggestion: #f59e0b; /* Yellow for style */
--color-ai-enhancement: #8b5cf6;  /* Purple for AI features */
```

### Component Patterns
- **Composition over Inheritance**: Build complex components from simple ones
- **Accessibility First**: WCAG 2.1 AA compliance built-in
- **Responsive Design**: Mobile-first with progressive enhancement
- **Performance Optimized**: Lazy loading and code splitting

---

## 🔧 Development Commands

```bash
# Development
pnpm run dev              # Start development server
pnpm run build            # Build for production
pnpm run start            # Start production server

# Code Quality
pnpm run lint             # Run ESLint
pnpm run lint:fix         # Fix ESLint issues
pnpm run type-check       # TypeScript type checking
pnpm run format           # Format code with Prettier

# Testing
pnpm run test             # Run all tests
pnpm run test:unit        # Run unit tests
pnpm run test:integration # Run integration tests
pnpm run test:e2e         # Run end-to-end tests
pnpm run test:watch       # Run tests in watch mode

# Database
pnpm run db:setup         # Set up database schema
pnpm run db:seed          # Seed database with sample data
pnpm run db:migrate       # Run database migrations
pnpm run db:reset         # Reset database

# Deployment
pnpm run deploy           # Deploy to Vercel
pnpm run analyze          # Analyze bundle size
```

---

## 📖 Documentation

### Project Documentation
- **[Project Overview](_docs/project-overview.md)**: High-level project goals and phases
- **[User Flow](_docs/user-flow.md)**: Complete user journey mapping
- **[Tech Stack](_docs/tech-stack.md)**: Detailed technology decisions and best practices
- **[Project Rules](_docs/project-rules.md)**: AI-first codebase standards and conventions
- **[UI Rules](_docs/ui-rules.md)**: Design principles and component guidelines
- **[Theme Rules](_docs/theme-rules.md)**: Complete design system and styling guide

### Development Phases
- **[Phase 0: Setup](_docs/phases/phase-0-setup.md)**: Project foundation and infrastructure
- **[Phase 1: MVP](_docs/phases/phase-1-mvp.md)**: Core writing assistant functionality
- **[Phase 2: Enhanced](_docs/phases/phase-2-enhanced.md)**: Advanced features and polish
- **[Phase 3: AI Enhancement](_docs/phases/phase-3-ai-enhancement.md)**: AI-powered features
- **[Phase 4: Production](_docs/phases/phase-4-production.md)**: Production-ready optimization

---

## 🤝 Contributing

### Development Principles
1. **AI-First**: Write code that's readable by both humans and AI tools
2. **Documentation**: Every component and function must have comprehensive documentation
3. **Testing**: All features require unit tests and critical paths need E2E tests
4. **Accessibility**: WCAG 2.1 AA compliance is mandatory
5. **Performance**: Optimize for Core Web Vitals and mobile devices

### Pull Request Process
1. Create feature branch from `main`
2. Implement changes following project conventions
3. Add comprehensive tests for new functionality
4. Update documentation for any API or component changes
5. Ensure all CI checks pass (linting, testing, accessibility)
6. Request review from maintainers

---

## 📊 Performance Targets

### Core Web Vitals
- **First Contentful Paint**: < 1.5s
- **Largest Contentful Paint**: < 2.5s
- **First Input Delay**: < 100ms
- **Cumulative Layout Shift**: < 0.1

### Application Performance
- **Dashboard Load**: < 2s on 3G connection
- **Editor Launch**: < 1s for document editing
- **AI Suggestions**: < 2s response time
- **Grammar Check**: < 500ms for paragraph analysis

---

## 🔒 Security & Privacy

### Security Measures
- **Authentication**: Secure JWT-based authentication with Supabase
- **Data Protection**: Row Level Security (RLS) for all database operations
- **Input Validation**: Comprehensive validation and sanitization
- **HTTPS Only**: All communications encrypted in transit
- **CSRF Protection**: Cross-site request forgery prevention

### Privacy Compliance
- **GDPR Ready**: Data export and deletion capabilities
- **Minimal Data Collection**: Only essential user data stored
- **Transparent Usage**: Clear privacy policy and data handling practices
- **User Control**: Full control over document privacy and sharing

---

## 📄 License

This project is licensed under the MIT License. See the [LICENSE](LICENSE) file for details.

---

## 🙋‍♂️ Support

For questions, issues, or contributions:

- **Documentation**: Check the `_docs/` directory for comprehensive guides
- **Issues**: Create an issue on GitHub with detailed reproduction steps
- **Discussions**: Use GitHub Discussions for feature requests and general questions

---

*Built with ❤️ for students who want to improve their writing with the power of AI.*

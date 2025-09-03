# User Flow Document

**Target Persona**: Students  
**Access Model**: Free for all features  
**Platform**: Web-based (online only)

---

## 1. Initial Landing & Authentication

### First-Time User Journey
1. **Landing Page**: Student arrives at homepage
   - Clear value proposition for academic writing assistance
   - "Get Started" CTA button
   - Option to "Sign In" for returning users

2. **Registration Flow**
   - Email and password signup form
   - Email verification step
   - Redirect to onboarding

3. **Onboarding Carousel** (2-3 frames)
   - Frame 1: Welcome - "Improve your academic writing with AI-powered assistance"
   - Frame 2: Features overview - Real-time grammar checking, style suggestions, AI modes
   - Frame 3: Getting started - "Create your first document or import existing work"

### Returning User Journey
1. **Sign In**
   - Email/password login form
   - "Forgot password" option
   - Direct redirect to dashboard

---

## 2. Dashboard & Document Management

### Main Dashboard
- **Header**: Logo, user profile menu, sign out option
- **Document Grid**: Visual cards showing recent documents
- **Primary Actions**:
  - "New Document" button (prominent)
  - "Import Document" button (.doc/.docx support)
- **Organization**:
  - Folder system in sidebar
  - Search functionality for documents
  - Sort options (recent, alphabetical, date created)

### Document Organization Flow
1. **Creating Folders**
   - Right-click context menu or "New Folder" button
   - Name folder (e.g., "English Essays", "Research Papers")
   
2. **Managing Documents**
   - Drag and drop documents into folders
   - Rename, duplicate, delete options via context menu
   - Move documents between folders

---

## 3. Document Creation & Import

### New Document Flow
1. Click "New Document"
2. Document opens in editor with:
   - Untitled document name (editable)
   - Clean text editor interface
   - AI mode selector (defaulted to "General")

### Import Document Flow
1. Click "Import Document"
2. File picker for .doc/.docx files
3. Document processing indicator
4. Opens imported document in editor
5. Preserves original formatting where possible

---

## 4. Editor Experience (Phase 1: Core Clone)

### Text Editor Interface
- **Clean writing environment** with minimal distractions
- **Document title** at top (editable)
- **Auto-save indicator** (saves every few seconds)
- **Word count** and basic document stats
- **Export options** in menu (PDF, .doc)

### Real-Time Assistance
1. **Grammar & Spell Check**
   - Red underlines for spelling errors
   - Blue underlines for grammar issues
   - Click to see correction suggestions

2. **Style Suggestions**
   - Yellow highlights for style improvements
   - Readability analysis feedback
   - Sentence structure recommendations

3. **Suggestion Interaction**
   - Click underlined text to see suggestions
   - Accept/reject suggestions with single click
   - "Ignore" option for false positives

---

## 5. AI Enhancement Features (Phase 2)

### AI Mode Selection
Located in editor toolbar with 4 modes:
- **General**: Balanced writing assistance
- **Creative**: Enhanced for creative writing, storytelling
- **Scholar**: Academic writing focus, formal tone
- **Professional**: Business/formal communication style

### Enhanced AI Suggestions
1. **Inline Suggestions**
   - Context-aware grammar and style corrections
   - Intelligent rephrasing options
   - Tone and clarity improvements

2. **Sidebar Information Panel**
   - **Triggered by**: Hovering over suggestions
   - **Content**: Detailed explanation of the suggestion
   - **Features**: 
     - Why the change is recommended
     - Alternative suggestions
     - Writing tips related to the issue

3. **Advanced Features**
   - **Content Generation**: Suggest sentence completions
   - **Paragraph Improvement**: Restructure paragraphs for better flow
   - **Goal-Based Recommendations**: Personalized based on writing patterns

---

## 6. Document Management Actions

### Within Editor
- **Save**: Automatic saving with manual save option
- **Export**: 
  - PDF export with formatting preserved
  - .doc export for compatibility
- **Document Settings**: Rename, move to folder
- **Back to Dashboard**: Return to document grid

### Collaboration Preparation (Future)
- Document sharing infrastructure ready
- Version history foundation
- Comment system architecture prepared

---

## 7. User Preferences & Settings

### Profile Settings
- **Account Information**: Email, password change
- **Writing Preferences**: Default AI mode selection
- **Notification Settings**: Email preferences for updates

### Editor Preferences
- **Display Options**: Font size, line spacing
- **Assistance Level**: Frequency of suggestions
- **Export Defaults**: Preferred format settings

---

## 8. Key User Journeys

### Journey A: New Student Essay
1. Sign in → Dashboard
2. Create new document → "English Essay Draft"
3. Select "Scholar" AI mode
4. Write essay with real-time grammar/style assistance
5. Review AI suggestions in sidebar
6. Export as PDF for submission

### Journey B: Improving Existing Work
1. Sign in → Dashboard
2. Import .docx file from previous assignment
3. Review document with enhanced AI suggestions
4. Accept/reject improvements based on explanations
5. Reorganize content using AI recommendations
6. Export improved version

### Journey C: Creative Writing Project
1. Dashboard → New document
2. Switch to "Creative" AI mode
3. Write story with creative suggestions
4. Use content generation for inspiration
5. Organize in "Creative Writing" folder
6. Export as PDF to share with writing group

---

## 9. Error States & Edge Cases

### Connection Issues
- Offline indicator with limited functionality
- Auto-save queue for when connection returns
- Clear messaging about online-only features

### Import Failures
- Error messages for unsupported formats
- File size limitations clearly communicated
- Fallback options for problematic documents

### AI Service Interruptions
- Graceful degradation to basic grammar checking
- Clear status indicators for AI feature availability
- Queue suggestions for when service returns

---

## 10. Success Metrics & User Goals

### Primary Student Goals
- **Academic Success**: Improve grades through better writing
- **Learning**: Understand grammar and style rules
- **Efficiency**: Faster editing and revision process
- **Confidence**: Feel assured about writing quality

### Feature Connection Map
- **Authentication** → **Dashboard** → **Document Creation/Import**
- **Editor** → **Real-time Assistance** → **AI Enhancement**
- **Document Management** → **Organization** → **Export/Sharing**
- **Onboarding** → **Feature Discovery** → **Ongoing Usage**

---

*This user flow document serves as the foundation for UI/UX design decisions and technical architecture planning for the GramAI project.*

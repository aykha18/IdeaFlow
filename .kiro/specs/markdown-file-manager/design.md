# Design Document

## Overview

IdeaFlow is a SaaS platform that enables developers to quickly create, share, and collaborate on documentation for their app ideas and projects. The platform combines markdown editing, diagram creation, and AI-powered document generation to streamline the process of documenting and sharing development concepts. It features both free public sharing and premium AI-assisted content generation.

## Architecture

The application follows a modern SaaS architecture with microservices and cloud-native design:

```
ideaflow-saas/
├── frontend/
│   ├── src/
│   │   ├── components/
│   │   │   ├── auth/
│   │   │   │   ├── Login.jsx           # Authentication
│   │   │   │   └── Register.jsx        # User registration
│   │   │   ├── editor/
│   │   │   │   ├── MarkdownEditor.jsx  # Rich markdown editor
│   │   │   │   ├── DiagramEditor.jsx   # Mermaid/diagram editor
│   │   │   │   └── AIAssistant.jsx     # AI content generation
│   │   │   ├── sharing/
│   │   │   │   ├── ShareModal.jsx      # Public/private sharing
│   │   │   │   ├── PublicViewer.jsx    # Public document view
│   │   │   │   └── CollabEditor.jsx    # Real-time collaboration
│   │   │   ├── dashboard/
│   │   │   │   ├── ProjectList.jsx     # User's projects
│   │   │   │   ├── Analytics.jsx       # View/share analytics
│   │   │   │   └── Billing.jsx         # Subscription management
│   │   │   └── common/
│   │   │       ├── Header.jsx          # Navigation
│   │   │       └── Sidebar.jsx         # Project navigation
│   │   ├── hooks/
│   │   │   ├── useAuth.js              # Authentication state
│   │   │   ├── useProjects.js          # Project management
│   │   │   ├── useCollaboration.js     # Real-time features
│   │   │   └── useAI.js                # AI integration
│   │   └── services/
│   │       ├── api.js                  # API client
│   │       ├── auth.js                 # Authentication service
│   │       ├── websocket.js            # Real-time communication
│   │       └── ai.js                   # AI service integration
├── backend/
│   ├── src/
│   │   ├── routes/
│   │   │   ├── auth.js                 # Authentication endpoints
│   │   │   ├── projects.js             # Project CRUD
│   │   │   ├── documents.js            # Document management
│   │   │   ├── sharing.js              # Public/private sharing
│   │   │   ├── collaboration.js        # Real-time collaboration
│   │   │   ├── ai.js                   # AI content generation
│   │   │   └── billing.js              # Subscription management
│   │   ├── middleware/
│   │   │   ├── auth.js                 # JWT authentication
│   │   │   ├── rateLimit.js            # API rate limiting
│   │   │   ├── subscription.js         # Feature access control
│   │   │   └── validation.js           # Input validation
│   │   ├── services/
│   │   │   ├── userService.js          # User management
│   │   │   ├── projectService.js       # Project operations
│   │   │   ├── documentService.js      # Document processing
│   │   │   ├── sharingService.js       # Share link management
│   │   │   ├── aiService.js            # AI integration
│   │   │   └── billingService.js       # Stripe integration
│   │   ├── models/
│   │   │   ├── User.js                 # User schema
│   │   │   ├── Project.js              # Project schema
│   │   │   ├── Document.js             # Document schema
│   │   │   └── ShareLink.js            # Share link schema
│   │   └── database/
│   │       ├── connection.js           # Database setup
│   │       └── migrations/             # Schema migrations
├── ai-service/                         # Separate AI microservice
│   ├── src/
│   │   ├── generators/
│   │   │   ├── documentGenerator.js    # AI doc generation
│   │   │   ├── diagramGenerator.js     # AI diagram creation
│   │   │   └── templateGenerator.js    # Smart templates
│   │   └── integrations/
│   │       ├── openai.js               # OpenAI integration
│   │       └── anthropic.js            # Claude integration
└── infrastructure/
    ├── docker/                         # Container configurations
    ├── kubernetes/                     # K8s deployment configs
    └── terraform/                      # Infrastructure as code
```

## Components and Interfaces

### Frontend Components

#### FileExplorer.jsx
- **Purpose**: Display workspace file tree and handle navigation
- **Key Features**:
  - Tree view of all markdown files
  - Search and filter functionality
  - Context menu for file operations
  - Drag and drop support for file organization

#### MarkdownEditor.jsx
- **Purpose**: Provide split-pane editor with live preview
- **Key Features**:
  - Syntax highlighting for markdown
  - Real-time preview pane
  - Auto-save functionality
  - Toolbar with common markdown formatting buttons

#### MarkdownViewer.jsx
- **Purpose**: Display rendered markdown in read-only mode
- **Key Features**:
  - Clean, readable markdown rendering
  - Table of contents generation
  - Print-friendly styling
  - Export functionality (HTML, PDF)

#### FileManager.jsx
- **Purpose**: Handle file creation, deletion, and organization
- **Key Features**:
  - Modal dialogs for file operations
  - Template selection for new files
  - Bulk operations support
  - File validation and error handling

### Backend Services

#### File Service (fileService.js)
- **Purpose**: Handle all file system operations
- **Key Functions**:
  - `createFile(filename, location, content)`: Create new .md files
  - `listFiles(directory)`: Get all .md files with metadata
  - `readFile(filepath)`: Read file contents
  - `updateFile(filepath, content)`: Save file changes
  - `deleteFile(filepath)`: Remove files safely
  - `validateFilename(filename)`: Ensure valid file names

#### Markdown Service (markdownService.js)
- **Purpose**: Process and render markdown content
- **Key Functions**:
  - `parseMarkdown(content)`: Convert markdown to HTML
  - `extractMetadata(content)`: Get frontmatter and document info
  - `generateTOC(content)`: Create table of contents
  - `validateMarkdown(content)`: Check for syntax issues
- **Dependencies**: `marked` for parsing, `highlight.js` for syntax highlighting

### API Endpoints

#### Authentication Routes (/api/auth)
- `POST /api/auth/register`: User registration
- `POST /api/auth/login`: User login
- `POST /api/auth/logout`: User logout
- `GET /api/auth/me`: Get current user
- `POST /api/auth/forgot-password`: Password reset

#### Project Routes (/api/projects)
- `GET /api/projects`: List user's projects
- `POST /api/projects`: Create new project
- `GET /api/projects/:id`: Get project details
- `PUT /api/projects/:id`: Update project
- `DELETE /api/projects/:id`: Delete project

#### Document Routes (/api/documents)
- `GET /api/projects/:projectId/documents`: List project documents
- `POST /api/projects/:projectId/documents`: Create document
- `GET /api/documents/:id`: Get document content
- `PUT /api/documents/:id`: Update document
- `DELETE /api/documents/:id`: Delete document

#### Sharing Routes (/api/sharing)
- `POST /api/documents/:id/share`: Create share link
- `GET /api/documents/:id/share`: Get sharing settings
- `PUT /api/documents/:id/share`: Update sharing settings
- `DELETE /api/documents/:id/share`: Revoke share link
- `GET /api/public/:shareId`: View public document

#### AI Routes (/api/ai) - Premium Feature
- `POST /api/ai/generate-document`: Generate document from idea
- `POST /api/ai/generate-diagram`: Create diagram from description
- `POST /api/ai/improve-content`: Enhance existing content
- `POST /api/ai/suggest-structure`: Suggest document structure

#### Collaboration Routes (/api/collaboration)
- `GET /api/documents/:id/collaborators`: List collaborators
- `POST /api/documents/:id/collaborators`: Add collaborator
- `DELETE /api/documents/:id/collaborators/:userId`: Remove collaborator
- `WebSocket /ws/documents/:id`: Real-time editing

#### Billing Routes (/api/billing)
- `GET /api/billing/subscription`: Get subscription status
- `POST /api/billing/subscribe`: Create subscription
- `POST /api/billing/cancel`: Cancel subscription
- `GET /api/billing/usage`: Get usage statistics

## Data Models

### File Metadata
```javascript
{
  id: string,
  filename: string,
  filepath: string,
  size: number,
  lastModified: Date,
  created: Date,
  isValid: boolean,
  type: 'file' | 'directory'
}
```

### Markdown Document
```javascript
{
  id: string,
  filename: string,
  content: string,
  htmlContent: string,
  metadata: {
    title: string,
    description: string,
    tags: array,
    frontmatter: object
  },
  stats: {
    wordCount: number,
    readingTime: number,
    headings: array
  },
  lastModified: Date
}
```

### User
```javascript
{
  id: string,
  email: string,
  username: string,
  displayName: string,
  avatar: string,
  subscription: {
    plan: 'free' | 'pro' | 'team',
    status: 'active' | 'cancelled' | 'expired',
    expiresAt: Date
  },
  usage: {
    documentsCreated: number,
    aiGenerationsUsed: number,
    storageUsed: number
  },
  createdAt: Date,
  lastLoginAt: Date
}
```

### Project
```javascript
{
  id: string,
  name: string,
  description: string,
  ownerId: string,
  collaborators: array,
  visibility: 'private' | 'public',
  documents: array,
  createdAt: Date,
  updatedAt: Date
}
```

### ShareLink
```javascript
{
  id: string,
  documentId: string,
  shareId: string,
  isPublic: boolean,
  password: string,
  expiresAt: Date,
  viewCount: number,
  createdAt: Date
}
```

### AIGeneration
```javascript
{
  id: string,
  userId: string,
  type: 'document' | 'diagram' | 'improvement',
  prompt: string,
  result: string,
  tokensUsed: number,
  createdAt: Date
}
```

## Error Handling

### Frontend Error Handling
- **Network Errors**: Display retry options and offline indicators
- **Validation Errors**: Real-time form validation with clear messages
- **File Upload Errors**: Progress indicators and error recovery
- **State Management**: Error boundaries to prevent app crashes

### Backend Error Handling
- **File System Errors**: Structured error responses with HTTP status codes
- **Permission Denied**: Clear authorization error messages
- **Invalid Requests**: Input validation with detailed error descriptions
- **Server Errors**: Logging and graceful degradation

### User Experience Errors
- **Loading States**: Skeleton screens and progress indicators
- **Empty States**: Helpful messages when no files exist
- **Unsaved Changes**: Confirmation dialogs before navigation
- **Browser Compatibility**: Graceful fallbacks for older browsers

## Testing Strategy

### Frontend Testing
- **Unit Tests**: Component testing with React Testing Library
- **Integration Tests**: User interaction flows and API integration
- **E2E Tests**: Full user workflows with Cypress or Playwright
- **Visual Tests**: Screenshot testing for UI consistency

### Backend Testing
- **Unit Tests**: Service functions and utility methods
- **Integration Tests**: API endpoints with test database
- **Load Tests**: Performance testing with multiple concurrent users
- **Security Tests**: Input validation and authentication testing

### Manual Testing
- **Cross-browser compatibility**: Chrome, Firefox, Safari, Edge
- **Responsive design**: Mobile and tablet layouts
- **Accessibility**: Screen reader compatibility and keyboard navigation
- **Performance**: Large file handling and real-time preview

## Implementation Considerations

### Frontend Dependencies
- **React**: Modern UI library with hooks and context
- **Next.js**: Full-stack React framework with SSR
- **@monaco-editor/react**: VS Code editor component
- **mermaid**: Diagram rendering library
- **socket.io-client**: Real-time collaboration
- **react-query**: Server state management
- **tailwindcss**: Utility-first CSS framework
- **framer-motion**: Animation library

### Backend Dependencies
- **Express**: Web framework for Node.js
- **Prisma**: Modern database ORM
- **PostgreSQL**: Primary database
- **Redis**: Caching and session storage
- **Socket.io**: Real-time communication
- **Stripe**: Payment processing
- **JWT**: Authentication tokens
- **bcrypt**: Password hashing
- **rate-limiter-flexible**: API rate limiting

### AI Service Dependencies
- **OpenAI API**: GPT models for content generation
- **Anthropic Claude**: Alternative AI model
- **Langchain**: AI workflow orchestration
- **Vector Database**: Embeddings for context

### Performance Optimizations
- **Code Splitting**: Lazy load components and routes
- **Caching**: Browser caching for static assets and API responses
- **Debouncing**: Limit API calls during real-time editing
- **Virtual Scrolling**: Handle large file lists efficiently

### Security Considerations
- **Input Sanitization**: Prevent XSS attacks in markdown content
- **File Path Validation**: Prevent directory traversal attacks
- **Rate Limiting**: Protect against abuse of file operations
- **HTTPS**: Secure communication between client and server

### User Experience
- **Responsive Design**: Mobile-first approach with breakpoints
- **Dark/Light Theme**: User preference with system detection
- **Keyboard Shortcuts**: Power user productivity features
- **Auto-save**: Prevent data loss with periodic saves
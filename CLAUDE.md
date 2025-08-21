# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Overview

This is a modern peer review journal system built with React 19 and Convex, featuring real-time collaboration, automated workflows, Google Scholar integration, and MCP (Model Context Protocol) endpoints for external integrations.

## Core Technologies

- **Frontend**: React 19 + TypeScript + Vite + TailwindCSS
- **Backend**: Convex (reactive database + serverless functions)
- **Authentication**: Convex Auth with username/password
- **Testing**: Jest with React Testing Library
- **Deployment**: Docker + Google Cloud Run

## Common Commands

### Development Workflow
```bash
npm install                    # Install dependencies
npm run dev                   # Start both frontend and backend (parallel)
npm run dev:frontend         # Vite dev server only (port 5173)
npm run dev:backend          # Convex dev server only
```

### Production & Quality Assurance
```bash
npm run build                # Production build
npm run lint                 # TypeScript checks, Convex validation, and build
npm test                     # Run Jest test suite
npm test:watch              # Jest in watch mode
```

### Convex Operations
```bash
npx convex dev              # Initialize and run Convex backend
npx convex deploy --prod    # Deploy to Convex production
npx convex dashboard        # Open Convex dashboard
```

## Architecture

### Database Schema (convex/schema.ts)

**Core Tables**:
- **users**: Authentication (managed by Convex Auth)
- **userData**: Extended user profiles with roles (author/editor/reviewer)
- **manuscripts**: Submitted papers with workflow status
- **articles**: Published articles (separate from manuscripts)
- **reviews**: Peer review assignments and submissions
- **roleRequests**: User role elevation requests

**Workflow Tables**:
- **manuscriptAuthors**: Many-to-many manuscript-author relationships
- **editorialDecisions**: Editorial decision history
- **proofingTasks**: Post-acceptance proofing workflow

**Key Indexes**:
- All tables indexed by primary relationships
- Status-based indexes for workflow queries
- Time-based indexes for chronological operations

### Convex Function Organization

**Public APIs** (convex/*.ts):
- **queries**: Data retrieval (getSubmissions, getReview, getPublishedBySlug)
- **mutations**: Data modification (createManuscript, assignReviewer, submitReview)
- **actions**: External operations (checkForOverdueReviews, notifyUser)
- **crons**: Automated tasks (hourly overdue review checks)

**HTTP Endpoints** (convex/http.ts):
- Health check: `/health`
- MCP API routes: `/mcp/v1/*` (see MCP Integration section)

### Frontend Architecture

**Pages** (src/pages/):
- Role-specific dashboards (Author/Editor/Reviewer)
- Manuscript workflow pages (submission, review, publication)
- Article viewer with Google Scholar meta tags

**Components** (src/components/):
- **ScholarMeta.tsx**: Google Scholar metadata generation
- **RoleSwitcher.tsx**: Multi-role user interface
- Reusable UI components following atomic design

## MCP Integration

The system exposes RESTful endpoints for external integrations via the Model Context Protocol:

### Authentication
- OAuth 2.1 Bearer tokens required
- Rate limiting (100 requests/minute default)
- Environment variable: `MCP_API_TOKEN`

### Endpoints (Base: `/mcp/v1`)

**Manuscript Operations**:
```http
POST /manuscripts              # Submit new manuscript
GET /manuscripts              # Search manuscripts
GET /manuscripts/{id}         # Get manuscript details
POST /manuscripts/{id}/reviewers  # Assign reviewers
POST /manuscripts/{id}/decision   # Editorial decision
POST /manuscripts/{id}/publish    # Publish article
```

**Review Operations**:
```http
PUT /reviews/{id}             # Submit review
```

**Search & Discovery**:
```http
GET /articles/search          # Search published articles
```

### Schema Validation
- Zod schemas for all MCP endpoints (convex/mcp.ts:52-104)
- Input validation with detailed error responses
- Structured response formats with pagination support

## Google Scholar Integration

### ScholarMeta Component
The `ScholarMeta` component automatically generates Highwire Press meta tags for published articles:

**Features**:
- Language detection from abstract text
- Author name parsing (LastName, FirstName format)
- DOI, volume, issue, page number support
- Validation helpers for meta tag compliance

**Usage**:
```tsx
import ScholarMeta from './components/ScholarMeta';

<ScholarMeta 
  article={transformedArticle} 
  baseUrl={window.location.origin} 
/>
```

**Generated Tags**:
- Required: `citation_title`, `citation_author`, `citation_publication_date`, `citation_pdf_url`
- Optional: Volume, issue, DOI, keywords, abstract URL
- Dublin Core fallbacks for broader compatibility

## Development Patterns

### Convex Best Practices
- Always use the new function syntax with args/returns validators
- Include `returns: v.null()` for functions that don't return data
- Use `withIndex` instead of `filter` for database queries
- Implement proper error handling in HTTP actions

### Frontend Patterns
- Role-based routing with authentication guards
- Real-time updates via Convex reactive queries
- Language detection for international content
- PDF handling with react-pdf integration

### Testing Strategy
- Jest configuration with jsdom environment
- Component testing with React Testing Library
- Path mapping for imports (`@/` → `src/`)
- Test files in `__tests__/` directories or `.test.tsx` suffix

## File Storage

- Convex file storage for PDF manuscripts
- Public URL generation via `ctx.storage.getUrl()`
- File metadata access through `_storage` system table
- Integration with ScholarMeta for PDF URLs

## Deployment

### Environment Variables
- `VITE_CONVEX_URL`: Frontend Convex connection
- `CONVEX_DEPLOY_KEY`: Production deployment key
- `MCP_API_TOKEN`: MCP endpoint authentication
- `NODE_ENV`: Environment flag

### CI/CD Pipeline
GitHub Actions workflow:
1. Lint & Test validation
2. Docker image build and push to GHCR
3. Convex production deployment
4. Google Cloud Run deployment

### Manual Deployment
```bash
# Docker
docker build -t ghcr.io/cyan-science/journal-mcp:latest .
docker push ghcr.io/cyan-science/journal-mcp:latest

# Convex
npx convex deploy --prod

# Cloud Run
gcloud run deploy cyan-science-journal \
  --image ghcr.io/cyan-science/journal-mcp:latest \
  --region us-central1 \
  --set-env-vars="VITE_CONVEX_URL=https://your-prod.convex.cloud"
```

## Key Implementation Notes

### Cursor Rules Integration
- Follows Convex development guidelines from `.cursor/rules/convex_rules.mdc`
- Enforces new function syntax and validation patterns
- HTTP endpoint patterns and authentication requirements

### Workflow States
- Manuscripts: `submitted` → `inReview` → `accepted`/`rejected` → `proofing` → `published`
- Reviews: `pending` → `submitted`
- Proofing: `pending` → `completed` → `published`

### Scholar Meta Validation
Use `validateScholarMeta(document)` to check for:
- Missing required tags
- Language consistency issues
- Content-language mismatches
- Duplicate language declarations
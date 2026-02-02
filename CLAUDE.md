# EPUB Reader - Simple Book Reading App

A web-based EPUB/HTML reader with progress tracking. Built with React, Express, Prisma, and PostgreSQL.

## Tech Stack
- **Backend**: Express + TypeScript + Prisma
- **Frontend**: React + TypeScript + Vite
- **Database**: PostgreSQL (files stored as BYTEA)
- **Auth**: JWT
- **Testing**: Jest + Playwright

## Commands

```bash
# Setup
docker-compose up -d                    # Start all services
cd backend && npx prisma generate       # Generate Prisma client
cd backend && npx prisma migrate dev    # Run migrations
cd backend && npx prisma studio         # View database GUI

# Development
npm run dev                             # Start dev server (auto-reload)
npm test                                # Run tests
npm run test:watch                      # Watch mode
npm run test:coverage                   # Coverage report

# Production
docker-compose -f docker-compose.prod.yml build
docker-compose -f docker-compose.prod.yml up -d
```

## Code Style

- **Modular**: Small, single-responsibility functions
- **Clean**: Descriptive names, no magic numbers, strict TypeScript
- **Tested**: Write tests alongside code, minimal mocking
- Use Prettier + ESLint (already configured)
- Domain-driven folders: `/domains/users`, `/domains/books`, `/domains/progress`

## Architecture

```
backend/src/
  domains/          # Feature modules (users, books, progress, auth)
  middleware/       # Auth, error handling, validation
  prisma/           # Schema and migrations
  
frontend/src/
  components/       # React components (Reader, BookList, Upload, Auth)
  services/         # API client
  hooks/            # Custom hooks (useAuth, useBooks, useProgress)
```

## Testing Rules

1. **Use real test database** - No mocking Prisma/DB
2. **Clean before each test** - `await prisma.user.deleteMany()` etc.
3. **Test data in tests** - Don't create shared fixtures
4. Run tests before committing

## Important Notes

### BYTEA Performance (CRITICAL)
**NEVER load fileData in list queries** - it's stored as binary and will kill performance.

```typescript
// ❌ BAD - loads entire file for every book
const books = await prisma.book.findMany({ where: { userId } });

// ✅ GOOD - exclude heavy binary fields
const books = await prisma.book.findMany({
  where: { userId },
  select: { id: true, title: true, author: true, fileType: true }
});

// Only load fileData when serving the actual file
const file = await prisma.book.findUnique({
  where: { id },
  select: { fileData: true, fileType: true }
});
```

### Security
- Max file size: 10MB (enforced in middleware)
- Validate EPUB files (check ZIP structure)
- Sanitize HTML files before storage
- JWT expires in 7 days

### Database
- Files stored as BYTEA (no filesystem storage)
- Prisma handles migrations: `npx prisma migrate dev --name description`
- Test DB runs on port 5433, separate from dev DB

## Project Documentation

For detailed info, see:
- `/docs/architecture.md` - Full system design
- `/docs/api.md` - API endpoints
- `prisma/schema.prisma` - Database schema with comments

## Workflow

1. Plan before coding - describe what you'll do first
2. Write tests alongside implementation
3. Run `npm test` before committing
4. Keep changes focused on one domain at a time

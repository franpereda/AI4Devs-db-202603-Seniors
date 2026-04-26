# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

LTI is a full-stack Talent Tracking System with a React frontend and an Express/TypeScript backend using Prisma ORM with PostgreSQL.

- **Frontend**: http://localhost:3000 (React dev server)
- **Backend**: http://localhost:3010 (Express API)
- **Database**: PostgreSQL on port 5432 (Docker)

## Development Commands

### Start everything

```bash
# 1. Start the database
docker-compose up -d

# 2. Backend (runs ts-node-dev with hot reload)
cd backend && npm install && npm run dev

# 3. Frontend (separate terminal)
cd frontend && npm install && npm start
```

### Backend

```bash
cd backend
npm run dev          # development with hot reload
npm run build        # compile TypeScript to dist/
npm start            # run compiled dist/index.js
npm test             # Jest with ts-jest
npm run start:prod   # build + start in one step
```

### Frontend

```bash
cd frontend
npm start            # React dev server
npm run build        # production build
npm test             # Jest
```

### Database / Prisma

```bash
cd backend
npx prisma migrate dev       # apply pending migrations
npx prisma generate          # regenerate Prisma client after schema changes
npx prisma migrate deploy    # apply migrations in production
```

## Architecture

### Backend — Clean Architecture

```
backend/src/
├── index.ts                          # Express entry, port 3010, Prisma client injected into req
├── routes/candidateRoutes.ts         # Route definitions
├── presentation/controllers/         # HTTP request/response handlers
├── application/
│   ├── services/candidateService.ts  # Business logic
│   ├── services/fileUploadService.ts # CV/resume upload logic (Multer)
│   └── validator.ts                  # Input validation
└── domain/models/                    # Domain models with Prisma save/findOne methods
    ├── Candidate.ts
    ├── Education.ts
    ├── WorkExperience.ts
    └── Resume.ts
```

The Prisma client is instantiated once in `index.ts` and attached to every Express request (`req.prisma`), so domain models and services access the DB through `req.prisma` rather than creating new client instances.

**API endpoints:**
- `POST /candidates` — create candidate with education, work experience, and resume
- `POST /upload` — file upload (CV)
- `GET /` — health check

### Frontend

```
frontend/src/
├── components/   # React components (AddCandidateForm, RecruiterDashboard, FileUploader)
└── services/     # Axios API calls (candidateService.js → backend at :3010)
```

Stack: React 18, TypeScript, React Router 6, Bootstrap 5, React DatePicker.

### Database Schema

```
Candidate (1→many Education, WorkExperience, Resume)
├── id, firstName, lastName, email (unique), phone, address
Education  — institution, title, startDate, endDate
WorkExperience — company, position, description, startDate, endDate
Resume — filePath, fileType, uploadDate
```

Schema lives in `backend/prisma/schema.prisma`. Migrations are in `backend/prisma/migrations/`.

## Environment Setup

Copy or reference `backend/.env`:

```
DB_PASSWORD=...
DB_USER=LTIdbUser
DB_NAME=LTIdb
DB_PORT=5432
DATABASE_URL="postgresql://${DB_USER}:${DB_PASSWORD}@localhost:${DB_PORT}/${DB_NAME}"
```

The `docker-compose.yml` at the project root reads from this `.env` to configure PostgreSQL.

## Testing

Tests live alongside the source files they test:

```
backend/src/application/services/candidateService.test.ts
backend/src/application/validator.test.ts
backend/src/domain/models/Education.test.ts
backend/src/presentation/controllers/candidateController.test.ts
```

Run a single test file:

```bash
cd backend && npx jest src/application/validator.test.ts
```

## Code Quality

Backend uses ESLint + Prettier (single quotes, trailing commas). Config files: `backend/.eslintrc.js`, `backend/.prettierrc`, `backend/tsconfig.json` (ES5 target, strict mode, commonjs).

# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Repository Overview

This repository contains the **PWE (Organization Management Platform)** project — a multi-tenant SaaS for managing organizations, members, events, registrations, attendance, and payments in Myanmar.

**Current status**: Documentation phase. Project specs live in `docs/pwe/`, Claude agent/skill configs in `src/.claude/`. Application code has not been scaffolded yet.

- **Project specs and docs**: `docs/pwe/` (Feature-spec, architecture, API design, database schema, tech stack)
- **Claude config**: `src/.claude/` (agents, skills, rules for scaffolding)
- **CI/CD workflows**: `.github/workflows/` (ci.yml, security.yml)
- **Team agreements**: `working-agreement.md`, `docs/decisions/`

## Repository Structure

```
├── docs/
│   ├── pwe/                      # PWE project specs and documentation
│   │   ├── Feature-spec.md       # 7 features, user stories, acceptance criteria
│   │   ├── architecture.md       # System architecture, container layout, multi-tenancy
│   │   ├── api-design.md         # REST API endpoint reference (base: /api/v1)
│   │   ├── database-schema.md    # PostgreSQL schema with ER diagrams
│   │   ├── tech-stack.md         # Technology choices with rationale
│   │   ├── deployment.md         # Deployment strategy (Linode)
│   │   ├── dev-deployment.md     # Dev/prod environment setup
│   │   ├── security.md           # Security model
│   │   └── pwe-pre-production.txt
│   ├── ARCHITECTURE.md           # Team architecture doc (template)
│   └── decisions/                # Architecture Decision Records
├── src/                          # Claude Code config + future app code
│   ├── .claude/                  # Claude Code configuration
│   │   ├── agents/               # Specialized subagents
│   │   │   ├── backend-api.md    # Backend API development
│   │   │   ├── database.md       # Database/Prisma work
│   │   │   ├── frontend.md       # React frontend development
│   │   │   └── devops.md         # Docker, CI/CD, deployment
│   │   ├── skills/               # Scaffolding skills
│   │   │   ├── scaffold-api.md   # Add API endpoints
│   │   │   ├── scaffold-feature.md # Scaffold new features
│   │   │   └── scaffold-model.md # Add database models
│   │   └── rules/
│   │       └── project-workflow.md # Workflow rules
│   └── README.md                 # src-level readme
├── .github/
│   └── workflows/
│       ├── ci.yml                # Lint, typecheck, test, build
│       └── security.yml          # Gitleaks + Semgrep (advisory)
├── working-agreement.md          # Team practices (GitHub Flow, roles)
├── SETUP.md                      # Initial setup checklist
└── .env.example                  # Environment variable template
```

### Target Application Structure (not yet scaffolded)

```
src/
├── backend/          # Express.js + TypeScript API
│   ├── src/
│   │   ├── config/       # env, database, auth config
│   │   ├── middleware/    # auth, error, tenant, validation
│   │   ├── modules/      # feature modules (org, member, event, etc.)
│   │   │   └── <feature>/
│   │   │       ├── <feature>.routes.ts
│   │   │       ├── <feature>.controller.ts
│   │   │       ├── <feature>.service.ts
│   │   │       ├── <feature>.validation.ts
│   │   │       └── __tests__/
│   │   ├── prisma/       # client instance, middleware
│   │   ├── utils/        # shared helpers
│   │   └── index.ts      # entry point
│   ├── prisma/
│   │   ├── schema.prisma
│   │   └── seed.ts
│   └── Dockerfile
└── frontend/         # React 19 + Vite + Tailwind
    ├── src/
    │   ├── components/   # shared UI components
    │   ├── features/     # feature-specific components/hooks
    │   │   └── <feature>/
    │   ├── hooks/        # shared custom hooks
    │   ├── lib/          # axios instance, utils
    │   ├── pages/        # route-level components
    │   ├── App.tsx
    │   └── main.tsx
    ├── tailwind.config.js
    ├── vite.config.ts
    └── Dockerfile
```

## Tech Stack

- **Runtime**: Node.js 24 LTS
- **Backend**: Express.js 4.x + TypeScript
- **Frontend**: React 19 + Vite 5 + Tailwind CSS 3
- **Database**: PostgreSQL 16 + Prisma 5
- **Auth**: JWT (15min access + 7d refresh in httpOnly cookies) + bcrypt
- **Validation**: Zod (shared schemas frontend + backend)
- **Testing**: Jest + Supertest (backend), Vitest + RTL (frontend)
- **Linting**: ESLint + Prettier
- **Containerization**: Docker + Docker Compose

## Key Commands

> Note: These commands apply once the application code has been scaffolded. Currently no application code exists.

```bash
# Start dev environment
docker compose up

# Run migrations
cd src/apps/backend && npx prisma migrate dev

# Seed database
cd src/apps/backend && npx prisma db seed

# Run backend tests
cd src/apps/backend && npm test

# Run frontend tests
cd src/apps/frontend && npm test

# Type check
cd src/apps/backend && npx tsc --noEmit
cd src/apps/frontend && npx tsc --noEmit
```

## Multi-Tenancy

Every organization gets complete data isolation:
- **Application level**: Prisma middleware auto-filters by `org_id`
- **Database level**: PostgreSQL Row-Level Security (RLS) policies
- **Auth level**: JWT contains `orgId`, middleware enforces access

## Role Hierarchy

- **admin**: Full access to org settings, members, events, payments, reports
- **staff**: Can manage members, events, registrations, attendance
- **member**: Can view events, self-register, view own profile

## CI Workflows

- **ci.yml**: Progressive CI — stays green until you add matching scripts. Runs lint, typecheck, test, build for Node/Python projects.
- **security.yml**: Advisory scans (gitleaks for secrets, semgrep for SAST). Currently non-blocking (`continue-on-error: true`).

Both workflows auto-detect the stack (Node if `package.json` exists, Python if `requirements.txt` or `pyproject.toml` exists).

## Team Practices

- **Git Flow**: Branch off `main` (`feat/...` or `fix/...`), PR, 1 teammate review, merge. No direct push to `main`, no self-merge.
- **PRs**: Keep under ~300 lines. Open Draft PRs early.
- **Decisions**: Record in `docs/decisions/` as numbered ADRs using the Y-statement format.
- **Roles**: Rotate weekly — Anchor (board + main health), Driver/Navigator (pairing), Reviewer of the week.

## Security

- Never commit `.env` files or secrets. Use `.env.example` as a template.
- Real secrets go in GitHub Settings → Secrets and variables → Actions.
- If a key leaks: rotate it immediately (git history keeps it forever).
- Dependabot creates weekly dependency PRs — review and merge regularly.

## Environment Variables

Backend `.env` (never commit):
```
DATABASE_URL=postgresql://...
JWT_SECRET=...
JWT_REFRESH_SECRET=...
PORT=3001
NODE_ENV=development
CORS_ORIGIN=http://localhost:5173
```

Frontend `.env`:
```
VITE_API_URL=http://localhost:3001/api/v1
```

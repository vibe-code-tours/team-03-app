# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

This is a **Vibe Code Tours project starter** - a team collaboration template with CI/CD, security scanning, and GitHub Flow practices baked in. It's designed for small team projects (typically 2-4 developers) working on AI-assisted development.

## Development Commands

### Node.js Stack (when package.json exists)
```bash
npm install              # Install dependencies
npm run dev              # Start development server
npm run lint             # Run ESLint
npm run typecheck        # Run TypeScript type checking
npm test                 # Run tests with Vitest
npm run build            # Build for production
```

### Python Stack (when requirements.txt or pyproject.toml exists)
```bash
pip install -r requirements.txt  # Install dependencies
python -m app                    # Start application
ruff check .                     # Lint with Ruff
pytest                           # Run tests
```

## Architecture

This is a template repository - **no application code exists yet**. The structure is:

```
.github/workflows/     # CI (lint, test, build) + security (gitleaks, semgrep)
docs/                  # Architecture docs + ADRs (Architecture Decision Records)
.env.example           # Secret template (copy to .env, never commit .env)
working-agreement.md   # Team practices (GitHub Flow, roles, reviews)
```

The CI workflow automatically detects Node.js or Python based on which config files exist.

## Team Practices (from working-agreement.md)

- **GitHub Flow:** Branch off main (`feat/...` / `fix/...`) → PR → 1 review from teammate (not author) → merge
- **No direct push to main. No self-merge.**
- **PRs should be small** (< ~300 lines). Open Draft PRs early.
- **CI must be green** before merge. Never commit secrets or .env files.
- **Roles rotate weekly:** Anchor (board + main health), Driver/Navigator (pairing), Reviewer of the week

## Security

- **gitleaks** scans for leaked API keys in CI (advisory, not blocking)
- **semgrep** runs SAST scans with community rules (advisory, not blocking)
- **Dependabot** creates weekly dependency update PRs
- Enable GitHub's native **secret scanning + push protection** in repo Settings

## Environment Variables

Required secrets (store in GitHub Settings → Secrets, not in code):
- `LLM_API_KEY` - API key for AI/LLM provider
- `DATABASE_URL` - Database connection (if used)

Configuration variables:
- `APP_ENV` - development/production
- `PORT` - Server port (default: 3000)
- `LLM_BASE_URL` - AI provider endpoint

## Key Files

- `SETUP.md` - One-time setup checklist (~1 hour) for new repos
- `docs/ARCHITECTURE.md` - Fill this in with your actual architecture
- `docs/decisions/` - Add ADRs when making framework/DB/hosting choices
- `.github/CODEOWNERS` - Replace placeholders with actual team GitHub usernames

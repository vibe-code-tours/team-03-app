# CI/CD Workflows

> How continuous integration and security scanning work in this repository.

---

## Overview

This repository ships with two GitHub Actions workflows:

| Workflow | File | Purpose |
|---|---|---|
| **CI** | `.github/workflows/ci.yml` | Lint, typecheck, test, build on every PR |
| **Security** | `.github/workflows/security.yml` | Secret scanning + static analysis |

Both workflows are **advisory by default** — they report findings without blocking merges. This lets the team learn to pass checks before enforcing them.

---

## CI Pipeline — `ci.yml`

### What It Does

Runs automated checks on every push to `main` and every pull request. If configured correctly, it catches bugs, style issues, and build failures before they reach production.

### Trigger Events

```yaml
on:
  push:
    branches: [main]      # Runs when code is pushed to main
  pull_request:            # Runs on every PR (any branch → main)
  workflow_dispatch:       # Manual trigger from GitHub UI
```

### Concurrency Control

```yaml
concurrency:
  group: ci-${{ github.ref }}
  cancel-in-progress: true
```

If you push twice quickly to the same branch, the first run is **cancelled** to save Actions minutes. Only the latest push runs.

### Permissions

```yaml
permissions:
  contents: read           # Minimal — read-only access
```

The workflow can read code but cannot modify anything. This follows the principle of least privilege.

---

### Node/TypeScript Path

Only runs if `package.json` exists in the repository root.

#### Step 1: Setup Node

```yaml
- name: Setup Node
  if: ${{ hashFiles('package.json') != '' }}
  uses: actions/setup-node@v4
  with:
    node-version: "20"
    cache: "npm"
```

- Installs Node.js 20
- Caches npm dependencies for faster subsequent runs
- `if: hashFiles('package.json') != ''` — skips if no `package.json`

#### Step 2: Install Dependencies

```yaml
- name: Install (Node)
  if: ${{ hashFiles('package.json') != '' }}
  run: npm ci || npm install
```

- Tries `npm ci` first (faster, deterministic, requires lockfile)
- Falls back to `npm install` if no `package-lock.json` exists
- Handles fresh repos gracefully

#### Step 3: Lint

```yaml
- name: Lint
  if: ${{ hashFiles('package.json') != '' }}
  run: npm run lint --if-present
```

- Runs ESLint (or configured linter)
- `--if-present` — skips if the `lint` script doesn't exist in `package.json`
- Catches code style issues, unused variables, potential bugs

#### Step 4: Typecheck

```yaml
- name: Typecheck
  if: ${{ hashFiles('package.json') != '' }}
  run: npm run typecheck --if-present
```

- Runs TypeScript compiler in no-emit mode
- Catches type errors without generating output files
- Skips if the `typecheck` script doesn't exist

#### Step 5: Test

```yaml
- name: Test
  if: ${{ hashFiles('package.json') != '' }}
  run: npm test --if-present
```

- Runs test suite (Vitest, Jest, or configured test runner)
- Skips if the `test` script doesn't exist

#### Step 6: Build

```yaml
- name: Build
  if: ${{ hashFiles('package.json') != '' }}
  run: npm run build --if-present
```

- Runs production build (Vite, Webpack, or configured build tool)
- Catches build errors before deployment
- Skips if the `build` script doesn't exist

---

### Python Path

Only runs if `requirements.txt` or `pyproject.toml` exists in the repository root.

#### Step 1: Setup Python

```yaml
- name: Setup Python
  if: ${{ hashFiles('requirements.txt', 'pyproject.toml') != '' }}
  uses: actions/setup-python@v5
  with:
    python-version: "3.12"
    cache: "pip"
```

- Installs Python 3.12
- Caches pip dependencies

#### Step 2: Install Dependencies

```yaml
- name: Install (Python)
  if: ${{ hashFiles('requirements.txt', 'pyproject.toml') != '' }}
  run: |
    python -m pip install --upgrade pip
    [ -f requirements.txt ] && pip install -r requirements.txt || true
    pip install ruff pytest
```

- Upgrades pip to latest version
- Installs project dependencies from `requirements.txt` (if exists)
- Installs `ruff` (linter) and `pytest` (test runner)

#### Step 3: Lint (ruff)

```yaml
- name: Lint (ruff)
  if: ${{ hashFiles('requirements.txt', 'pyproject.toml') != '' }}
  run: ruff check . || true    # ch-8: drop || true to enforce
```

- Runs ruff linter on all Python files
- `|| true` — reports findings but **does not fail** the workflow
- To enforce: remove `|| true`

#### Step 4: Test (pytest)

```yaml
- name: Test (pytest)
  if: ${{ hashFiles('requirements.txt', 'pyproject.toml') != '' }}
  run: pytest -q || true       # ch-8: drop || true to enforce
```

- Runs pytest with quiet output
- `|| true` — reports findings but **does not fail** the workflow
- To enforce: remove `|| true`

---

### Key Design: Progressive Enforcement

The CI workflow is **green by default**. Every step is guarded by:

| Guard | Effect |
|---|---|
| `if: hashFiles(...)` | Skip if config file doesn't exist |
| `--if-present` | Skip if npm script doesn't exist |
| `\|\| true` | Report findings but don't fail (Python) |

**To enforce a check:**

1. Add the script to `package.json` (Node) or remove `|| true` (Python)
2. Mark the `ci` check as "required" in GitHub branch protection settings

This lets teams **learn to pass checks** before they're enforced — no wall of red on day one.

---

## Security Scanning — `security.yml`

### What It Does

Runs two security scanners that **report findings without blocking merges**. Designed to teach security hygiene without frustrating beginners.

### Trigger Events

Same as CI: `push` to `main`, `pull_request`, `workflow_dispatch`.

### Concurrency Control

```yaml
concurrency:
  group: security-${{ github.ref }}
  cancel-in-progress: true
```

Same pattern — cancels superseded runs to save Actions minutes.

---

### Job 1: `secrets` (gitleaks)

**Purpose:** Find leaked API keys, tokens, passwords in git history.

#### Configuration

```yaml
secrets:
  name: secrets (gitleaks)
  runs-on: ubuntu-latest
  timeout-minutes: 10
  continue-on-error: true          # ch-8: remove to enforce
```

- `continue-on-error: true` — job **always succeeds** (green) even if findings are detected
- Findings appear in the run logs for review

#### Checkout with Full History

```yaml
- uses: actions/checkout@v4
  with:
    fetch-depth: 0             # Full history scan
```

- `fetch-depth: 0` clones the **entire git history**
- Gitleaks can scan past commits, not just the latest
- Catches secrets added and removed in previous commits

#### Run gitleaks

```yaml
- name: gitleaks (secrets scan)
  run: |
    docker run --rm -v "$PWD:/repo" ghcr.io/gitleaks/gitleaks:v8.18.4 \
      detect --source /repo --redact --verbose
```

**Why Docker instead of the GitHub Action?**

| Approach | License Requirement |
|---|---|
| `gitleaks-action@v2` | Paid `GITLEAKS_LICENSE` for organization accounts |
| Docker image | **Free** — no license gate |

**Flags:**

| Flag | Purpose |
|---|---|
| `--source /repo` | Scan the mounted repository |
| `--redact` | Hide actual secret values in output |
| `--verbose` | Show detailed findings |
| `v8.18.4` | Pinned version for reproducible builds |

---

### Job 2: `sast` (semgrep)

**Purpose:** Find code vulnerabilities using static analysis (SAST).

#### Configuration

```yaml
sast:
  name: sast (semgrep)
  runs-on: ubuntu-latest
  timeout-minutes: 10
  continue-on-error: true          # ch-8: remove to enforce
```

Same advisory pattern — always green, findings in logs.

#### Setup and Install

```yaml
- uses: actions/checkout@v4
- uses: actions/setup-python@v5
  with:
    python-version: "3.12"
    cache: "pip"
- name: Install semgrep
  run: python -m pip install --upgrade pip semgrep
```

Installs semgrep via pip.

#### Run semgrep

```yaml
- name: Run semgrep (community rules)
  run: semgrep scan --config=auto --error --skip-unknown-extensions .
```

| Flag | Purpose |
|---|---|
| `--config=auto` | Auto-detect languages, pull relevant community rules |
| `--error` | Exit non-zero on findings (but `continue-on-error` keeps job green) |
| `--skip-unknown-extensions` | Ignore files it can't parse |
| `.` | Scan current directory |

**What it catches:**

- SQL injection
- XSS (cross-site scripting)
- Command injection
- Insecure defaults
- Hardcoded credentials
- Other common vulnerabilities

> **Note:** Expect some false positives — triaging them is part of the learning process.

---

## How They Work Together

```
Push to main or Open PR
        │
        ├─── ci.yml ──────────────────────────────────────┐
        │     ├── Node: lint → typecheck → test → build   │
        │     └── Python: lint → test                     │
        │                                                 │
        └─── security.yml ────────────────────────────────┤
              ├── secrets: gitleaks (leaked keys)         │
              └── sast: semgrep (code vulnerabilities)    │
                                                           │
                                                           ▼
                                              Both report results
                                              (advisory, not blocking)
```

---

## Enforcement Timeline

| Phase | CI | Security | How to Enable |
|---|---|---|---|
| **Advisory (default)** | Runs, reports | Runs, reports | `continue-on-error: true`, `\|\| true` |
| **Enforce** | Blocks merge | Blocks merge | Remove guards + mark checks required |

### How to Enforce a Check

1. **Remove the guard:**
   - CI (Node): Add the script to `package.json`
   - CI (Python): Remove `|| true` from lint/test commands
   - Security: Remove `continue-on-error: true` from the job

2. **Mark as required in GitHub:**
   - Go to **Settings → Rules → Rulesets**
   - Edit the ruleset targeting `main`
   - Under **Require status checks to pass**, add `ci` or `security`

3. **Result:** PRs that fail the check cannot be merged.

---

## Common Commands

### Run CI Locally

```bash
# Node
npm run lint
npm run typecheck
npm test
npm run build

# Python
ruff check .
pytest -q
```

### Run Security Scanners Locally

```bash
# gitleaks (requires Docker)
docker run --rm -v "$PWD:/repo" ghcr.io/gitleaks/gitleaks:v8.18.4 detect --source /repo --redact --verbose

# semgrep (requires Python)
pip install semgrep
semgrep scan --config=auto .
```

### Trigger Workflow Manually

```bash
# Using GitHub CLI
gh workflow run ci.yml
gh workflow run security.yml
```

---

## Troubleshooting

### CI stays green even with errors

- Check if the script exists in `package.json`
- Check if `|| true` is suppressing failures (Python)
- Verify the `if: hashFiles(...)` condition matches your file

### gitleaks finds a secret

1. **Rotate the key immediately** — it's compromised
2. Remove the secret from code
3. Add the file to `.gitignore`
4. Commit the fix
5. The next scan will pass

### semgrep has too many false positives

- This is expected initially
- Triage findings and learn which are real
- You can suppress specific rules with `# nosemgrep` comments
- Consider creating a `.semgrepignore` file for known false positives

---

## Related Documentation

- [SETUP.md](../SETUP.md) — Step-by-step setup including enabling branch protection
- [working-agreement.md](../working-agreement.md) — Team rules including "CI must be green"
- [FILE_EXPLANATIONS.md](./FILE_EXPLANATIONS.md) — Every file in the repository

---
name: env-setup
description: >
  Bootstrap project environment configuration. Covers stack detection, .env.example
  scaffolding, .gitignore setup, multi-environment configs (dev/staging/prod), CI/CD
  secret setup, secret management patterns, dependency verification, and env var
  validation scripts. Use whenever the user mentions new project setup, set up .env,
  bootstrap project, environment variables, gitignore, env setup, env file,
  .env.example, project scaffold, missing env var, environment config, secrets setup,
  or CI secrets. If someone is starting a new project or a project is missing env
  configuration, use this skill.
---

## Before Starting
Read `~/.claude/skills/env-setup/LEARNINGS.md` for past lessons.

---

# Environment Setup

## Step 1: Detect the Stack

Check which files are present to identify the stack:

| File present | Stack |
|-------------|-------|
| `package.json` | Node.js / JavaScript / TypeScript |
| `requirements.txt` or `pyproject.toml` | Python |
| `go.mod` | Go |
| `Gemfile` | Ruby |
| `pom.xml` or `build.gradle` | Java |
| `Cargo.toml` | Rust |
| `composer.json` | PHP |

Then use the appropriate `.gitignore` template from `references/gitignore-templates.md` and the appropriate `.env.example` template from `references/env-patterns.md`.

---

## Step 2: .gitignore Setup

**Critical rule: set this up before the first commit.**

Copy the template for your stack from `references/gitignore-templates.md` and add it as `.gitignore` in the project root. Always include:

```gitignore
# Secrets — never commit these
.env
.env.local
.env.*.local

# OS
.DS_Store
Thumbs.db

# Editor
.vscode/
.idea/
*.swp
```

Verify it's working:
```bash
git check-ignore -v .env       # should output: .gitignore:1:.env  .env
```

---

## Step 3: .env.example Structure

`.env.example` is committed to the repo. It shows what variables are needed without real values.

**Rules:**
- All real secrets go in `.env` (gitignored)
- `.env.example` uses placeholder values, never real values
- Group variables by service
- Comment each variable explaining what it does and where to get it
- Mark required vs optional

```bash
# ─── App ──────────────────────────────────────────
NODE_ENV=development
PORT=3000
APP_URL=http://localhost:3000

# ─── Database ─────────────────────────────────────
# Get from: Neon dashboard > Connection string
DATABASE_URL=postgresql://user:password@host/dbname

# ─── Auth ─────────────────────────────────────────
# Get from: Clerk dashboard > API Keys
CLERK_SECRET_KEY=sk_test_XXXXXXXX
NEXT_PUBLIC_CLERK_PUBLISHABLE_KEY=pk_test_XXXXXXXX

# ─── External APIs ────────────────────────────────
# Get from: Stripe dashboard > Developers > API Keys
STRIPE_SECRET_KEY=sk_test_XXXXXXXX
STRIPE_WEBHOOK_SECRET=whsec_XXXXXXXX

# ─── Optional ─────────────────────────────────────
# SENTRY_DSN=              # Error tracking — optional in dev
# REDIS_URL=               # Only needed if using caching
```

---

## Step 4: Multi-Environment Config

### File naming convention
```
.env              # local development (gitignored)
.env.example      # template committed to repo
.env.test         # test environment (can commit if no secrets)
.env.staging      # staging (gitignored, set in CI/CD)
.env.production   # production (gitignored, set in CI/CD)
```

### Loading strategy (Node.js with dotenv)
```javascript
// Load env based on NODE_ENV
import dotenv from 'dotenv';

const envFile = process.env.NODE_ENV === 'test' ? '.env.test' : '.env';
dotenv.config({ path: envFile });
```

### 12-Factor principle
Never hardcode environment differences in code. Everything that varies between environments is an env var. If `if (process.env.NODE_ENV === 'production')` appears more than in startup config, you have a code smell.

---

## Step 5: Env Var Validation Script

Fail fast at startup if required vars are missing. Add this to your app startup:

**Node.js:**
```javascript
// src/config/env.ts
const required = [
  'DATABASE_URL',
  'CLERK_SECRET_KEY',
  'STRIPE_SECRET_KEY',
];

const missing = required.filter(key => !process.env[key]);

if (missing.length > 0) {
  console.error(`Missing required environment variables:\n  ${missing.join('\n  ')}`);
  process.exit(1);
}

export const config = {
  databaseUrl: process.env.DATABASE_URL!,
  clerkSecretKey: process.env.CLERK_SECRET_KEY!,
  stripeSecretKey: process.env.STRIPE_SECRET_KEY!,
  port: parseInt(process.env.PORT ?? '3000', 10),
  nodeEnv: process.env.NODE_ENV ?? 'development',
};
```

**Python:**
```python
# config/env.py
import os
import sys

required = ['DATABASE_URL', 'SECRET_KEY', 'STRIPE_SECRET_KEY']
missing = [key for key in required if not os.getenv(key)]

if missing:
    print(f"Missing required env vars: {', '.join(missing)}", file=sys.stderr)
    sys.exit(1)

config = {
    'database_url': os.environ['DATABASE_URL'],
    'secret_key': os.environ['SECRET_KEY'],
    'stripe_secret_key': os.environ['STRIPE_SECRET_KEY'],
    'debug': os.getenv('DEBUG', 'false').lower() == 'true',
}
```

---

## Step 6: CI/CD Secret Setup

### GitHub Actions
1. Go to repo Settings > Secrets and variables > Actions > New repository secret
2. Add each secret from your `.env.production`
3. Reference in workflow:

```yaml
env:
  DATABASE_URL: ${{ secrets.DATABASE_URL }}
  STRIPE_SECRET_KEY: ${{ secrets.STRIPE_SECRET_KEY }}
```

**Environment-scoped secrets** (different values for staging vs prod):
1. Settings > Environments > Create `staging` and `production` environments
2. Add secrets under each environment
3. Reference in workflow:
```yaml
jobs:
  deploy:
    environment: production   # pulls from production-scoped secrets
```

### Secret management for teams

| Approach | Best for |
|----------|---------|
| `.env` file shared via 1Password / Bitwarden | Small teams |
| Doppler | Teams who want a proper secrets manager |
| AWS Secrets Manager | Already on AWS |
| Vercel / Railway env dashboard | Platform-specific projects |

**Never** share secrets via Slack, email, or plaintext. Use an encrypted secrets manager.

---

## Step 7: Dependency Verification

Check the project actually runs with the right tool versions:

```bash
# Node.js — add to package.json
{
  "engines": {
    "node": ">=18.0.0",
    "npm": ">=9.0.0"
  }
}

# Python — add to pyproject.toml
[tool.poetry.dependencies]
python = "^3.11"
```

Add a `check-deps` script that runs on startup in dev:
```bash
#!/bin/bash
# scripts/check-deps.sh
node_required="18"
node_actual=$(node -v | sed 's/v//' | cut -d. -f1)

if [ "$node_actual" -lt "$node_required" ]; then
  echo "Node.js $node_required+ required, got $node_actual"
  exit 1
fi
echo "✓ Dependencies OK"
```

See `references/gitignore-templates.md` and `references/env-patterns.md` for full templates.

# .env Patterns and Templates

## .env.example — Full Stack Template

```bash
# ─── App ────────────────────────────────────────────────
NODE_ENV=development
PORT=3000
APP_URL=http://localhost:3000
# Production: APP_URL=https://myapp.com

# ─── Database ───────────────────────────────────────────
# Get from: Neon / Supabase / Railway dashboard > Connection string
DATABASE_URL=postgresql://user:password@host:5432/dbname
# Neon format: postgresql://user:password@ep-xxx.us-east-2.aws.neon.tech/neondb?sslmode=require

# ─── Auth ───────────────────────────────────────────────
# Get from: Clerk dashboard > API Keys
CLERK_SECRET_KEY=sk_test_XXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXX
NEXT_PUBLIC_CLERK_PUBLISHABLE_KEY=pk_test_XXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXX
CLERK_WEBHOOK_SECRET=whsec_XXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXX

# ─── Payments ───────────────────────────────────────────
# Get from: Stripe dashboard > Developers > API Keys
STRIPE_SECRET_KEY=sk_test_XXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXX
STRIPE_PUBLISHABLE_KEY=pk_test_XXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXX
STRIPE_WEBHOOK_SECRET=whsec_XXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXX

# ─── Storage ────────────────────────────────────────────
# Get from: AWS console > IAM > Access Keys
AWS_ACCESS_KEY_ID=AKIAXXXXXXXXXXXXXXXX
AWS_SECRET_ACCESS_KEY=XXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXX
AWS_REGION=us-east-1
AWS_S3_BUCKET=my-app-uploads

# ─── Email ──────────────────────────────────────────────
# Get from: Resend dashboard > API Keys
RESEND_API_KEY=re_XXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXX
FROM_EMAIL=noreply@myapp.com

# ─── Cache / Queue ──────────────────────────────────────
# Get from: Upstash console > Database > REST API
UPSTASH_REDIS_REST_URL=https://xxx.upstash.io
UPSTASH_REDIS_REST_TOKEN=XXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXX

# ─── Monitoring (optional) ──────────────────────────────
# SENTRY_DSN=https://xxx@sentry.io/xxx
# POSTHOG_KEY=phc_XXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXX

# ─── AI (if applicable) ─────────────────────────────────
# ANTHROPIC_API_KEY=sk-ant-XXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXX
# OPENAI_API_KEY=sk-XXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXX
```

---

## Minimal Node.js .env.example

```bash
NODE_ENV=development
PORT=3000
DATABASE_URL=postgresql://localhost:5432/myapp
JWT_SECRET=your-jwt-secret-min-32-chars
```

---

## Python .env.example

```bash
# App
FLASK_ENV=development
PORT=8000
DEBUG=true
SECRET_KEY=your-secret-key-here

# Database
DATABASE_URL=postgresql://user:password@localhost:5432/myapp

# External APIs
API_KEY=your-api-key-here
```

---

## Validation Script — Node.js (TypeScript)

```typescript
// src/config/env.ts
// Import this at the very start of your app entry point

const required: string[] = [
  'DATABASE_URL',
  'CLERK_SECRET_KEY',
  'STRIPE_SECRET_KEY',
];

const missing = required.filter(key => !process.env[key]);

if (missing.length > 0) {
  console.error(
    `\n❌ Missing required environment variables:\n  ${missing.join('\n  ')}\n\nCopy .env.example to .env and fill in the missing values.\n`
  );
  process.exit(1);
}

// Type-safe config object — import this throughout the app
export const config = {
  nodeEnv: process.env.NODE_ENV ?? 'development',
  port: parseInt(process.env.PORT ?? '3000', 10),
  databaseUrl: process.env.DATABASE_URL!,
  clerkSecretKey: process.env.CLERK_SECRET_KEY!,
  stripeSecretKey: process.env.STRIPE_SECRET_KEY!,
  isProduction: process.env.NODE_ENV === 'production',
  isDevelopment: process.env.NODE_ENV === 'development',
} as const;
```

---

## Validation Script — Python

```python
# config/env.py
import os
import sys
from typing import Optional

def get_required(key: str) -> str:
    value = os.getenv(key)
    if not value:
        print(f"❌ Missing required env var: {key}", file=sys.stderr)
        sys.exit(1)
    return value

def get_optional(key: str, default: Optional[str] = None) -> Optional[str]:
    return os.getenv(key, default)

# Call at startup
class Config:
    DATABASE_URL = get_required("DATABASE_URL")
    SECRET_KEY = get_required("SECRET_KEY")
    STRIPE_SECRET_KEY = get_required("STRIPE_SECRET_KEY")
    DEBUG = get_optional("DEBUG", "false").lower() == "true"
    PORT = int(get_optional("PORT", "8000"))
    ENV = get_optional("NODE_ENV", "development")

config = Config()
```

---

## Multi-Environment Loading — Node.js

```javascript
// With dotenv (basic)
import dotenv from 'dotenv';
import path from 'path';

const envFile = process.env.NODE_ENV === 'test'
  ? '.env.test'
  : '.env';

dotenv.config({ path: path.resolve(process.cwd(), envFile) });
```

```javascript
// With dotenv-flow (handles .env, .env.local, .env.development.local automatically)
// npm install dotenv-flow
import 'dotenv-flow/config';
// Loads: .env → .env.local → .env.{NODE_ENV} → .env.{NODE_ENV}.local
// Each file overrides the previous (local files take priority)
```

---

## GitHub Actions — Using Secrets

```yaml
# In your workflow file
jobs:
  deploy:
    runs-on: ubuntu-latest
    environment: production    # use environment-scoped secrets

    steps:
      - uses: actions/checkout@v4

      - name: Set up environment
        env:
          DATABASE_URL: ${{ secrets.DATABASE_URL }}
          STRIPE_SECRET_KEY: ${{ secrets.STRIPE_SECRET_KEY }}
          CLERK_SECRET_KEY: ${{ secrets.CLERK_SECRET_KEY }}
        run: |
          echo "DATABASE_URL=$DATABASE_URL" >> $GITHUB_ENV
          # Note: never echo secrets directly — this writes to GITHUB_ENV safely

      - name: Build and test
        run: npm run build && npm test
```

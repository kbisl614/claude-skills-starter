---
name: release-notes
description: >
  Generate structured release notes and changelogs from git history, PR lists, or
  commit messages. Covers conventional commit parsing, change categorization, semantic
  versioning, breaking change callouts, migration notes, and multiple tone variants
  (technical, user-facing, executive). Use whenever the user mentions release notes,
  changelog, what changed, summarize commits, CHANGELOG, release, version bump,
  what's new, write release notes, generate changelog, release summary, breaking
  changes, or semver. If a release is being prepared or a version is being cut, use
  this skill.
---

## Before Starting
Read `~/.claude/skills/release-notes/LEARNINGS.md` for past lessons.

---

# Release Notes

## Step 1: Extract the Changes

```bash
# Changes since last tag
git log v1.2.0..HEAD --oneline

# Changes between two tags
git log v1.1.0..v1.2.0 --oneline

# With author and date
git log v1.2.0..HEAD --pretty=format:"%h %s (%an, %ad)" --date=short

# Since a date
git log --after="2024-01-01" --oneline

# Full commit messages (for finding breaking changes in footers)
git log v1.2.0..HEAD --format="%H%n%B%n---"
```

---

## Step 2: Categorize the Changes

### Conventional commit prefixes → categories
| Prefix | Category |
|--------|----------|
| `feat:` | New Features |
| `fix:` | Bug Fixes |
| `perf:` | Performance |
| `BREAKING CHANGE` or `feat!:` / `fix!:` | Breaking Changes |
| `docs:` | Documentation |
| `refactor:` | Internal / Developer Experience |
| `test:` | Internal (usually omit from user-facing notes) |
| `chore:` | Internal (usually omit from user-facing notes) |
| `build:` / `ci:` | Internal (usually omit) |
| `deps:` | Dependencies |

### What to include per audience
| Category | Technical | User-facing | Executive |
|----------|-----------|-------------|-----------|
| Breaking Changes | ✅ always | ✅ always | ✅ always |
| New Features | ✅ | ✅ | ✅ |
| Bug Fixes | ✅ | ✅ significant ones | ✅ notable only |
| Performance | ✅ | ✅ | ✅ if significant |
| Internal/Refactor | ✅ | ❌ | ❌ |
| Dependencies | ✅ | ❌ | ❌ |

### Messy git history (no conventional commits)
Group by impact when you can't parse prefixes:
- **New** — clearly new behavior
- **Fixed** — things that were broken
- **Changed** — existing behavior that changed
- **Internal** — anything that doesn't affect users

---

## Step 3: Version Bump Decision

Follow [Semantic Versioning](https://semver.org/): `MAJOR.MINOR.PATCH`

| Change type | Bump |
|------------|------|
| Breaking changes (API, behavior, config) | MAJOR |
| New features (backwards compatible) | MINOR |
| Bug fixes, patches | PATCH |
| Pre-release | Append `-alpha.1`, `-beta.2`, `-rc.1` |

**When in doubt, err toward MINOR** — a wrong PATCH is worse than a wrong MINOR.

---

## Step 4: Write the Notes

Three tone variants for the same changes. See `references/templates.md` for full templates.

### Technical changelog (developers, power users)
```markdown
## [1.3.0] — 2024-01-15

### Breaking Changes
- `UserAPI.createUser()` now requires `role` parameter. Previously defaulted to `"member"`.
  Migration: Add `role: "member"` to all existing `createUser()` calls.

### New Features
- Add cursor-based pagination to `/v1/users` endpoint (PR #234, @alice)
- Add `POST /v1/users/:id/deactivate` endpoint

### Bug Fixes
- Fix race condition in session token refresh causing 401 errors on concurrent requests (fixes #189)

### Internal
- Migrate from CJS to ESM modules
- Add integration tests for auth middleware
```

### User-facing release notes (product users)
```markdown
## Version 1.3.0 — January 2024

**What's new:**
- You can now page through large user lists much faster — search results load instantly even with thousands of records
- Easily deactivate users without deleting them — reactivate anytime

**Fixed:**
- Resolved an issue where you might be unexpectedly logged out while using the app

**Important:** If you're using our API, please see the migration guide below before upgrading.
```

### Executive summary (leadership, stakeholders)
```markdown
**v1.3.0 — January 2024**

Performance improvements to user management and a fix for a session reliability issue that affected a small percentage of concurrent users. One API-level breaking change requiring a migration step for API customers.
```

---

## Breaking Changes — Make Them Impossible to Miss

```markdown
## ⚠️ Breaking Changes

### `AUTH_SECRET` env var renamed to `JWT_SECRET`
**Who is affected:** All deployments

**Before:**
```bash
AUTH_SECRET=your-secret-key
```

**After:**
```bash
JWT_SECRET=your-secret-key
```

**Migration:** Rename the environment variable in your `.env` file and any CI/CD secrets before upgrading.
```

---

## Migration Notes Format

Use when users need to take action to upgrade:

```markdown
## Migration Guide: v1.2 → v1.3

### 1. Update environment variables
Rename `AUTH_SECRET` → `JWT_SECRET` in all environments.

### 2. Update API calls (API users only)
`createUser()` now requires a `role` parameter:
```javascript
// Before
await api.createUser({ email, name });

// After
await api.createUser({ email, name, role: 'member' });
```

### 3. Database migration
Run: `npm run db:migrate`
Expected duration: < 1 minute, no downtime.
```

---

## GitHub Release Format

```markdown
## What's Changed

### 🚨 Breaking Changes
- `UserAPI.createUser()` now requires `role` parameter by @alice in #234

### ✨ New Features
- Cursor-based pagination for user list endpoint by @bob in #231
- User deactivation endpoint by @carol in #228

### 🐛 Bug Fixes
- Fix session token race condition by @alice in #229

### 🔧 Internal
- Migrate to ESM modules by @bob in #225
- Add auth middleware integration tests by @carol in #222

**Full Changelog:** https://github.com/org/repo/compare/v1.2.0...v1.3.0
```

See `references/templates.md` for CHANGELOG.md entry template and GitHub release template.

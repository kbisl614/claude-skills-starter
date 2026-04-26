# Release Notes Templates

## CHANGELOG.md Entry Template

```markdown
## [1.3.0] — 2024-01-15

### ⚠️ Breaking Changes
- `UserAPI.createUser()` now requires `role` parameter. See migration guide below.

### ✨ New Features
- Add cursor-based pagination to `/v1/users` endpoint (#234)
- Add `POST /v1/users/:id/deactivate` endpoint (#228)
- Export user data as CSV from admin panel (#215)

### 🐛 Bug Fixes
- Fix race condition in session token refresh causing 401 errors on concurrent requests (#189)
- Fix date formatting in export to use UTC consistently (#201)

### ⚡ Performance
- Reduce user list query time by 60% via index optimization (#222)

### 🔧 Internal / Developer Experience
- Migrate from CJS to ESM modules (#219)
- Add integration tests for auth middleware (#210)
- Upgrade to Node.js 20 (#208)

### 📦 Dependencies
- Bump `express` from 4.18.0 to 4.19.2
- Bump `stripe` from 14.0.0 to 15.1.0

---

## Migration Guide: 1.2.x → 1.3.0

### `createUser()` now requires `role`

**Before:**
```javascript
await api.createUser({ email, name });
```

**After:**
```javascript
await api.createUser({ email, name, role: 'member' });
```

Available roles: `admin`, `member`, `viewer`

---

## [1.2.1] — 2024-01-03

### 🐛 Bug Fixes
- Fix null pointer exception when user has no profile photo (#195)

---

## [1.2.0] — 2023-12-15

...
```

---

## GitHub Release Template

```markdown
## What's Changed in v1.3.0

### ⚠️ Breaking Changes
- `UserAPI.createUser()` now requires `role` parameter by @alice in #234

**Migration:** Add `role: "member"` to all `createUser()` calls before upgrading.

### ✨ New Features
- Cursor-based pagination for user list endpoint by @bob in #231
- User deactivation without deletion by @carol in #228
- CSV export for user data by @alice in #215

### 🐛 Bug Fixes
- Fix session token race condition causing 401 on concurrent requests by @alice in #189
- Fix UTC consistency in date exports by @bob in #201

### ⚡ Performance
- 60% faster user list queries via index optimization by @carol in #222

### 🔧 Internal
- ESM migration by @bob in #219
- Add auth integration tests by @carol in #210

**Full Changelog:** https://github.com/org/repo/compare/v1.2.0...v1.3.0

---

## New Contributors
* @newdev made their first contribution in #215
```

---

## Three Tone Variants — Same Changes

The same v1.3.0 release written three ways:

### Technical (for developers / API consumers)

```markdown
## v1.3.0 — 2024-01-15

### Breaking Changes
- `UserAPI.createUser()` now requires `role: string` parameter (previously optional, defaulted to `"member"`). Update all callers before upgrading.

### New
- Cursor-based pagination on `GET /v1/users` via `cursor` query param. Offset pagination still supported.
- `POST /v1/users/:id/deactivate` — sets status to `inactive`, preserves record. Reverse with `/activate`.
- CSV export at `GET /v1/users/export?format=csv` (requires `admin` role).

### Fixed
- Race condition in token refresh: concurrent requests could receive 401 even with valid session. Now uses distributed lock.
- Date fields in CSV export now consistently UTC; was previously server local time.

### Performance
- `GET /v1/users` p95 latency: 340ms → 138ms. Added composite index on `(status, createdAt)`.
```

### User-Facing (for product users)

```markdown
## January 2024 Update

**New this month:**
- Browse large user lists much faster — pages load instantly even with thousands of users
- Deactivate users without losing their history or settings — reactivate them anytime you need
- Download your full user list as a spreadsheet from the admin panel

**Fixed:**
- Resolved an issue where some users were unexpectedly signed out while actively using the app
- Fixed inconsistent dates in exported reports

**Note for developers:** If you use our API, please review the migration guide before upgrading to v1.3.0.
```

### Executive Summary

```markdown
**v1.3.0 — January 2024**

Performance improvements to user management (60% faster list loading), a new deactivation feature for user lifecycle management, and resolution of a session reliability issue affecting a small percentage of concurrent sessions. One API breaking change with a straightforward migration path for API customers.
```

---

## Git Log Commands Reference

```bash
# Since last tag
git log $(git describe --tags --abbrev=0)..HEAD --oneline

# Between two specific tags
git log v1.2.0..v1.3.0 --oneline

# With PR numbers (if commits reference them)
git log v1.2.0..HEAD --pretty=format:"%s" | grep -E "#[0-9]+"

# Grouped by conventional commit type
git log v1.2.0..HEAD --pretty=format:"%s" | sort

# Full messages (to find BREAKING CHANGE footers)
git log v1.2.0..HEAD --format="COMMIT: %s%n%b%n---"

# With author and date
git log v1.2.0..HEAD --pretty=format:"- %s (%an)"

# Files changed
git diff v1.2.0..HEAD --name-only
```

---

## Semantic Versioning Quick Reference

```
MAJOR.MINOR.PATCH

1.0.0  → 2.0.0   Breaking change (removed API, changed behavior clients depend on)
1.0.0  → 1.1.0   New feature (backwards compatible)
1.0.0  → 1.0.1   Bug fix (backwards compatible)

Pre-release:
1.0.0-alpha.1     Early preview, may change
1.0.0-beta.2      Feature complete, finding bugs
1.0.0-rc.1        Release candidate, ready unless show-stopper found

When in doubt: new feature = MINOR, not PATCH
```

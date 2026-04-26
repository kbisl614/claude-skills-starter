---
name: api-design
description: >
  Design REST APIs with consistent route naming, request/response shapes, error
  formats, OpenAPI specs, pagination, webhooks, rate limiting, auth patterns, and
  versioning. Use whenever the user mentions design an API, REST routes, openapi,
  endpoint design, make a api, make an api, API design, API endpoints, REST API,
  API structure, design endpoints, route naming, API spec, swagger, webhook design,
  API versioning, build an API, or needs to plan out HTTP endpoints. If someone
  is designing or building an HTTP API, use this skill.
---

## Before Starting
Read `~/.claude/skills/api-design/LEARNINGS.md` for past lessons.

---

# REST API Design

## Route Naming

**Rules:**
- Nouns, not verbs — the HTTP method IS the verb
- Plural resources: `/users`, not `/user`
- Max 2 levels of nesting — deeper is a smell
- kebab-case for multi-word resources: `/team-members`
- Version in URL: `/v1/users`

```
✅ GET    /v1/users
✅ GET    /v1/users/:id
✅ POST   /v1/users
✅ PATCH  /v1/users/:id
✅ DELETE /v1/users/:id
✅ GET    /v1/users/:id/posts     (nested, max depth)
✅ POST   /v1/users/:id/activate  (action exception — OK for state changes)

❌ GET    /v1/getUsers
❌ POST   /v1/createUser
❌ GET    /v1/users/:id/posts/:postId/comments/:commentId/likes  (too deep)
```

---

## HTTP Method Semantics

| Method | Use for | Idempotent? |
|--------|---------|-------------|
| GET | Read — no side effects | Yes |
| POST | Create — non-idempotent | No |
| PUT | Full replace — idempotent | Yes |
| PATCH | Partial update — only changed fields | No (usually) |
| DELETE | Delete | Yes |

**PUT vs PATCH:** Use PATCH unless you're replacing the entire resource. Clients shouldn't need to send all fields just to change one.

---

## Request/Response Shape

### Standard envelope
```json
{
  "data": { ... },       // the actual payload
  "meta": {              // pagination, counts, etc.
    "total": 247,
    "page": 1,
    "perPage": 20
  }
}
```

### List response
```json
{
  "data": [
    { "id": "usr_abc", "name": "Alice", "email": "alice@example.com" }
  ],
  "meta": {
    "total": 247,
    "page": 1,
    "perPage": 20,
    "hasMore": true
  }
}
```

### Naming conventions — pick one and never deviate
- **camelCase** for JavaScript/TypeScript APIs (most common)
- **snake_case** for Python APIs

---

## Error Format

Every error response uses the same shape. Never return plain strings.

```json
{
  "error": {
    "code": "VALIDATION_ERROR",
    "message": "Email address is invalid",
    "details": [
      { "field": "email", "message": "Must be a valid email address" },
      { "field": "name", "message": "Required" }
    ]
  }
}
```

### HTTP status codes — the ones that actually matter

| Code | Use for |
|------|---------|
| 200 | Success |
| 201 | Created (POST that made a new resource) |
| 204 | Success, no body (DELETE) |
| 400 | Bad request — client sent invalid data |
| 401 | Unauthenticated — no valid credentials |
| 403 | Forbidden — authenticated but not authorized |
| 404 | Not found |
| 409 | Conflict — e.g., duplicate email |
| 422 | Validation error — well-formed but semantically invalid |
| 429 | Rate limited |
| 500 | Server error — never expose internals |

**Never return 200 with an error in the body.** Pick the right 4xx or 5xx.

---

## Versioning

### URL versioning (recommended)
```
/v1/users
/v2/users    # breaking change? bump the version
```

**When to bump the version:**
- Removing or renaming a field
- Changing a field's type
- Changing behavior that clients depend on

**When NOT to bump:** Adding new optional fields — these are backwards-compatible.

### Deprecation headers
```
Sunset: Sat, 31 Dec 2025 23:59:59 GMT
Deprecation: true
Link: </v2/users>; rel="successor-version"
```

---

## Authentication Patterns

| Pattern | Use when |
|---------|---------|
| Bearer JWT | User-facing APIs, sessions |
| API Key in header | Server-to-server, developer APIs |
| OAuth2 (Authorization Code) | Third-party integrations |
| OAuth2 (Client Credentials) | Machine-to-machine |

```
Authorization: Bearer eyJhbGciOiJSUzI1NiJ9...   # JWT
X-API-Key: sk_live_XXXXXXXXXXXXXXXX               # API key (use header, not query param)
```

**Never** put API keys in query parameters — they appear in logs.

---

## Pagination

### Offset pagination (simple, good for UIs)
```
GET /v1/users?page=2&perPage=20

Response:
{
  "data": [...],
  "meta": { "total": 247, "page": 2, "perPage": 20, "hasMore": true }
}
```

### Cursor pagination (large datasets, real-time data)
```
GET /v1/events?limit=20
GET /v1/events?limit=20&cursor=eyJpZCI6MTIzfQ==   # next page

Response:
{
  "data": [...],
  "meta": { "nextCursor": "eyJpZCI6MTQ0fQ==", "hasMore": true }
}
```

**When to use which:**
- Offset: when users need to jump to page 7 of results
- Cursor: when data changes frequently, or you have millions of rows

---

## Filtering and Sorting

```
# Filtering
GET /v1/users?filter[status]=active
GET /v1/users?filter[status][in]=active,pending
GET /v1/users?filter[createdAt][gte]=2024-01-01

# Sorting
GET /v1/users?sort=createdAt          # ascending
GET /v1/users?sort=-createdAt         # descending (leading dash)
GET /v1/users?sort=-createdAt,name    # multiple fields

# Field selection
GET /v1/users?fields=id,name,email    # sparse fieldsets
```

---

## Webhook Design

```json
POST https://customer-endpoint.com/webhooks
Content-Type: application/json
X-Webhook-Signature: sha256=abc123...
X-Webhook-Id: evt_01HX3YZABC
X-Webhook-Timestamp: 1705312800

{
  "id": "evt_01HX3YZABC",
  "type": "user.created",
  "createdAt": "2024-01-15T10:00:00Z",
  "data": {
    "id": "usr_abc",
    "email": "alice@example.com"
  }
}
```

**Signing (HMAC-SHA256):**
```javascript
const signature = crypto
  .createHmac('sha256', webhookSecret)
  .update(`${timestamp}.${body}`)
  .digest('hex');
// Header: X-Webhook-Signature: sha256=<signature>
```

**Delivery rules:**
- Retry on non-2xx with exponential backoff (1s, 5s, 30s, 5m, 30m)
- Include idempotency key so receivers can deduplicate retries
- Timeout after 30 seconds

---

## Rate Limiting

### Response headers (always include these)
```
X-RateLimit-Limit: 100
X-RateLimit-Remaining: 43
X-RateLimit-Reset: 1705312800    # Unix timestamp when limit resets
Retry-After: 60                  # seconds to wait (on 429 only)
```

### 429 response body
```json
{
  "error": {
    "code": "RATE_LIMITED",
    "message": "Too many requests. Retry after 60 seconds.",
    "retryAfter": 60
  }
}
```

### Strategy
- Per-user rate limits (not per-IP) for authenticated APIs
- Different limits per tier (free: 100/hour, pro: 5000/hour)
- Separate limits for read vs write operations

See `references/openapi-example.md` for a complete OpenAPI 3.0 spec showing all these patterns.

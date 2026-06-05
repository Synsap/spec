# RFC-0003 — Registry API

| Field | Value |
|---|---|
| RFC | 0003 |
| Title | Registry API Specification v1.0 |
| Status | **Draft** |
| Depends on | RFC-0001, RFC-0002 |
| Created | May 2026 |
| Discussion | [github.com/synsap/spec/discussions/3](https://github.com/synsap/spec/discussions/3) |

---

## Abstract

This RFC specifies the HTTP API that the Synsap registry exposes. It is the contract between the registry server and all clients: the `synsap` CLI, the web frontend, third-party tools, and federated private registries.

The API is versioned, JSON-native, and designed to be implementable by anyone — so organisations can run their own compliant private registry that any `synsap` client can talk to without modification.

---

## Base URL

```
Public registry:   https://registry.synsap.ai/v1
API docs:          https://registry.synsap.ai/v1/openapi.json
Health check:      https://registry.synsap.ai/healthz
```

---

## API principles

1. **JSON everywhere.** All request/response bodies are `application/json` except tarball upload (multipart) and download (octet-stream).
2. **Versioned from day one.** All endpoints prefixed `/v1/`. Breaking changes introduce `/v2/` with a 12-month deprecation window.
3. **Reads are always public.** All GET endpoints require no authentication.
4. **Idempotent writes.** PUT and PATCH are idempotent. POST is not.
5. **Consistent error shape.** Every error: `{ error: { code, message, docs_url, request_id } }`.
6. **Cursor-based pagination.** All list endpoints use cursor tokens, not offset.
7. **Federation-ready.** Any compliant server can implement this API. Private registries implement a subset.
8. **Async where necessary.** Operations > ~1s (security scan, tarball processing) return a job ID for polling.

### Standard headers

```
Authorization: Bearer <token>
Content-Type:  application/json
X-Synsap-Client: synsap/1.0.0
X-Request-Id:  <uuid>
```

### Rate limits

| Tier | Read | Write | Publish | Window |
|---|---|---|---|---|
| Unauthenticated | 100/min | — | — | per IP |
| Authenticated | 600/min | 60/min | 10/hour | per token |
| Verified creator | 600/min | 60/min | 50/hour | per token |

---

## Authentication

### Token format

```
synsap_live_xxxxxxxxxxxxxxxxxxxxxxxxxxxx   # production
synsap_test_xxxxxxxxxxxxxxxxxxxxxxxxxxxx   # sandbox
```

### Token scopes

| Scope | Permission |
|---|---|
| `packages:read` | Read package metadata and tarballs |
| `packages:publish` | Publish new package versions |
| `packages:deprecate` | Deprecate or yank versions |
| `org:read` | Read org membership and settings |
| `org:write` | Manage org membership |
| `webhook:write` | Create and delete webhooks |

### OIDC Trusted Publishing (recommended for CI)

Eliminates long-lived tokens from CI/CD. The registry exchanges a short-lived OIDC token (GitHub Actions, GitLab CI) for a short-lived registry token valid for one publish operation.

```yaml
# GitHub Actions — no secrets needed
permissions:
  id-token: write

steps:
  - run: synsap publish   # OIDC token picked up automatically
```

**Endpoint:** `POST /v1/auth/oidc/exchange`

```json
// Request
{ "id_token": "<oidc-token>", "package": "@acme/my-package" }

// Response
{ "token": "synsap_live_xxxx", "expires_at": "2026-05-20T10:15:00Z" }
```

---

## Packages API

### `GET /v1/packages/:scope/:name`

Get full metadata for a package. Returns all versions, latest version details, download stats, and security scan status.

```json
{
  "name": "@acme/fullstack-engineer",
  "type": "agent",
  "latest": "3.2.0",
  "dist_tags": { "latest": "3.2.0", "beta": "4.0.0-beta.1" },
  "versions": {
    "3.2.0": {
      "manifest":     {},
      "tarball_url":  "https://registry.synsap.ai/v1/tarballs/...",
      "integrity":    "sha256-abc123...",
      "published_at": "2026-05-01T10:00:00Z",
      "security_scan": { "status": "pass", "score": 94 }
    }
  },
  "downloads": { "last_day": 142, "last_week": 891, "last_month": 3204 }
}
```

### `GET /v1/packages/:scope/:name/:version`

Get metadata for a specific version or dist-tag.

### `GET /v1/tarballs/:scope/:name/:version.tar.gz`

Download a package tarball. Served via CDN. `Cache-Control: public, max-age=31536000, immutable` — content-addressed and permanent.

> **Important:** Clients MUST verify SHA-256 integrity against the metadata endpoint value before extracting.

### `POST /v1/resolve`

Resolve a full dependency graph server-side. Returns a flat list of resolved packages with pinned versions and tarball URLs. Optional for private registry implementations.

```json
// Request
{
  "packages": [
    { "name": "@acme/fullstack-engineer", "range": "^3.2" }
  ]
}

// Response
{
  "resolved": [
    { "name": "@acme/fullstack-engineer", "version": "3.2.0", "integrity": "sha256-..." },
    { "name": "@acme/react-expert", "version": "4.1.0", "required_by": ["@acme/fullstack-engineer@3.2.0"] }
  ],
  "conflicts": []
}
```

---

## Publish API

### `POST /v1/packages/:scope/:name/versions`

Publish a new version. Returns a job ID — package is staged but not publicly visible until security scan completes.

```
Content-Type: multipart/form-data
  manifest  (application/json)
  tarball   (application/octet-stream)
  checksum  (text/plain — SHA-256 hex)
```

```json
// Response — HTTP 202
{ "job_id": "job_abc123", "status": "pending", "eta_seconds": 15 }
```

### `GET /v1/jobs/:job_id`

Poll the status of an async job.

```json
// Complete
{
  "job_id": "job_abc123",
  "status": "complete",
  "result": {
    "package": "@acme/fullstack-engineer@3.2.0",
    "published": true,
    "security_scan": { "status": "pass", "score": 94, "findings": [] }
  }
}
```

### `PATCH /v1/packages/:scope/:name/versions/:version`

Deprecate or un-deprecate a version.

```json
{ "deprecated": true, "deprecation_message": "Use @acme/new-package instead" }
```

### `DELETE /v1/packages/:scope/:name/versions/:version`

Yank a version. Only permitted within 72 hours of publish AND if zero installs recorded.

---

## Search API

### `GET /v1/search`

```
Parameters:
  q       (required)  — full-text search, supports: type:skill author:acme tag:devops
  type    (optional)  — prompt | skill | bundle | rule | mcp | command | agent
  agent   (optional)  — filter by agent compatibility
  sort    (optional)  — relevance (default) | downloads | updated
  limit   (optional)  — default 10, max 50
  cursor  (optional)  — pagination cursor
```

```json
{
  "total": 1204,
  "cursor": "eyJwYWdlIjoy...",
  "results": [
    {
      "name":        "@acme/fullstack-engineer",
      "type":        "agent",
      "version":     "3.2.0",
      "security_scan": { "status": "pass", "score": 94 },
      "downloads":   { "last_month": 3204 },
      "install":     "synsap install @acme/fullstack-engineer"
    }
  ]
}
```

### `GET /v1/search/suggest`

Autocomplete suggestions. Returns up to 8 package name suggestions matching a prefix.

---

## Users & Organisations API

- `GET /v1/users/:username` — public profile
- `GET /v1/users/:username/packages` — packages by user
- `GET /v1/orgs/:org` — org profile
- `GET /v1/orgs/:org/members` — member list (auth required)
- `PUT /v1/orgs/:org/members/:username` — add/update member
- `DELETE /v1/orgs/:org/members/:username` — remove member
- `POST /v1/tokens` — create access token
- `DELETE /v1/tokens/:token_id` — revoke token

---

## Security API

- `GET /v1/packages/:scope/:name/versions/:version/security` — full scan report
- `POST /v1/packages/:scope/:name/versions/:version/security/reports` — report a vulnerability
- `GET /v1/security/advisories` — public advisories feed

---

## Webhooks

### Event types

| Event | Trigger |
|---|---|
| `package.published` | New version published and scan passed |
| `package.publish_failed` | Version rejected by scan |
| `package.deprecated` | Version marked deprecated |
| `security.advisory` | New public advisory published |

### Payload format

```
POST https://your-server.example.com/webhooks/synsap
X-Synsap-Event:     package.published
X-Synsap-Delivery:  evt_abc123
X-Synsap-Signature: sha256=<hmac-sha256-of-body>

{ "event": "package.published", "data": { ... } }
```

> **Always verify the `X-Synsap-Signature` header.** Compute `HMAC-SHA256(body, secret)` and compare.

---

## Federation — Private Registries

### Minimum Viable Registry (required endpoints)

| Endpoint | Purpose |
|---|---|
| `GET /v1` | Registry identity + feature flags |
| `GET /v1/packages/:scope/:name` | Package metadata |
| `GET /v1/packages/:scope/:name/:version` | Version metadata |
| `GET /v1/tarballs/:scope/:name/:version` | Tarball download |
| `POST /v1/packages/:scope/:name/versions` | Publish |
| `GET /v1/jobs/:job_id` | Poll async job |
| `GET /v1/search` | Search |
| `GET /healthz` | Health check |

### Discovery endpoint

```json
// GET /v1
{
  "name":         "Acme Internal Registry",
  "spec_version": "1.0",
  "public":       false,
  "scopes":       ["@acme"],
  "features": {
    "search":    true,
    "webhooks":  true,
    "oidc":      true
  }
}
```

---

## Error catalogue

| Code | HTTP | Meaning |
|---|---|---|
| `E_NOT_FOUND` | 404 | Package or version does not exist |
| `E_VERSION_EXISTS` | 409 | Version already published |
| `E_SCAN_FAILED` | 422 | Security scan rejected the package |
| `E_UNAUTHORIZED` | 401 | No token or invalid token |
| `E_FORBIDDEN` | 403 | Token lacks required scope |
| `E_SCOPE_TAKEN` | 409 | Scope already claimed |
| `E_SCOPE_PRIVATE` | 403 | Scope is private; publish to owning registry |
| `E_YANK_WINDOW_EXPIRED` | 409 | 72-hour yank window passed |
| `E_YANK_HAS_INSTALLS` | 409 | Version has installs; use deprecation instead |
| `E_MANIFEST_INVALID` | 422 | manifest.yaml failed schema validation |
| `E_RATE_LIMITED` | 429 | Too many requests |

```json
{
  "error": {
    "code":       "E_VERSION_EXISTS",
    "message":    "Version 3.2.0 of @acme/fullstack-engineer already exists.",
    "docs_url":   "https://synsap.ai/errors/E_VERSION_EXISTS",
    "request_id": "req_abc123"
  }
}
```

---

## Unresolved questions

1. **Should the resolve endpoint be mandatory for compliant private registries?**
2. **What is the retention policy for security scan results when the scanner is updated?**
3. **Should the API support mirroring/proxying the public registry?**
4. **GraphQL vs REST for the web frontend?** (REST only for v1 — GraphQL deferred)
5. **How are download counts protected from inflation attacks?**

---

*RFC-0003 · Registry API · Draft · May 2026*

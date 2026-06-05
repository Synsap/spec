# RFC-0006 — Private Registry Protocol

| Field | Value |
|---|---|
| RFC | 0006 |
| Title | Private Registry Protocol |
| Status | **Draft** |
| Depends on | RFC-0001, RFC-0002, RFC-0003 |
| Created | May 2026 |
| Discussion | [github.com/synsap/spec/discussions/6](https://github.com/synsap/spec/discussions/6) |

---

## Abstract

This RFC specifies how organisations deploy and operate their own `synsap`-compatible private registry: the three deployment models, the minimum protocol surface a compliant server must implement, transparent request routing, scope ownership and claim verification, proxy and mirror modes, private security scanning, and a Docker-based reference implementation.

---

## Motivation

Not all agents and skills should be public. An organisation's `@acme/customer-support-agent` — trained on proprietary data, wired to internal tools, containing business logic — must never be published to the public registry. At the same time, that agent depends on public packages like `@community/git-workflow`.

> **Design goal:** A developer runs `synsap install @acme/my-agent` and gets the private package from the org registry plus all public dependencies from `synsap.ai` — transparently, in one command.

---

## Three deployment models

### Model A — Cloud-Hosted (synsap.ai managed)

Private packages hosted on `synsap.ai` under a private org namespace. No infrastructure to manage.

- **Use when:** Teams of 2–50. No compliance requirement for on-premise.
- **Scanning:** Full L1+L2+L3 scanner.
- **Limitation:** Packages stored on synsap.ai servers. Not suitable for highly regulated environments.

### Model B — Self-Hosted (org-run server)

Organisation runs their own registry server using the reference Docker image.

- **Use when:** Enterprises with data residency requirements. Full control needed.
- **Scanning:** Configurable: synsap.ai scanner API, local open-source scanner, or disabled.
- **Limitation:** Organisation responsible for availability, backups, and upgrades.

### Model C — Air-Gapped (fully offline)

No outbound internet. All packages (public and private) mirrored into org registry. Nothing calls synsap.ai.

- **Use when:** Defence, finance, healthcare — outbound internet prohibited.
- **Scanning:** Must run open-source scanner locally.
- **Limitation:** Mirror must be manually updated before going offline.

---

## Protocol compliance

### Minimum Viable Registry (required endpoints)

| Endpoint | Required for |
|---|---|
| `GET /v1` | Registry identity + feature flags |
| `GET /v1/packages/:scope/:name` | `synsap info`, version resolution |
| `GET /v1/packages/:scope/:name/:version` | `synsap install` (metadata) |
| `GET /v1/tarballs/:scope/:name/:version` | `synsap install` (download) |
| `POST /v1/packages/:scope/:name/versions` | `synsap publish` |
| `GET /v1/jobs/:job_id` | `synsap publish` (poll scan) |
| `GET /v1/search` | `synsap search` |
| `GET /healthz` | Health check |

### Compliance test suite

```bash
npx @synsap/compliance-check https://your-registry.example.com

# Output:
  MVR (required)
  ✓  GET /v1                    → spec_version: "1.0"
  ✓  GET /v1/packages/:scope    → 200 with valid metadata
  ✓  GET /v1/tarballs/:scope    → 200 binary, integrity header
  ✓  POST /v1/packages/...      → 202 with job_id
  ✓  GET /healthz               → 200 { status: "ok" }
  
Result: COMPLIANT
```

---

## Request routing

The `synsap` CLI routes requests based on package scope. Developers never need to know which registry a package lives in.

```yaml
# .synsap/config.yaml
registries:
  "@acme":   "https://registry.mycompany.internal/v1"  # private
  default:   "https://registry.synsap.ai/v1"           # public fallback

registry_tokens:
  "registry.mycompany.internal": "${SYNSAP_PRIVATE_TOKEN}"
```

Install output — mixed registry, one command:

```
$ synsap install @acme/my-agent

Resolving @acme/my-agent@1.0.0 from registry.mycompany.internal...

  Dependencies:
  ├── @acme/internal-skill@2.0.0    → registry.mycompany.internal  [private]
  ├── @community/git-workflow@1.5.3 → registry.synsap.ai           [public]
  └── @acme-oss/formatter@3.0.1    → registry.synsap.ai           [public]

✓ 3 packages installed in 2.1s
```

> **Security:** The CLI never sends a private registry token to the public registry, and never sends the public registry token to a private registry.

---

## Scope ownership

A scope (e.g. `@acme`) is exclusively owned by one entity — a user or organisation.

### Personal scopes

`@username` is automatically granted on account creation. Always reserved for that user.

### Org scopes

To claim `@acme`:
1. User must be an owner of the GitHub org `acme`
2. synsap.ai verifies via GitHub API
3. If verified: `@acme` scope granted
4. Only org members can publish `@acme/*` packages

### Scope squatting prevention

- Scopes matching active GitHub orgs (≥ 10 members OR ≥ 5 repos) cannot be claimed by unaffiliated accounts
- Well-known company names (Forbes 2000) are reserved until the company claims them
- Inactive scopes (zero publishes in 24 months, zero downloads) can be reclaimed via verified dispute

---

## Proxy & mirror mode

### Proxy mode (default for Model B)

Requests for packages not in the private registry are forwarded to the upstream registry and cached.

```yaml
# Registry server config.yaml
mode: proxy

uplinks:
  public:
    url: https://registry.synsap.ai/v1
    timeout: 10s

packages:
  "@mycompany/*":
    access: authenticated
    publish: org_members
    proxy: false           # never forward to upstream

  "**":
    access: authenticated
    proxy: public
    cache_ttl: 3600
```

### Mirror mode (air-gap preparation)

Pre-downloads packages from the public registry into local storage. When mirroring a `bundle` package, all registry dependencies declared under `dependencies` (skills, prompts, agents, rules) must also be mirrored — `mirror-sync` fetches them automatically by reading the bundle manifest.

```bash
# Run on a machine WITH internet access
npx @synsap/mirror-sync \
  --registry-url https://registry.mycompany.internal/v1 \
  --packages "@community/git-workflow@^1.5" \
  --token $MIRROR_TOKEN

# Or sync by lock file:
npx @synsap/mirror-sync --lock ./synsap.lock
```

---

## Air-gap mode

```yaml
# ~/.synsap/config.yaml — developer machine
registries:
  default: "https://registry.mycompany.internal/v1"

airgap: true    # fails loudly if CLI would call synsap.ai
```

When `airgap: true`:
- Any request to a domain not in `registries` config fails with `E_AIRGAP_VIOLATION`
- `synsap login` uses token-based auth only — no OAuth browser flow
- Update checks are disabled

---

## Security scanning options for private packages

| Option | How | Suitable for | Trade-off |
|---|---|---|---|
| A — synsap.ai scanner API | Send tarball to cloud scanner | Model A, Model B (low sensitivity) | Package content leaves org network |
| B — Local open-source scanner | Run L1+L2 inside org network | Model B, Model C (air-gapped) | L3 requires self-hosted LLM |
| C — Disabled (not recommended) | No scanning | Fully controlled internal publishers only | No automated protection |

---

## Reference implementation

```yaml
# docker-compose.yaml
services:
  registry:
    image: ghcr.io/synsap/registry:latest
    ports: ["4874:4874"]
    environment:
      REGISTRY_URL:    "https://registry.mycompany.internal"
      STORAGE_BACKEND: "filesystem"        # or s3, gcs, azure
      UPLINK_URL:      "https://registry.synsap.ai/v1"
      SCAN_MODE:       "local"             # or api, disabled
      DATABASE_URL:    "postgresql://..."
    volumes:
      - ./data:/data
      - ./config.yaml:/etc/synsap/config.yaml

  postgres:
    image: postgres:16-alpine
    environment:
      POSTGRES_DB: synsap_registry
```

### Storage backends

| Backend | Config |
|---|---|
| Filesystem | `STORAGE_BACKEND=filesystem` |
| S3 / R2 / MinIO | `STORAGE_BACKEND=s3` |
| Google Cloud | `STORAGE_BACKEND=gcs` |
| Azure Blob | `STORAGE_BACKEND=azure` |

---

## Unresolved questions

1. **Should self-hosted registries be required to register with synsap.ai?** Required for scope lock, optional otherwise.
2. **How do we handle a self-hosted registry going offline while a public package depends on it?** Fail loudly — no silent fallback.
3. **What is the mirror sync frequency SLA for air-gapped environments?** Recommendation only — not enforceable.

---

*RFC-0006 · Private Registry Protocol · Draft · May 2026*

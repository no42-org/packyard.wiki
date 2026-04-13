# Packyard

Packyard is a self-hosted, authenticated artifact distribution platform for **OpenNMS Meridian** — the commercial LTS distribution. It delivers GPG-signed RPM, Debian, and OCI container packages to paying subscribers through standard package manager tooling (`dnf`, `apt`, `docker pull`) using HTTP Basic Auth with component-scoped subscription keys.

---

## Table of Contents

1. [Project Status](#project-status)
2. [Problem Statement](#problem-statement)
3. [Technical Research](#technical-research)
4. [Design and Architecture Decisions](#design-and-architecture-decisions)
5. [Architectural Overview](#architectural-overview)
6. [C4 Architecture Diagrams](#c4-architecture-diagrams)
7. [Implementation Goals](#implementation-goals)
8. [Testing](#testing)

---

## Project Status

| Epic | Scope | Status |
|------|-------|--------|
| 1 — Platform Foundation | Docker Compose stack, Traefik TLS, URL structure, GPG endpoint | ✅ Done |
| 2 — Subscription Authentication | Auth service, forwardAuth, SQLite key store, component scope | ✅ Done |
| 3 — Key Management API | CRUD admin API, structured errors, usage tracking | ✅ Done |
| 4 — Promotion Pipeline | RustFS staging, RPM/DEB/OCI GitHub Actions promotion workflows | ✅ Done |
| 5 — Hardening & CI | CI pipeline, integration tests, verify script, local dev docs | 🔄 In Progress |

**Current branch:** `feat/ci-pipeline` — CI pipeline, integration test workflow, Apple Silicon arm64 fix, multi-arch aptly image, manual test plan.

**Implemented and merged:**
- Full Docker Compose stack with all services wired
- Auth service with forwardAuth, component-scope enforcement (RPM bug fixed: `{component}/{year}/{os-arch}` path order), instant revocation
- Admin API (create / list / inspect / revoke), idempotent revocation, structured error schema
- Promotion workflows: `promote-rpm.yml`, `promote-deb.yml`, `promote-oci.yml`
- CI: `ci.yml` (auth unit tests → Docker image builds), `integration.yml` (stack smoke test)
- Multi-arch aptly image: `ghcr.io/no42-org/packyard-aptly` built via `build-aptly.yml` (linux/amd64 + linux/arm64)
- `docker-compose.override.local.yml` — arm64 override swaps zot to `zot-linux-arm64`
- `local-testing/verify.sh` — 12-check automated smoke test
- Dependabot: npm, Go modules, GitHub Actions, Docker image pins

---

## Problem Statement

OpenNMS Meridian is distributed to approximately 500 paying subscribers across three deployment components: **Core**, **Minion**, and **Sentinel**. Each subscriber holds a license scoped to one or more of these components.

### The Challenge

Meridian must be installable using **standard operating system tooling** — `dnf` on RHEL/CentOS, `apt` on Debian/Ubuntu, and `docker pull` for OCI images. This means the distribution channel must behave like a native OS package repository, not a custom download portal or web app.

At the same time, access must be:
- **Authenticated** — only subscribers with valid keys may download packages
- **Component-scoped** — a Core-only subscriber cannot pull Minion or Sentinel packages
- **Revocable** — access must be terminable instantly when a subscription lapses
- **Auditable** — each key access is counted for usage reporting

### Constraints

- Subscribers use automated tooling (Ansible, Terraform, Kubernetes pull secrets) — custom UIs or login flows are a non-starter
- Repository URLs must be **stable across time** — once published, a `meridian-2025` RPM URL must never change
- The platform must run on a **single VM** with Docker Compose — no Kubernetes, no cloud-managed services
- Admin operations (key provisioning, revocation) must be **network-isolated** from the public-facing endpoints

### Solution Space

The solution is a purpose-built ingress platform that sits in front of standard repository backends (nginx/createrepo_c for RPM, Aptly for DEB, Zot for OCI) and enforces subscription authentication at the Traefik forwardAuth layer — invisible to the subscriber's package manager.

---

## Technical Research

### Traefik v3 forwardAuth

A dedicated research session verified Traefik v3's forwardAuth integration patterns against the official documentation and GitHub source code. Key findings:

**Routing and middleware attachment**
- Middleware is attached per-router via the `middlewares:` array — there is no global middleware mechanism
- This enables selective application: authenticated routes get `forwardAuth`, unauthenticated routes (GPG key endpoint) do not
- Three router categories must be explicit: authenticated-public, unauthenticated-public, and admin-internal

**Middleware chain ordering**
- `forwardAuth` must be placed **before** `stripPrefix` in the middleware chain
- The auth service needs to see the full request path (e.g. `/rpm/core/...`) to validate component scope
- If `stripPrefix` runs first, the auth service loses the component prefix and cannot enforce scoping

**Fail-closed behaviour**
- If the auth service is unavailable, Traefik returns HTTP 503 — never HTTP 200
- This guarantees that an outage of the auth service blocks all access rather than opening it

**Access log credential redaction**
- Authorization headers must be explicitly redacted in Traefik's access log configuration
- Config: `Authorization: redact` prevents subscriber credentials from appearing in logs (NFR requirement)

**File provider**
- Dynamic configuration uses the file provider with `watch: true` enabled by default
- Directory-based config is preferred over single-file for modularity

### Package Repository Tooling

| Format | Tool | Version | Notes |
|--------|------|---------|-------|
| RPM | createrepo_c + nginx | — | Metadata rebuild must be serialised per component/OS |
| DEB | Aptly | 1.6.2 | Snapshot model: 2 most recent retained per component/year |
| OCI | Zot | v2.1.2 | OCI Distribution Spec v1 compliant, multi-arch (x86_64 + ARM64) |
| Staging | RustFS | latest | S3-compatible; loopback-only (127.0.0.1:9000) |
| Signing | GPG + cosign | — | Keys live in GHA secrets only; never written to VM disk |

### Authentication Approach

HTTP Basic Auth was chosen over alternatives (tokens in headers, OAuth, mTLS) because:
- It is natively supported by `dnf`, `apt`, and `docker` without extra configuration
- Credentials can be embedded in repo URLs for automated deployments (`https://key:@pkg.hzn.opennms.com/...`)
- No custom client-side tooling is required

The auth service uses **SQLite in WAL mode** as the key store, with a pure-Go driver (no CGo) for cross-platform builds. No in-process caching — every request hits SQLite directly to guarantee instant revocation.

---

## Design and Architecture Decisions

### ADR-1: Traefik as TLS Terminator and Auth Gateway

**Decision:** Use Traefik 3.6 as the single ingress point with ACME/Let's Encrypt TLS and forwardAuth middleware.

**Rationale:** Traefik's forwardAuth middleware enables clean separation between authentication logic (the Go auth service) and routing logic (Traefik). This avoids embedding auth in every backend service. ACME integration eliminates certificate management overhead on a single-VM deployment.

**Consequence:** All routing rules must be defined explicitly per-router. The admin entrypoint (`127.0.0.1:8443`) is a separate Traefik entrypoint bound to loopback only, ensuring the admin API is unreachable from the public network at the socket level.

---

### ADR-2: Component-Scoped Subscription Keys

**Decision:** Subscription keys are scoped to one or more Meridian components (Core, Minion, Sentinel), enforced at the forwardAuth layer by matching the request path prefix against the key's allowed components.

**Rationale:** Meridian licenses are sold per-component. A subscriber with a Core-only license must not be able to pull Minion packages. Enforcement at the ingress layer (rather than the application layer) ensures this cannot be bypassed by hitting backend endpoints directly.

**Key format:** `crypto/rand` 32 bytes → 64-character lowercase hex string. Not a UUID — random bytes provide higher entropy and no structure to exploit.

---

### ADR-3: No In-Process Auth Caching

**Decision:** The forwardAuth service reads SQLite on every request; no in-memory cache.

**Rationale:** FR11 requires that key revocation takes effect immediately. Any TTL-based cache would create a window where a revoked key continues to authenticate. The performance cost (sub-millisecond SQLite WAL reads) is acceptable given the <100ms forwardAuth budget (NFR1).

---

### ADR-4: Year-Versioned Repository URLs

**Decision:** Repository paths include the Meridian year (e.g. `/rpm/core/meridian-2025/rhel/9/`). These paths are immutable after publication.

**Rationale:** Subscribers configure their package manager once and expect it to work indefinitely. A URL that changes between Meridian releases forces manual reconfiguration across 500 subscribers. Year-versioned paths coexist on the same platform — `meridian-2024` and `meridian-2025` live side by side.

---

### ADR-5: SQLite as Key Store (KeyStore Interface)

**Decision:** Define a `KeyStore` interface with 5 methods first; implement with SQLite. The interface is the contract — the implementation is swappable.

```
KeyStore interface:
  CreateKey(ctx, req) → Key, error
  GetByValue(ctx, value) → Key, error
  ListKeys(ctx, filter) → []Key, error
  RevokeKey(ctx, id) → error
  IncrementUsage(ctx, id) → error
```

**SQLite config:** WAL mode, `synchronous=NORMAL`, `busy_timeout=5000ms`, `MaxOpenConns=1` (single writer, no connection pool conflicts).

**Rationale:** SQLite is sufficient for 500 subscribers and eliminates an external database dependency. The interface boundary keeps the auth service testable and the persistence layer replaceable if load grows.

---

### ADR-6: Serialised RPM Metadata Rebuilds

**Decision:** GitHub Actions concurrency group `rpm-publish-{component}-{os}` with `cancel-in-progress: false` serialises `createrepo_c` runs per component/OS combination.

**Rationale:** Concurrent `createrepo_c` runs on the same repository directory corrupt `repomd.xml`. Queuing (not cancelling) ensures no publish run is dropped — each queues behind the previous.

---

### ADR-7: Aptly Snapshot Retention Policy

**Decision:** Retain the 2 most recent Aptly snapshots per component/year. Before any snapshot deletion, guard with `aptly publish list -raw` to ensure the snapshot is not currently published.

**Rationale:** Deleting a live Aptly snapshot corrupts the published repository. The retention guard prevents this. Two snapshots provide a rollback point without unbounded disk growth.

---

### ADR-8: Admin API Network Isolation

**Decision:** The admin API (key provisioning) is served on a separate Traefik entrypoint bound to `127.0.0.1:8443`. It is not reachable from the public internet at the TCP/IP level.

**Rationale:** Key management operations (create, revoke, list) must never be accessible to subscribers. Binding to loopback enforces this at the OS socket level — no routing rule, firewall rule, or middleware misconfiguration can expose it.

---

### Error Response Schema

Admin API errors follow a structured **Code + Message** pattern:

```json
{
  "code": "KEY_SCOPE_MISMATCH",
  "message": "Key 'abc123' is scoped to 'core' but requested path is '/minion/'",
  "component_requested": "minion",
  "key_scope": "core"
}
```

- `code` — machine-readable SCREAMING_SNAKE_CASE constant for programmatic handling
- `message` — human-readable description with enough context to diagnose without reading logs
- Additional fields — context-specific key/value pairs for support and debugging

Package serving endpoints (RPM/DEB/OCI) return bare `HTTP 401` with no body on auth failure — `dnf`/`apt`/`docker` do not parse response bodies, so structured errors would be wasted bytes.

---

## Architectural Overview

### System Topology

```
Internet
    │
    ▼ :443 (0.0.0.0)
┌─────────────────────────────────┐
│         Traefik 3.6.12          │
│   TLS termination (ACME/LE)     │
│   forwardAuth middleware        │
│   Access log: Authorization:    │
│   redact, ClientUsername: drop  │
└──────┬──────────┬───────────────┘
       │          │ forwardAuth
       │          ▼
       │   ┌─────────────┐
       │   │ auth service│  Go 1.26 + chi v5
       │   │  :8080      │  SQLite (WAL mode)
       │   └─────────────┘
       │
       ├──► rpm (nginx) — /rpm/{component}/{year}/{os}/{arch}/
       ├──► deb (nginx) → aptly — /deb/{component}/{dist}/
       ├──► zot (OCI registry) — /v2/{component}/
       └──► static (nginx) — /gpg-key.pub  [no auth]

:8443 (127.0.0.1 only)
┌─────────────────────────────────┐
│      Traefik admin entrypoint   │
│      → auth service admin API   │
└─────────────────────────────────┘

Internal (backend network only):
┌──────────┐    ┌──────────────────────┐
│  RustFS  │◄───│ GHA Promotion Runner  │
│ staging  │    │  (RPM/DEB/OCI sign   │
│ :9000    │    │   + publish)         │
└──────────┘    └──────────────────────┘
```

### Network Segmentation

| Network | Members | Purpose |
|---------|---------|---------|
| `proxy` | Traefik, auth, rpm, deb, zot, static | Public-facing serving |
| `backend` | auth, aptly, RustFS | Promotion pipeline and key store |

### Service Inventory

| Service | Image | Role |
|---------|-------|------|
| `traefik` | `traefik:3.6.12` | Ingress, TLS, forwardAuth routing |
| `auth` | `./auth` (Go 1.26 build) | Subscription key validation + admin API |
| `rpm` | `./rpm` (nginx + createrepo_c) | RPM package + metadata serving |
| `deb` | `nginx:alpine` | Aptly public data serving |
| `aptly` | `ghcr.io/no42-org/packyard-aptly:1.6.2` | DEB repository management (multi-arch: amd64 + arm64) |
| `zot` | `ghcr.io/project-zot/zot-linux-amd64:v2.1.2` | OCI registry (arm64: `zot-linux-arm64`) |
| `rustfs` | `rustfs/rustfs:latest` | S3-compatible staging (loopback only) |
| `rustfs-init` | `amazon/aws-cli:latest` | One-shot init: creates `staging` bucket |
| `backup` | `keinos/sqlite3:latest` | Daily SQLite backup of the key store |
| `static` | `nginx:alpine` | Public GPG/cosign key endpoint |

### Auth Flow (per request)

```
Subscriber request
    │
    ▼
Traefik router match
    │
    ▼
forwardAuth → auth service
    │             │
    │             ├─ Parse Basic Auth header
    │             ├─ GetByValue(key) from SQLite
    │             ├─ Validate component scope vs X-Forwarded-Uri
    │             ├─ IncrementUsage(key.id)
    │             └─ Return 200 (allow) or 401 (deny) or 503 (error)
    │
    ▼
stripPrefix middleware (strips /rpm/, /deb/, etc.)
    │
    ▼
Backend service (rpm nginx / aptly nginx / zot)
```

### Repository URL Structure

```
RPM:  https://pkg.hzn.opennms.com/rpm/{component}/meridian-{year}/{os}/{major}/{arch}/
DEB:  https://pkg.hzn.opennms.com/deb/{component}/dists/meridian-{year}/
OCI:  https://pkg.hzn.opennms.com/v2/{component}/meridian/manifests/{tag}
GPG:  https://pkg.hzn.opennms.com/gpg-key.pub  (unauthenticated)
```

**Component values:** `core` | `minion` | `sentinel`

**RPM OS targets:** `rhel/8`, `rhel/9`, `rhel/10`, `centos/10`

**DEB OS targets:** Debian 12 (bookworm), Debian 13 (trixie), Ubuntu 22.04 (jammy), Ubuntu 24.04 (noble)

---

## C4 Architecture Diagrams

### Level 1 — System Context

Who uses Packyard and what external systems does it depend on.

```mermaid
C4Context
    title System Context — Packyard

    Person(subscriber, "Subscriber", "Meridian customer using dnf, apt, or docker pull to install packages")
    Person(operator, "Operator", "OpenNMS staff provisioning and revoking subscription keys")
    Person(ci, "GHA Pipeline", "GitHub Actions runner promoting and signing build artifacts")

    System(packyard, "Packyard", "Self-hosted authenticated artifact distribution platform. Serves GPG-signed RPM, DEB, and OCI packages to paying subscribers via HTTP Basic Auth with component-scoped keys.")

    System_Ext(letsencrypt, "Let's Encrypt", "ACME certificate authority for TLS")
    System_Ext(github, "GitHub Actions", "CI/CD platform — signs and promotes build artifacts into Packyard staging")

    Rel(subscriber, packyard, "Downloads packages", "HTTPS :443 / HTTP Basic Auth")
    Rel(operator, packyard, "Manages subscription keys", "HTTPS :8443 / Admin API (loopback only)")
    Rel(ci, packyard, "Promotes signed artifacts to staging", "S3 API (loopback :9000)")
    Rel(packyard, letsencrypt, "Obtains and renews TLS certificates", "ACME / HTTPS")
```

---

### Level 2 — Container

The eight services running inside Docker Compose and how they connect.

```mermaid
C4Container
    title Container Diagram — Packyard

    Person(subscriber, "Subscriber")
    Person(operator, "Operator")
    Person(ci, "GHA Pipeline")

    System_Boundary(packyard, "Packyard (Docker Compose on single VM)") {
        Container(traefik, "Traefik", "3.6.12", "TLS termination via ACME. Routes all inbound traffic. Applies forwardAuth middleware on authenticated routes. Admin entrypoint bound to 127.0.0.1:8443.")
        Container(auth, "Auth Service", "Go 1.26.2 / chi v5", "Validates HTTP Basic Auth credentials. Enforces component scope against request path. Exposes key management admin API. Reads/writes SQLite on every request — no cache.")
        ContainerDb(sqlite, "SQLite", "WAL mode", "Subscription key store. Single writer (MaxOpenConns=1). busy_timeout=5000ms.")
        Container(rpm, "RPM Server", "nginx + createrepo_c", "Serves RPM packages and yum repository metadata. Year-versioned paths: /rpm/{component}/meridian-{year}/{os}/{arch}/")
        Container(aptly, "Aptly", "v1.6.2 (multi-arch)", "Manages DEB repository snapshots. Retains 2 most recent per component/year. Prune guard prevents deleting live snapshots. Custom image: ghcr.io/no42-org/packyard-aptly")
        Container(deb, "DEB Server", "nginx", "Serves Aptly public data. Path: /deb/{component}/dists/meridian-{year}/")
        Container(zot, "OCI Registry", "Zot v2.1.2", "OCI Distribution Spec v1. Multi-arch (x86_64 + ARM64). Path: /v2/{component}/meridian/")
        Container(rustfs, "RustFS", "S3-compatible", "Artifact staging bucket. Bound to 127.0.0.1:9000 — not reachable from public internet.")
        Container(static, "Static Server", "nginx", "Serves GPG public key at /gpg-key.pub. No authentication required.")
    }

    Rel(subscriber, traefik, "Package download", "HTTPS :443")
    Rel(operator, traefik, "Key management", "HTTPS :8443 (loopback)")
    Rel(ci, rustfs, "Upload signed artifact", "S3 API (loopback)")
    Rel(traefik, auth, "forwardAuth on every package request", "HTTP — X-Forwarded-Uri header")
    Rel(auth, sqlite, "Key lookup + usage increment", "SQL / WAL")
    Rel(traefik, rpm, "Proxy (after auth)", "HTTP — stripPrefix /rpm/")
    Rel(traefik, deb, "Proxy (after auth)", "HTTP — stripPrefix /deb/")
    Rel(traefik, zot, "Proxy (after auth)", "HTTP — stripPrefix /v2/")
    Rel(traefik, static, "Proxy (no auth)", "HTTP")
    Rel(deb, aptly, "Reads published repository data", "filesystem volume")
    Rel(ci, rpm, "createrepo_c rebuild after promote", "GHA runner on VM")
    Rel(ci, aptly, "aptly import + snapshot + publish", "GHA runner on VM")
    Rel(ci, zot, "cosign-signed image push", "OCI / HTTPS")
```

---

### Level 3 — Component (Auth Service)

Internal structure of the auth service — the most critical component in the system.

```mermaid
C4Component
    title Component Diagram — Auth Service

    Container(traefik, "Traefik", "3.6.12", "Routes requests and calls forwardAuth")

    Container_Boundary(auth, "Auth Service (Go 1.26.2)") {
        Component(router, "HTTP Router", "chi v5", "Mounts forwardAuth handler at /auth and admin API routes at /admin/keys. Two separate route groups — public forwardAuth and loopback-only admin.")
        Component(forwardauth, "ForwardAuth Handler", "HTTP handler", "Parses Basic Auth header. Calls KeyStore.GetByValue. Validates key component scope against X-Forwarded-Uri path prefix. Calls KeyStore.IncrementUsage on success. Returns 200 (allow) / 401 (deny) / 503 (auth service error).")
        Component(adminapi, "Admin API Handler", "HTTP handler", "POST /keys — create key with label and component scope. GET /keys — list with optional filters. GET /keys/{id} — inspect detail. DELETE /keys/{id} — revoke.")
        Component(keystore, "KeyStore", "Go interface", "CreateKey / GetByValue / ListKeys / RevokeKey / IncrementUsage. Interface defined first — implementation is swappable.")
        Component(sqliteimpl, "SQLite KeyStore", "modernc.org/sqlite (pure Go)", "Implements KeyStore. WAL mode. MaxOpenConns=1 (single writer). busy_timeout=5000ms. Key values are 64-char hex (crypto/rand 32 bytes).")
    }

    ContainerDb(sqlite, "SQLite DB", "File on named volume", "subscription_keys table: id, value, label, components, created_at, revoked_at, usage_count")

    Rel(traefik, forwardauth, "GET /auth", "HTTP — X-Forwarded-Uri, Authorization headers")
    Rel(traefik, adminapi, "CRUD /admin/keys", "HTTP — loopback :8443 only")
    Rel(router, forwardauth, "routes /auth")
    Rel(router, adminapi, "routes /admin/keys")
    Rel(forwardauth, keystore, "GetByValue(keyValue), IncrementUsage(id)")
    Rel(adminapi, keystore, "CreateKey, ListKeys, RevokeKey, GetByValue")
    Rel(keystore, sqliteimpl, "delegates to concrete implementation")
    Rel(sqliteimpl, sqlite, "SQL reads/writes", "WAL / busy_timeout")
```

---

## Implementation Goals

The project is structured as five epics, each delivering a vertically complete slice of functionality.

### Epic 1 — Platform Foundation ✅

**Goal:** A running Docker Compose stack with Traefik TLS termination, correct URL structure for all three package formats, and a publicly accessible GPG key endpoint.

| Story | Deliverable | Status |
|-------|-------------|--------|
| 1.1 | Docker Compose scaffold with Traefik 3.6 and ACME TLS | ✅ |
| 1.2 | GPG public key served at `/gpg/meridian.asc` (unauthenticated) | ✅ |
| 1.3 | Package serving URL structure (RPM/DEB/OCI path hierarchy) | ✅ |

**Success:** `curl https://pkg.hzn.opennms.com/gpg/meridian.asc` returns the GPG public key. All backend URL paths resolve to the correct service.

---

### Epic 2 — Subscription Authentication ✅

**Goal:** Every package endpoint requires a valid subscription key. Invalid or missing credentials return HTTP 401. The admin API is isolated to loopback.

| Story | Deliverable | Status |
|-------|-------------|--------|
| 2.1 | Go auth service scaffold with `KeyStore` interface + SQLite implementation | ✅ |
| 2.2 | forwardAuth endpoint: validates key value, checks component scope, increments usage | ✅ |
| 2.3 | Traefik middleware wiring — forwardAuth on all package routes; admin entrypoint on 127.0.0.1:8443 | ✅ |

**Bug fixed:** RPM component extraction used wrong path segment index (`parts[2]` → `parts[1]`); actual URL format is `/rpm/{component}/{year}/{os-arch}/`, not `{os-arch}/{component}/...`.

**Success:** `dnf install` with a valid Core key succeeds. The same key against a Minion path returns 401. Revoking the key takes effect on the next request.

---

### Epic 3 — Key Management API ✅

**Goal:** The admin API provides full CRUD for subscription keys, with structured error responses and usage tracking.

| Story | Deliverable | Status |
|-------|-------------|--------|
| 3.1 | `POST /keys` — create key with label and component scope | ✅ |
| 3.2 | `GET /keys` — list all keys with optional `?component=` filter | ✅ |
| 3.3 | `GET /keys/{id}` — inspect key detail including usage count | ✅ |
| 3.4 | `DELETE /keys/{id}` — revoke key; idempotent (204 if already revoked, 404 if never existed) | ✅ |

**Success:** An operator can provision a new subscriber key, verify it works, revoke it, and confirm the revocation takes effect — all without touching the database directly.

---

### Epic 4 — Promotion Pipeline ✅

**Goal:** Signed packages can be promoted from RustFS staging to the live repositories through GitHub Actions workflows.

| Story | Deliverable | Status |
|-------|-------------|--------|
| 4.1 | RustFS staging bucket + `aws-cli` init container | ✅ |
| 4.2 | RPM promotion: pull from staging, GPG sign, `createrepo_c` rebuild (serialised per component/OS) | ✅ |
| 4.3 | DEB promotion: Aptly import, snapshot, publish, prune old snapshots | ✅ |
| 4.4 | OCI promotion: pull from staging, `cosign` sign, push to Zot | ✅ |

**Success:** A GHA `workflow_dispatch` run results in a signed, installable package at the correct URL. Concurrent promotion runs for the same component/OS queue rather than corrupt each other (concurrency group with `cancel-in-progress: false`).

---

### Epic 5 — Hardening & CI 🔄

**Goal:** The platform is verified with automated CI, a local development experience, and documented manual test procedures.

| Deliverable | Status |
|-------------|--------|
| `ci.yml` — auth unit tests + Docker image builds on every push/PR | ✅ |
| `integration.yml` — stack smoke test on every push/PR | ✅ |
| `build-aptly.yml` — multi-arch aptly image published to ghcr.io | ✅ |
| Dependabot: Actions SHAs, Go modules, Docker images | ✅ |
| `docker-compose.override.local.yml` — arm64 override (Apple Silicon) | ✅ |
| `local-testing/verify.sh` — 12-check automated smoke test | ✅ |
| Local development docs (README "Local Development" section) | ✅ |
| Manual test plan | ✅ |
| Container hardening: `cap_drop: [ALL]`, `read_only: true`, `no-new-privileges` on all services | ✅ |
| Promotion workflow hardening: immutable action SHA pins, concurrency guards, GPG placeholder guard, crane checksum verification | ✅ |
| Replace `ssh-keyscan` with stored `SSH_KNOWN_HOST` secret in all promotion workflows | ✅ |
| End-to-end subscriber install test (RPM, DEB, OCI) | ⬜ |
| Production deployment runbook | ⬜ |

#### GitHub Actions Secrets

The promotion workflows require the following repository secrets (**Settings → Secrets and variables → Actions**):

| Secret | Description |
|--------|-------------|
| `SSH_PRIVATE_KEY` | Private key for the `deploy` user on the production host |
| `SSH_KNOWN_HOST` | Pre-verified host fingerprint — see below |
| `HOST` | Hostname or IP of the production server |
| `RUSTFS_ACCESS_KEY` | RustFS S3 access key (same as `.env`) |
| `RUSTFS_SECRET_KEY` | RustFS S3 secret key (same as `.env`) |
| `GPG_PRIVATE_KEY` | ASCII-armored GPG private key for RPM/DEB signing |
| `GPG_KEY_ID` | Key ID or fingerprint (e.g. `ops@example.com`) |
| `GPG_PASSPHRASE` | Passphrase protecting the GPG private key |
| `COSIGN_PRIVATE_KEY` | cosign private key (`cosign.key` contents) |
| `COSIGN_PASSWORD` | Passphrase protecting the cosign private key |

**Obtaining `SSH_KNOWN_HOST`**

The promotion workflows connect to the production host over SSH to publish signed artifacts. Rather than trusting whatever key the host presents at connection time (`ssh-keyscan` is vulnerable to MITM), the host fingerprint is pre-pinned as a repository secret.

Run once from a trusted network:

```bash
ssh-keyscan -H pkg.example.com
```

Copy the output line (e.g. `|1|...|... ssh-ed25519 AAAA...`) into a new repository secret named `SSH_KNOWN_HOST`.

Before adding it, verify the fingerprint matches what the server reports directly:

```bash
# On the production host
ssh-keygen -lf /etc/ssh/ssh_host_ed25519_key.pub
```

The fingerprint must match. If it does not, the network path is compromised — do not proceed.

---

## Coverage Summary

| Requirement Type | Count | Covered |
|-----------------|-------|---------|
| Functional Requirements | 34 | 34/34 ✅ |
| Non-Functional Requirements | 17 | 17/17 ✅ |
| Epics | 5 | 4/5 ✅ (Epic 5 in progress) |
| User Journeys | 5 | 5/5 ✅ |

---

## Testing

| Resource | Purpose |
|----------|---------|
| [Manual Test Plan](Manual-Test-Plan) | Step-by-step guide to learn the stack and verify all scenarios: forwardAuth, scope enforcement, key lifecycle, metrics, log redaction, backup integrity |
| `local-testing/verify.sh` | Automated 12-check smoke test (~60s) — run after stack startup to confirm all routes work |
| `.github/workflows/integration.yml` | CI integration test — runs on every push and PR |

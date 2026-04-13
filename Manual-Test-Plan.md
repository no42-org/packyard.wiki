A hands-on walkthrough for learning how the stack works and verifying all key scenarios.
Run each section in order — later sections depend on state created earlier.

The automated smoke test (`local-testing/verify.sh`) covers 12 checks in ~60 seconds.
This plan goes deeper: OCI scope, short-password fast-reject, expired keys, cross-scope isolation,
metric counter verification, log redaction, and backup integrity.

---

## Prerequisites

Stack running with the CI override (HTTP, no TLS required):

```bash
# x86-64
docker compose -f docker-compose.yml -f docker-compose.override.ci.yml up -d

# Apple Silicon (arm64)
docker compose -f docker-compose.yml \
               -f docker-compose.override.ci.yml \
               -f docker-compose.override.local.yml \
               up -d
```

Tools needed: `docker`, `curl`, `jq`

| Port | Purpose |
|------|---------|
| `:80` | Traefik — all subscriber-facing routes |
| `:8080` | Auth admin API (published by CI override) |
| `:9090` | Auth Prometheus metrics (published by CI override) |

---

## 1. Stack Health

**What this teaches:** how to verify all services are running and what the health check endpoints look like.

```bash
docker compose -f docker-compose.yml -f docker-compose.override.ci.yml ps
```

Expected: all services show `running` or `healthy`. The `rustfs-init` service shows `exited (0)` — it is a one-shot init container that creates the staging bucket on first start.

```bash
# Traefik is ready when the static file endpoint returns 200
curl -v http://localhost/gpg/meridian.asc

# Auth service health
curl -s http://localhost:8080/health
```

Expected: HTTP 200 for both.

---

## 2. Unauthenticated Routes

**What this teaches:** `/gpg/` is served by the `static` nginx container and is deliberately outside Traefik's forwardAuth middleware. No credentials are needed.

```bash
curl -o /dev/null -w "%{http_code}\n" http://localhost/gpg/meridian.asc
curl -o /dev/null -w "%{http_code}\n" http://localhost/gpg/cosign.pub
```

Expected: `200` for both.

```bash
curl -s http://localhost/gpg/meridian.asc | head -3
```

Expected: ASCII-armored GPG key (`-----BEGIN PGP PUBLIC KEY BLOCK-----`).

**Negative — authenticated routes without credentials return 401:**

```bash
curl -o /dev/null -w "%{http_code}\n" http://localhost/rpm/core/2025/el9-x86_64/
```

Expected: `401` — Traefik called `/auth`, auth rejected the missing credentials.

---

## 3. Subscription Key Lifecycle

**What this teaches:** the admin API (`:8080`) is the control plane. Keys are 64-char hex IDs used as HTTP Basic passwords.

### 3.1 Create keys

The `core` and `minion` keys are captured into shell variables because they are used throughout later sections — scope cross-checks (§5), revocation (§6), and metrics (§7). The `sentinel` key is created without capturing its ID: the only new thing to verify here is the full JSON response shape, so `jq .` is used instead of `jq -r '.id'`.

```bash
# core key — saved for §5 scope tests and §6 revocation
CORE_KEY=$(curl -s -X POST http://localhost:8080/api/v1/keys \
  -H 'Content-Type: application/json' \
  -d '{"component": "core", "label": "test-core"}' | jq -r '.id')
echo "core key: $CORE_KEY"

# minion key — saved for §5 cross-scope tests and §7 metrics
MINION_KEY=$(curl -s -X POST http://localhost:8080/api/v1/keys \
  -H 'Content-Type: application/json' \
  -d '{"component": "minion", "label": "test-minion"}' | jq -r '.id')
echo "minion key: $MINION_KEY"
```

Expected: 64-character hex strings. HTTP 201.

The third call demonstrates the full response shape — no need to save the ID since no later step requires a sentinel-scoped key:

```bash
curl -s -X POST http://localhost:8080/api/v1/keys \
  -H 'Content-Type: application/json' \
  -d '{"component": "sentinel", "label": "test-sentinel"}' | jq .
```

Expected fields: `id`, `component`, `label`, `active` (true), `created_at`.

### 3.2 List and filter

```bash
# All keys
curl -s http://localhost:8080/api/v1/keys | jq 'length'

# Filter by component
curl -s "http://localhost:8080/api/v1/keys?component=core" | jq '.[].label'

# Invalid component — 400
curl -s -o /dev/null -w "%{http_code}\n" \
  "http://localhost:8080/api/v1/keys?component=invalid"
```

Expected: `400` with `{"code":"INVALID_COMPONENT","message":"..."}`.

### 3.3 Inspect a key

```bash
curl -s "http://localhost:8080/api/v1/keys/${CORE_KEY}" | jq .
```

Expected: full key object with `"active": true`.

```bash
# Non-existent key → 404
curl -s -o /dev/null -w "%{http_code}\n" \
  "http://localhost:8080/api/v1/keys/$(printf '%064s' | tr ' ' '0')"
```

Expected: `404` with `{"code":"KEY_NOT_FOUND","message":"..."}`.

### 3.4 Key with expiry

Generate an expiry timestamp 1 hour from now. The `date` command syntax differs between macOS (BSD) and Linux (GNU):

```bash
# macOS
EXPIRY=$(date -u -v+1H +%Y-%m-%dT%H:%M:%SZ)

# Linux
EXPIRY=$(date -u -d '+1 hour' +%Y-%m-%dT%H:%M:%SZ)

# Portable — tries GNU date first, falls back to BSD
EXPIRY=$(date -u -d '+1 hour' +%Y-%m-%dT%H:%M:%SZ 2>/dev/null \
  || date -u -v+1H +%Y-%m-%dT%H:%M:%SZ)

echo "expires: $EXPIRY"
```

```bash
EXPIRY_KEY=$(curl -s -X POST http://localhost:8080/api/v1/keys \
  -H 'Content-Type: application/json' \
  -d "{\"component\": \"core\", \"label\": \"expiry-test\", \"expires_at\": \"${EXPIRY}\"}" \
  | jq -r '.id')
echo "expiry key: $EXPIRY_KEY"
```

The key is valid for the next hour. Confirm it works now:

```bash
curl -u "subscriber:${EXPIRY_KEY}" \
  -o /dev/null -w "%{http_code}\n" \
  http://localhost/rpm/core/2025/el9-x86_64/
```

Expected: `200`.

**To observe expiry without waiting an hour**, create a second key that expires in 10 seconds:

```bash
EXPIRY_SHORT=$(date -u -d '+10 seconds' +%Y-%m-%dT%H:%M:%SZ 2>/dev/null \
  || date -u -v+10S +%Y-%m-%dT%H:%M:%SZ)

SHORT_KEY=$(curl -s -X POST http://localhost:8080/api/v1/keys \
  -H 'Content-Type: application/json' \
  -d "{\"component\": \"core\", \"label\": \"short-expiry\", \"expires_at\": \"${EXPIRY_SHORT}\"}" \
  | jq -r '.id')

# Works immediately
curl -u "subscriber:${SHORT_KEY}" \
  -o /dev/null -w "before expiry: %{http_code}\n" \
  http://localhost/rpm/core/2025/el9-x86_64/

sleep 11

# Rejected after expiry
curl -u "subscriber:${SHORT_KEY}" \
  -o /dev/null -w "after expiry:  %{http_code}\n" \
  http://localhost/rpm/core/2025/el9-x86_64/
```

Expected: `before expiry: 200`, then `after expiry: 401`.

### 3.5 Invalid component on create

```bash
curl -s -X POST http://localhost:8080/api/v1/keys \
  -H 'Content-Type: application/json' \
  -d '{"component": "unknown", "label": "bad"}' | jq .
```

Expected: HTTP `400`, `{"code":"INVALID_COMPONENT","message":"..."}`.

---

## 4. ForwardAuth — Allow / Deny

**What this teaches:** every request to `/rpm/`, `/deb/`, `/oci/` goes through Traefik → `GET /auth` → auth service. The auth service reads the `X-Forwarded-Uri` header to extract the component and compares it against the key's scope.

### 4.1 Valid key — allowed

```bash
# RPM: /rpm/{component}/{year}/{os-arch}/
curl -u "subscriber:${CORE_KEY}" \
  -o /dev/null -w "%{http_code}\n" \
  http://localhost/rpm/core/2025/el9-x86_64/

# DEB: /deb/{component}/{year}/
curl -u "subscriber:${CORE_KEY}" \
  -o /dev/null -w "%{http_code}\n" \
  http://localhost/deb/core/2025/
```

Expected: RPM → `200` (nginx serves an empty directory listing). DEB → `200` or `404`.

A `404` on the DEB path is **not an auth failure** — it means auth passed and Traefik forwarded the request to the `deb` nginx container, but nginx found no Aptly-published content at that path (no packages have been promoted yet). You can tell the difference by the response body: an auth rejection is a bare `401` with an **empty body** (the auth service never sends a body); a nginx 404 comes back with an HTML page and a `Server: nginx/...` header.

### 4.2 Wrong password — denied

```bash
BAD_KEY=$(printf '%064s' | tr ' ' 'x')
curl -u "subscriber:${BAD_KEY}" \
  -o /dev/null -w "%{http_code}\n" \
  http://localhost/rpm/core/2025/el9-x86_64/
```

Expected: `401`.

### 4.3 Short password — fast-rejected before DB lookup

The auth service rejects passwords that are not exactly 64 characters before touching the database.

```bash
curl -u "subscriber:tooshort" \
  -o /dev/null -w "%{http_code}\n" \
  http://localhost/rpm/core/2025/el9-x86_64/
```

Expected: `401` (no DB lookup happens).

### 4.4 No credentials — denied

```bash
curl -o /dev/null -w "%{http_code}\n" \
  http://localhost/rpm/core/2025/el9-x86_64/
```

Expected: `401`.

---

## 5. Component Scope Enforcement

**What this teaches:** a key scoped to `core` cannot access `minion` or `sentinel` repos, even with a valid key value. Enforcement happens in the auth service by comparing the key's `component` field against the path segment extracted from `X-Forwarded-Uri`.

```bash
# core key vs minion path — denied
curl -u "subscriber:${CORE_KEY}" \
  -o /dev/null -w "%{http_code}\n" \
  http://localhost/rpm/minion/2025/el9-x86_64/

# core key vs sentinel path — denied
curl -u "subscriber:${CORE_KEY}" \
  -o /dev/null -w "%{http_code}\n" \
  http://localhost/rpm/sentinel/2025/el9-x86_64/

# minion key vs core path — denied
curl -u "subscriber:${MINION_KEY}" \
  -o /dev/null -w "%{http_code}\n" \
  http://localhost/rpm/core/2025/el9-x86_64/

# minion key vs its own scope — allowed
curl -u "subscriber:${MINION_KEY}" \
  -o /dev/null -w "%{http_code}\n" \
  http://localhost/rpm/minion/2025/el9-x86_64/
```

Expected: first three `401`, last one `200`.

### 5.1 OCI component extraction

OCI paths use `/oci/v2/meridian-{component}/...`. The auth service strips the `meridian-` prefix when extracting the component.

```bash
# core key on OCI core repo
curl -u "subscriber:${CORE_KEY}" \
  -o /dev/null -w "%{http_code}\n" \
  "http://localhost/oci/v2/meridian-core/tags/list"

# core key on OCI minion repo — denied
curl -u "subscriber:${CORE_KEY}" \
  -o /dev/null -w "%{http_code}\n" \
  "http://localhost/oci/v2/meridian-minion/tags/list"

# Path without meridian- prefix — denied (unrecognised format)
curl -u "subscriber:${CORE_KEY}" \
  -o /dev/null -w "%{http_code}\n" \
  "http://localhost/oci/v2/someother-repo/tags/list"
```

Expected: first `200` or `404` (Zot has no images pushed yet, but auth passed), second and third `401`.

---

## 6. Key Revocation

**What this teaches:** revocation is immediate — the next forwardAuth call rejects the key. Revocation is idempotent.

```bash
# Confirm key works
curl -u "subscriber:${CORE_KEY}" \
  -o /dev/null -w "%{http_code}\n" \
  http://localhost/rpm/core/2025/el9-x86_64/
```

Expected: `200`.

```bash
# Revoke
curl -s -X DELETE "http://localhost:8080/api/v1/keys/${CORE_KEY}" \
  -o /dev/null -w "%{http_code}\n"
```

Expected: `204`.

```bash
# Same request immediately after — denied
curl -u "subscriber:${CORE_KEY}" \
  -o /dev/null -w "%{http_code}\n" \
  http://localhost/rpm/core/2025/el9-x86_64/
```

Expected: `401`.

```bash
# Revoke again — idempotent 204
curl -s -X DELETE "http://localhost:8080/api/v1/keys/${CORE_KEY}" \
  -o /dev/null -w "%{http_code}\n"

# Revoke a key that never existed — 404
curl -s -X DELETE \
  "http://localhost:8080/api/v1/keys/$(printf '%064s' | tr ' ' '0')" \
  -o /dev/null -w "%{http_code}\n"
```

Expected: `204` (already revoked, idempotent), then `404`.

```bash
# Revoked key is still visible in admin API with active=false
curl -s "http://localhost:8080/api/v1/keys/${CORE_KEY}" | jq '{id, active}'
```

Expected: `{"id": "...", "active": false}`.

---

## 7. Prometheus Metrics

**What this teaches:** the auth service exposes counters and histograms tracking every forwardAuth decision.

```bash
curl -s http://localhost:9090/metrics | grep packyard_auth
```

Expected metric names:

```
packyard_auth_requests_total{status="allowed"}
packyard_auth_requests_total{status="denied"}
packyard_auth_duration_seconds_bucket{...}
packyard_auth_duration_seconds_sum
packyard_auth_duration_seconds_count
```

Verify counters increment:

```bash
BEFORE=$(curl -s http://localhost:9090/metrics \
  | grep 'packyard_auth_requests_total{status="allowed"}' | awk '{print $2}')

curl -u "subscriber:${MINION_KEY}" \
  -o /dev/null http://localhost/rpm/minion/2025/el9-x86_64/

AFTER=$(curl -s http://localhost:9090/metrics \
  | grep 'packyard_auth_requests_total{status="allowed"}' | awk '{print $2}')

echo "allowed: before=$BEFORE after=$AFTER"
```

Expected: `after` = `before + 1`.

---

## 8. Log Redaction

**What this teaches:** the auth service must never log credential values (security NFR). Normal forwardAuth decisions — allow and deny — produce **no log line at all**. This is intentional: logging every auth call would be extremely noisy at production volume and risks leaking credential context. The only auth log entries you will ever see are warnings (`IncrementUsage` failure) and errors (store unavailable).

Make some requests — an allow and a scope-mismatch deny — then check the logs:

```bash
curl -u "subscriber:${MINION_KEY}" \
  http://localhost/rpm/minion/2025/el9-x86_64/ > /dev/null  # allow

curl -u "subscriber:${MINION_KEY}" \
  http://localhost/rpm/core/2025/el9-x86_64/ > /dev/null    # scope mismatch — deny

docker compose -f docker-compose.yml -f docker-compose.override.ci.yml \
  logs --no-log-prefix auth | tail -20
```

Expected: **no new log lines** from either request. Every deny path — bad credentials, unknown key, revoked key, scope mismatch — returns 401 silently. There is no log entry that would even contain a `key_id` to redact on a denied request. The allow path is equally silent unless `IncrementUsage` fails (an error condition not seen under normal operation).

Verify the key value never appears anywhere in the full log history:

```bash
docker compose -f docker-compose.yml -f docker-compose.override.ci.yml \
  logs --no-log-prefix auth | grep -c "${MINION_KEY}"
```

Expected: `0`.

---

## 9. Backup Verification

**What this teaches:** the `backup` service writes a daily `sqlite3 .backup` to the `auth-backup` volume. The backup is transaction-safe and integrity-checked.

The `backup` container is Alpine-based (`keinos/sqlite3`) — it has `sh`, not bash. The script uses `#!/bin/sh` and is fully POSIX-compatible.

```bash
# Trigger on-demand backup
docker compose -f docker-compose.yml -f docker-compose.override.ci.yml \
  exec backup /scripts/backup-keystore.sh

# List backup files
docker compose -f docker-compose.yml -f docker-compose.override.ci.yml \
  exec backup ls -lh /backup/
```

Expected: at least one file named `keystore-YYYYMMDD-HHMMSS.db`.

```bash
# Verify integrity and row count
LATEST=$(docker compose -f docker-compose.yml -f docker-compose.override.ci.yml \
  exec backup ls -t /backup/ | head -1 | tr -d '\r')

docker compose -f docker-compose.yml -f docker-compose.override.ci.yml \
  exec backup sqlite3 /backup/${LATEST} \
  "PRAGMA integrity_check; SELECT count(*) FROM subscription_key;"
```

Expected: `ok` from integrity check, then a row count matching the number of keys created.

---

## 10. Cleanup

```bash
# Revoke remaining test keys
curl -s -X DELETE "http://localhost:8080/api/v1/keys/${MINION_KEY}" \
  -o /dev/null -w "minion key revoked: %{http_code}\n"

# Confirm no active keys remain
curl -s http://localhost:8080/api/v1/keys | jq '[.[] | select(.active)] | length'

# Tear down (add -v to also remove volumes)
docker compose -f docker-compose.yml -f docker-compose.override.ci.yml down
```

---

## Coverage vs verify.sh

`local-testing/verify.sh` is a fast automated smoke test (12 checks, ~60s). This plan adds:

| Scenario | verify.sh | This plan |
|----------|-----------|-----------|
| Stack startup | ✅ | ✅ |
| Traefik readiness | ✅ | ✅ |
| Auth health | ✅ | ✅ |
| GPG unauthenticated | ✅ | ✅ |
| RPM valid key | ✅ | ✅ |
| RPM bad key | ✅ | ✅ |
| RPM wrong scope | ✅ | ✅ |
| DEB valid key | ✅ | ✅ |
| Metrics presence | ✅ | ✅ |
| Key revocation | partial | ✅ full lifecycle |
| OCI scope | — | ✅ |
| Short password fast-reject | — | ✅ |
| Invalid component on create | — | ✅ |
| Expired key | — | ✅ |
| Cross-scope isolation matrix | — | ✅ |
| Metric counter increment | — | ✅ |
| Log redaction | — | ✅ |
| Backup integrity | — | ✅ |

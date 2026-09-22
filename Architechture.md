# Architecture

This page describes the current system architecture — what exists and how
it fits together. For *why* each choice was made, see
[Architecture Decisions](./architecture-decisions.md).

---

## System overview

```mermaid
flowchart TB
    Client[Browser]
    CF[Cloudflare<br/>DNS / proxy — optional]
    App[Spring Boot container<br/>Render]

    subgraph App_Internals[" "]
        direction TB
        RL[ratelimit/<br/>filter — runs first]
        RD[redirect/<br/>cache-aside lookup]
        URL[url/<br/>create + owns short_urls]
        AN[analytics/<br/>click tracking]
    end

    Redis[(Redis<br/>Upstash)]
    PG[(PostgreSQL<br/>Neon)]

    Client --> CF --> App
    App --> RL
    RL -->|allowed| RD
    RL -.->|429, rejected| Client
    RD -->|cache hit| Redis
    RD -->|cache miss| URL
    URL --> PG
    URL -->|populate cache| Redis
    App --> AN
    AN --> PG
    App -->|POST /urls| URL
```

**Single deployable unit** (modular monolith): one container, one deploy
pipeline. Modules are folders enforced by Java package-private visibility,
not separate services — see ADR-001, ADR-004.

---

## Deployment architecture

```mermaid
flowchart LR
    User[User] --> CF[Cloudflare<br/>optional]
    CF --> Render[Render<br/>free web service<br/>Docker container]
    Render -->|JDBC| Neon[Neon<br/>free Postgres]
    Render -->|rediss://| Upstash[Upstash<br/>free Redis]
```

All four pieces are free-tier services (ADR-002: containerized, not
serverless — long-running container avoids JVM cold starts and keeps a
persistent DB connection pool).

---

## Modules

| Module | Responsibility | Owns |
|---|---|---|
| `url/` | Create short codes, validate + store target URLs | `short_urls` table |
| `redirect/` | Resolve a code to a target URL, cache-aside | Nothing directly — calls `url/`'s service on cache miss (ADR-005) |
| `ratelimit/` | Throttle requests per IP before they reach anything else | Redis counter keys |
| `analytics/` | Record click events | `click_events` table |
| `common/` | Cross-cutting infra only (Redis config, global exception handling) | — |

---

## Data model

**`short_urls`** (owned by `url/`)

| Column | Notes |
|---|---|
| `id` | Internal PK, never exposed |
| `code` | Random Base62, unique + indexed (ADR-006) |
| `target_url` | |
| `created_at` | |
| `expires_at` | Nullable — added Phase 1 |
| `click_count` | Denormalized counter, updated on redirect |

**`click_events`** (owned by `analytics/`)

| Column | Notes |
|---|---|
| `id` | Internal PK |
| `short_code` | Not a foreign key — decoupled from `url/`'s table (ADR-005 spirit) |
| `timestamp` | |
| `ip_hash` | Salted SHA-256, never raw IP (ADR-010) |
| `user_agent` | |
| `referrer` | |

---

## Request flow — resolving a short URL

```mermaid
sequenceDiagram
    participant B as Browser
    participant RL as ratelimit/
    participant RD as redirect/
    participant R as Redis
    participant U as url/
    participant P as Postgres
    participant A as analytics/

    B->>RL: GET /abc123
    alt over limit
        RL-->>B: 429 Too Many Requests
    else allowed
        RL->>RD: forward request
        RD->>R: GET url:abc123
        alt cache hit
            R-->>RD: target URL
        else cache miss
            RD->>U: resolve("abc123")
            U->>P: SELECT ... WHERE code = ?
            P-->>U: row (or not found)
            U-->>RD: target URL
            RD->>R: SET url:abc123 (populate cache)
        end
        RD->>A: record click (async decision — ADR-010)
        RD-->>B: 302 Location: target URL
    end
```

---

## Tech stack

| Layer | Choice | Why |
|---|---|---|
| Language / framework | Java 21, Spring Boot 3.3 | Existing skill set (ADR-002 accepts the cold-start trade-off this implies) |
| Database | PostgreSQL (Neon) | Source of truth for URLs and clicks |
| Cache | Redis (Upstash) | Cache-aside for redirects, rate-limit counters — introduced Phase 2 (ADR-007) |
| Hosting | Render | Free-tier container hosting, auto-deploy from GitHub |
| CDN/DNS | Cloudflare (optional) | Fronting Render, added later if a custom domain is used |
| Internal structure | Package-by-feature, layered within each module | ADR-003, ADR-004 |

---

## Build phase status

See [Architecture Decisions](./architecture-decisions.md#phased-build-order)
for the full phase list and reasoning. Update the checklist below as each
phase ships and redeploys:

- [ ] Phase 0 — MVP (`url/` + `redirect/`, Postgres only)
- [ ] Phase 1 — Validation + expiry
- [ ] Phase 2 — Redis cache-aside
- [ ] Phase 3 — Rate limiting
- [ ] Phase 4 — SSRF/abuse protection
- [ ] Phase 5 — Click analytics
- [ ] Phase 6 — Load testing + chaos testing
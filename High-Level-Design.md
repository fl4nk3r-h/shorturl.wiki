# High-Level Design (HLD)

This document describes the system at the module level — what each module
is responsible for, how modules interact, and the non-functional
priorities that shaped those boundaries. For per-file detail, see the
[Low-Level Design](./Low-Level-Design). For *why* each choice was made
over its alternatives, see [Architecture Decisions](./Architecture-Decisions).

---

## System boundary

One deployable unit (ADR-001: modular monolith). A single Spring Boot
process handles everything — no network hop between modules, no service
discovery, one deploy pipeline. The system boundary is the container
itself; everything inside it is organized, not distributed.

```mermaid
flowchart TB
    Client[Browser] --> App[Single Spring Boot process]
    App --> PG[(PostgreSQL)]
    App --> Redis[(Redis)]
```

## Module responsibility matrix

| Module | Owns | Does not own | Talks to |
|---|---|---|---|
| `url/` | Short-code creation, `short_urls` table, input validation | Redirect resolution, caching, rate limiting | Postgres directly |
| `redirect/` | Resolving a code to a target URL, cache population | The `short_urls` table itself | Redis directly; `url/`'s service on cache miss (never Postgres directly — ADR-005) |
| `ratelimit/` | Per-IP request throttling, runs before every other module | Any business logic about URLs | Redis directly |
| `analytics/` | Recording click events, `click_events` table | Deciding *whether* a redirect is valid | Postgres directly |
| `common/` | Cross-cutting infrastructure wiring only (Redis connection bean, global error formatting) | Any feature logic | Nothing feature-specific |

**Design principle enforced by this table:** every module owns exactly one
table (or no table). No two modules read or write the same table — the
one place this could have happened (`redirect/` reading `short_urls`) was
deliberately routed through `url/`'s service instead (ADR-005), so the
"owns" column stays true without exception.

## Request flow — the two entry points

There are exactly two ways a request enters the system, and each has a
distinct non-functional priority:

**1. `POST /urls` (create) — correctness matters more than speed.**
A user creating a link can tolerate a few hundred milliseconds; what they
can't tolerate is a validation gap (ADR-009) or a colliding code
(ADR-006). This path goes straight through `url/`'s full validation and
persistence logic every time — no caching, because writes must be correct
before they're fast.

**2. `GET /{code}` (redirect) — speed and availability matter more than
freshness.** This is the hot path — vastly more frequent than creates —
and it's built around that: `ratelimit/` rejects abuse before any
expensive work happens, `redirect/` tries Redis before Postgres, and a
briefly stale cached URL is an acceptable trade-off for lower latency
(ADR-007).

```mermaid
sequenceDiagram
    participant B as Browser
    participant RL as ratelimit/
    participant RD as redirect/
    participant U as url/
    participant A as analytics/

    B->>RL: GET /abc123
    RL->>RD: allowed
    RD->>RD: check Redis
    alt cache miss
        RD->>U: resolve("abc123")
    end
    RD->>A: record click
    RD-->>B: 302
```

## Non-functional priorities driving the module boundaries

- **Redirect availability > redirect freshness** → cache-aside, not
  write-through (ADR-007)
- **Cheap requests rejected before expensive ones run** → `ratelimit/`
  sits first in the pipeline, not wrapped around the DB call (ADR-008)
- **Schema changes should touch one module, not many** → strict
  one-table-per-module ownership, `redirect/` never queries `short_urls`
  directly (ADR-005)
- **Security validation is stateless, needs no infrastructure** →
  `UrlValidator` is pure logic inside `url/`, addable in its own phase
  with zero new infra (ADR-009)
- **Analytics must not become a liability** → `analytics/` stores hashed,
  not raw, IPs (ADR-010)

## What this HLD deliberately does not cover

Per-class responsibilities, method signatures, and field-level detail live
in the LLD — this document stops at the module boundary on purpose, so it
stays accurate even as individual classes inside a module change.
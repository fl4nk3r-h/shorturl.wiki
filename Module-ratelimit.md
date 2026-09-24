# Module: ratelimit/

> **Status: designed, not yet built.** Planned for Phase 3 — depends on
> Redis, which doesn't exist in the system until Phase 2. This page
> documents the design ahead of implementation, matching the phased build
> order in [Architecture Decisions](./Architecture-Decisions#phased-build-order).

Owns per-IP request throttling. Positioned to run before every other
module — see [ADR-008](./Architecture-Decisions#adr-008-rate-limiting--redis-fixed-window-per-ip-checked-first-in-the-pipeline).

---

## Responsibility

| In scope | Out of scope |
|---|---|
| Deciding allow/deny for a request, per IP | Any business logic about URLs |
| Reading/writing Redis counter keys | Caching redirect targets — that's `redirect/` |
| Running first in the filter chain, before routing | Deciding *how* a request is handled once allowed |

## Class diagram

```mermaid
classDiagram
    class RateLimitFilter {
        +doFilter(HttpServletRequest, HttpServletResponse, FilterChain) void
    }
    class RateLimiterService {
        +tryAcquire(String clientKey) boolean
    }

    RateLimitFilter --> RateLimiterService
    RateLimiterService ..> Redis : INCR + EXPIRE
```

Split for the same reason as every controller/service pair in this
codebase: `RateLimiterService` has no HTTP awareness at all — given any
string key, it returns allow/deny. That means it can be unit-tested
against a real or fake Redis client without ever booting a servlet
container, which `RateLimitFilter` (HTTP-only, extracts the IP, calls the
service) can't offer on its own.

## Sequence diagram — a request arriving at the filter

```mermaid
sequenceDiagram
    participant B as Browser
    participant F as RateLimitFilter
    participant S as RateLimiterService
    participant R as Redis

    B->>F: any request
    F->>F: resolve client IP (X-Forwarded-For or remote addr)
    F->>S: tryAcquire(ip)
    S->>R: INCR rate_limit:{ip}
    alt first request in window
        S->>R: EXPIRE rate_limit:{ip} (window seconds)
    end
    R-->>S: current count
    alt count <= limit
        S-->>F: allowed
        F->>F: chain.doFilter() — request proceeds normally
    else count > limit
        S-->>F: denied
        F-->>B: 429 Too Many Requests
    end
```

Deliberately runs as a servlet **filter**, not inside `redirect/`'s
controller — this is what lets it reject a flood before Postgres or even
Redis's *other* keys (the URL cache) get touched, which is the entire
point of ADR-008.

## Data owned

No table. Redis keys only, of the form `rate_limit:{ip}`, each with a TTL
equal to the window — self-expiring, nothing to clean up manually.

## Known, accepted limitation

Fixed-window counting (not sliding-window/token-bucket): a burst can
briefly exceed the nominal limit right at a window boundary. Documented as
acceptable at this project's scale in ADR-008, not silently ignored.

## Related decisions

[ADR-008](./Architecture-Decisions#adr-008) (mechanism, ordering, and
the fixed-window trade-off)
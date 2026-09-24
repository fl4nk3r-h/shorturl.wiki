# Module: redirect/

Owns resolving a short code to a target URL, and the cache-aside pattern
around that lookup. Owns no data of its own — deliberately, see
[ADR-005](./Architecture-Decisions.md#adr-005-redirect-calls-urls-service-never-queries-short_urls-directly).

---

## Responsibility

| In scope | Out of scope |
|---|---|
| Checking Redis for a cached target URL | Creating short URLs — that's `url/` |
| Calling `url/`'s service on a cache miss | Querying `short_urls` directly — never |
| Populating the cache after a miss | Deciding rate limits — that's `ratelimit/`, runs earlier |
| Returning the `302` | Recording the click itself — delegates to `analytics/` |

## Class diagram

```mermaid
classDiagram
    class RedirectController {
        +redirect(String code) ResponseEntity
    }
    class RedirectService {
        +resolveAndTrack(String code) String
    }
    class UrlService {
        <<url/ module>>
        +resolve(String code) String
    }
    class ClickTracker {
        <<analytics/ module>>
        +record(String code, HttpServletRequest) void
    }

    RedirectController --> RedirectService
    RedirectService --> UrlService : cache miss only
    RedirectService --> ClickTracker : every request
    RedirectService ..> Redis : cache read/write
```

No entity, no repository in this module — that absence is intentional,
not incomplete. `redirect/` reads through `url/`'s service and Redis
only; it never becomes a second thing in the codebase that knows the
`short_urls` schema.

## Sequence diagram — `GET /{code}`

```mermaid
sequenceDiagram
    participant B as Browser
    participant RL as ratelimit/ RateLimitFilter
    participant Ctrl as RedirectController
    participant Svc as RedirectService
    participant R as Redis
    participant U as url/ UrlService
    participant A as analytics/ ClickTracker

    B->>RL: GET /abc123
    alt over limit
        RL-->>B: 429
    else allowed
        RL->>Ctrl: forward request
        Ctrl->>Svc: resolveAndTrack("abc123")
        Svc->>R: GET url:abc123
        alt cache hit
            R-->>Svc: target URL
        else cache miss
            Svc->>U: resolve("abc123")
            U-->>Svc: target URL (or not-found/expired)
            Svc->>R: SET url:abc123 (TTL)
        end
        Svc->>A: record(code, request)
        Svc-->>Ctrl: target URL
        Ctrl-->>B: 302 Location: target URL
    end
```

Two open decisions this diagram intentionally simplifies, tracked
separately rather than guessed at here:

- **Not-found / expired handling** — currently both fall through as "no
  target," which the controller would need to turn into a `404`. Whether
  an expired link should instead redirect to a friendly "this link
  expired" page is still an open item.
- **Negative caching** — repeated lookups of an invalid code currently hit
  Postgres (via `url/`) every single time. Caching the *absence* of a
  code with a short TTL would reduce that, at the cost of a colder path
  taking one cache-miss round trip after the code becomes valid — noted
  as a deferred decision, not yet built.

## Related decisions

[ADR-005](./Architecture-Decisions.md#adr-005) (service boundary, not table access) ·
[ADR-007](./Architecture-Decisions.md#adr-007) (cache-aside, why Redis waits until Phase 2) ·
[ADR-008](./Architecture-Decisions.md#adr-008) (why rate limiting runs before this module, not inside it)
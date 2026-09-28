# Module: url/

Owns short-code creation and the `short_urls` table. This is the module
other code depends on, never the other way around — see
[ADR-005](./Architecture-Decisions.md#adr-005-redirect-calls-urls-service-never-queries-short_urls-directly).

---

## Responsibility

| In scope | Out of scope |
|---|---|
| Validating a submitted URL (scheme, SSRF checks) | Resolving/redirecting a code — that's `redirect/` |
| Generating a unique short code | Caching — that's `redirect/` |
| Persisting `short_urls` | Click tracking — that's `analytics/` |
| Exposing a lookup method for `redirect/` to call | Rate limiting — that's `ratelimit/` |

## Class diagram

```mermaid
classDiagram
    class UrlController {
        +create(CreateUrlRequest) CreateUrlResponse
    }
    class UrlService {
        +createShortUrl(CreateUrlRequest) CreateUrlResponse
        +resolve(String code) String
    }
    class ShortUrlRepository {
        <<interface>>
        +findByCode(String) ShortUrl
        +existsByCode(String) boolean
    }
    class ShortUrl {
        Long id
        String code
        String targetUrl
        Instant createdAt
        Instant expiresAt
        long clickCount
    }
    class CodeGenerator {
        +generate(int length) String
    }
    class UrlValidator {
        +validate(String url) ValidationResult
    }
    class CreateUrlRequest {
        String url
        Instant expiresAt
        String customCode
    }
    class CreateUrlResponse {
        String code
        String shortUrl
        String targetUrl
        Instant expiresAt
    }

    UrlController --> UrlService
    UrlController ..> CreateUrlRequest
    UrlController ..> CreateUrlResponse
    UrlService --> ShortUrlRepository
    UrlService --> CodeGenerator
    UrlService --> UrlValidator
    ShortUrlRepository --> ShortUrl
```

`UrlController` and `UrlService` are separate for the usual reason (HTTP
concerns vs. business logic). `CodeGenerator` and `UrlValidator` are
separate from `UrlService` specifically because neither needs a database
or a Spring context to be correct — they're the two easiest things in this
module to unit test in total isolation, which is worth protecting by not
folding them into a class that *does* need all that infrastructure.

## Sequence diagram — `POST /urls`

```mermaid
sequenceDiagram
    participant C as Client
    participant Ctrl as UrlController
    participant Svc as UrlService
    participant Val as UrlValidator
    participant Gen as CodeGenerator
    participant Repo as ShortUrlRepository

    C->>Ctrl: POST /urls {url}
    Ctrl->>Svc: createShortUrl(request)
    Svc->>Val: validate(url)
    alt invalid
        Val-->>Svc: invalid + reason
        Svc-->>Ctrl: InvalidUrlException
        Ctrl-->>C: 400
    else valid
        Val-->>Svc: valid
        loop until unique (max 5 attempts)
            Svc->>Gen: generate(7)
            Svc->>Repo: existsByCode(candidate)
            Repo-->>Svc: true / false
        end
        Svc->>Repo: save(ShortUrl)
        Repo-->>Svc: saved entity
        Svc-->>Ctrl: CreateUrlResponse
        Ctrl-->>C: 201 + response
    end
```

The retry loop exists because random-code generation (ADR-006) trades a
small, bounded collision risk for non-enumerable codes — "insert, catch
the collision, retry" rather than a separate existence-check query, since
that's also race-safe against a concurrent request generating the same
code.

## Public interface (what other modules are allowed to call)

Only one method is meant to be called from outside this module:

```
UrlService.resolve(String code) -> target URL (or not-found/expired)
```

`redirect/` calls this on a cache miss. Nothing else in `url/` — not
`ShortUrlRepository`, not the entity, not the validator — should be
reachable from another module's code. If a future module needs something
else from `url/`, the fix is adding a new method to this interface, not
reaching around it.

## Data owned

**`short_urls`**

| Column | Type/Constraint | Notes |
|---|---|---|
| `id` | `Long`,generated | Internal PK, never exposed |
| `code` | `String`,length 7, unique, not null | Random Base62, unique + indexed |
| `target_url` | `String`, length 2048, not null | The destination. |
| `created_at` | `Instant`, not null | When the link was made. |
| `expires_at` | `Instant` Nullable (Phase 1) | Optional expiry, added in Phase 1. `null` means the link never expires. |
| `click_count` | `long`, not null | A denormalized counter, updated on redirect |

## Internal Structure
| Class | Responsibility | Notes | Implementation Notes |
|-------|----------------|-------|----------------------|
| CodeGenerator | Utility class responsible for generating unique, random, alphanumeric short codes. |It uses a Base62 alphabet which are URL-friendly | [Code-Generator](./Code-Generator-implementation)
| ...

## Related decisions

[ADR-005](./Architecture-Decisions#adr-005) (service boundary) ·
[ADR-006](./Architecture-Decisions#adr-006) (code generation) ·
[ADR-009](./Architecture-Decisions#adr-009) (SSRF validation)
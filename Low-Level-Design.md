# Low-Level Design (LLD)

Per-file breakdown: what each class is responsible for, and why it's its
own file rather than folded into a neighbor. For the module-level picture
this sits inside, see the [High-Level Design](./High-Level-Design).

The rule applied throughout: **one file, one reason to change.** If two
pieces of logic would need to change for unrelated reasons, they're
separate files, even if they're small.

---
 
## Module pages
 
| Module | Status | Page |
|---|---|---|
| `url/` | Built — Phase 0 | [Module: url/](./Module-url) |
| `redirect/` | Built — Phase 0 | [Module: redirect/](./Module-redirect) |
| `ratelimit/` | Designed, not yet built — Phase 3 | [Module: ratelimit/](./Module-ratelimit) |
| `analytics/` | Designed, not yet built — Phase 5 | [Module: analytics/](./Module-analytics) |
| `common/` | Built — grows as needed | [Module: common/](./Module-common) |
 
"Designed, not yet built" pages document the plan ahead of
implementation, deliberately matching the phased build order — the code
doesn't exist in the repo until its phase ships, but the design is
settled ahead of time so the phase itself is just execution, not
re-deciding things under time pressure.
 
---

## Root

**`UrlShortenerApplication.java`**
Spring Boot entry point. The one file in the whole codebase allowed to
implicitly know all four modules exist, because its only job is starting
the process — every module-internal class stays blind to the others by
design (see HLD's module boundary table).

---

## `url/` — creating and storing short URLs

**`UrlController.java`**
HTTP-only concern: parses `POST /urls`, calls `UrlService`, maps the
result to a status code. Contains no business logic — if a rule here ever
needs a unit test that isn't about HTTP status codes, that rule belongs in
the service instead.

**`UrlService.java`**
The module's business logic and its *only* public-facing entry point for
other modules (ADR-005). Orchestrates: call `UrlValidator`, call
`CodeGenerator`, retry on collision, save via `ShortUrlRepository`, expose
the narrow lookup method `redirect/` calls on a cache miss. Two callers
(the controller, and `redirect/`) is exactly why this logic lives in a
service rather than directly in the controller — a controller has no
business being called by another module.

**`ShortUrl.java`** *(entity)*
JPA mapping for the `short_urls` table. Deliberately dumb — a data
carrier, no business logic. If validation logic crept in here, it would
become invisible to anything not reading this specific file.

**`ShortUrlRepository.java`**
Spring Data JPA interface, package-private in intent (only ever called by
`UrlService`, never directly by the controller or by another module) —
this is the file that makes ADR-005 real: it's the *only* repository that
touches `short_urls`.

**`CodeGenerator.java`**
Pure utility, single responsibility: produce a random Base62 string
(ADR-006). Deliberately separated from `UrlService` because it has zero
dependencies (no DB, no Spring context needed) and is the easiest possible
thing in this codebase to unit test in isolation — bundling it into
`UrlService` would mean dragging a repository mock along just to test
random-string generation.

**`UrlValidator.java`**
Pure validation logic: scheme allowlist, private-IP/localhost/cloud-metadata
blocking (ADR-009). Separated from `UrlService` for the same reason as
`CodeGenerator` — no infrastructure dependency, trivially testable with a
table of URLs and expected pass/fail results, and it's the single place
future SSRF-hardening work would touch.

**`dto/CreateUrlRequest.java`**
The module's public input contract — what a client is allowed to send.
Kept separate from the `ShortUrl` entity so the HTTP contract and the
database schema can evolve independently (e.g. adding an internal-only
column to `ShortUrl` shouldn't change what `POST /urls` accepts).

**`dto/CreateUrlResponse.java`**
The module's public output contract — deliberately narrower than the
entity (no internal `id`, for instance). Same separation-of-concerns
reasoning as the request DTO.

---

## `redirect/` — resolving a code, cache-aside

**`RedirectController.java`**
HTTP-only: parses `GET /{code}`, calls `RedirectService`, returns the
`302`. No cache logic here — that's a deliberate mirror of `UrlController`'s
discipline.

**`RedirectService.java`**
Implements the cache-aside pattern itself: check Redis, on miss call
`url/`'s service (never touches Postgres directly — ADR-005), populate the
cache, notify `analytics/`. This is the one file in the module that
actually needs to exist as "the redirect logic," everything else here is
just HTTP plumbing around it.

*No entity, no repository in this module* — a deliberate absence, not an
oversight. `redirect/` never owns data; it only reads through `url/`'s
service and Redis.

---

## `ratelimit/` — request throttling

**`RateLimiterService.java`**
Pure logic: given a key (an IP), ask Redis for a fixed-window count,
decide allow/deny. No HTTP awareness at all — this is deliberate so it
could be unit-tested against a real or fake Redis client without ever
booting a servlet container.

**`RateLimitFilter.java`**
The HTTP-awareness this module needs: a servlet filter that extracts the
client IP from the request and calls `RateLimiterService`. Kept separate
from the service above for the same reason `UrlController` is separate
from `UrlService` — one file translates HTTP into a plain decision
request, the other file makes the decision.

---

## `analytics/` — click tracking

**`ClickEvent.java`** *(entity)*
JPA mapping for `click_events`. Like `ShortUrl`, deliberately a plain data
carrier.

**`ClickEventRepository.java`**
Spring Data JPA interface for `click_events` — the only file allowed to
query that table, mirroring the discipline in `url/`.

**`ClickTracker.java`**
The service `redirect/` calls to record a click: hashes the IP with the
salt (ADR-010), builds a `ClickEvent`, saves it. This is also where the
still-open sync-vs-async decision from ADR-010 will actually be
implemented — isolating that decision to one file means changing it later
(e.g. making the write async) doesn't ripple into `redirect/` at all.

---

## `common/` — genuinely cross-cutting only

**`RedisConfig.java`**
One Redis connection bean, shared because *two* unrelated modules
(`redirect/` for caching, `ratelimit/` for counters) both need a
connection and neither should own configuring it — putting it in either
module would make the other module quietly depend on it.

**`GlobalExceptionHandler.java`**
One consistent error-response shape across every controller in every
module. Framework-level concern, not a business rule any one module
should own — if `url/`'s controller and `redirect/`'s controller each
formatted errors differently, that inconsistency would only be visible by
reading both files side by side.

**Discipline to hold onto:** if a file could plausibly live inside one
specific module instead of here, it should. `common/` growing large over
time is a signal that a module boundary is leaking, not a place to default
to when unsure where something goes.
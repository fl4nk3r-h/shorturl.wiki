# Architecture Decisions — url-shortener

This page records the architectural decisions made for this project and, more
importantly, *why* — including the alternatives that were considered and
rejected. The guiding principle throughout: **build the MVP first, add one
deliberate piece of complexity at a time, redeploy after each phase.**
Nothing here is included because "that's how it's usually done" — every
decision is tied to a concrete reason tied to this project's actual scale
and goals.

---

## ADR-001: Modular monolith, not microservices

**Status:** Decided

**Context:** Need to choose a system-level architecture for a single-developer
portfolio project on free-tier infrastructure.

**Decision:** One deployable unit (single Spring Boot app, single Render
service), internally organized into independent modules.

**Rationale:** Microservices solve problems this project doesn't have —
independent scaling, independent deployment, independent team ownership.
Adopting them here would mean paying real costs (network calls between
services, distributed consistency, multiple deploy pipelines, service
discovery) for zero benefit. A modular monolith gets the organizational
benefit (clear boundaries, no spaghetti coupling) without the operational
tax. If a module ever genuinely outgrows the monolith, it can be extracted
later — with evidence, not as a starting assumption.

**Alternatives considered:** Microservices (rejected — over-engineered for
current scale).

---

## ADR-002: Containerized deployment, not serverless/usage-based

**Status:** Decided

**Context:** Traffic is low-volume and spiky — the pattern serverless is
usually best suited for.

**Decision:** Deploy as a long-running container (Docker, on Render), not
as FaaS/serverless functions.

**Rationale:** Spring Boot on the JVM has a cold-start penalty (JVM boot +
Spring context initialization, often 1–3+ seconds) that cancels out
serverless's pay-per-use advantage. Serverless also complicates database
connection pooling — each invocation opening a fresh Postgres connection
risks exhausting Neon's free-tier connection limit without a pooler in
front. Containers keep a long-lived connection pool (HikariCP) and avoid
cold starts entirely once warm.

**Alternatives considered:** Serverless/FaaS (rejected for this language —
would be a strong fit in Go or Node instead, but that's a different
project, not a reason to re-architect this one).

---

## ADR-003: Simple layered architecture, not hexagonal/Clean/CQRS

**Status:** Decided

**Context:** Need an internal code organization pattern within each module.

**Decision:** Controller → Service → Repository, within each feature
module. Hexagonal architecture (ports & adapters) is deferred as a named
future phase, not adopted up front.

**Rationale:** Hexagonal buys swappable infrastructure and infra-free unit
tests — real benefits, but ones that only pay off once there's an actual
need to swap an adapter or test business logic without spinning up
Redis/Postgres. Adopting it now would mean designing interfaces around
guesses instead of real constraints. Clean Architecture and CQRS solve
problems (total framework independence, divergent read/write scaling) that
don't exist at this project's scale either.

**Discipline kept without adopting the full pattern:** each module talks to
its own repository through the module's service layer, not directly —
cheap insurance that makes a future hexagonal refactor incremental rather
than a rewrite, if that day comes.

**Alternatives considered:** Hexagonal/ports-and-adapters (deferred, not
rejected — good future phase once there's a concrete trigger). Clean
Architecture, CQRS (rejected — no current requirement justifies either).

---

## ADR-004: Package-by-feature, not package-by-layer

**Status:** Decided

**Context:** Need a repo structure that actually enforces the modular
monolith decision (ADR-001), not just describes it.

**Decision:**
```
url/          — creating + storing short URLs (owns the short_urls table)
redirect/     — resolving a code, cache-aside read
ratelimit/    — request throttling
analytics/    — click tracking
common/       — only genuinely cross-cutting infra (Redis config, global
                exception handling)
```

**Rationale:** Package-by-layer (top-level `controller/`, `service/`,
`repository/` folders across the whole app) doesn't enforce module
boundaries — any service can reach into any repository regardless of
feature. Package-by-feature lets Java's package-private visibility do real
enforcement: a class with no access modifier is invisible outside its own
folder. This turns "modules" from a documentation convention into
something the compiler actually checks.

**Alternatives considered:** Package-by-layer (rejected — boundaries would
exist only in documentation, not in code).

---

## ADR-005: redirect/ calls url/'s service, never queries short_urls directly

**Status:** Decided

**Context:** `redirect/` needs URL data that `url/` owns, on a cache miss.

**Decision:** `redirect/` calls a narrow public method on `url/`'s service
(e.g. "give me the target for this code"). `redirect/` never queries the
`short_urls` table itself.

**Rationale:** A shared *service call* is far cheaper to later turn into a
real network call (if these modules were ever split into separate
services) than a shared *table*, which is the classic hidden coupling that
makes monoliths hard to break apart. If both modules independently knew
the table schema, any schema change would require updating two modules
instead of one.

**Alternatives considered:** `redirect/` gets its own read-only repository
on the same table (rejected — cheaper to write, but creates hidden
schema coupling between modules).

---

## ADR-006: Random Base62 short codes with insert-and-retry on collision

**Status:** Decided

**Context:** Need a strategy for generating the short code itself.

**Decision:** Generate a random 7-character Base62 string. On insert,
if the unique constraint on `code` is violated, generate a new random code
and retry.

**Rationale:** A sequential/auto-increment-encoded scheme is simpler and
guarantees uniqueness without a retry, but sequential codes are
enumerable — anyone can walk `/1`, `/2`, `/3` and scrape every link ever
created, and the codes leak your creation volume over time. Random codes
avoid both problems. At 7 characters of Base62 there are ~3.5 trillion
possible codes, so collisions are rare enough that "insert, catch the
constraint violation, retry" beats a separate existence-check query on
both simplicity and race-safety (a check-then-insert has a race window a
concurrent request could land in; insert-and-catch doesn't).

**Alternatives considered:** Sequential ID encoded to Base62 (rejected —
enumerable, leaks volume). Hash of the target URL (rejected — would
require its own collision handling and blocks shortening the same URL
twice with different settings).

---

## ADR-007: Redis introduced in Phase 2, not from day one

**Status:** Decided

**Context:** Back-of-envelope capacity estimate shows Postgres alone could
serve this project's realistic traffic without a cache.

**Decision:** MVP (Phase 0–1) ships on Postgres only. Redis cache-aside is
added in Phase 2, specifically so there's already a latency baseline
(from Phases 0–1, deployed and measurable) to compare against.

**Rationale:** Introducing Redis on day one, before there's any evidence
it's needed, would mean the project's own narrative ("here's why I added
caching") is fabricated rather than earned. Deferring it one phase costs
nothing and makes the eventual before/after comparison honest.

**Cache pattern chosen:** cache-aside (read-through on miss, populate
after). Rejected write-through (would populate the cache for links that
may never be clicked, wasteful at this scale).

---

## ADR-008: Rate limiting — Redis fixed-window, per-IP, checked first in the pipeline

**Status:** Decided

**Context:** Need abuse protection against request floods, once Redis
already exists (Phase 3, after ADR-007).

**Decision:** Fixed-window counter in Redis, keyed by client IP, checked
in a filter that runs *before* the request reaches any controller, cache,
or database call.

**Rationale:** Ordering matters here as much as the mechanism — if rate
limiting ran after the cache/DB lookup, a request flood would still cost
real Redis/Postgres round-trips before being rejected. Checking it first
means an attacker's flood costs almost nothing to reject. Fixed-window
(vs. sliding-window) is a known, named simplification — bursts at window
boundaries can briefly exceed the nominal limit — acceptable at this
scale and explicitly documented as the "real" future upgrade rather than
silently accepted.

**Alternatives considered:** Sliding-window/token-bucket (deferred —
more correct, not yet justified by real traffic). Per-API-key limiting
(deferred — would require adding auth, out of scope for now).

---

## ADR-009: SSRF/abuse validation as pure logic, no new infrastructure

**Status:** Decided

**Context:** Need to stop the service being used as an open redirector to
internal/private targets (localhost, private IP ranges, cloud metadata
endpoints).

**Decision:** Scheme allowlist (http/https only) plus resolved-IP checks
against loopback, link-local, site-local, and the cloud metadata address
(`169.254.169.254`), enforced at URL-creation time.

**Rationale:** This is pure validation logic layered onto the existing
`url/` module — no new infrastructure required, which is why it's a cheap
Phase 4 addition. Known, explicitly documented gap: the check re-resolves
DNS only at creation time, not at redirect time, so a DNS-rebinding attack
could in principle slip past it. Stated openly rather than implied to be
airtight.

---

## ADR-010: Click analytics store salted IP hashes, not raw IPs

**Status:** Decided

**Context:** Need per-click analytics (timestamp, rough origin, referrer)
without the service becoming a surveillance log.

**Decision:** `analytics/` module stores a salted SHA-256 hash of the
client IP, never the raw address.

**Rationale:** Analytics utility (rough traffic patterns, abuse detection)
doesn't require ever reconstructing an individual visitor's exact IP.
Hashing with a salt gets the useful signal without the liability of
storing raw IPs indefinitely.

**Open question, deliberately not yet decided:** should the click-event
write happen synchronously in the redirect request (simpler, adds latency
to the hot path) or fire-and-forget (faster response, small risk of
losing a click on failure)? To be decided when Phase 5 is actually built,
not defaulted to whichever is less typing.

---

## Open items (not yet decided)

- **Expired-link handling:** does an expired code 404, or redirect to a
  friendly "this link expired" page?
- **Negative caching:** should a "not found" lookup also be cached
  (short TTL) so repeated hits on invalid codes don't hit Postgres every
  time? Relevant as a mild abuse-mitigation, independent of the rate
  limiter.
- **Hexagonal refactor trigger:** not scheduled — revisit if a concrete
  need appears (e.g. wanting to unit-test business logic without spinning
  up Redis/Postgres, or wanting to swap an infrastructure piece).

## Phased build order

Each phase below ends in a redeploy; nothing is added before the previous
phase gives a concrete reason to need it.

0. **MVP** — `url/` + `redirect/` only, Postgres, no Redis, no rate
   limiting, no analytics. Deploy target: Render + Neon.
1. **Validation + expiry** — reject malformed/non-http(s) URLs, add
   `expires_at`.
2. **Redis cache-aside** — introduced once Phase 0–1 gives a latency
   baseline to compare against. Adds Upstash.
3. **Rate limiting** — built on the Redis already introduced in Phase 2.
4. **SSRF/abuse protection** — pure logic, no new infrastructure.
5. **Click analytics** — new table, deliberate sync-vs-async decision.
6. **Load testing + chaos testing** — deliberately break Redis, then
   Postgres, against the live deployment; measure and document actual
   before/after numbers.
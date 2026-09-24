# Module: analytics/

> **Status: designed, not yet built.** Planned for Phase 5. This page
> documents the design ahead of implementation, matching the phased build
> order in [Architecture Decisions](./Architecture-Decisions#phased-build-order).

Owns click tracking and the `click_events` table. Called by `redirect/`
on every resolved request, never called directly by an external client
(no `dto/` folder for that reason — see the LLD index's reasoning on when
a module earns one).

---

## Responsibility

| In scope | Out of scope |
|---|---|
| Recording that a code was clicked | Deciding whether a redirect is valid — that's `redirect/`/`url/` |
| Hashing IPs before storage | Serving analytics back out via an API — not built yet, would be its own future endpoint |
| Owning `click_events` | Owning `short_urls` — foreign-key-free by design, see below |

## Class diagram

```mermaid
classDiagram
    class ClickTracker {
        +record(String code, HttpServletRequest) void
    }
    class ClickEventRepository {
        <<interface>>
        +save(ClickEvent) ClickEvent
    }
    class ClickEvent {
        Long id
        String shortCode
        Instant timestamp
        String ipHash
        String userAgent
        String referrer
    }
    class RedirectService {
        <<redirect/ module>>
    }

    RedirectService --> ClickTracker : every resolved request
    ClickTracker --> ClickEventRepository
    ClickEventRepository --> ClickEvent
```

`shortCode` is stored as a plain string, **not** a foreign key to
`short_urls`. That's deliberate, in the same spirit as ADR-005: `analytics/`
shouldn't need a hard schema dependency on `url/`'s table just to log
which code was clicked. The cost is that an old click event could
technically reference a code that's since been deleted — acceptable,
since analytics is a log, not a referential integrity boundary.

## Sequence diagram — recording a click

```mermaid
sequenceDiagram
    participant RS as redirect/ RedirectService
    participant CT as ClickTracker
    participant Repo as ClickEventRepository

    RS->>CT: record("abc123", request)
    CT->>CT: hash(ip + salt) with SHA-256
    CT->>CT: truncate user-agent / referrer to safe lengths
    CT->>Repo: save(ClickEvent)
    Repo-->>CT: saved
    Note over RS,CT: Open decision — does RS wait for this call<br/>to finish before responding, or fire-and-forget?
```

The note in that diagram is the one genuinely undecided piece of this
module (ADR-010): a **synchronous** call is simpler and guarantees every
click gets logged, at the cost of adding a small amount of latency to the
hot redirect path. **Fire-and-forget** (e.g. an async method, or pushing
onto a queue) keeps the redirect path fast but risks silently losing a
click if the write fails. Left open on purpose rather than defaulted —
decide it when this module actually gets built, with real latency numbers
from Phase 6 in hand if possible.

## Data owned

**`click_events`**

| Column | Notes |
|---|---|
| `id` | Internal PK |
| `short_code` | Plain string, not a foreign key (see above) |
| `timestamp` | |
| `ip_hash` | Salted SHA-256 — raw IPs are never stored |
| `user_agent` | Truncated to a safe max length |
| `referrer` | Truncated to a safe max length |

## Related decisions

[ADR-010](./Architecture-Decisions#adr-010-click-analytics-store-salted-ip-hashes-not-raw-ips)
(hashing rationale, open sync-vs-async question)
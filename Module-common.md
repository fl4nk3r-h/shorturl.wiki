# Module: common/

Not a feature module — it holds only infrastructure wiring genuinely
needed by *more than one* feature module. Nothing here should ever
contain business logic; if it does, that's a sign the boundary has
leaked (see the discipline note in the [LLD index](./Low-Level-Design)).

---

## Responsibility

| In scope | Out of scope |
|---|---|
| Beans/config that multiple modules need (e.g. one shared Redis connection) | Anything specific to one module's feature |
| Consistent HTTP error formatting across every controller | Deciding what counts as an error for a given module — each module still throws its own exception types |

Because of that narrow scope, `common/` doesn't get a class diagram or a
sequence diagram in the usual sense — there's no request flow through it,
only shared dependencies other modules reach into.

## Dependency diagram — who actually uses what's in here

```mermaid
flowchart LR
    subgraph common
        RC[RedisConfig]
        GEH[GlobalExceptionHandler]
    end

    subgraph redirect
        RD[RedirectService]
        RCtrl[RedirectController]
    end

    subgraph ratelimit
        RL[RateLimiterService]
        RLCtrl[implicit — filter, no dedicated controller]
    end

    subgraph url
        UCtrl[UrlController]
    end

    subgraph analytics
        ACtrl[none — no external endpoint yet]
    end

    RC --> RD
    RC --> RL
    GEH --> UCtrl
    GEH --> RCtrl
```

Two files currently, each with a different reason for being shared:

**`RedisConfig`** — exists here because *two* otherwise-unrelated modules
(`redirect/` for the URL cache, `ratelimit/` for counters) both need a
Redis connection bean, and neither should be the one that owns configuring
it for the other. Putting it in either module would make that module an
invisible dependency of the other.

**`GlobalExceptionHandler`** — exists here because every controller in
every module needs the *same* error-response shape (status code, message,
timestamp) for consistency's sake, but deciding *what* is an error
(`InvalidUrlException`, `ShortUrlNotFoundException`,
`RateLimitExceededException`) still belongs to each module — this class
only catches and formats, it doesn't define the exception types
themselves.

## Growth discipline

`common/` is the one module allowed to be a little vague by nature — but
that's exactly why it needs a rule to stop it becoming a dumping ground:
**before adding anything here, check whether it could live inside one
specific module instead.** If yes, it belongs there. This folder growing
large over time is itself a signal worth noticing, not something to shrug
off as normal.

## Related decisions

None directly — `common/` exists as a consequence of ADR-001/ADR-004
(modular monolith, package-by-feature) rather than a decision of its own:
*something* has to hold genuinely cross-cutting wiring, and the
alternative (duplicating `RedisConfig` in two modules, or picking one
module to silently own it for the other) would violate the module
boundaries those ADRs establish.
# Integrations Preset Mapping

This guide defines which companion presets must be loaded when using each integration preset.

## Global Baseline

- Follow root `AGENTS.md` progressive rule loading policy.
- Before production code, combine at least:
  - one Architecture preset
  - one Tech Stack preset
  - one Security preset
  - one Data preset
- For all external APIs, load `presets/abstractions/anti-corruption-layer.mdc`.

## Companion Mapping Matrix


| Integration preset                                     | Required companion presets                                                                                                                | Recommended companion presets                                                                                                                                                                                                                               |
| ------------------------------------------------------ | ----------------------------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `presets/integrations/plaid-mx-banking.mdc`            | `presets/abstractions/anti-corruption-layer.mdc` `presets/data-persistence/caching-redis.mdc` `presets/abstractions/design-patterns.mdc`  | `presets/architecture/hexagonal-clean.mdc` `presets/domains/fintech-banking.mdc` `presets/data-persistence/relational-orm.mdc` or `presets/data-persistence/nosql-document.mdc` One backend tech stack preset (`dotnet.mdc`, `python.mdc`, or `nodejs.mdc`) |
| `presets/integrations/interactive-brokers.mdc`         | `presets/abstractions/anti-corruption-layer.mdc` `presets/abstractions/design-patterns.mdc` `presets/data-persistence/caching-redis.mdc`  | `presets/architecture/hexagonal-clean.mdc` `presets/architecture/cqrs-event-sourcing.mdc` `presets/domains/fintech-trading.mdc` `presets/data-persistence/relational-orm.mdc` One backend tech stack preset (`dotnet.mdc`, `python.mdc`, or `nodejs.mdc`)   |
| `presets/integrations/pepperstone-ctrader-fix.mdc`     | `presets/abstractions/anti-corruption-layer.mdc` `presets/abstractions/design-patterns.mdc` `presets/security/auth-and-secrets.mdc`       | `presets/architecture/hexagonal-clean.mdc` `presets/architecture/clean-architecture-eda.mdc` `presets/domains/fintech-trading.mdc` `presets/data-persistence/caching-redis.mdc` One backend tech stack preset (`dotnet.mdc` or `python.mdc`)                |
| `presets/integrations/dukascopy-tiingo-marketdata.mdc` | `presets/abstractions/anti-corruption-layer.mdc` `presets/data-persistence/relational-orm.mdc` `presets/abstractions/design-patterns.mdc` | `presets/architecture/clean-architecture-eda.mdc` `presets/data-persistence/nosql-document.mdc` (optional for time-series access patterns) `presets/security/rate-limiting.mdc` One backend tech stack preset (`dotnet.mdc` or `python.mdc`)                |


## Standard Load Order

1. Architecture preset(s)
2. Tech stack preset
3. Security preset(s)
4. Data preset(s)
5. `presets/abstractions/anti-corruption-layer.mdc`
6. Integration preset
7. Domain preset
8. `presets/abstractions/design-patterns.mdc` (if not already loaded)

## Notes

- If a preset appears in both required and recommended lists, treat it as required.
- `caching-redis.mdc` is required for webhook/idempotency coordination, short-lived locks, and rate limiting.
- `design-patterns.mdc` is required for Strategy and resilience controls (Circuit Breaker and Retry) around external API calls.
- For FIX integrations, pair `auth-and-secrets.mdc` with ACL to protect session credentials and sanitize logs.
- For high-volume historical ingestion, prefer idempotent bulk writes and anomaly logging between primary and verification providers.


# Agentic Lifecycle Tutorial (Detailed)

This tutorial shows exactly how an Itexus developer can use Cursor IDE plus this preset library to build a Hexagonal Trading Bot in either:
- Python (`FastAPI` + `SQLAlchemy`)
- .NET (Hexagonal layering with equivalent repositories, adapters, and test flow)

The goal is not just to "generate code", but to run a controlled lifecycle:
1. Plan safely
2. Implement with TDD
3. Test in sandbox
4. Review adversarially
5. Clean up before merge

Use these commands in chat with the agent:
- `/plan`
- `/code`
- `/test`
- `/review`
- `/cleanup`

## 0) Before You Start in Cursor IDE

### Workspace preparation
1. Open the repository root in Cursor.
2. Ensure these paths exist:
   - `presets/`
   - `memory-bank/` (runtime state directory)
   - `memory-bank-templates/` (templates)
   - `harnesses/` (MCP and automation configs)
3. If `memory-bank/` files are missing, create from templates:
   - `memory-bank/tasks.md`
   - `memory-bank/activeContext.md`
   - `memory-bank/productContext.md`
   - `memory-bank/audit-log.md`

### Core operating rule
- Never load all presets at once.
- Load only what is needed for the current phase to avoid context bloat.
- For any major refactor or package installation, update `memory-bank/audit-log.md` first.

### Trading bot target capability
- Fetch candle data
- Compute moving averages
- Produce `BUY` / `SELL` / `HOLD` signals
- Place orders via IBKR adapter
- Track asynchronous order updates via ACL mapping

---

## 1) `/plan` - Initialization and Control Plane

### Presets to load
- `presets/lifecycle/control-plane.mdc`
- `presets/architecture/hexagonal-clean.mdc`
- `presets/integrations/interactive-brokers.mdc`
- `presets/data-persistence/relational-orm.mdc`

### What you ask the agent in Cursor
Use a prompt like:
```text
/plan Build architecture plan for a hexagonal trading bot in Python FastAPI (or .NET), with IBKR integration via ACL, and propose initial schema for orders/order_events/positions.
```

### What the agent should produce in this phase
1. A boundary-first architecture plan:
   - Domain has no framework, DB, or vendor imports.
   - Application layer exposes ports (`ITradingProvider`, repositories, secrets, circuit breaker).
   - Adapters contain all IBKR, ORM, and secrets details.
2. A file/folder scaffold proposal for chosen stack.
3. A migration intent doc (not executed yet) describing tables and indexes.

### Required audit entry before major action
Before schema generation, dependency installation, or broad refactor:
- Append entry in `memory-bank/audit-log.md` with:
  - Timestamp
  - Agent Action
  - Files Touched
  - Expected Result
  - Why

Example:
| Timestamp | Agent Action | Files Touched | Expected Result |
| --- | --- | --- | --- |
| 2026-03-20T12:00:00Z | Plan hexagonal modules and initial persistence model | `src/domain/*`, `src/application/*`, `src/adapters/*`, `migrations/*` | Stable architecture boundaries and migration blueprint |

### HITL checkpoint
- Agent must stop and request explicit human approval before:
  - first DB migration generation
  - destructive data operations
  - irreversible terminal commands

---

## 2) `/code` - TDD and Core Domain Implementation

### Presets to load
- `presets/testing/tdd-unit-testing.mdc`
- `presets/architecture/hexagonal-clean.mdc`
- `presets/domains/fintech-trading.mdc`
- `presets/abstractions/anti-corruption-layer.mdc`
- `presets/integrations/interactive-brokers.mdc`
- One tech stack preset:
  - `presets/tech-stack/python.mdc` or `presets/tech-stack/dotnet.mdc`

### TDD order is mandatory (Red -> Green -> Refactor)
The agent must:
1. Write failing tests first.
2. Implement minimum logic to pass.
3. Refactor while tests remain green.

### Domain-first scope (what to implement first)
Implement these domain concepts before HTTP or DB details:
- `SignalType`: `BUY | SELL | HOLD`
- `MovingAverageCrossover` service
- `Candle` value object (timestamp, open, high, low, close, volume)
- `TradingDecision` entity/value object

### Required failing unit tests (minimum set)
- Crossover up produces `BUY`
- Crossover down produces `SELL`
- No crossover produces `HOLD`
- Insufficient candle count raises domain validation error
- Decimal-safe calculations are used

### Port contracts
Define ports in application boundary:
- `ITradingProvider`
- `IMarketDataProvider`
- `IOrderRepository`
- `IPositionRepository`
- `ISecretsProvider`
- `ICircuitBreaker`

No adapter details in these contracts beyond canonical internal DTOs.

### ACL implementation (critical for IBKR)
All IBKR payloads must stay in adapter boundary.

Implement mapper layer:
- Incoming IBKR JSON -> internal canonical models
- Internal command -> IBKR request payload
- IBKR status -> `DomainOrderStatus`

Example status mapping:
- `PreSubmitted` -> `PENDING`
- `Submitted` -> `ACCEPTED`
- `PartiallyFilled` -> `PARTIALLY_FILLED`
- `Filled` -> `FILLED`
- `Cancelled`/`ApiCancelled` -> `CANCELED`
- Unknown -> `UNKNOWN` + alert

### Security and secrets during code phase
Load:
- `presets/security/auth-and-secrets.mdc`

Apply:
- No hardcoded tokens
- Secret retrieval via secrets adapter only
- No token logging

---

## 3) `/test` - Sandboxed Integration and E2E Testing

### Presets to load
- `presets/testing/e2e-playwright.mdc`
- `presets/integrations/interactive-brokers.mdc`
- `presets/security/rate-limiting.mdc` (recommended)

### Harness to use
- `harnesses/e2e-sandbox-mcp/mcp-docker-test-runner.json`

### Non-negotiable test rule
- Do not run full E2E natively on host OS.
- Use sandbox command entrypoints only (for example `make test-e2e` via MCP runner).

### Sandbox topology (recommended)
- `api` container (FastAPI or .NET API)
- `postgres` container
- `ibkr-mock` container (paper-trading mock behavior)
- `test-runner` container (Playwright)

### Test execution sequence
1. Bring up containers.
2. Apply migrations in sandbox DB.
3. Seed deterministic fixtures.
4. Run targeted spec first (trade execution path).
5. Run full E2E suite.
6. Collect artifacts:
   - terminal logs
   - Playwright traces
   - screenshots/videos

### Failure triage procedure
For each failing test:
1. Parse terminal output (timeout/assertion/selector/network errors).
2. Open trace and align with network timeline.
3. Locate boundary where state diverged:
   - UI flow issue?
   - API contract mismatch?
   - ACL mapping mismatch?
   - async order polling flaw?
4. Apply minimal fix.
5. Re-run impacted spec, then regression set.

### Example fix loop
- Failure: "Expected order to become FILLED within 20s."
- Evidence: IBKR mock emits `PreSubmitted` only.
- Root cause: polling state machine misses transition rule.
- Fix: update adapter transition logic + ACL mapping branch.
- Verify: targeted spec green -> full suite green.

---

## 4) `/review` - Adversarial Code Review Gate

### Presets to load
- `presets/workflows/reviewer-persona.mdc`
- `presets/security/owasp-top-10.mdc`
- `presets/abstractions/anti-corruption-layer.mdc`
- Active architecture preset (`hexagonal-clean.mdc` at minimum)

### Behavior in this phase
- Agent must stop writing new features.
- Agent focuses on defect/risk finding only.
- Output findings by severity with concrete fixes.

### Required review checklist
- Missing error handling paths
- Missing transaction rollback in multi-step DB operations
- Exposed secrets in code/config/logs
- ORM N+1 query risks
- Tight vendor coupling (ACL leaks)

### Mandatory scenario to verify
Reviewer should detect and block merge on:
1. Trade execution flow missing transaction rollback.
2. Exposed IBKR/API secret requiring migration to Secret Manager adapter.

### Expected review output format
- Critical findings
- High findings
- Medium findings
- Low findings
- "No findings" explicitly if none

---

## 5) `/cleanup` - Tech Debt and Branch Finalization

### Presets to load
- `presets/workflows/janitor-persona.mdc`
- `presets/security/owasp-top-10.mdc` (for dependency risk context)
- `presets/data-persistence/relational-orm.mdc` (for migration/index hygiene)

### Cleanup actions
1. Dead-code scan:
   - Python: `vulture`
   - .NET: dead-code/static analysis tooling
2. Remove orphaned DTOs/imports/classes after reference confirmation.
3. Dependency audit:
   - Python: `pip-audit`
   - JS/TS packages (if present): `npm audit`
4. Consolidate duplicate utility functions (DRY).
5. Flag/remove over-engineered abstractions (YAGNI).
6. Final formatting/linting/tests before PR.

### Database migration cleanup checklist
- Unapplied migrations?
- Schema-model drift?
- Unused indexes?
- Unsafe migration scripts?

If destructive DB cleanup is proposed, stop and request HITL approval.

---

## Reference Architecture Template

Use this as final structure target (adapt names per stack):

```text
src/
  domain/
    entities/
    value_objects/
    services/
    enums/
  application/
    ports/
    use_cases/
  adapters/
    inbound/
      api/
      scheduler/
    outbound/
      ibkr/
        acl/
      persistence/
      secrets/
      resilience/
  bootstrap/
tests/
  unit/
  integration/
  e2e/
migrations/
memory-bank/
harnesses/
```

## What "Done" Looks Like

A branch is ready for PR when all are true:
- Architecture boundaries are enforced.
- Domain logic is test-first and deterministic.
- IBKR integration is fully wrapped by ACL.
- Secrets are managed via Secret Manager adapter, no hardcoded credentials.
- E2E suite passes in sandbox.
- Adversarial review has no unresolved critical/high issues.
- Cleanup workflow completed (dead code, dependency audit, migration hygiene).
- Audit log includes major action rationale and outcomes.

## Copy-Paste Command Prompts for Cursor Chat

### `/plan`
```text
/plan Use hexagonal-clean + interactive-brokers + control-plane presets to produce architecture, module boundaries, and migration intent. Add audit entry before major actions and pause for HITL before first migration generation.
```

### `/code`
```text
/code Load tdd-unit-testing + python(or dotnet) + fintech-trading + hexagonal-clean + anti-corruption-layer + interactive-brokers. Write failing moving-average tests first, then implement minimal domain and ACL.
```

### `/test`
```text
/test Load e2e-playwright preset and run tests only via e2e sandbox MCP docker runner. Start postgres + ibkr mock in sandbox, parse logs/traces, fix failing tests autonomously.
```

### `/review`
```text
/review Switch to reviewer persona and owasp-top-10. Do not implement new features. Find rollback gaps, secret exposure, N+1 ORM issues, and ACL leaks with severity-ranked fixes.
```

### `/cleanup`
```text
/cleanup Switch to janitor persona. Run dead-code analysis, dependency audit, remove orphaned DTOs/imports, check migration/index hygiene, and finalize branch for PR.
```

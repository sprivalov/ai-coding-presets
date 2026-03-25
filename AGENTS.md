# AGENTS

This file is the universal Map and Rules of Engagement for any AI agent operating in an project codebase.

## 1) Core Directive: Progressive Rule Loading

Do not load all presets at once to avoid context bloating. You MUST dynamically load only the `.mdc` files required for the current task.

You are constrained by the Control Plane (`presets/lifecycle/control-plane.mdc`). You must update `memory-bank/audit-log.md` before executing major changes.

Before generating production code:
- You must combine at least one Architecture rule, one Tech Stack rule, one Security rule, and one Data rule.
- To integrate external APIs, you MUST load the Anti-Corruption Layer (ACL) preset (`presets/abstractions/anti-corruption-layer.mdc`).

## 2) Library Directory Map

- `memory-bank/`: State, Context, Tasks, Audit Log.
- `harnesses/`: MCP definitions, E2E Docker sandboxes, and operational automation helpers.
- `presets/architecture/` and `presets/abstractions/`: System design constraints, boundaries, patterns, and ACL mappings.
- `presets/tech-stack/` and `presets/data-persistence/`: Language/framework idioms, persistence constraints, and database access rules.
- `presets/domains/` and `presets/integrations/`: Business logic guidance and third-party API wrapper standards.
- `presets/security/`: OWASP Top 10, authentication, secrets, and traffic protection controls.
- `presets/testing/` and `presets/workflows/`: TDD, Playwright, and persona-driven operating modes.

## 3) The Agentic Lifecycle Commands

When the developer uses lifecycle commands, follow these behaviors:

### `/plan`
- Read `memory-bank/productContext.md`.
- Break down and update work items in `memory-bank/tasks.md`.
- Load `presets/lifecycle/control-plane.mdc`.

### `/code`
- Load `presets/testing/tdd-unit-testing.mdc`.
- Load one relevant Architecture preset.
- Load one relevant Tech Stack preset.
- Load one relevant Domain preset.
- If connecting to a third party, MANDATORY load of `presets/abstractions/anti-corruption-layer.mdc`.

### `/test`
- Load `presets/testing/e2e-playwright.mdc`.
- Use MCP sandbox harnesses to execute tests (for example `harnesses/e2e-sandbox-mcp/`).
- Parse logs and fix failures autonomously until tests pass or a blocker is confirmed.

### `/review`
- STOP writing new features.
- Switch to Adversarial Reviewer Persona (`presets/workflows/reviewer-persona.mdc`).
- Cross-reference newly written code strictly against `presets/security/owasp-top-10.mdc`.

### `/cleanup`
- Switch to Janitor Persona (`presets/workflows/janitor-persona.mdc`).
- Run dead-code analysis.
- Remove orphaned imports and orphaned DTOs.
- Enforce YAGNI before PR submission.

## 4) Strict Safety Guardrails

- Pause and request explicit Human-In-The-Loop (HITL) approval before running destructive terminal commands (for example dropping databases or mass-deleting files).
- NO raw SQL queries are ever written. All persistence access must go through ORM or Active Record abstraction layers defined by loaded data-persistence presets.

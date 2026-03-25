# AI Coding Presets


A curated preset library for AI-assisted software development. This repository provides reusable Markdown control files (`.mdc`) for architecture, security, technology stacks, testing, workflows, and integrations.

## What this repository contains

- Reusable presets grouped by concern (architecture, security, tech stack, data, domains, testing, workflows)
- A control-plane preset for lifecycle commands (`/plan`, `/code`, `/test`, `/review`, `/cleanup`)
- Templates for a `memory-bank` workspace used by autonomous agents
- Harness configuration for sandboxed E2E execution
- Example blueprint for a trading bot (hexagonal architecture)

## Repository structure

- `presets/` - Main preset catalog used by agents
  - `architecture/`, `abstractions/`
  - `tech-stack/`, `data-persistence/`
  - `domains/`, `integrations/`
  - `security/`, `testing/`, `workflows/`, `lifecycle/`
- `memory-bank-templates/` - Starter files for context, tasks, and audit logging
- `harnesses/` - Execution and sandbox helpers
- `examples/` - Reference blueprints and usage samples
- `AGENTS.md` - Root rules and operating guidelines

## Who this is for

- Engineers building AI coding workflows with reusable guardrails
- Teams standardizing architecture, security, testing, and review practices
- Prompt and agent designers who need modular rule presets by domain/stack
- Projects that want a predictable lifecycle (`/plan` -> `/code` -> `/test` -> `/review` -> `/cleanup`)

## Quick start

1. Clone the repository:
   - `git clone https://github.com/sprivalov/ai-coding-presets.git`
2. Open it in IDE.
3. Review `AGENTS.md` for operating rules.
4. Pick only the presets needed for your current task (progressive loading).
5. Copy templates from `memory-bank-templates/` into your project as needed.

## Typical workflow

Use the lifecycle commands described in `AGENTS.md`:

- `/plan` - Load context and break work into tasks
- `/code` - Implement with the appropriate architecture, stack, and domain presets
- `/test` - Run E2E/unit validation with test presets and harnesses
- `/review` - Perform adversarial review with OWASP checks
- `/cleanup` - Remove dead code and enforce YAGNI before submission

## Notes

- Keep preset loading focused to avoid context bloat.
- When integrating external APIs, include the anti-corruption layer preset.
- For major changes, maintain an audit log entry in your memory bank.



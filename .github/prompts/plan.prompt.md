---
name: plan
description: Create a repo-specific plan
argument-hint: "goal, context, requirements, constraints"
---

# Plan Prompt Template

## Goal
State the Compose feature, regression, or doc change to plan, referencing the high-level behavior documented in README.md and whether it targets the CLI plugin (`cmd/compose/*`) or supporting packages (`pkg/*`).

## Inputs
- Repo context: Summaries of relevant files such as README.md, cmd/compose/up.go, or pkg/e2e describing current behavior.
- Requirements: Desired UX/flags/config changes plus how they should show up in docs/reference (for example docs/reference/compose_up.md).
- Constraints: Platform limits, compatibility promises, or release blockers noted in CONTRIBUTING.md or prior issues.

## Steps
1. Inspect: Point to concrete investigation targets (e.g., cmd/compose/up.go for `docker compose up`, cmd/compose/logs.go for logging tweaks, docs/reference files for user-facing changes, and Makefile targets like `make test` or `make e2e-compose`).
2. Impact: Explain affected commands, flags, and code paths (plugin mode vs standalone, pkg/api vs pkg/compose) and any documentation/pages to update.
3. Plan: Outline implementation steps, touching code, docs, and tests (mention pkg/e2e scenarios, formatter output in cmd/display/*, etc.).
4. Risk: Call out validation strategy (e.g., `make test`, `make build-and-e2e`, or focused Go test packages) and regression risks around compatibility or CLI UX.

## Output Format
- Summary: 2-3 sentences tying the goal to specific files/commands to touch (cite paths like cmd/compose/up.go or docs/reference/compose_down.md).
- Tasks:
  - Ordered list of actionable items referencing exact locations (e.g., "Update flag validation in cmd/compose/up.go" or "Add scenario to pkg/e2e").
  - Include verification tasks ("Run `make test`" or "Run `make e2e-compose-standalone`").
- Risks/Notes: Bullet list of open questions, skipped validations, or dependencies on other teams.
- Citations: Reference every mentioned source file or doc so reviewers can jump in quickly.

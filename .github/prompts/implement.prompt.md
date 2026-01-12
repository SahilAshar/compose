---
name: implement
description: Implement a requested change with file-level details
argument-hint: "goal, targets, behavior, criteria, steps, tests"
---

# Implement Prompt Template

## Goal
Describe the Compose CLI behavior to implement or fix, referencing the concrete subcommand (for example `docker compose logs`) and the expected container/runtime outcome documented in README.md and docs/reference/compose_<command>.md.

## Inputs
- Target files/modules: Enumerate every file that must change, focusing on CLI entrypoints under cmd/compose/*.go (for example cmd/compose/up.go), shared orchestration logic in pkg/compose and pkg/api, display utilities in cmd/display/*, and any docs/reference or docs/examples artifacts that expose the feature.
- Existing behavior: Summarize today’s flow across the relevant Go files (cmd/compose/*_test.go, pkg/api/api.go, pkg/e2e) and docs pages so the implementer can trace how flags/options are validated, serialized, and shown to users.
- Acceptance criteria: Detail the observable CLI response, configuration validation, and documentation changes required, including which test suites (unit, integration, e2e) must pass.

## Steps
1. Inspect: Review the impacted command in cmd/compose/<command>.go, helpers in pkg/compose and pkg/api, docs/reference coverage (e.g., docs/reference/compose_up.md), and any existing tests in cmd/compose/*_test.go or pkg/e2e to understand the current UX.
2. Modify: Implement the change in the CLI layer and supporting packages (cmd/compose, pkg/api, pkg/compose, internal/*), update prompt/completion output if applicable, and add/update nearby unit tests to guard the new behavior.
3. Update: Sync documentation and fixtures by editing docs/reference pages, docs/examples/provider.go (if providers change), completion assets, and any generated files or compose YAML snippets touched by the feature.
4. Validate: Build and test using `make build`, targeted `go test ./cmd/compose -run <name>`, and the suites defined in the Makefile such as `make test`, `make e2e-compose`, and `make e2e-compose-standalone`; include any manual `docker compose ...` smoke checks when docs or UX change.

## Output Format
- Summary: 2-3 bullet points referencing the updated files (e.g., cmd/compose/up.go, pkg/api/api.go, docs/reference/compose_up.md) and the user-visible change.
- Changes:
  - Highlight the critical code edits or new components with their file paths and rationale.
  - Mention documentation/fixture/config updates that keep CLI help and examples consistent.
- Tests/Checks:
  - List every command that was run (`make build`, `make test`, `go test ./cmd/compose/...`, `make e2e-compose`, etc.) or explicitly call out what still needs to run.
- Citations: Provide repo-relative links to the files/lines that prove the behavior and docs updates are covered.

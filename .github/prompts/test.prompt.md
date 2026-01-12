---
name: test
description: Plan and report test execution for a change
argument-hint: "scope, commands, environment, results"
---

# Test Prompt Template

## Goal
Describe how the change is validated across Docker Compose surfaces. Tie each verification to the actual CLI contract (for lifecycle flows cite [docs/reference/compose_up.md](docs/reference/compose_up.md)) and make clear whether you exercised the plugin (`docker compose ...`) or standalone binary.

## Inputs
- Test scope: List the commands/components touched and link to the source or test files you rely on (e.g., [cmd/compose/top_test.go](cmd/compose/top_test.go) for `docker compose top`, [pkg/e2e/compose_up_test.go](pkg/e2e/compose_up_test.go) for service orchestration, and supporting docs under [docs/reference](docs/reference)).
- Commands available: Select from [Makefile](Makefile) targets — `make test`, `make e2e-compose`, `make e2e-compose-standalone`, `make build-and-e2e`, and, when binaries must be rebuilt before E2E, `make build-and-e2e-compose` or `make build-and-e2e-compose-standalone`. Note any filters such as `E2E_TEST=TestUpWait` or `EXCLUDE_E2E_TESTS`.
- Environment notes: Specify plugin vs standalone mode (see [pkg/e2e/e2e_config_plugin.go](pkg/e2e/e2e_config_plugin.go) and [pkg/e2e/e2e_config_standalone.go](pkg/e2e/e2e_config_standalone.go)), Docker Engine/Desktop version, OS/arch, and whether helpers like `make example-provider` were required.

## Steps
1. Inventory coverage. Point to the exact tests you expect to exercise (unit suites in [cmd](cmd), integration suites in [pkg/e2e](pkg/e2e), fixtures in [pkg/e2e/fixtures](pkg/e2e/fixtures)). Call out any gaps and the files you would extend (for example, add scenarios beside `TestRunTopCore` in [cmd/compose/top_test.go](cmd/compose/top_test.go) or new fixtures used by [pkg/e2e/compose_up_test.go](pkg/e2e/compose_up_test.go)).
2. Execute automated suites. Run `make test` for fast feedback, then the relevant E2E target: `make e2e-compose` for plugin mode, `make e2e-compose-standalone` for standalone, or `make build-and-e2e` when both need to be rebuilt and executed together. Use `E2E_TEST=...` to isolate cases, especially when touching flows covered by [pkg/e2e/framework.go](pkg/e2e/framework.go). If manual reproduction is required, mirror the fixture logic (e.g., run `docker compose up --wait -d` against the same compose files referenced in [pkg/e2e/compose_up_test.go](pkg/e2e/compose_up_test.go) to confirm the behavior promised in [docs/reference/compose_up.md](docs/reference/compose_up.md)).
3. Summarize outcomes. For each command, state PASS/FAIL, elapsed time, and any notable logs (wait conditions, exit codes, resource cleanup) so reviewers can map the evidence back to the contract. Mention when a test exercises plugin vs standalone and any deviations from defaults (parallelism, tags, custom env such as `E2E_TEST` filters).
4. Handle failures. Capture the failing command, stack traces, container logs, and whether follow-up debugging was performed. File bugs or TODOs referencing the exact test file (e.g., [pkg/e2e/compose_up_test.go](pkg/e2e/compose_up_test.go)) when you defer fixes.

## Output Format
- Summary: 1-3 sentences explaining what was tested, why it proves the change, and how it lines up with the documented behavior.
- Commands Run:
  - List every `make ...` invocation and any direct CLI command (e.g., the `docker compose up --wait` reproduction tied to the fixtures you described).
- Results:
  - For each command, capture PASS/FAIL plus the key observation (logs, exit codes, regenerated artifacts).
- Citations:
  - Link to the code/tests/docs that back each claim (such as [Makefile](Makefile), [cmd/compose/top_test.go](cmd/compose/top_test.go), [pkg/e2e/compose_up_test.go](pkg/e2e/compose_up_test.go), and [docs/reference/compose_up.md](docs/reference/compose_up.md)).

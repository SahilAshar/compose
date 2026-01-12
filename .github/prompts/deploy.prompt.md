---
name: deploy
description: Create a deployment checklist and summary
argument-hint: "goal, target, services, credentials, verification"
---

# Deploy Prompt Template

## Goal
Describe the deployment or release being coordinated, referencing the CLI entrypoints in cmd/compose (for example cmd/compose/up.go) and the user-facing guides in docs/reference (such as docs/reference/compose_up.md or docs/reference/compose_publish.md). Clarify whether you are shipping a new plugin binary, publishing documentation, or rolling out a Compose workflow.

## Inputs
- Deployment target: Specify the distribution surface (Docker Desktop plugin, Linux CLI plugin, CI runners) and tie it to the installation steps from README.md (copying binaries into ~/.docker/cli-plugins).
- Services/components: Enumerate the commands, packages, or docs touched (cmd/compose/*.go, pkg/api, docs/reference/*, docs/examples/provider.go) so every artifact is tracked.
- Required credentials/vars: List registry credentials, signing keys, or environment variables needed by Makefile targets (`DESTDIR`, `E2E_TEST`, Buildx settings) and by `docker compose publish` flows.

## Steps
1. Verify sources: Ensure code and docs are ready—review cmd/compose/<command>.go, supporting packages in pkg/compose or pkg/api, and regenerated docs via `make docs`. Confirm version metadata in internal/Version matches the release tag.
2. Build artifacts: Run `make build` for local testing, then use `make binary`, `make binary-with-coverage`, or `make binary-cross` (Buildx bake) to generate platform-specific binaries under ./bin/build. Capture checksums and artifact locations.
3. Install & smoke test: Use `make install` or manual copies into ~/.docker/cli-plugins/docker-compose, check permissions (`chmod +x` as in README.md), and run sanity commands such as `docker compose version`, `docker compose up --wait`, or other subcommands impacted by the change.
4. Publish/update channels: Push artifacts or docs using the appropriate automation—`make docs` for reference pages, GitHub Releases for binaries, or workflows described in docs/reference/compose_publish.md when pushing app bundles. Document credentials and dry-run steps.
5. Rollback plan: Keep the previous binaries from ./bin/build or the last GitHub release, and outline how to restore them (copy old binary back, revert docs commits, disable feature flags). Reference README.md instructions for uninstalling/reinstalling the plugin safely.

## Output Format
- Summary: Describe what shipped, which artifacts moved, and the commands executed (e.g., `make binary-cross`, `make install`).
- Commands Run:
  - List build/install/publish commands in execution order (for example `make build`, `make binary`, `docker compose version`).
- Verification:
  - Capture health checks and validation evidence, including doc validation (`make validate-docs`), smoke tests, or publish dry-runs.
- Citations: Reference the files or docs consulted (README.md, Makefile, cmd/compose/up.go, docs/reference/compose_publish.md) so reviewers can audit each step.

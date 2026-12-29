# AGENTS.md

## Workflow & Owner Rules

- **Branches & PRs:** Never commit directly to the default branch. Make changes on a feature branch and open a pull request.
- **Approvals:** Never merge PRs, delete branches, or archive repositories without explicit owner approval.
- **Local sync:** Fast-forward a local default branch from its remote tracking branch only after the approved PR has landed. Do not merge a feature branch into the local default branch to land changes.
- **CI:** Do not add or use GitHub Actions. Report local validation separately from remote CI.
- **Handoffs:** Keep dated status, active task queues, and session state in separate handoff or planning docs, not here.
- **CI provider:** Use local checks before approval; [the README](README.md#6-ci) documents Jenkins guidance if remote CI is needed.

## Project & Commands

- **Stack / working directory:** Electron/React/npm in `apps/terminal-ui/`, Python API in `apps/terminal-backend/`, and the OpenAPI contract in `packages/api-contract/openapi/`.
- **Setup:** In the UI run `npm ci`; for the backend use Python 3.11–3.13 in a venv and run `pip install -e '.[dev]'` per the [backend README](apps/terminal-backend/README.md). Backend tests require Python 3.11+ because the application imports `datetime.UTC`, even though the backend README also lists 3.10.
- **Verify:** Run the [local checks](GITHUB_RULES.md#local-checks): UI lint, tests and build; backend `ruff check .` and `pytest`; and the root OpenAPI JSON check.

## Repo-Specific Rules

- Develop against the OpenAPI contract, not UI-internal assumptions. Keep UI, API, and contract changes within the ownership boundaries in [README.md](README.md).
- Keep KIS account details and credentials local; use the backend's documented local development flow.

# GitHub repository rules

- Submit all changes to `main` through pull requests; do not push directly.
- Do not merge pull requests or delete branches without explicit owner approval. Keep automatic branch deletion disabled.
- Do not use GitHub Actions. Run the checks below locally before requesting approval. If automated CI is needed, see the [Jenkins guidance](README.md#6-ci).

## Local checks

After installing the dependencies described in the [UI README](apps/terminal-ui/README.md) and [backend README](apps/terminal-backend/README.md), run:

**UI** (from `apps/terminal-ui`):

```sh
npm run lint
npm test
npm run build
```

**Backend** (from `apps/terminal-backend`):

```sh
ruff check .
pytest
```

**OpenAPI JSON syntax** (from the repo root):

```sh
python3 -m json.tool packages/api-contract/openapi/v1.openapi.json > /dev/null
```

# Contributing to Aiwana

Thank you for helping improve Aiwana. Please keep changes focused, evidence-backed and safe for tenant data.

## Before you start

- Read `README.md`, `SECURITY.md` and `REPOSITORY_AUDIT.md`.
- Check existing issues and avoid duplicating work.
- Never include credentials, private customer documents, model weights or generated runtime data.

## Development

Backend:

```powershell
\.venv\Scripts\python.exe -m pytest -q
```

Frontend:

```powershell
cd frontend
npm install
npm run build
npm run test:e2e
```

## Pull requests

- Explain the user-visible and operational impact.
- Include tests for behavior changes and tenant/RBAC boundaries.
- Update documentation and the claim/status language when capabilities change.
- Do not weaken production readiness checks to make tests pass.
- Keep migrations backward-compatible and describe rollback implications.

## Extension points

The main extension boundaries are `app/services/ingestion`, `app/services/retrieval`, `app/services/agentic`, `app/services/llm`, `app/services/huggingface`, `app/services/worker` and `frontend/components`. Prefer existing interfaces and deterministic offline fallbacks for tests.

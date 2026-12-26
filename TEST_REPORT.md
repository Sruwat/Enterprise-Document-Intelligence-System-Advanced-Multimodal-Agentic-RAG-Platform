# Test Report

**Branch:** `chore/open-source-readiness`  
**Run date:** 2026-10-27

## Executed checks

| Check | Command | Result |
|---|---|---|
| Backend suite | `python -m pytest -q` (repository `.venv`) | **167 passed** in 175.13s |
| Frontend build | `cd frontend; $env:NEXT_PRIVATE_BUILD_WORKER='1'; npm run build` | **Passed**; 10 app routes statically generated |
| Frontend E2E | `cd frontend; npm run test:e2e` | **9 passed, 1 skipped** in 35.9s across Chromium and mobile projects |
| Python dependency consistency | `.\.venv\Scripts\python.exe -m pip check` | **Passed**; no output |
| npm dependency audit | `cd frontend; npm audit --audit-level=high` | **Failed gate**; 6 advisories reported |
| pip-audit | `pip-audit -r requirements-backend.txt` | **Not run**; `pip-audit` is not installed in the environment |
| Git secret-file scan | `git log --all -p` for env/key/credential paths | No tracked secret-file history found |

## Warnings

The Redis deprecation warning was removed by migrating `setex` to the modern `set(..., ex=...)` API. The full suite was rerun after that change.

## Not completed in this run

- Live Postgres/Redis/Qdrant/worker Docker smoke.
- Backup/restore drill against production-like services.
- Live OCR corpus benchmark.
- Sustained load/concurrency benchmark.
- External SAST/DAST and OpenSSF Scorecard run.
- Container image vulnerability scan.

These are explicitly open rather than inferred as passing.

# Aiwana Repository Audit

**Audit date:** 2026-10-27  
**Branch:** `chore/open-source-readiness`  
**Repository:** `Sruwat/Enterprise-Document-Intelligence-System-Advanced-Multimodal-Agentic-RAG-Platform`

## Scope and method

Audited the tracked source tree, backend routes/services/storage, frontend routes/components/state, Docker and deployment files, tests, data fixtures, browser extension, Git history, dependency manifests and security-sensitive configuration. No `AGENTS.md` files were present in the repository. The audit did not rewrite Git history or inspect private files outside the repository except the local ignored environment for secret-file checks.

## Repository state

- Working branch: `chore/open-source-readiness`
- Baseline `main` was clean before this branch was created.
- Remote: `origin` points to the requested GitHub repository.
- No tracked `.env`, private-key, credential or token file was found in current files or reachable history.
- `.env`, virtual environments, local models, runtime output, local databases and frontend dependencies are ignored.
- Apache-2.0 has been added after project-owner approval.

## Architecture inventory

| Area | Observed implementation | Status |
|---|---|---|
| API | FastAPI routes for auth, workspaces, ingest, query, browser, documents, Data Vault, health, evaluation, observability and admin | Implemented |
| Query engine | Agentic planning/runtime, retrieval runner, generation/fallback, verification, citations, SSE streaming and memory services | Implemented; live-provider validation remains |
| Ingestion | PDF, DOCX, PPTX, XLSX, CSV, image/multimodal metadata, OCR hooks, artifacts and page previews | Implemented; corpus and dependency validation remain |
| Retrieval | Dense, sparse/BM25, hybrid fusion, query rewriting, reranking, parent/neighbor context and graph enrichment | Implemented; recall and production latency gates remain |
| Storage | Postgres SQLAlchemy repository, SQLite development repository, Qdrant adapter, Redis cache/queue, local/S3-compatible object-store abstraction | Implemented with local fallbacks; live production stack not proven in this audit |
| Graph | Postgres graph abstraction, disabled fallback, entity/relationship extraction and graph proof tests | Implemented; Neo4j is optional and not the default proof path |
| Security | Required production auth, RBAC, workspace checks, API keys, invitation foundations, security headers and rate-limit settings | Implemented/tested; external security review remains |
| Frontend | Next.js route shell, dashboard, chat, sources, evidence, Data Vault, admin, settings, features and usage pages | Implemented; mocked Playwright E2E coverage exists |
| Extension | Manifest V3 capture popup/background/content scaffold and browser APIs | Foundation; distribution and live browser validation remain |
| Operations | Compose profiles, migrations, smoke runner, launch doctor, backup/restore tools, local runner and deployment docs | Implemented; live deployment and restore drill remain |

## Feature truth table

### Working + tested

- Authentication defaults and protected workspace access.
- RBAC and tenant/workspace scoping tests.
- Parser/chunker tests for supported document types.
- Hybrid retrieval, sparse search, reranker and query-mode tests.
- Agentic response contract, grounding, citation and abstention tests.
- Graph extraction/proof and tenant-filter tests.
- Data Vault footprint, lineage, retention, purge and deletion-request tests.
- API-key, browser API, worker foundation, backup and migration tests.
- Frontend auth, navigation, upload, streaming, evidence, API-key and mobile tests.

### Implemented, requires live infrastructure validation

- Postgres runtime path and Alembic migrations.
- Redis cache, session, rate limit and queue behavior.
- Qdrant server payload filters and production collection indexes.
- Durable worker operation and retry behavior under load.
- Provider-native token streaming and cancellation against a real provider.
- PaddleOCR/Tesseract scanned-document quality on a representative corpus.
- Hugging Face real model loading and resource limits.
- Graph lift against a live seeded evaluation run.
- Object storage, backup and restore in a production-like environment.

### Foundation or deployment option

- S3-compatible object-store interface and SSE-KMS configuration.
- Shared logical tenancy plus a resolver for a dedicated customer data plane.
- Optional Neo4j service in the production compose profile.
- Google OAuth and invitation foundations.

### Roadmap / not proven

- Native Zimyo integration or connector contract.
- Fully provisioned per-customer cloud data planes/Terraform.
- SSO/SAML implementation and external compliance certification.
- Sustained concurrency capacity and a universal 200-page scanned-PDF SLA.
- Immediate deletion from every backup copy.

## Material findings

1. **Open-source governance was absent.** There was no contribution guide, code of conduct, security policy, issue templates, CI workflow, citation metadata, roadmap or support policy. This branch adds those controls, including the approved Apache-2.0 `LICENSE`.
2. **Dependency security needs maintenance.** `npm audit --audit-level=high` reported 6 advisories in the installed frontend dependency tree, including the current Next.js dependency range. The audit report is recorded; dependency upgrades should be tested separately rather than applied blindly.
3. **Production compose requires explicit secret setup.** The production profile intentionally requires `POSTGRES_PASSWORD`, MinIO credentials and `NEXT_PUBLIC_API_BASE_URL`; deployment documentation must keep this explicit.
4. **Fallbacks can obscure production readiness.** SQLite, local Qdrant, deterministic LLM, disabled graph and degraded HF paths are useful for development but must remain blocked or clearly reported in production readiness.
5. **The project does not use LangGraph as a declared dependency.** The repository contains an internal agentic orchestration implementation. README claims should describe that implementation rather than claim LangGraph unless the dependency is deliberately added and tested.
6. **Frontend tests use mocked APIs.** They prove UI contracts, not live backend integration.
7. **No external credentials or client data were found in tracked history.** This is a scan result, not a guarantee about untracked files or third-party GitHub history outside reachable commits.

## Recommended release posture

Publish an initial `0.1.0-alpha` or `0.1.0` only after license approval. `0.1.0-alpha` is the more accurate choice while live infrastructure, security review, and production load evidence remain open.

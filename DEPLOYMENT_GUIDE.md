# Deployment Guide

## Local development

```powershell
Copy-Item .env.example .env
docker compose up --build
```

Open `http://localhost:3000` for the Next.js UI and `http://localhost:8000/health` for the API. Local fallback modes are suitable for development only.

## Production compose profile

1. Copy `.env.production.example` to `.env.production`.
2. Replace every `change-me` value and provide `AUTH_SECRET`, database credentials, object-store credentials, LLM configuration and frontend origin.
3. Review CORS, SMTP, OAuth, retention and object-storage settings.
4. Start the stack:

```bash
docker compose -f docker-compose.prod.yml up -d --build
```

5. Run the authenticated smoke test:

```bash
AIWANA_SMOKE_STRICT=true python tools/smoke_prod.py
```

6. Run the launch doctor and inspect `/readiness/launch` before accepting traffic.

## Required production properties

- `REQUIRE_AUTH=true`
- `ENABLE_LOCAL_USER_FALLBACK=false`
- `DATABASE_BACKEND=postgres`
- Redis-backed cache/session/rate limit/queue
- Server Qdrant, not file fallback
- Durable object storage with encryption and retention policy
- Separate worker process and health signal
- Non-default secrets and TLS at the ingress layer

## Rollback and restore

Use the versioned image tag and run the documented backup/restore tools in `ops/backup-restore.md` and `ops/restore-drill.md`. A real restore drill is required before production launch; this repository does not claim that drill has passed.

## Known limitations

Native Zimyo integration, SSO/SAML, fully provisioned dedicated data planes, universal scanned-PDF guarantees and external compliance certification are not included by default.

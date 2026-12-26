# Security Audit

## Scope

Reviewed authentication, authorization, tenant/workspace boundaries, uploads, storage keys, environment configuration, Docker profiles, dependency manifests, Git history and common secret patterns.

## Positive controls observed

- Production defaults require authentication and disable local-user fallback.
- Workspace membership and RBAC permissions are checked in backend routes.
- Qdrant payload filters and repository queries carry tenant/workspace scope.
- API keys are stored as hashes and displayed masked after creation.
- Upload handling uses application-controlled directories and document identifiers rather than trusting the original filename as a storage path.
- Security headers and rate-limit backends are configurable.
- Private-only LLM policy can block external processing.
- `.env`, local model weights, runtime output, databases and dependencies are ignored.
- No tracked secret-file history was found in reachable local Git history.

## Risks and follow-up

| Risk | Severity | Evidence | Required action |
|---|---|---|---|
| Frontend dependency advisories | High/Critical reported by npm audit | 6 advisories, including the Next.js range | Upgrade Next and transitive packages in a separate tested change; rerun build/E2E |
| Fallback storage in development | High if enabled in production | Local SQLite/Qdrant fallback code exists | Keep readiness launch-blocking for fallback profiles and document deployment variables |
| Prompt injection/malicious documents | Medium | Guardrails and grounded verification exist | Add adversarial corpus tests and isolate tool permissions per workspace |
| Live dependency health unproven | High operational risk | No full production smoke in this audit | Run authenticated strict smoke with Postgres, Redis, Qdrant and worker |
| Backup deletion semantics | Medium | Purge receipt includes backup-retention caveat | Document retention windows and run restore/deletion drill |
| Secrets in external GitHub history | Unknown outside reachable history | Local reachable history scan clean | Run GitHub secret scanning/Scorecard after repository access is confirmed |

## No-go claims

Do not claim zero leakage, absolute privacy, instant deletion from backups, SOC 2/HIPAA/GDPR certification, or a live dedicated cloud deployment based on this repository alone.

## Historical secret handling

No tracked credentials were found, so no history rewrite was attempted. If GitHub scanning later finds a historical secret, revoke/rotate it first and request explicit approval before rewriting history.

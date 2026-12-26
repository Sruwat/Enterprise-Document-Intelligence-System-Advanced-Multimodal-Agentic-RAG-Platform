# Security Policy

## Supported versions

The latest `main` branch and the latest tagged release are the supported versions while the project is pre-1.0.

## Reporting a vulnerability

Do not open a public issue for a security vulnerability. Contact the repository maintainers privately through the security contact configured on GitHub, including:

- affected component and version/commit;
- concise reproduction steps or proof of concept;
- impact and tenant/security boundary affected;
- suggested mitigation, if known.

Do not send real credentials, customer documents or personal data. Redact logs and use synthetic examples.

Maintainers will acknowledge a report when practical, investigate, coordinate a fix, and publish a disclosure only after affected users can protect themselves.

## Security expectations for contributors

- Keep secrets in environment variables or a secret manager.
- Preserve authentication, RBAC and tenant filters on every new route.
- Validate upload names and content types; never construct paths from untrusted filenames.
- Treat retrieved documents as untrusted input and test prompt-injection boundaries.
- Add regression tests for authorization and data isolation fixes.

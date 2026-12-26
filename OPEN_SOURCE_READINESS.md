# Open-Source Readiness

## Current assessment

**Status: conditional, not yet release-ready.** The codebase is publishable as an alpha/pilot project under Apache-2.0 after the dependency/security gates are addressed.

## Added on this branch

- Contribution, conduct, security, support, roadmap, changelog and contributor guidance.
- Citation metadata and GitHub issue/PR templates.
- Dependabot configuration.
- CI workflow for backend tests, frontend build and frontend E2E.
- Factual audit, test report, security audit, deployment guide and final verification report.

## Remaining eligibility gaps

- Dependency remediation for the six npm audit advisories.
- Clean CI run in GitHub Actions, including dependency installation from a clean runner.
- Live service smoke, OCR corpus, restore drill and load evidence.
- Clarified third-party model and test-document licensing.
- Optional OpenSSF Scorecard and container scanning.

## Release recommendation

Recommended first release: **`0.1.0-alpha`** after license approval. Move to `0.1.0` only after clean CI, dependency remediation and the production validation gates listed above.

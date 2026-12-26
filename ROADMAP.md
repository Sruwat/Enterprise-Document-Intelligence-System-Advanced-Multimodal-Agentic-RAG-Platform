# Roadmap

## Near term

- Remediate frontend dependency advisories and add clean CI evidence.
- Run live Postgres/Redis/Qdrant/worker smoke and backup/restore drills.
- Validate scanned OCR and 100–200 page documents on representative corpora.
- Add adversarial prompt-injection and malicious-document evaluation cases.

## Product hardening

- Improve latency and reranking tail behavior using measured benchmarks.
- Complete durable worker operations, dead-letter handling and job dashboards.
- Validate graph lift and citation correctness on customer-like evaluation sets.
- Complete browser-extension authentication and distribution workflow.

## Enterprise integrations

- Define and implement a native Zimyo integration contract.
- Add OIDC/SAML where required by deployment customers.
- Provision optional dedicated customer data planes with infrastructure-as-code.

## Governance

- Choose the project license.
- Run OpenSSF Scorecard and container security scans.
- Publish a stable `0.1.0` only after the production gates are evidenced.

# Security design and threat considerations

## Assets and trust boundaries

- Security event payloads and source credentials.
- Analyst identities, access tokens, incident notes, and response actions.
- Detection/risk data and model artifacts.
- Database, broker, registry, cluster, and GitOps credentials.
- Audit history and deployment configuration.

External sources and analyst browsers cross the ingress boundary. Services cross database and broker boundaries. CI and GitOps cross code-to-runtime boundaries. Local development is not production: local credentials must be disposable and no real sensitive telemetry should be committed.

## Main threats and controls

| Threat | Design response |
|---|---|
| Forged/replayed events | Authenticate source where feasible, validate payload, bound request size, deduplicate with stable source/event identity, rate-limit at an appropriate boundary |
| Stolen or overprivileged token | Keycloak lifecycle, short-lived tokens, issuer/audience/signature validation, backend authorization, least privilege |
| Gateway bypass | Every backend validates identity and authorization independently |
| SQL/broker credential reuse | Per-service database roles and broker permissions; no shared superuser in deployed environment |
| Lost/duplicated event | Transactional outbox and idempotent consumers; retries and dead-letter inspection |
| Malicious event content/log injection | Schema validation, safe encoding, bounded fields, structured logging and redaction |
| Poisoned or misleading model output | Provenance, offline evaluation, versioned model, bounded influence, analyst/risk policy separation |
| Secret leakage through Git/images/logs | Secret scanning, SOPS + age at deployment stage, image scanning, log hygiene |
| Compromised workload | Non-root, restricted capabilities, resource limits, least-privilege RBAC, Kyverno policies when deployed |
| Audit tampering or confusion | Separate append-oriented audit ownership and access policy; distinguish audit from mutable logs/events |

## Data handling and open decisions

Define event classification, retention, redaction, and any personal data handling before ingesting real datasets. Default development fixtures must be synthetic. Audit access and retention should be tighter than ordinary logs. Determine whether event payloads need encryption at rest beyond PostgreSQL volume/database controls during the security phase. Threat modeling is iterative and must be updated when external sources, browser workflows, or cluster exposure are added.

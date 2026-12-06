# CyberSentinel contributor instructions

## Architecture and boundaries

- Follow `docs/architecture/blueprint.md`, the ADRs in `docs/adr/`, and the current roadmap phase. Update these documents when an accepted decision changes.
- Keep the six target business contexts distinct: Event Ingestion, AI Detection, Risk Assessment, Incident Management, Notification, and Audit. Add a service only when its ownership and independent operational boundary are justified.
- Kubernetes Services/DNS provide in-cluster discovery. Traefik is external ingress; Spring Cloud Gateway is application API routing and policy enforcement. Never add Eureka.
- Keycloak owns identity. Each backend validates tokens and authorizes its own operations. Do not trust the gateway as the sole enforcement point.
- Use REST for direct request/response work and RabbitMQ for asynchronous workflows. Avoid long synchronous service chains.
- A service owns its schema/database. Never read or write another service's tables. Share versioned contracts, not persistence entities.
- Keep anomaly detections, risk assessments, and confirmed incidents as separate concepts and records.
- Persist and publish reliably with a transactional outbox where a database change must emit a message. Assume at-least-once delivery; consumers must be idempotent.
- Keep model training separate from inference and keep AI inference independently deployable from Java services.

## Code and API conventions

- Use clean layering and domain language; keep transport DTOs separate from domain and persistence models.
- Validate inputs at boundaries. Return stable, documented error shapes; do not expose stack traces or internal details.
- Version public REST and event contracts. Prefer additive evolution; document compatibility and deprecation.
- Use UTC timestamps, explicit identifiers, bounded payloads, and correlation/causation identifiers in asynchronous flows.
- Externalize configuration. Never commit credentials, tokens, private keys, or real sensitive event data.
- Log structured operational facts. Do not log secrets or unnecessary personal/security payload data.
- Provide health, readiness, and liveness behavior appropriate to each process. Do not make a liveness check depend on an optional remote service.
- Container workloads should run as non-root, use pinned/reproducible image inputs where practical, drop unnecessary Linux capabilities, and define resource requests/limits in deployment stages.

## Security

- Apply least privilege to users, service accounts, database roles, broker credentials, and Kubernetes RBAC.
- Enforce authentication and authorization in each backend; test denial paths as well as success paths.
- Protect sensitive fields, minimize retention, and document event data classification and redaction.
- Use TLS at appropriate trust boundaries in deployable environments. Local development shortcuts must be explicit and must not become production defaults.
- Keep audit records distinct from diagnostic logs and business events. Audit records should identify actor, action, target, outcome, and time, while avoiding secret values.
- Treat ML output as evidence for analyst/risk workflows, not as an automatic confirmed incident unless an explicit, documented policy says so.
- Include dependency, image, secret, and API security checks in CI as their tools are introduced; document findings and exceptions rather than suppressing them silently.

## Testing and verification

- Add tests with each implementation phase: unit tests for domain behavior, integration tests for database/broker boundaries, contract checks for message/API compatibility, and focused security tests for authorization and validation.
- Test duplicate delivery, retry, and failure paths for asynchronous consumers and outbox publication.
- Keep tests deterministic and local-first. Do not require paid services, cloud accounts, or external APIs.
- Do not claim a check passed unless it was run; report commands and limitations. Do not add test suites unrelated to the requested phase.
- Establish phase-specific acceptance criteria in `docs/roadmap.md` and demonstrate the working path end to end before expanding scope.

## Dependencies and complexity

- Before adding a technology or library, state the capability it supplies, why existing project components cannot meet the need, local resource cost, license/edition availability, and maintenance impact. Record material architectural choices as ADRs.
- Prefer free/open-source components runnable locally. Do not depend on paid tiers, hosted services, or commercial APIs.
- Add tools only at the phase where a working capability needs them. Keep optional extensions optional.
- Avoid speculative abstractions, duplicated infrastructure, and microservices without a clear data or operational boundary.

## Documentation and consistency

- Keep setup, architecture diagrams, event/API contracts, security assumptions, operational procedures, and phase acceptance criteria aligned with implementation.
- Update `README.md`, relevant architecture/security/DevOps/observability documentation, and ADRs when behavior or decisions change.
- Use Mermaid for diagrams maintained as source. Check diagram direction and ownership against the text.
- Keep root structure aligned with `docs/architecture/repository-structure.md`; do not create empty service implementations to reserve names.

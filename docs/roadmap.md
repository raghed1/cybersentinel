# Implementation roadmap

Phases are ordered to establish one demonstrable workflow before adding the rest of the platform. Keep each phase small enough to run locally on a 16 GB Windows/WSL2 machine. Do not start every infrastructure component together.

## Phase 0 — Foundation (current)

- **Objective:** Agree on boundaries, rules, structure, and an incremental delivery path.
- **Components:** Architecture blueprint, repository guide, ADRs, CI/CD/security/observability strategy, roadmap.
- **Technologies:** Markdown, Mermaid, Git when initialized.
- **Dependencies:** None.
- **Deliverables:** This documentation foundation and `AGENTS.md`.
- **Acceptance:** Architecture distinguishes anomaly/risk/incident; ownership and flows are explicit; roadmap phases have testable outcomes; no business services are implemented.
- **Demonstration:** Review diagrams, ADRs, and this roadmap; verify the repository tree and clean documentation links.

## Phase 1 — Event ingestion vertical slice

- **Objective:** Accept and persist a normalized security event reliably and demonstrate asynchronous publication.
- **Components:** Event Ingestion Spring Boot service, event schema/OpenAPI, PostgreSQL migration, transactional outbox relay, RabbitMQ, small idempotent demonstrator consumer or CLI.
- **Technologies:** Java LTS selected at phase start, Spring Boot, Maven, PostgreSQL, RabbitMQ, Docker Compose, Flyway or Liquibase (choose one by ADR if needed).
- **Dependencies:** Phase 0.
- **Deliverables:** Local run instructions, validation/error contract, deduplication rule, outbox and broker topology, structured logs/correlation ID, health endpoints.
- **Acceptance/tests:** Unit tests for normalization/validation; DB integration test proving event and outbox atomicity; broker integration test proving publication/retry; duplicate message test proving idempotency; API test for valid and invalid events.
- **Demonstration:** Start only PostgreSQL, RabbitMQ, and ingestion; submit one event; show persisted event/outbox, consumed event, and safe behavior during broker outage/recovery.

## Phase 2 — Authentication and service security

- **Objective:** Protect event submission and prove service-side authorization.
- **Components:** Keycloak realm/client configuration, token validation in ingestion, source/analyst roles, security tests and threat-model update.
- **Technologies:** Keycloak, OAuth2/OIDC, Spring Security resource server.
- **Dependencies:** Phase 1 API and deployment workflow.
- **Deliverables:** Disposable local realm, documented role mapping and token acquisition, configuration without committed secrets.
- **Acceptance/tests:** Valid token accepted; bad issuer/signature, expired token, missing scope/role, and unauthenticated requests rejected; backend remains secure when called without gateway.
- **Demonstration:** Obtain a local token and submit authorized event; show unauthorized cases receive stable errors.

## Phase 3 — Detection and risk assessment

- **Objective:** Turn accepted events into separately persisted detection and risk records asynchronously.
- **Components:** Independent Python inference service and offline training/evaluation entry point; Risk Assessment service; versioned event contracts; minimal model/data fixture.
- **Technologies:** FastAPI, scikit-learn Isolation Forest baseline, Java/Spring Boot, RabbitMQ; evaluate SHAP/XGBoost only if justified by the selected model/use case.
- **Dependencies:** Phase 1 event contract and broker conventions; Phase 2 identity conventions.
- **Deliverables:** Reproducible baseline and evaluation, model/version metadata, explanation limitations, risk policy and rationale, consumer idempotency.
- **Acceptance/tests:** Fixed fixture reproduces expected pipeline outcomes; no-anomaly results are retained; risk considers likelihood and impact separately; duplicate messages do not duplicate outcomes; model output never directly mutates incident state.
- **Demonstration:** Submit normal and suspicious fixture events and inspect event, anomaly result, and risk assessment as distinct records.

## Phase 4 — Incident lifecycle and audit

- **Objective:** Enable analyst investigation with traceable state changes.
- **Components:** Incident Management API/domain, analyst permissions, incident database, Audit service/records, UI investigation views, policy-controlled incident creation.
- **Technologies:** Spring Boot, PostgreSQL, RabbitMQ, React/TypeScript, Keycloak.
- **Dependencies:** Phases 1–3 and authorization model.
- **Deliverables:** Incident lifecycle, assignments/status transitions, investigation notes, audit events, minimal usable UI.
- **Acceptance/tests:** Valid and invalid transitions; authorized analyst operations; every material action records actor/action/target/outcome; risk/anomaly remain distinct from incident; contract and end-to-end tests.
- **Demonstration:** Follow one suspicious event through detection and assessment, explicitly open an incident, investigate, resolve, and inspect the audit history.

## Phase 5 — Notifications and operational observability

- **Objective:** Deliver incident notifications asynchronously and make actual system behavior diagnosable.
- **Components:** Notification service with retry/delivery state; OpenTelemetry instrumentation and collector pipeline; dashboards and actionable alerts.
- **Technologies:** RabbitMQ, OTel, Grafana Alloy, Prometheus, Grafana OSS, Loki, Tempo, Alertmanager.
- **Dependencies:** Incident domain events and stable service telemetry.
- **Deliverables:** Local Compose observability profile, trace propagation across HTTP and broker, dashboards sourced from real metrics, notification retry visibility.
- **Acceptance/tests:** Notification idempotency/retry tests; trace joins across service boundary; alert rules map to measurable conditions and include runbooks; no high-cardinality labels or fabricated metrics.
- **Demonstration:** Trigger an incident, follow its trace, inspect measured service/broker health, and simulate a notification failure/retry.

## Phase 6 — CI security and quality pipeline

- **Objective:** Automate repeatable quality, security, and artifact checks.
- **Components:** Jenkins pipeline, build/test stages, quality analysis, artifact/image build and scans, SBOM/report handling.
- **Technologies:** Jenkins, Maven, SonarQube Community Build, Gitleaks, OWASP Dependency-Check, Trivy, OWASP ZAP baseline against a running local target.
- **Dependencies:** Runnable applications, containers, and documented local pipeline.
- **Deliverables:** Pipeline-as-code, pinned tool versions, local Jenkins Compose profile, documented findings/exception policy.
- **Acceptance/tests:** Pipeline runs from clean checkout; a controlled test secret/dependency/image finding is surfaced; reports are retained; no paid editions/features are required.
- **Demonstration:** Run pipeline on the repo, inspect test and security reports, and show a deliberately introduced safe test fixture is caught.

## Phase 7 — Kubernetes and GitOps

- **Objective:** Deploy the working platform to a resource-conscious local cluster reproducibly.
- **Components:** kind cluster configuration, Helm charts, Traefik ingress, Argo CD app-of-apps or equivalent, Harbor if registry is useful, policies/secrets.
- **Technologies:** Docker, kind, Helm, Argo CD, Traefik, Harbor, Kyverno, SOPS + age, OpenTofu where lifecycle warrants it.
- **Dependencies:** Containerized services, CI artifact versioning, resource estimates.
- **Deliverables:** Modular local cluster setup/teardown, health probes, resource requests/limits, least-privilege RBAC, policy and encrypted configuration.
- **Acceptance/tests:** Fresh local cluster reconciles from Git; pod security policy blocks a deliberate invalid manifest; encrypted secrets decrypt only through documented local key flow; service endpoints and readiness work.
- **Demonstration:** Create kind, sync via Argo CD, verify healthy workflow, change a versioned config and observe reconciliation.

## Phase 8 — Reliability, performance, and extensions

- **Objective:** Measure limits and add only evidence-backed resilience/scaling features.
- **Components:** Load profile, failure injection, capacity notes, HPA; optional KEDA queue scaling; optional model explainability improvements.
- **Technologies:** k6, Resilience4j, Kubernetes HPA, KEDA if queue depth scaling solves a demonstrated need.
- **Dependencies:** Kubernetes deployment and baseline metrics.
- **Deliverables:** Reproducible scenarios, measured SLO candidates, resource/cost profile for local hardware, remediation records.
- **Acceptance/tests:** Load and failure behavior measured; no claim of capacity without evidence; retries/timeouts/circuit breakers tested; autoscaling is verified from actual signals.
- **Demonstration:** Run documented load/failure scenario and compare measured service latency, errors, queue depth, and recovery.

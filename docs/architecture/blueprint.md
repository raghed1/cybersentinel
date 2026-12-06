# Architecture blueprint

## System context

CyberSentinel receives security telemetry from users, test generators, and eventually adapters. Analysts use a React/TypeScript console to review detections, risk assessments, and incidents. Identity is handled by Keycloak. The platform stores operational data in service-owned PostgreSQL databases, moves domain events through RabbitMQ, and exposes operational telemetry to the observability stack.

```mermaid
flowchart LR
  Sources[Event sources] -->|HTTPS| Edge[Traefik ingress]
  Analyst[Security analyst] -->|HTTPS| Edge
  Edge --> Gateway[Spring Cloud Gateway]
  Gateway --> UI[React + TypeScript console]
  Gateway --> Ingest[Event Ingestion]
  Gateway --> Incidents[Incident Management]
  Analyst -. OIDC login .-> IAM[Keycloak]
  Ingest -->|event.accepted| Broker[(RabbitMQ)]
  Broker --> Detection[AI Detection]
  Detection -->|anomaly.detected| Broker
  Broker --> Risk[Risk Assessment]
  Risk -->|risk.assessed| Broker
  Broker --> Incidents
  Incidents -->|incident and audit events| Broker
  Broker --> Notify[Notification]
  Broker --> Audit[Audit]
  Ingest --- DB1[(Ingestion DB)]
  Detection --- DB2[(Detection DB)]
  Risk --- DB3[(Risk DB)]
  Incidents --- DB4[(Incident DB)]
  Notify --- DB5[(Notification DB)]
  Audit --- DB6[(Audit DB)]
  Telemetry[OTel instrumentation] -. traces, metrics, logs .-> Obs[Prometheus / Loki / Tempo / Grafana]
```

## Service boundaries and ownership

| Context | Owns | Emits / consumes |
|---|---|---|
| Event Ingestion | Source authentication/validation, canonical event envelope, deduplication, accepted-event persistence | Emits `security.event.accepted.v1` |
| AI Detection | Feature extraction, model registry/version reference, inference result and explanation | Consumes accepted events; emits `security.anomaly.detected.v1` |
| Risk Assessment | Likelihood, impact, business context, score rationale and policy version | Consumes anomaly and relevant context; emits `security.risk.assessed.v1` |
| Incident Management | Incident lifecycle, assignment, investigation notes, resolution, status history | Consumes policy-eligible risk signals; emits incident lifecycle events |
| Notification | Delivery attempts, templates, channel configuration, retry state | Consumes notification-worthy events; emits delivery status |
| Audit | Append-oriented security action records and provenance | Consumes audit-worthy domain events and explicit audit commands |

Each service owns its tables, migration history, database role, and data retention policy. Local development may use one PostgreSQL server with separate databases/roles. Cross-context reads use APIs or published events, never direct table access. Audit is logically and operationally separate from application logs.

## Communication and event flow

REST is for commands or queries needing an immediate response, such as submitting an event or retrieving an incident. RabbitMQ carries work that can proceed asynchronously. The initial event flow is `event.accepted` → detection → anomaly result → risk assessment → incident policy. Avoid a synchronous chain across all these contexts.

Messages use versioned schemas, stable event IDs, aggregate/entity IDs, UTC occurrence time, producer, correlation ID, causation ID, and a bounded data payload. Define routing keys, retry/backoff, dead-letter handling, schema compatibility, and ownership alongside each contract. Delivery is at least once: consumers persist processed message IDs or equivalent idempotency keys in their own transaction.

Where a service writes state and must publish an event, it writes the state and outbox row in one database transaction. A relay publishes pending rows and marks progress; duplicate publication is expected and safe. Do not claim exactly-once delivery.

## Security architecture

Keycloak is the OIDC identity provider and issues access tokens. Traefik exposes only intended routes. Spring Cloud Gateway provides centralized routing and edge policy, while each backend independently validates token signature, issuer, audience, expiry, and required roles/scopes. Service-to-service identity and authorization must be explicit; the gateway is not a trust bypass.

Use TLS at deployed trust boundaries, least-privilege PostgreSQL and RabbitMQ identities, secret injection rather than committed values, input limits, validation, and safe error responses. Classify and minimize event data; redact sensitive fields from logs. Audit actor/action/target/outcome separately from logs and domain events. Local credentials are disposable and documented as development-only.

Kubernetes workloads should use non-root identities, restricted capabilities, resource requests/limits, probes, and scoped RBAC. Kyverno policies, SOPS + age, and image scanning are introduced in deployment phases, not represented as protections before enforcement exists.

## Infrastructure and delivery

Development starts with independently runnable applications and a small Docker Compose dependency set. A later local deployment stage uses kind, Traefik, Helm, and Argo CD. Harbor is an optional self-hosted registry when image publishing is needed. OpenTofu is used only for repeatable infrastructure that benefits from stateful provisioning; it is not required to express ordinary Kubernetes manifests. Kyverno and SOPS + age enter with cluster policy and GitOps secret workflows.

CI in Jenkins builds and tests changed components, checks contracts, scans secrets/dependencies/images, and publishes versioned artifacts to a local/self-hosted Harbor instance when configured. Argo CD reconciles reviewed, versioned Helm configuration into kind. No cloud provider or paid hosted service is required. See [delivery strategy](../devops/strategy.md).

## Observability architecture

Services emit structured operational logs and OpenTelemetry traces/metrics with correlation IDs propagated across REST and RabbitMQ headers. Grafana Alloy collects/forwards telemetry. Prometheus scrapes application and Kubernetes metrics; Loki stores logs; Tempo stores traces; Grafana provides exploration and dashboards; Alertmanager routes actionable alerts. kube-state-metrics and cAdvisor expose cluster/container state in the Kubernetes phase. Business events and audit records are not substitutes for telemetry. Metrics must represent measured behavior, with bounded-cardinality labels. See [observability strategy](../observability/strategy.md).

## Machine-learning lifecycle

Training is an offline, reproducible workflow over suitably classified and sanitized data. It records dataset provenance, feature definitions, code/dependency versions, evaluation metrics, model artifact checksum, and approval. Inference remains an independent Python/FastAPI service and reports model/version, score, and meaningful explanation or feature contributions with uncertainty/limitations. SHAP or XGBoost is not mandatory until a model and evaluation justify them; Isolation Forest is the initial candidate baseline. Retraining and deployment require evaluation against a documented baseline. Model output is a detection, not a risk verdict or incident confirmation.

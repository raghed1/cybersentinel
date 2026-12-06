# Observability strategy

## Signals and ownership

- **Logs:** Structured operational diagnostics with timestamp, service, level, trace/correlation ID, and safe context. No secrets or unnecessary event payloads.
- **Metrics:** Measured counters, gauges, and histograms such as request duration, validation outcomes, outbox age/count, consumer lag, retries, and delivery failures. Use bounded labels; never use event/user IDs as metric labels.
- **Traces:** OpenTelemetry spans across HTTP and RabbitMQ propagation, with trace and correlation identifiers.
- **Business events:** Domain facts exchanged between services; not diagnostic logs.
- **Audit records:** Security-relevant actor actions and outcomes; not replaceable by logs.

## Target local stack

OpenTelemetry instrumentation exports to Grafana Alloy. Prometheus scrapes service and Kubernetes metrics; Loki stores logs; Tempo stores traces. Grafana presents dashboards and exploration. Alertmanager routes actionable alerts with runbooks. In the Kubernetes phase, kube-state-metrics and cAdvisor contribute cluster/container measurements.

Introduce the stack in an optional Compose profile after a service emits useful signals, then deploy it to kind. Keep the minimum application workflow runnable without the full stack to protect local resources. Resource sizing and retention are documented when the profile is implemented.

## Quality rules

Health/readiness/liveness endpoints report process and dependency state accurately. Liveness must not restart a healthy process because an optional downstream is unavailable. Alerts target actionable symptoms and include a response path. Dashboards use real measured data and describe units/time windows. No synthetic “security posture” gauges or claims of detection quality without a defined, measured source.

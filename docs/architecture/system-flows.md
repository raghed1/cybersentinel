# Key system flows

## Event to investigation

1. A source submits a bounded event payload to the ingestion API. The service authenticates/identifies the source, validates and normalizes the payload, assigns a stable event ID, and persists it with an outbox record.
2. An outbox relay publishes `security.event.accepted.v1`. The detection consumer deduplicates by event ID and stores an inference result, even when the result is “no anomaly.”
3. A detected anomaly is published with model/version and evidence references. The risk service combines it with business context and a versioned policy to calculate likelihood and impact.
4. An explicit policy threshold or analyst action may request an incident. Incident Management owns the case and its lifecycle. Risk score alone does not silently become a confirmed incident.
5. Notification consumes eligible incident events. Audit records meaningful actor/system actions and outcomes. Delivery failures and retries remain visible.

## Analyst interaction and authorization

The analyst authenticates with Keycloak. The UI receives an OIDC token and calls the gateway. The gateway routes the request; the target service independently validates the token and enforces its own resource-level permission. Incident status changes are domain commands and produce audit-worthy outcomes.

## Failure behavior

If RabbitMQ is unavailable after an event is accepted, the committed outbox row remains pending and can be retried. If a message is delivered twice, the consumer's idempotency record prevents duplicate effects. Poison messages are bounded/retried and eventually dead-lettered for inspection. A downstream outage does not force event submission to synchronously wait on every service.

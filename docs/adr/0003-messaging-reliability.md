# ADR 0003: REST, RabbitMQ, and reliable asynchronous publication

- **Status:** Accepted
- **Context:** Direct user operations need immediate responses; detection and downstream workflows can be long-running and must tolerate outages.
- **Decision:** Use REST for synchronous commands/queries and RabbitMQ for asynchronous domain events. Where a persisted change must publish, persist an outbox row in the same transaction and relay it. Consumers are idempotent and assume at-least-once delivery.
- **Consequences:** Outbox cleanup, retries, dead-lettering, schema evolution, and idempotency are explicit design work. No exactly-once claim is made.
- **Alternatives:** Direct database writes from consumers violate ownership. Dual-writing the database and broker can lose messages. Synchronous service chains increase latency and failure coupling.

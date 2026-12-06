# Architecture Decision Records

ADRs capture decisions that constrain implementation. Status `Accepted` means the project currently follows the choice; revisit with a new ADR rather than silently rewriting history.

| ADR | Decision | Status |
|---|---|---|
| [0001](0001-service-boundaries.md) | Six bounded business contexts, implemented progressively | Accepted |
| [0002](0002-data-ownership.md) | Database per service; shared local server is acceptable | Accepted |
| [0003](0003-messaging-reliability.md) | REST plus RabbitMQ, outbox, and idempotent consumers | Accepted |
| [0004](0004-edge-and-identity.md) | Traefik ingress, Spring gateway, Keycloak and backend token checks | Accepted |
| [0005](0005-ml-lifecycle.md) | Separate training/inference and distinct anomaly, risk, incident concepts | Accepted |
| [0006](0006-local-first-delivery.md) | Local-first staged Compose then kind/GitOps | Accepted |


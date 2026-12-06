# ADR 0004: Ingress, gateway, and identity responsibilities

- **Status:** Accepted
- **Context:** The system needs external routing and application-level API policy without duplicating identity ownership.
- **Decision:** Traefik handles cluster ingress; Spring Cloud Gateway handles application API routing/policies; Keycloak is the OIDC identity provider. Every backend validates token properties and authorizes its own operations. Kubernetes Services/DNS provide internal discovery; no Eureka.
- **Consequences:** Gateway and backend responsibilities must remain distinct; token issuer/audience/role mapping requires shared conventions. Local development may defer these components until authentication phase.
- **Alternatives:** Eureka duplicates Kubernetes discovery. Trusting the gateway alone means direct service access can bypass authorization. Making Traefik own application authorization conflates ingress and domain policy.

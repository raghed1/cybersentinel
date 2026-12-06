# ADR 0006: Local-first, progressive infrastructure

- **Status:** Accepted
- **Context:** One developer has Windows/WSL2 and approximately 16 GB RAM. The full target toolchain is too heavy to run continuously.
- **Decision:** Start with service-local execution and a minimal Docker Compose dependency profile. Add CI, observability, then kind/Helm/Argo CD progressively. Use free/open-source editions and self-hosted services only. Introduce OpenTofu when repeatable provisioning needs justify it.
- **Consequences:** Some production-like concerns arrive later, but each stage remains runnable and demonstrable on local hardware. Tool edition/license assumptions must be rechecked when introduced.
- **Alternatives:** Running the entire stack at once consumes resources and impedes focused development. Requiring cloud resources or paid hosted products violates project constraints.

# ADR 0002: Service-owned data stores

- **Status:** Accepted
- **Context:** Independent services need autonomy and must not couple through shared table schemas.
- **Decision:** Each service owns its database/schema, migrations, credentials, and retention. Local development may run one PostgreSQL server with a separate database and role per service. Other services use APIs or events.
- **Consequences:** No cross-service SQL joins; query needs require APIs, projections, or event-fed read models. More databases add configuration overhead, so provision them progressively.
- **Alternatives:** A shared database with cross-service table access is rejected because it undermines ownership. Separate database servers locally are unnecessary resource overhead.

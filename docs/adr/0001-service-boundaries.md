# ADR 0001: Service boundaries and incremental implementation

- **Status:** Accepted
- **Context:** The target platform has ingestion, detection, risk, incident, notification, and audit responsibilities. Implementing all at once creates high operational cost and disconnected components.
- **Decision:** Preserve these six bounded contexts as the target, each with a clear owner and independently deployable boundary. Implement only when a vertical slice needs the capability, starting with ingestion. Do not create extra services for technical layers without a meaningful data/operational boundary.
- **Consequences:** Teams can evolve ownership and scale separately; contracts and asynchronous flows require care. A solo developer keeps local resource use manageable by activating only phase-required components.
- **Alternatives:** One monolith would be simpler initially but would not exercise the intended distributed boundaries. Building all six immediately is rejected as premature and expensive.

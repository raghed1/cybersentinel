# Repository structure

```text
.
├── AGENTS.md
├── README.md
├── apps/
│   ├── event-ingestion/       # Java/Spring Boot, introduced in Phase 1
│   ├── ai-detection/          # Python/FastAPI, introduced in a later phase
│   ├── risk-assessment/
│   ├── incident-management/
│   ├── notification/
│   └── audit/
├── contracts/
│   ├── openapi/               # versioned REST contracts
│   └── events/                # versioned event schemas
├── deploy/
│   ├── compose/               # phase-scoped local dependencies
│   ├── helm/
│   └── gitops/
├── docs/
│   ├── architecture/
│   ├── adr/
│   ├── devops/
│   ├── observability/
│   ├── roadmap.md
│   └── security/
├── infra/
│   ├── kind/
│   ├── policies/
│   └── tofu/
├── tests/
│   ├── contract/
│   ├── e2e/
│   └── performance/
└── tools/
```

Only documentation directories and this structure guide are established in the foundation assignment. Service directories are logical destinations, not empty implementations. Create each directory when its phase begins. Keep service-local unit/integration tests with the service; use root `tests/` for cross-service suites. Keep contracts provider-neutral and versioned. Put configuration with its lifecycle owner and avoid a single unstructured `config/` dumping ground.

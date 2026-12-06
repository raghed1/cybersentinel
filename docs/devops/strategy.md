# CI/CD and deployment strategy

## Progressive delivery

1. Developers run one application and its needed dependencies locally; Compose profiles contain only the current phase's infrastructure.
2. Jenkins CI validates changed applications and contracts, then builds versioned images. Reports from tests and scanners are retained.
3. A self-hosted Harbor registry is added when a repeatable image publishing workflow is needed.
4. Helm packages Kubernetes workloads. Argo CD watches the deployment configuration and reconciles reviewed versions into local kind.

CI builds and verifies; GitOps configuration declares desired deployment state. Secrets are not committed in plaintext: SOPS + age is introduced with GitOps. Local keys remain outside the repository. OpenTofu is reserved for infrastructure with a real provisioning lifecycle, not used as a decorative wrapper around Helm.

## Tool introduction gates

| Tool | Purpose and gate |
|---|---|
| Maven | Java build lifecycle and dependency management with first Java service |
| Jenkins | Reproducible CI pipeline once there is code to build; local profile only |
| SonarQube Community Build | Static quality review where its current free edition supports the chosen checks; verify edition before use |
| Gitleaks, OWASP Dependency-Check, Trivy | Secret, dependency, and image checks as corresponding assets exist |
| OWASP ZAP | Baseline dynamic scan against a running local API; findings require triage |
| Docker / Compose | Isolated local dependencies and reproducible development |
| kind / Helm / Argo CD / Traefik | Kubernetes stage after a working vertical slice exists |
| Harbor | Self-hosted registry when publishing/consuming versioned images is useful |
| Kyverno | Admission policy enforcement in the cluster stage |
| SOPS + age | Encrypted GitOps configuration in the cluster stage |
| OpenTofu | Repeatable provisioning only when infrastructure lifecycle complexity warrants it |

All selected versions and editions must be checked against current project licensing and feature availability before integration. Prefer pinned versions and document local resource requirements. No paid cloud or SaaS is required.

## Pipeline shape

For changed components: checkout → secret scan → compile/build → unit tests → integration/contract tests → dependency scan → static analysis → container build and scan → publish immutable version when registry is configured → deployment config update/reconciliation. ZAP and load tests run against an available test deployment, not as fabricated checks in every build. Failures are visible; accepted exceptions have an owner, rationale, and expiry.

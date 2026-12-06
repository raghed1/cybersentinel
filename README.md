# CyberSentinel

CyberSentinel is a local-first security monitoring and incident management platform. It is an individual engineering project focused on a credible event-to-investigation workflow and the engineering practices needed to operate it.

## Objectives

- Ingest, validate, normalize, and retain security events.
- Detect suspicious patterns and assess risk as distinct steps.
- Create incidents only through explicit incident rules or analyst action.
- Support investigation, notifications, and an auditable history.
- Demonstrate secure service development, asynchronous integration, CI/CD, Kubernetes, and observability progressively.

An **anomaly** is a detection result, a **risk assessment** estimates potential harm using context, and an **incident** is a tracked response case. One may lead to another, but they are not synonyms.

## Architecture

The target architecture uses independently deployable bounded-context services: Event Ingestion, AI Detection, Risk Assessment, Incident Management, Notification, and Audit. Java/Spring Boot owns business services; Python/FastAPI owns model inference. PostgreSQL databases are service-owned. REST serves direct queries and commands; RabbitMQ carries asynchronous domain events. See [the architecture blueprint](docs/architecture/blueprint.md) and [ADRs](docs/adr/).

## Repository map

```text
apps/                 # service source, added by roadmap phases
contracts/            # versioned API and event schemas
deploy/               # Compose, Helm, Kubernetes, GitOps configurations
docs/                 # architecture, ADRs, security, delivery, observability
infra/                # local cluster and infrastructure-as-code
tests/                # cross-service, contract, and performance tests
tools/                # developer utilities
```

See [the full tree](docs/architecture/repository-structure.md).

## Local development

The foundation phase contains documentation only; no application or infrastructure stack is required yet. For later phases, use Windows with WSL2 and Docker Engine/Desktop. The first executable slice will use Docker Compose and only the dependencies needed for that slice. Kubernetes/kind and Argo CD are deferred until deployment manifests and a working service slice exist. See [development and delivery strategy](docs/devops/strategy.md).

Do not place secrets in source control. The development workflow will use non-production local credentials and documented secret injection; SOPS + age is reserved for encrypted deployment configuration when GitOps is introduced.

## Roadmap

The phased plan, dependencies, deliverables, and acceptance criteria are in [the implementation roadmap](docs/roadmap.md). The recommended next phase is **Phase 1: runnable local event-ingestion vertical slice**, with an event API, PostgreSQL ownership, migrations, outbox, RabbitMQ publication, and an idempotent demonstrator consumer. It will not prematurely implement all six services.

## Project rules

See [AGENTS.md](AGENTS.md) for architecture constraints, security, testing, dependency, and documentation rules that apply to future contributions.

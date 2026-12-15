# Kafka Connect Ops Guardian

[![CI](https://github.com/sajuu730/kafka-connect-ops-guardian/actions/workflows/ci.yml/badge.svg)](https://github.com/sajuu730/kafka-connect-ops-guardian/actions/workflows/ci.yml)
[![Java](https://img.shields.io/badge/Java-21-orange)](https://openjdk.org/projects/jdk/21/)
[![Spring Boot](https://img.shields.io/badge/Spring%20Boot-3.x-brightgreen)](https://spring.io/projects/spring-boot)

**An operational reliability service for distributed Kafka Connect clusters.**

Kafka Connect Ops Guardian polls the Kafka Connect Distributed REST API, identifies failed tasks and connector-level failures, classifies common failure causes, and coordinates guarded, rate-limited task recovery. It exposes operational metrics and sends structured incidents to a configurable webhook.

> **Portfolio project:** an independently developed engineering demonstration using a local Kafka Connect environment and synthetic failure scenarios. It is not affiliated with, or connected to, an employer, customer environment or proprietary system.
>
> **Project status: Early-stage implementation.** Automated recovery is disabled by default. CI success validates the build and automated tests; it does not establish production readiness or prove behavior against every Kafka Connect deployment.

## Capabilities

- Scheduled polling of /connectors and /connectors/{name}/status.
- FAILED task detection and connector-level FAILED state detection.
- Trace-based root-cause classification for common failure patterns.
- Per-task rolling-window restart limits and cooldown for opt-in task restart.
- Structured incident webhook delivery with bounded exponential retries; structured logging when no webhook is configured.
- Isolation of connector-inspection and incident-delivery failures so one failure does not stop the rest of a polling cycle.
- Prometheus metrics and Spring Boot Actuator health endpoints.
- Unit tests for classification, REST API calls, monitoring, restart circuit-breaker behavior and webhook retries.
- Dockerfile, local Compose example, Kubernetes Deployment, Service and ConfigMap.
- GitHub Actions workflow for Maven verification and Docker image build.
- Separate version-tagged GHCR publishing workflow.

## Architecture

```mermaid
flowchart TD
    CONNECT[Kafka Connect Distributed REST API] --> POLL[Scheduled REST Poller]
    POLL --> STATUS[Task Status Evaluation]
    STATUS --> CLASS[Trace-based Root Cause Classifier]
    STATUS --> REC[Recovery Coordinator]
    REC --> GUARD[Rolling Restart Budget + Cooldown]
    GUARD -->|Allowed and enabled| RESTART[POST task restart endpoint]
    CLASS --> EVENT[Structured Incident]
    REC --> EVENT
    EVENT --> WEBHOOK[Webhook with bounded retries]
    EVENT --> LOG[Structured logs]
    POLL --> METRICS[Micrometer metrics]
    REC --> METRICS
    METRICS --> PROM[Prometheus / Actuator]
```

## Safety defaults

Automated recovery is disabled by default. When enabled, a per-task rolling restart budget and cooldown prevent unbounded restart loops. The service records an accepted restart request; it does not treat that request as proof the task recovered. A later poll must observe the task's state.

## Technology

Java 21 · Spring Boot · Kafka Connect REST API · Micrometer · Prometheus · Docker · Kubernetes · JUnit 5 · Maven

## Quick start

Requirements: Java 21, Maven 3.9+, and Docker Engine with Compose plugin.

```bash
mvn --batch-mode verify
docker build -t kafka-connect-ops-guardian .
docker compose up --build
```

Check the service and the Connect endpoint:

```bash
curl http://localhost:8080/actuator/health
curl http://localhost:8080/actuator/prometheus
curl http://localhost:8083/connectors
```

To run against a separately running Connect REST endpoint:

```bash
CONNECT_URL=http://localhost:8083 mvn spring-boot:run
```

See [Configuration](docs/configuration.md) for environment variables and defaults.

## CI and verification

The GitHub Actions CI workflow runs Maven verification and builds the container image locally. A separate release workflow publishes version-tagged images to GHCR when a semantic version tag (for example v0.1.0) is pushed.

[View GitHub Actions runs](https://github.com/sajuu730/kafka-connect-ops-guardian/actions) · [Container release guide](docs/releasing.md)

## Important limitations

- Stalled-task detection is not implemented. Kafka Connect's standard status API does not provide record-level progress; a reliable progress signal must come from connector-specific metrics or another monitoring integration.
- Restart budgets are held in process memory. Run one Guardian replica while recovery is enabled; distributed coordination is required before active-active recovery.
- Webhook retries are synchronous and bounded. There is no durable outbox, so a process crash or prolonged endpoint outage can still lose an incident.
- Webhook authentication/signing and credential rotation are deployment responsibilities, not built-in features.
- Recovery currently targets failed tasks; it does not automatically restart entire connectors or alter connector configuration.
- Root-cause classification is heuristic and should be treated as diagnostic assistance, not a definitive diagnosis.
- A detected connector-level failure is reported, but the current automatic recovery path does not restart an entire connector.

## Recovery change acceptance checklist

Before enabling recovery in a new environment:

1. Verify monitoring-only mode detects a failed task without issuing a restart.
2. Enable recovery in an isolated test cluster and confirm the rolling restart budget and cooldown limit repeated failures.
3. Simulate a rejected restart request and verify it is not reported as successful recovery.
4. Confirm a subsequent status poll observes RUNNING before declaring recovery complete.
5. Restart Guardian and account for the loss of its in-memory restart budget before re-enabling recovery.

Configuration validation and rollback are separate future capabilities. Before implementing them, require plugin validation, a redacted configuration snapshot, explicit approval, post-change health checks and a tested rollback path. These are acceptance criteria, not claims of implemented functionality.

## Interpreting recovery outcomes

An accepted restart request is an intermediate outcome, not a recovered task. Operators should distinguish detection, restart acceptance and subsequent observed health. If the task remains failed, inspect the connector trace and dependency health before approving another attempt. Keep recovery disabled during configuration investigations until the failure cause is understood.

## Restart budget incident handover

Before restarting Guardian itself, disable automated recovery and record the affected connector/task IDs, recent restart requests and last observed task states. After startup, inspect Connect status again before enabling recovery: the previous in-memory restart budget is not restored. Keep a single recovery-enabled replica during the handover.

## Documentation

- [Architecture and limitations](docs/architecture.md)
- [Operations guide](docs/operations.md)
- [Configuration reference](docs/configuration.md)
- [Delivery roadmap](docs/roadmap.md)
- [Container release guide](docs/releasing.md)
- [Demo and screenshot capture guide](docs/demo-capture.md)

Never expose the Connect REST API publicly. Use TLS, authentication, network policies, secret references and restricted RBAC in production.

## License

MIT. See LICENSE.

## Recovery safety checklist

Before enabling automated recovery, inspect the failed task trace, verify the configured cooldown and restart limit, and confirm incident delivery. Leave recovery disabled when investigating persistent configuration or authentication failures.

**How to verify:** Treat a restart request as an attempt, not proof of recovery. Recheck the individual task state and, where available, confirm progress over the next observation interval. Record the failed trace before restart so an unchanged failure can be investigated without another restart loop.

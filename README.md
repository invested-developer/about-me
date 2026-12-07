# Private Project Contributions

A public, high-level overview of private software projects I have built or contributed to. The source code for these projects is private. This page describes what the systems do and what I worked on. It contains no source code, credentials, customer data or internal documents.

## Highlights

- **Internal Developer Platform.** Architected an IDP for DevOps teams with a GitOps-driven continuous delivery pipeline. Deployment failures dropped by 85%.
- **Hybrid Kafka platform.** Moved internal traffic off Confluent Cloud onto a self-hosted cluster while keeping external traffic in sync on a cloud cluster. This gave the team more control, cut costs and reduced reliance on a fully managed service.
- **Azure migration.** Led the migration of 30+ microservices to Azure with zero downtime, using Terraform for infrastructure as code. Resource optimisation cut costs by 40%.
- **Real-time IoT tracking.** Built a system that processes 10M+ geolocation events a day with sub-second latency and feeds an analytics dashboard.
- **Developer tooling.** Created workspace templates and automation tools that cut project setup time by 65%.

---

## Featured: IPST.Make DevOps Internal Developer Platform

**Stack:** Java, Quarkus, Angular, Kafka, Kubernetes, Prometheus, Azure Key Vault, PostgreSQL/Flyway, OpenAPI, Testcontainers, k3s

The IDP is a single dashboard for about 35 microservices across 9 environment stages. It replaces manual YAML edits, ad-hoc scripts and untracked releases.

### What I built

**IDP backend and UI (`devops-service`, `devops-ui`)**
- Quarkus/Java backend and Angular UI.
- GitOps-driven promotions, epics and hotfixes.
- A unified audit log across all platform actions.
- Kafka topic management.
- Service onboarding from Jira and GitHub.
- Kept the OpenAPI spec, the generated UI client and the contract tests in sync.

**Per-cluster agent (`devops-agent`)**
- A small Java agent that runs in each cluster and connects outbound over WebSocket.
- Runs only allow-listed Kubernetes, Prometheus, Kafka and Key Vault actions, so the central service holds no cluster credentials.
- Security: token authentication, proof-of-token handshakes and signed pod-to-pod forwarding.
- Supports running multiple replicas.

**Kafka topic replicator (`topic-replicator`)**
- A Java worker that copies Kafka topics byte for byte between clusters, with at-least-once delivery.
- Runs as one Kubernetes deployment per flow, with offset tracking, reset jobs, and health and metrics endpoints.
- The IDP starts, stops and monitors each flow.

**Kafka Topic Browser**
- A read-only message viewer with filters, live follow, and Avro, Protobuf and JSON Schema decoding.
- Served by the agent, with per-session limits and audit logging.

**Quality and delivery**
- Integration tests with Testcontainers, k3s and a stubbed GitHub API.
- A full local end-to-end check across Kafka, Kubernetes, the agent, the replicator and the service.
- Flyway database migrations, release notes, CVE review and architecture docs.

### Architecture at a glance

```
            ┌──────────────┐        ┌──────────────────┐
  Users ───▶│  devops-ui   │──REST─▶│  devops-service  │──▶ GitHub / Jira
            │  (Angular)   │        │  (Quarkus/Java)  │──▶ Audit log (DB)
            └──────────────┘        └────────┬─────────┘
                                             │ WebSocket (agent dials out)
                    ┌────────────────────────┼────────────────────────┐
                    ▼                        ▼                        ▼
            ┌──────────────┐         ┌──────────────┐         ┌──────────────┐
            │ devops-agent │         │ devops-agent │   ...   │ devops-agent │
            │  cluster A   │         │  cluster B   │         │  cluster N   │
            └──────┬───────┘         └──────────────┘         └──────────────┘
                   │ allow-listed actions only
                   ▼
     Kubernetes · Prometheus · Kafka · Key Vault · topic-replicator flows
```

---

## Other private projects

| Project | Organisation | Type |
|---|---|---|
| Fusion API | SF Tech Development | API / backend service |
| Ravcom | SF Tech Development | Application |
| Galaxy Service | Invested Developer | Backend service |
| Nova 1Map Budget App | Invested Developer | Budgeting application |
| Nova 1Map Budget | Invested Developer | Budgeting (supporting project) |
| The Ninth Room | Invested Developer | Application |
| Fusedynamics Site | Invested Developer | Website |

These repositories are private. I can walk through them in more detail on request, within the limits of my agreements with each organisation.

## Experience areas

- **Platform engineering:** internal developer platforms, GitOps, CI/CD, release management
- **Event streaming:** Kafka (self-hosted and Confluent Cloud), cross-cluster replication, schema formats (Avro, Protobuf, JSON Schema)
- **Cloud and infrastructure:** Azure, Kubernetes, Terraform, Prometheus
- **Backend:** Java, Quarkus, REST/OpenAPI, WebSocket, PostgreSQL, Flyway
- **Frontend:** Angular, web applications and sites
- **Quality and security:** Testcontainers, contract testing, end-to-end testing, CVE review, least-privilege design

## Privacy

All projects listed here remain private. This overview does not include proprietary source code, internal specifications, secrets, customer data or private infrastructure details.

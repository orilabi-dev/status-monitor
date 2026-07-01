# Status Monitor

A self-hosted status page and uptime monitor — periodically checks a list of endpoints, stores results over time, and displays a public status page with alerting when something goes down.

Built incrementally as a learning project across a Linux → DevOps → Kubernetes roadmap (LFCS → CKA), evolving from a bare-metal Linux service into a fully containerized, Kubernetes-native, observable application.

## Features (target end-state)

- Periodic HTTP checks against a configurable list of endpoints (status code + response time)
- Historical results stored in PostgreSQL
- Public-facing status page
- Metrics exposed to Prometheus, visualized in Grafana
- Alerting via Alertmanager (Slack/email) when an endpoint is down

## Architecture

```
                        ┌─────────────┐
                        │   Ingress   │
                        └──────┬──────┘
                               │
                    ┌──────────┴──────────┐
                    │                     │
              ┌─────▼─────┐        ┌──────▼──────┐
              │  API/Web   │        │  Grafana    │
              │  (status   │        │  Dashboard  │
              │   page)    │        │             │
              └─────┬──────┘        └──────┬──────┘
                    │                      │
              ┌─────▼──────┐        ┌──────▼──────┐
              │  Postgres  │        │ Prometheus  │
              │ (results)  │◄───────┤  (metrics)  │
              └─────▲──────┘        └─────────────┘
                    │
              ┌─────┴──────┐
              │  CronJob/  │
              │  Worker    │
              │ (checker)  │
              └────────────┘
```

## Tech Stack

| Component | Choice |
|---|---|
| API/backend | Python (FastAPI) or Node (Express) |
| Database | PostgreSQL |
| Checker worker | Same language, separate process |
| Containerization | Docker |
| CI/CD | GitHub Actions |
| IaC | Terraform |
| Cloud | AWS |
| Orchestration | Kubernetes (k3s locally, EKS eventually) |
| Metrics | Prometheus |
| Dashboards | Grafana |
| Alerting | Alertmanager → Slack/email |

## Project Status

🚧 Work in progress — currently in **Phase 1 (Linux fundamentals)**. See commit history for progress.

## Roadmap

- [ ] Phase 1: Checker script running as a systemd service on a hardened Linux VM
- [ ] Phase 2: Containerized with Docker, CI/CD via GitHub Actions, infrastructure provisioned with Terraform
- [ ] Phase 3: Deployed to Kubernetes with Prometheus/Grafana monitoring and alerting

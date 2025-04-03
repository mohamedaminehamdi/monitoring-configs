# rpotential FuzeBox Monitoring Setup

Documentation for the monitoring of the rpotential FuzeBox EC2 instance and its 3 hosted applications.

---

## Overview

| Component | Details |
|-----------|---------|
| **EC2 Instance** | `platform-rpotential-fuzebox` — `203.0.113.11` |
| **Monitoring Server** | `monitoring-host` — `100.64.0.10` |
| **Connection** | AutoSSH tunnel (monitoring-host → EC2 port 9100 via port 9201) |
| **Stack** | Prometheus + Blackbox Exporter + Grafana |

---

## Monitored URLs (Blackbox HTTP Probes)

| URL | Service | Port on EC2 |
|-----|---------|-------------|
| `https://rpotential.google.fuzebox.example.com` | Google FuzeBox Frontend | 8080 |
| `https://rpotential.adecco.fuzebox.example.com` | Adecco FuzeBox Frontend | 8081 |
| `https://uop-pipeline-launchpad.rpotential.fuzebox.example.com` | UoP Pipeline (Streamlit) | 8501 |

---

## EC2 Containers

Running on `platform-rpotential-fuzebox` (203.0.113.11):

| Container | Image (ECR) | Port |
|-----------|-------------|------|
| `rpotential-google-fuzebox-frontend` | `123456789012.dkr.ecr.us-west-2.amazonaws.com/rpotential-google-fuzebox-frontend` | 8080 |
| `rpotential-adecco-fuzebox-frontend` | `123456789012.dkr.ecr.us-west-2.amazonaws.com/rpotential-adecco-fuzebox-frontend` | 8081 |
| `uop-platform` | — | 8501 |
| `uop-postgres` | PostgreSQL | 5432 |


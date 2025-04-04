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

---

## Prometheus Configuration

### Blackbox HTTP Probes

Added to `/etc/prometheus/prometheus.yml` on monitoring-host:

```yaml
  - job_name: "blackbox-rpotential"
    metrics_path: /probe
    params:
      module: [http_2xx]
    static_configs:
      - targets:
          - https://rpotential.google.fuzebox.example.com
          - https://rpotential.adecco.fuzebox.example.com
          - https://uop-pipeline-launchpad.rpotential.fuzebox.example.com
    relabel_configs:
      - source_labels: [__address__]
        target_label: __param_target
      - source_labels: [__param_target]
        target_label: instance
      - target_label: __address__
        replacement: localhost:9115
```

### EC2 System Metrics (Node Exporter via SSH Tunnel)

```yaml
  - job_name: "rpotential-fuzebox-server"
    static_configs:
      - targets: ["localhost:9201"]
        labels:
          app: "rpotential-fuzebox"
```

---

## AutoSSH Tunnel

### Service file

Location on monitoring-host: `/etc/systemd/system/autossh-rpotential.service`

```ini
[Unit]
Description=AutoSSH tunnel to rpotential-fuzebox EC2
After=network-online.target
Wants=network-online.target

[Service]
User=monitoring-host
ExecStart=/usr/bin/autossh -M 0 -N \
  -o "ServerAliveInterval=30" \
  -o "ServerAliveCountMax=3" \
  -o "StrictHostKeyChecking=no" \
  -i /home/monitoring-host/.ssh/webserver-access.pem \
  -L 9201:localhost:9100 \
  ubuntu@203.0.113.11
Restart=always
RestartSec=10

[Install]
WantedBy=multi-user.target
```

### Port mapping

| Local (monitoring-host) | Remote (EC2) | Purpose |
|-----------------|-------------|---------|
| 9201 | 9100 | Node Exporter (system metrics) |

### SSH Key

- Key: `/home/monitoring-host/.ssh/webserver-access.pem`
- Copied from Mac `~/.ssh/keys/webserver-access.pem`
- Same key used by GitHub Actions for deployment

### Commands

```bash
# Check tunnel status
sudo systemctl status autossh-rpotential

# Restart tunnel
sudo systemctl restart autossh-rpotential

# Verify metrics flow
curl -s http://localhost:9201/metrics | head -3
```

---


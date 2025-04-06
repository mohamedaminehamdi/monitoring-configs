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

## Node Exporter on EC2

Installed on `platform-rpotential-fuzebox` (203.0.113.11):

- **Version**: 1.8.1
- **Binary**: `/usr/local/bin/node_exporter`
- **Service**: `/etc/systemd/system/node_exporter.service`
- **Port**: 9100 (localhost only, accessed via SSH tunnel)

```bash
# Check status on EC2
ssh platform-rpotential-fuzebox
sudo systemctl status node_exporter
curl -s http://localhost:9100/metrics | head -3
```

---

## Grafana Dashboards

### r.Potential FuzeBox — Health Monitor

- **File**: `rpotential-health-dashboard.json`
- **UID**: `rpotential-health`
- **Datasource variable**: `DS_PROMETHEUS`

**Panels:**
1. **Uptime Status** — UP/DOWN stat for each URL (green/red)
2. **HTTP Response Duration** — line chart with mean/max per URL
3. **Probe Success History** — step graph showing uptime over time
4. **SSL Certificate Expiry** — days remaining per URL (color-coded thresholds)
5. **DNS Lookup Duration** — DNS resolution time per URL
6. **TLS Handshake Duration** — TLS version info per URL
7. **HTTP Status Codes** — current response code per URL

### Node Exporter Full (EC2 System Metrics)

- **Template ID**: 1860 (imported from Grafana)
- Shows: CPU, memory, disk, network, filesystem for the EC2 instance

---

## Alert Rules

### File

`rpotential-health-alerts.json` — provisioned at `/etc/grafana/provisioning/alerting/` on monitoring-host.

**Datasource UID**: `cez4lcogjz9xcd` (Prometheus on monitoring-host)

### Rules

| Alert | Query | Condition | Pending | Severity | Service Label |
|-------|-------|-----------|---------|----------|---------------|
| rpotential Google FuzeBox DOWN | `probe_success{instance="https://rpotential.google.fuzebox.example.com"}` | < 1 | 2m | critical | `rpotential-google` |
| rpotential Adecco FuzeBox DOWN | `probe_success{instance="https://rpotential.adecco.fuzebox.example.com"}` | < 1 | 2m | critical | `rpotential-adecco` |
| UoP Pipeline Launchpad DOWN | `probe_success{instance="https://uop-pipeline-launchpad..."}` | < 1 | 2m | critical | `rpotential-uop` |
| SSL Certificate Expiring Soon | `(probe_ssl_earliest_cert_expiry - time()) / 86400` | < 14 days | 0s | warning | `rpotential` |

### Notification Routing

- **Contact point**: `Slack - rpotention`
- **Policy matcher**: `service =~ rpotential.*`
- **Channel**: #rpotential (Slack)

---

## Verification Commands

Run from monitoring-host:

```bash
# All services running?
sudo systemctl status autossh-rpotential prometheus grafana-server blackbox_exporter

# Blackbox probes healthy?
curl -s "http://localhost:9115/probe?target=https://rpotential.google.fuzebox.example.com&module=http_2xx" | grep probe_success
curl -s "http://localhost:9115/probe?target=https://rpotential.adecco.fuzebox.example.com&module=http_2xx" | grep probe_success
curl -s "http://localhost:9115/probe?target=https://uop-pipeline-launchpad.rpotential.fuzebox.example.com&module=http_2xx" | grep probe_success

# Node Exporter tunnel working?
curl -s http://localhost:9201/metrics | head -3

# Prometheus targets healthy?
curl -s http://localhost:9090/api/v1/targets | jq '.data.activeTargets[] | select(.labels.job | test("rpotential")) | {job: .labels.job, instance: .labels.instance, health: .health}'
```

---

## Troubleshooting

### Tunnel down
```bash
sudo journalctl -u autossh-rpotential -f
# Check if SSH key is still valid
ssh -i /home/monitoring-host/.ssh/webserver-access.pem ubuntu@203.0.113.11 "echo ok"
```

### Probe failing
```bash
# Test manually
curl -v https://rpotential.google.fuzebox.example.com
# Check nginx on EC2
ssh platform-rpotential-fuzebox "sudo nginx -t && sudo systemctl status nginx"
```

### Alerts firing incorrectly
```bash
# Check datasource UID matches
curl -s -u admin:PASSWORD http://localhost:3000/api/datasources | jq '.[] | select(.type=="prometheus") | .uid'
# Should return: cez4lcogjz9xcd
```

---

## Setup Date

2026-03-15

## Files in this directory

| File | Purpose |
|------|---------|
| `rpotential-health-dashboard.json` | Grafana health monitor dashboard |
| `rpotential-health-alerts.json` | Grafana provisioned alert rules |
| `rpotential-monitoring-setup.md` | This documentation |
| `autossh-beatai.service` | SSH tunnel for beat-ai (existing) |
| `beat-ai-api-dashboard.json` | Beat AI dashboard (existing) |
| `beat-ai-api-alerts.json` | Beat AI alerts (existing) |
| `grafana-setup-guide.md` | General setup guide (existing) |
| `setup-logs.md` | Loki/Promtail setup for beat-ai (existing) |

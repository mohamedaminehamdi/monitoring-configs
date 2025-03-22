# Monitoring Configs

Centralized monitoring configurations for all projects running on the **monitoring-host** server (Grafana + Prometheus + Loki + Blackbox Exporter).

## Architecture

```
monitoring-host (100.64.0.10)
├── Grafana        :3000   — Dashboards & Alerts
├── Prometheus     :9090   — Metrics collection
├── Loki           :3100   — Log aggregation
├── Blackbox       :9115   — HTTP/SSL health probes
└── Node Exporter  :9100   — Monitoring-host system metrics

Targets:
├── beat-ai        (203.0.113.10)  — via autossh tunnel (ports 9101-9103)
└── rpotential     (203.0.113.11)  — via autossh tunnel (port 9201)
```

## Structure

```
.
├── grafana-setup-guide.md              # General setup guide (shared)
├── loki/
│   ├── loki-config.yaml                # Loki server config
│   └── loki.service                    # Loki systemd unit
├── promtail/
│   ├── promtail-config.yaml            # Promtail config template
│   └── promtail.service                # Promtail systemd unit
├── beat-ai/
│   ├── autossh-beatai.service          # SSH tunnel to beat-ai EC2
│   ├── beat-ai-api-alerts.json         # Grafana alert rules
│   ├── beat-ai-api-dashboard.json      # Grafana dashboard
│   └── setup-logs.md                   # Loki/Promtail setup for beat-ai
└── rpotential/
    ├── autossh-rpotential.service      # SSH tunnel to rpotential EC2
    ├── rpotential-health-alerts.json   # URL health + SSL alert rules
    ├── rpotential-server-alerts.json   # EC2 server alert rules (CPU/mem/disk)
    ├── rpotential-health-dashboard.json# Health monitor dashboard
    └── rpotential-monitoring-setup.md  # Full setup documentation
```

## Projects

### beat-ai

Monitoring for the Beat AI API backend on AWS EC2.

- **EC2**: `vipplay-beat-ai` — `203.0.113.10`
- **Metrics**: HTTP requests, response times, error rates, cron jobs, Node.js runtime
- **Logs**: Application logs via Loki/Promtail
- **Alerts**: Cron job failures, high 5xx error rate

### rpotential

Monitoring for the rpotential FuzeBox platforms on AWS EC2.

- **EC2**: `platform-rpotential-fuzebox` — `203.0.113.11`
- **URLs monitored**:
  - `rpotential.google.fuzebox.example.com` (Google FuzeBox)
  - `rpotential.adecco.fuzebox.example.com` (Adecco FuzeBox)
  - `uop-pipeline-launchpad.rpotential.fuzebox.example.com` (UoP Pipeline)
- **Alerts**: URL downtime, SSL cert expiry, high CPU/memory/disk, server unreachable
- **Slack channel**: #rpotential (contact point: `Slack - rpotention`)

## Quick Reference

### Monitoring-host service commands

```bash
# Check all services
sudo systemctl status prometheus grafana-server loki blackbox_exporter

# Check tunnels
sudo systemctl status autossh-beatai autossh-rpotential

# Verify Prometheus targets
curl -s http://localhost:9090/api/v1/targets | jq '.data.activeTargets[] | {job: .labels.job, health: .health}'

# Restart after config change
promtool check config /etc/prometheus/prometheus.yml
sudo systemctl restart prometheus
```

### Config locations on monitoring-host

| Service | Config | Data |
|---------|--------|------|
| Grafana | `/etc/grafana/grafana.ini` | `/var/lib/grafana/` |
| Prometheus | `/etc/prometheus/prometheus.yml` | `/var/lib/prometheus/` |
| Loki | `/etc/loki/loki-config.yaml` | `/var/lib/loki/` |
| Blackbox | `/etc/blackbox_exporter/blackbox.yml` | — |
| Alerts | `/etc/grafana/provisioning/alerting/` | — |

### Adding a new project

1. Create a new folder under this repo (e.g., `my-project/`)
2. Install Node Exporter on the target server
3. Set up autossh tunnel from monitoring-host (use existing `.service` files as template)
4. Add scrape targets to `/etc/prometheus/prometheus.yml` on monitoring-host
5. Create dashboard + alert JSON files
6. Deploy alerts to `/etc/grafana/provisioning/alerting/` on monitoring-host
7. Document everything in `my-project/setup.md`

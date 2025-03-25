# Grafana Monitoring Setup Guide

Complete guide to set up Grafana + Prometheus + Loki monitoring for any project on the monitoring-host server.

---

## Table of Contents

1. [Prerequisites](#1-prerequisites)
2. [Install Grafana](#2-install-grafana)
3. [Install Prometheus](#3-install-prometheus)
4. [Install Node Exporter](#4-install-node-exporter-on-target-server)
5. [Install Blackbox Exporter](#5-install-blackbox-exporter)
6. [Install Loki](#6-install-loki)
7. [Install Promtail](#7-install-promtail-on-target-server)
8. [SSH Tunnels](#8-ssh-tunnels)
9. [Configure Prometheus](#9-configure-prometheus)
10. [Add Data Sources in Grafana](#10-add-data-sources-in-grafana)
11. [Create Dashboards](#11-create-dashboards)
12. [Create Alert Rules](#12-create-alert-rules)
13. [Configure Slack Notifications](#13-configure-slack-notifications)
14. [Expose Grafana with HTTPS](#14-expose-grafana-with-https)
15. [Maintenance](#15-maintenance)

---

## 1. Prerequisites

**Monitoring server (monitoring-host or similar):**
- Ubuntu 22.04+ (or any Linux)
- Ports available: 3000 (Grafana), 9090 (Prometheus), 3100 (Loki), 9115 (Blackbox)
- At least 2GB RAM, 20GB disk

**Target server (the app you're monitoring):**
- SSH access from monitoring server
- App exposes a `/metrics` endpoint (Prometheus format) OR logs to files

**Tools needed:**
- `curl`, `unzip`, `jq` on both servers
- `autossh` on monitoring server (for persistent tunnels)

---

## 2. Install Grafana

On the **monitoring server**:

```bash
# Add Grafana APT repository
sudo apt-get install -y apt-transport-https software-properties-common wget
sudo mkdir -p /etc/apt/keyrings/
wget -q -O - https://apt.grafana.com/gpg.key | gpg --dearmor | sudo tee /etc/apt/keyrings/grafana.gpg > /dev/null
echo "deb [signed-by=/etc/apt/keyrings/grafana.gpg] https://apt.grafana.com stable main" | sudo tee /etc/apt/sources.list.d/grafana.list

# Install
sudo apt-get update
sudo apt-get install -y grafana

# Start and enable
sudo systemctl daemon-reload
sudo systemctl enable --now grafana-server
sudo systemctl status grafana-server
```

Grafana runs on port **3000** by default. Access at `http://<server-ip>:3000`.

Default login: `admin` / `admin` (you'll be prompted to change it).

### Configuration

Edit `/etc/grafana/grafana.ini` for custom settings:

```ini
[server]
# If behind a reverse proxy
root_url = https://grafana.yourdomain.com
domain = grafana.yourdomain.com

[security]
admin_user = admin
# Set a strong password on first login

[auth.anonymous]
enabled = false
```

```bash
sudo systemctl restart grafana-server
```

---

## 3. Install Prometheus

On the **monitoring server**:

```bash
# Create user
sudo useradd --system --no-create-home --shell /bin/false prometheus

# Download
PROM_VERSION="2.51.1"
curl -O -L "https://github.com/prometheus/prometheus/releases/download/v${PROM_VERSION}/prometheus-${PROM_VERSION}.linux-amd64.tar.gz"
tar xvf prometheus-${PROM_VERSION}.linux-amd64.tar.gz
cd prometheus-${PROM_VERSION}.linux-amd64

# Install binaries
sudo mv prometheus promtool /usr/local/bin/
sudo mv consoles console_libraries /etc/prometheus/

# Create directories
sudo mkdir -p /etc/prometheus /var/lib/prometheus
sudo chown prometheus:prometheus /var/lib/prometheus

# Clean up
cd ..
rm -rf prometheus-${PROM_VERSION}.linux-amd64*
```

### Create config

```bash
sudo nano /etc/prometheus/prometheus.yml
```

```yaml
global:
  scrape_interval: 15s
  evaluation_interval: 15s

scrape_configs:
  - job_name: "prometheus"
    static_configs:
      - targets: ["localhost:9090"]
```

### Create systemd service

```bash
sudo nano /etc/systemd/system/prometheus.service
```

```ini
[Unit]
Description=Prometheus Monitoring
After=network-online.target
Wants=network-online.target

[Service]
User=prometheus
Group=prometheus
Type=simple
ExecStart=/usr/local/bin/prometheus \
  --config.file=/etc/prometheus/prometheus.yml \
  --storage.tsdb.path=/var/lib/prometheus/ \
  --storage.tsdb.retention.time=90d \
  --web.console.templates=/etc/prometheus/consoles \
  --web.console.libraries=/etc/prometheus/console_libraries
Restart=always
RestartSec=10

[Install]
WantedBy=multi-user.target
```

```bash
sudo chown -R prometheus:prometheus /etc/prometheus
sudo systemctl daemon-reload
sudo systemctl enable --now prometheus
sudo systemctl status prometheus
```

Verify: `curl -s http://localhost:9090/-/healthy` should return `Prometheus Server is Healthy.`

---

## 4. Install Node Exporter (on target server)

Node Exporter exposes system metrics (CPU, memory, disk, network).

On the **target server**:

```bash
# Download
NODE_EXP_VERSION="1.8.1"
curl -O -L "https://github.com/prometheus/node_exporter/releases/download/v${NODE_EXP_VERSION}/node_exporter-${NODE_EXP_VERSION}.linux-amd64.tar.gz"
tar xvf node_exporter-${NODE_EXP_VERSION}.linux-amd64.tar.gz
sudo mv node_exporter-${NODE_EXP_VERSION}.linux-amd64/node_exporter /usr/local/bin/
rm -rf node_exporter-${NODE_EXP_VERSION}.linux-amd64*
```

### Create systemd service

```bash
sudo nano /etc/systemd/system/node_exporter.service
```

```ini
[Unit]
Description=Node Exporter
After=network-online.target
Wants=network-online.target

[Service]
User=nobody
Type=simple
ExecStart=/usr/local/bin/node_exporter
Restart=always
RestartSec=10

[Install]
WantedBy=multi-user.target
```

```bash
sudo systemctl daemon-reload
sudo systemctl enable --now node_exporter
```

Verify: `curl -s http://localhost:9100/metrics | head -5`

Node Exporter listens on port **9100**.

---

## 5. Install Blackbox Exporter

Blackbox Exporter probes endpoints (HTTP, HTTPS, TCP) for uptime and SSL cert monitoring.

On the **monitoring server**:

```bash
# Download
BB_VERSION="0.25.0"
curl -O -L "https://github.com/prometheus/blackbox_exporter/releases/download/v${BB_VERSION}/blackbox_exporter-${BB_VERSION}.linux-amd64.tar.gz"
tar xvf blackbox_exporter-${BB_VERSION}.linux-amd64.tar.gz
sudo mv blackbox_exporter-${BB_VERSION}.linux-amd64/blackbox_exporter /usr/local/bin/
rm -rf blackbox_exporter-${BB_VERSION}.linux-amd64*
```

### Create config

```bash
sudo mkdir -p /etc/blackbox_exporter
sudo nano /etc/blackbox_exporter/blackbox.yml
```

```yaml
modules:
  http_2xx:
    prober: http
    timeout: 10s
    http:
      valid_http_versions: ["HTTP/1.1", "HTTP/2.0"]
      valid_status_codes: [200]
      follow_redirects: true
      preferred_ip_protocol: "ip4"
  tcp_connect:
    prober: tcp
    timeout: 5s
```

### Create systemd service

```bash
sudo nano /etc/systemd/system/blackbox_exporter.service
```

```ini
[Unit]
Description=Blackbox Exporter
After=network-online.target
Wants=network-online.target

[Service]
User=nobody
Type=simple
ExecStart=/usr/local/bin/blackbox_exporter \
  --config.file=/etc/blackbox_exporter/blackbox.yml
Restart=always
RestartSec=10

[Install]
WantedBy=multi-user.target
```

```bash
sudo systemctl daemon-reload
sudo systemctl enable --now blackbox_exporter
```

Verify: `curl -s "http://localhost:9115/probe?target=https://google.com&module=http_2xx" | grep probe_success`

---

## 6. Install Loki

Loki is the log aggregation system (like Prometheus but for logs).

On the **monitoring server**:

```bash
# Download
LOKI_VERSION="3.4.2"
curl -O -L "https://github.com/grafana/loki/releases/download/v${LOKI_VERSION}/loki-linux-amd64.zip"
unzip loki-linux-amd64.zip
sudo mv loki-linux-amd64 /usr/local/bin/loki
sudo chmod +x /usr/local/bin/loki
rm loki-linux-amd64.zip

# Create user and directories
sudo useradd --system --no-create-home --shell /bin/false loki
sudo mkdir -p /etc/loki /var/lib/loki
sudo chown loki:loki /var/lib/loki
```

### Create config

```bash
sudo nano /etc/loki/loki-config.yaml
```

```yaml
auth_enabled: false

server:
  http_listen_port: 3100

common:
  path_prefix: /var/lib/loki
  storage:
    filesystem:
      chunks_directory: /var/lib/loki/chunks
      rules_directory: /var/lib/loki/rules
  replication_factor: 1
  ring:
    kvstore:
      store: inmemory

schema_config:
  configs:
    - from: "2024-01-01"
      store: tsdb
      object_store: filesystem
      schema: v13
      index:
        prefix: index_
        period: 24h

limits_config:
  retention_period: 30d
  allow_structured_metadata: true

compactor:
  working_directory: /var/lib/loki/compactor
  retention_enabled: true
  delete_request_store: filesystem
  compaction_interval: 10m
```

### Create systemd service

```bash
sudo nano /etc/systemd/system/loki.service
```

```ini
[Unit]
Description=Loki Log Aggregation System
After=network-online.target
Wants=network-online.target

[Service]
User=loki
Group=loki
Type=simple
ExecStart=/usr/local/bin/loki -config.file=/etc/loki/loki-config.yaml
Restart=always
RestartSec=10

[Install]
WantedBy=multi-user.target
```

```bash
sudo systemctl daemon-reload
sudo systemctl enable --now loki
```

Verify (wait 15s after start): `curl -s http://localhost:3100/ready` should return `ready`.

---

## 7. Install Promtail (on target server)

Promtail reads log files and pushes them to Loki.

On the **target server**:

```bash
# Download
LOKI_VERSION="3.4.2"
curl -O -L "https://github.com/grafana/loki/releases/download/v${LOKI_VERSION}/promtail-linux-amd64.zip"
unzip promtail-linux-amd64.zip
sudo mv promtail-linux-amd64 /usr/local/bin/promtail
sudo chmod +x /usr/local/bin/promtail
rm promtail-linux-amd64.zip

# Create directories
sudo mkdir -p /etc/promtail /var/lib/promtail
```

### Create config

```bash
sudo nano /etc/promtail/promtail-config.yaml
```

```yaml
server:
  http_listen_port: 9080
  grpc_listen_port: 0

positions:
  filename: /var/lib/promtail/positions.yaml

clients:
  # Push to Loki (adjust URL based on your network setup)
  # If using reverse SSH tunnel: http://localhost:3100/loki/api/v1/push
  # If Loki is directly reachable: http://<loki-ip>:3100/loki/api/v1/push
  - url: http://localhost:3100/loki/api/v1/push

scrape_configs:
  - job_name: my-app
    static_configs:
      - targets:
          - localhost
        labels:
          job: my-app
          __path__: /var/log/my-app/*.log

    # Optional: parse JSON logs
    pipeline_stages:
      - json:
          expressions:
            level: level
            message: message
            timestamp: timestamp
      - labels:
          level:
      - timestamp:
          source: timestamp
          format: "2006-01-02T15:04:05.000Z"
      - output:
          source: message
```

**Adapt the config:**
- Change `job` label to your app name
- Change `__path__` to where your log files are
- Adjust `pipeline_stages` based on your log format (JSON, plain text, etc.)

### Create systemd service

```bash
sudo nano /etc/systemd/system/promtail.service
```

```ini
[Unit]
Description=Promtail Log Shipper
After=network-online.target
Wants=network-online.target

[Service]
User=root
Type=simple
ExecStart=/usr/local/bin/promtail -config.file=/etc/promtail/promtail-config.yaml
Restart=always
RestartSec=10

[Install]
WantedBy=multi-user.target
```

```bash
sudo systemctl daemon-reload
sudo systemctl enable --now promtail
```

Verify: `curl -s http://localhost:9080/ready`

---

## 8. SSH Tunnels

If the target server is remote (e.g., AWS EC2), use SSH tunnels to securely expose its ports to the monitoring server.

On the **monitoring server**, install autossh:

```bash
sudo apt-get install -y autossh
```

### Create tunnel service

```bash
sudo nano /etc/systemd/system/autossh-myapp.service
```

```ini
[Unit]
Description=AutoSSH tunnel to My App Server
After=network-online.target
Wants=network-online.target

[Service]
User=<your-user>
ExecStart=/usr/bin/autossh -M 0 -N \
  -o "ServerAliveInterval=30" \
  -o "ServerAliveCountMax=3" \
  -i /home/<your-user>/.ssh/<key>.pem \
  -L <local-port>:localhost:<app-port> \
  -L <local-port>:localhost:9100 \
  -R 3100:localhost:3100 \
  <user>@<target-server-ip>
Restart=always
RestartSec=10

[Install]
WantedBy=multi-user.target
```

**Port mapping explained:**

| Flag | Direction | Purpose |
|------|-----------|---------|
| `-L 9101:localhost:3001` | Pull (monitoring ← target) | Access app metrics from monitoring server |
| `-L 9102:localhost:9100` | Pull (monitoring ← target) | Access Node Exporter from monitoring server |
| `-R 3100:localhost:3100` | Push (target → monitoring) | Allow Promtail on target to reach Loki |

```bash
sudo systemctl daemon-reload
sudo systemctl enable --now autossh-myapp
sudo systemctl status autossh-myapp
```

### Verify tunnels

```bash
# Test app metrics (from monitoring server)
curl -s http://localhost:9101/metrics | head -3

# Test node exporter (from monitoring server)
curl -s http://localhost:9102/metrics | head -3

# Test Loki reachability (from target server)
curl -s http://localhost:3100/ready
```

---

## 9. Configure Prometheus

Add scrape targets for your app.

Edit `/etc/prometheus/prometheus.yml` on the **monitoring server**:

```yaml
global:
  scrape_interval: 15s
  evaluation_interval: 15s

scrape_configs:
  # Prometheus self-monitoring
  - job_name: "prometheus"
    static_configs:
      - targets: ["localhost:9090"]

  # Node Exporter on monitoring server itself
  - job_name: "node_exporter"
    static_configs:
      - targets: ["localhost:9100"]

  # Your app's custom metrics (via tunnel)
  - job_name: "my-app"
    metrics_path: "/metrics"
    static_configs:
      - targets: ["localhost:9101"]
        labels:
          app: "my-app"

  # Target server system metrics (via tunnel)
  - job_name: "my-app-server"
    static_configs:
      - targets: ["localhost:9102"]
        labels:
          app: "my-app-server"

  # Blackbox HTTP probes (uptime + SSL)
  - job_name: "blackbox-http"
    metrics_path: /probe
    params:
      module: [http_2xx]
    static_configs:
      - targets:
          - https://myapp.com
          - https://api.myapp.com/health
    relabel_configs:
      - source_labels: [__address__]
        target_label: __param_target
      - source_labels: [__param_target]
        target_label: instance
      - target_label: __address__
        replacement: localhost:9115
```

```bash
# Validate config
promtool check config /etc/prometheus/prometheus.yml

# Restart
sudo systemctl restart prometheus
```

### Verify targets

```bash
curl -s http://localhost:9090/api/v1/targets | jq '.data.activeTargets[] | {job: .labels.job, health: .health}'
```

All targets should show `"health": "up"`.

---

## 10. Add Data Sources in Grafana

In Grafana UI (`https://grafana.yourdomain.com`):

### Prometheus
1. **Connections > Data sources > Add data source**
2. Select **Prometheus**
3. URL: `http://localhost:9090`
4. Click **Save & test** — should say "Successfully queried the Prometheus API"

### Loki
1. **Connections > Data sources > Add data source**
2. Select **Loki**
3. URL: `http://localhost:3100`
4. Click **Save & test** — should say "Data source successfully connected"

---

## 11. Create Dashboards

### Option A: Import a pre-built template

For system metrics (Node Exporter):
1. **Dashboards > New > Import**
2. Enter template ID: **1860** (Node Exporter Full)
3. Select your Prometheus data source
4. Click **Import**

### Option B: Import a custom JSON

1. Create a dashboard JSON file (see examples below)
2. **Dashboards > New > Import > Upload dashboard JSON file**
3. Select data source, click **Import**

### Option C: Build manually

1. **Dashboards > New > New Dashboard > Add visualization**
2. Select data source (Prometheus or Loki)
3. Write your query
4. Choose panel type (Time series, Stat, Gauge, Logs, etc.)
5. Configure panel options (title, units, thresholds, legend)
6. Click **Apply**

### Common panel types and queries

**Request Rate (Time series):**
```promql
rate(http_requests_total{job="my-app"}[5m])
```
Legend: `{{method}} {{route}} {{status_code}}`

**Response Time Percentiles (Time series):**
```promql
histogram_quantile(0.95, rate(http_request_duration_seconds_bucket{job="my-app"}[5m]))
histogram_quantile(0.50, rate(http_request_duration_seconds_bucket{job="my-app"}[5m]))
```

**Error Rate (Time series):**
```promql
sum(rate(http_requests_total{job="my-app", status_code=~"5.."}[5m]))
```

**Service Uptime (Stat):**
```promql
probe_success{job="blackbox-http"}
```
Value mappings: 1 = UP (green), 0 = DOWN (red)

**SSL Cert Expiry (Stat):**
```promql
(probe_ssl_earliest_cert_expiry{job="blackbox-http"} - time()) / 86400
```
Unit: days

**CPU Usage (Time series):**
```promql
rate(process_cpu_seconds_total{job="my-app"}[5m])
```

**Memory Usage (Time series):**
```promql
process_resident_memory_bytes{job="my-app"}
```
Unit: bytes (SI)

**Application Logs (Logs panel — Loki):**
```logql
{job="my-app"}
```
Filter errors: `{job="my-app", level="error"}`

---

## 12. Create Alert Rules

### In Grafana UI

1. **Alerting > Alert rules > New alert rule**
2. **Name** the alert
3. **Query A**: select data source, enter PromQL query
4. **Expression B (Reduce)**: reducer = Last, input = A
5. **Expression C (Threshold)**: set condition (e.g., "is above 0.5")
6. **Folder**: create or select an alert folder
7. **Evaluation group**: create or select (e.g., "my-app-checks", interval: 1m)
8. **Pending period**: how long condition must be true before firing
9. **Labels**: add `severity` (critical/warning) and `service`
10. **Annotations**: add `summary` and `description`
11. Click **Save rule and exit**

### Essential alerts for any project

| Alert | Query | Condition | Pending | Severity |
|-------|-------|-----------|---------|----------|
| Service Down | `probe_success{job="blackbox-http"}` | < 1 | 2m | critical |
| High Error Rate | `sum(rate(http_requests_total{job="my-app", status_code=~"5.."}[5m]))` | > 0.5 | 2m | critical |
| High CPU | `100 - (avg(rate(node_cpu_seconds_total{mode="idle"}[5m])) * 100)` | > 85 | 5m | warning |
| High Memory | `(1 - node_memory_MemAvailable_bytes / node_memory_MemTotal_bytes) * 100` | > 85 | 5m | warning |
| Disk Full | `(1 - node_filesystem_avail_bytes{mountpoint="/"} / node_filesystem_size_bytes{mountpoint="/"}) * 100` | > 80 | 10m | critical |
| SSL Cert Expiring | `(probe_ssl_earliest_cert_expiry{job="blackbox-http"} - time()) / 86400` | < 14 | 0s | warning |

### Via provisioning (JSON file)

Place alert JSON files in `/etc/grafana/provisioning/alerting/` and restart Grafana.

```bash
sudo systemctl restart grafana-server
```

---

## 13. Configure Slack Notifications

### Create a Slack webhook

1. Go to [api.slack.com/apps](https://api.slack.com/apps)
2. Create a new app > From scratch
3. Enable **Incoming Webhooks**
4. Add a webhook to a channel (e.g., `#alerts`)
5. Copy the webhook URL

### Add contact point in Grafana

1. **Alerting > Contact points > Add contact point**
2. Name: `Slack`
3. Integration: **Slack**
4. Webhook URL: paste your webhook URL
5. Optional: set channel, title template, message template
6. Click **Test** to verify, then **Save**

### Set as default notification policy

1. **Alerting > Notification policies**
2. Edit the default policy
3. Set contact point to `Slack`
4. Save

Now all alerts fire to Slack by default.

---

## 14. Expose Grafana with HTTPS

Use Caddy (simplest) or Nginx as a reverse proxy.

### Option A: Caddy (recommended — auto HTTPS)

```bash
sudo apt install -y caddy
```

Edit `/etc/caddy/Caddyfile`:

```
grafana.yourdomain.com {
    reverse_proxy localhost:3000
}
```

```bash
sudo systemctl restart caddy
```

Caddy automatically provisions and renews Let's Encrypt certificates.

### Option B: Nginx + Certbot

```bash
sudo apt install -y nginx certbot python3-certbot-nginx
```

```bash
sudo nano /etc/nginx/sites-available/grafana
```

```nginx
server {
    listen 80;
    server_name grafana.yourdomain.com;

    location / {
        proxy_pass http://localhost:3000;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;

        # WebSocket support (for live dashboard updates)
        proxy_http_version 1.1;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection "upgrade";
    }
}
```

```bash
sudo ln -s /etc/nginx/sites-available/grafana /etc/nginx/sites-enabled/
sudo nginx -t
sudo systemctl reload nginx
sudo certbot --nginx -d grafana.yourdomain.com
```

---

## 15. Maintenance

### Daily checks

```bash
# All services running?
sudo systemctl status prometheus grafana-server loki blackbox_exporter

# All Prometheus targets healthy?
curl -s http://localhost:9090/api/v1/targets | jq '.data.activeTargets[] | {job: .labels.job, health: .health}'

# Loki ready?
curl -s http://localhost:3100/ready

# Tunnel alive?
sudo systemctl status autossh-myapp
```

### Update components

```bash
# Check current versions
prometheus --version
loki --version
grafana-server --version

# Update Grafana
sudo apt-get update && sudo apt-get install -y grafana
sudo systemctl restart grafana-server

# Update Prometheus/Loki/Promtail — download new version and replace binary
# Then restart the service
```

### Backup Grafana

```bash
# Grafana stores dashboards and settings in SQLite by default
sudo cp /var/lib/grafana/grafana.db /backup/grafana-$(date +%Y%m%d).db

# Or export dashboards via API
curl -s -H "Authorization: Bearer <api-key>" \
  http://localhost:3000/api/dashboards/uid/<dashboard-uid> | jq . > dashboard-backup.json
```

### Disk usage

```bash
# Prometheus data
du -sh /var/lib/prometheus/

# Loki data
du -sh /var/lib/loki/

# Adjust retention if needed:
# Prometheus: --storage.tsdb.retention.time=90d (in service file)
# Loki: retention_period: 30d (in loki-config.yaml)
```

### Restart after config changes

```bash
# After editing prometheus.yml
promtool check config /etc/prometheus/prometheus.yml
sudo systemctl restart prometheus

# After editing loki-config.yaml
sudo systemctl restart loki

# After editing promtail-config.yaml (on target server)
sudo systemctl restart promtail

# After adding provisioning files
sudo systemctl restart grafana-server
```

---

## Quick Reference

### Default ports

| Service | Port |
|---------|------|
| Grafana | 3000 |
| Prometheus | 9090 |
| Loki | 3100 |
| Node Exporter | 9100 |
| Blackbox Exporter | 9115 |
| Promtail | 9080 |

### Config file locations

| Service | Config | Data |
|---------|--------|------|
| Grafana | `/etc/grafana/grafana.ini` | `/var/lib/grafana/` |
| Prometheus | `/etc/prometheus/prometheus.yml` | `/var/lib/prometheus/` |
| Loki | `/etc/loki/loki-config.yaml` | `/var/lib/loki/` |
| Blackbox | `/etc/blackbox_exporter/blackbox.yml` | — |
| Promtail | `/etc/promtail/promtail-config.yaml` | `/var/lib/promtail/` |
| Node Exporter | — (no config needed) | — |

### Service commands

```bash
sudo systemctl start <service>
sudo systemctl stop <service>
sudo systemctl restart <service>
sudo systemctl status <service>
sudo systemctl enable <service>    # start on boot
sudo journalctl -u <service> -f   # tail logs
```

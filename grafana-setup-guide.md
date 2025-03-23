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


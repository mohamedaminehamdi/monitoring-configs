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


# Loki + Promtail Setup for Beat AI Logs

## Architecture

```
EC2 (Beat AI)                          Monitoring-host (Grafana)
┌─────────────────┐                    ┌─────────────────┐
│ beat-ai-backend │                    │                 │
│ (Docker)        │                    │  Grafana        │
│   └─ /app/logs/ │──volume──┐         │    ↕            │
│                 │          │         │  Loki (:3100)   │
│ Promtail        │──push──→ │ ←─SSH─→ │                 │
│   reads logs    │  :3100   │  tunnel │  Prometheus     │
└─────────────────┘          │         └─────────────────┘
                   /var/log/beat-ai/
```

Promtail on EC2 reads log files and pushes to Loki on monitoring-host via a reverse SSH tunnel.

---

## Step 1: Update SSH Tunnel (monitoring-host)

Add the reverse tunnel port (`-R 3100`) so EC2 can reach Loki on monitoring-host.

```bash
ssh ops@100.64.0.10
```

Edit the autossh service:

```bash
sudo nano /etc/systemd/system/autossh-beatai.service
```

Update `ExecStart` to add the `-R` line:

```ini
ExecStart=/usr/bin/autossh -M 0 -N -o "ServerAliveInterval=30" -o "ServerAliveCountMax=3" \
  -i /root/.ssh/ec2-access.pem \
  -L 9101:localhost:3001 \
  -L 9102:localhost:9100 \
  -R 3100:localhost:3100 \
  ubuntu@ec2-203-0-113-10.us-west-2.compute.amazonaws.com
```

```bash
sudo systemctl daemon-reload
sudo systemctl restart autossh-beatai
```

---

## Step 2: Install Loki (monitoring-host)

```bash
ssh ops@100.64.0.10
```

```bash
# Download Loki
curl -O -L "https://github.com/grafana/loki/releases/download/v3.4.2/loki-linux-amd64.zip"
unzip loki-linux-amd64.zip
sudo mv loki-linux-amd64 /usr/local/bin/loki
sudo chmod +x /usr/local/bin/loki
rm loki-linux-amd64.zip


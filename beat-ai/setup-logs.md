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

# Create loki user and directories
sudo useradd --system --no-create-home --shell /bin/false loki
sudo mkdir -p /etc/loki /var/lib/loki
sudo chown loki:loki /var/lib/loki

# Copy config
sudo cp ~/loki-config.yaml /etc/loki/loki-config.yaml

# Copy and enable service
sudo cp ~/loki.service /etc/systemd/system/loki.service
sudo systemctl daemon-reload
sudo systemctl enable --now loki

# Verify
sudo systemctl status loki
curl -s http://localhost:3100/ready
```

---

## Step 3: Add Loki Data Source in Grafana

1. Go to **Connections > Data sources > Add data source**
2. Select **Loki**
3. URL: `http://localhost:3100`
4. Click **Save & test**

---

## Step 4: Update Docker Deployment (EC2)

The deploy workflow needs a volume mount so log files persist outside the container.

In the `docker run` command, add `-v /var/log/beat-ai:/app/logs`:

```bash
docker run -d \
  --restart unless-stopped \
  --env-file /home/ubuntu/backend.env \
  -p $HOST_PORT:$CONTAINER_PORT \
  -v /var/log/beat-ai:/app/logs \
  --name $CONTAINER_NAME \
  $IMAGE_URI
```

Create the log directory on EC2 first:

```bash
ssh -i ~/.ssh/ec2-access.pem ubuntu@ec2-203-0-113-10.us-west-2.compute.amazonaws.com

sudo mkdir -p /var/log/beat-ai
sudo chown 1000:1000 /var/log/beat-ai   # matches appuser UID in Docker
```

---

## Step 5: Install Promtail (EC2)

```bash
ssh -i ~/.ssh/ec2-access.pem ubuntu@ec2-203-0-113-10.us-west-2.compute.amazonaws.com
```

```bash
# Download Promtail
curl -O -L "https://github.com/grafana/loki/releases/download/v3.4.2/promtail-linux-amd64.zip"
unzip promtail-linux-amd64.zip
sudo mv promtail-linux-amd64 /usr/local/bin/promtail
sudo chmod +x /usr/local/bin/promtail
rm promtail-linux-amd64.zip

# Create directories
sudo mkdir -p /etc/promtail /var/lib/promtail

# Copy config
sudo cp ~/promtail-config.yaml /etc/promtail/promtail-config.yaml

# Copy and enable service
sudo cp ~/promtail.service /etc/systemd/system/promtail.service
sudo systemctl daemon-reload
sudo systemctl enable --now promtail

# Verify
sudo systemctl status promtail
curl -s http://localhost:9080/ready
```

---

## Step 6: Verify End-to-End

```bash
# On monitoring-host — check Loki has received logs
curl -s "http://localhost:3100/loki/api/v1/labels" | jq .

# Should show labels like: job, level, context
```

In Grafana: **Explore > Select Loki data source > Run query:**

```logql
{job="beat-ai-api"}
```

---

## Step 7: Add Logs Panel to Dashboard

After verifying logs flow, add a Logs panel to the Beat AI API dashboard:

- Panel type: **Logs**
- Data source: **Loki**
- Query: `{job="beat-ai-api"}`
- Filter by level: `{job="beat-ai-api", level="error"}`

---

## File Locations Summary

| File              | Server  | Path                                         |
| ----------------- | ------- | -------------------------------------------- |
| Loki config       | monitoring-host | `/etc/loki/loki-config.yaml`                 |
| Loki service      | monitoring-host | `/etc/systemd/system/loki.service`           |
| Promtail config   | EC2     | `/etc/promtail/promtail-config.yaml`         |
| Promtail service  | EC2     | `/etc/systemd/system/promtail.service`       |
| App logs (volume) | EC2     | `/var/log/beat-ai/`                          |
| Autossh tunnel    | monitoring-host | `/etc/systemd/system/autossh-beatai.service` |

## Troubleshooting

```bash
# Check Promtail targets (on EC2)
curl -s http://localhost:9080/targets

# Check Loki is receiving data (on monitoring-host)
curl -s "http://localhost:3100/loki/api/v1/query?query={job=%22beat-ai-api%22}&limit=5" | jq .

# Check tunnel is working (on EC2)
curl -s http://localhost:3100/ready

# Promtail logs
sudo journalctl -u promtail -f

# Loki logs
sudo journalctl -u loki -f
```

# Grafana practical lab | Amazon Linux 2023

**Beginner → Advanced · 20 exercises · Linux CLI · AWS EC2**

Build a dashboard that answers three questions: Is the server busy? Is the monitoring system receiving data? Did the server recover after an incident?

> Use a disposable EC2 instance, not a production host. Run server commands in Bash as `ec2-user` with sudo unless marked **local**. Complete the labs in order. This guide uses Docker for Grafana and Prometheus, and a native systemd service for Node Exporter so it measures the host rather than a container.

## Roadmap

| Stage | Labs | Deliverable |
|---|---|---|
| Foundations | 01–05 | Secure Linux monitoring endpoint |
| Collection | 06–09 | Working Prometheus and Grafana connection |
| Visualization | 10–12 | Reusable dashboard and PromQL queries |
| Incident response | 13–16 | Alert, controlled failure and recovery |
| Operations | 17–20 | Custom metric, backup, troubleshooting and cleanup |

## 01 · Understand the architecture

Grafana visualizes data and evaluates alert rules. Prometheus periodically reads (scrapes) metrics and stores timestamped samples. Node Exporter exposes Linux counters and gauges. Unlike a hosted monitoring service, this stack runs on your own VM.

```mermaid
flowchart LR
  B[Student browser] -->|SSH tunnel| G[Grafana 3000]
  subgraph EC2[Amazon Linux 2023]
    G -->|PromQL| P[Prometheus 9090]
    P -->|Scrape every 15 seconds| N[Node Exporter 9100]
    N --> L[Linux CPU RAM disk and network]
    P --> D[(Time series storage)]
    G --> S[(Dashboards and alerts)]
  end
```

**Read the arrows as requests.** Metric values travel back in the responses. No Datadog account, Grafana Cloud account or public dashboard port is required.

## 02 · Launch a dedicated EC2 instance

1. Open AWS Console → EC2 → Instances → Launch instances. Select Mumbai (`ap-south-1`) if appropriate.
2. Name it `grafana-lab`. Choose Amazon Linux 2023, **x86_64**, `t3.small` (2 GiB RAM), 16 GiB gp3. These are lab recommendations, not free-tier guarantees.
3. Create an RSA key pair named `grafana-lab` and download the PEM securely.
4. Select a public subnet with an internet gateway and a public IPv4 address. Allow inbound TCP **22 from My IP only**. Keep outbound access for packages, DNS and image pulls.
5. Launch and wait for status checks. Copy the public IPv4 address.

| Port | Listener | Public inbound rule? |
|---|---|---|
| 22 | SSH | Your IP only |
| 3000 | Grafana | No |
| 9090 | Prometheus | No |
| 9100 | Node Exporter | No |

AWS compute, public IPv4, storage and transfer may cost money. Stopping a VM does not delete its volumes.

## 03 · Connect and inspect the machine

**Local Linux terminal**, from the directory containing your key. Replace `PUBLIC_IP` before running.

```bash
chmod 400 grafana-lab.pem
ssh -i grafana-lab.pem -o ExitOnForwardFailure=yes -L 127.0.0.1:13000:127.0.0.1:3000 -L 127.0.0.1:19090:127.0.0.1:9090 ec2-user@PUBLIC_IP
```

Verify the SSH host fingerprint against a trusted source. Keep this session open. If disconnected, repeat the SSH command. The local ports intentionally differ from the server ports.

**EC2 terminal:**

```bash
cat /etc/os-release
uname -m
nproc
free -h
df -h /
sudo ss -lntp | grep -E ':(3000|9090|9100)\b' || true
```

Expect Amazon Linux 2023 and `x86_64`. No matching listeners should appear. If ports are occupied, use a clean instance rather than stopping unknown services.

## 04 · Install Docker and supporting tools

```bash
sudo dnf --disablerepo='mysql*' install -y docker tar gzip procps-ng python3
sudo systemctl enable --now docker
sudo systemctl is-active docker
sudo docker version
```

The repository flag ignores unrelated external MySQL repositories for this command only. No Docker group membership is necessary.

```bash
sudo mkdir -p /opt/grafana-lab
sudo chown ec2-user:ec2-user /opt/grafana-lab
cd /opt/grafana-lab
sudo docker volume create grafana-lab-data
sudo docker volume create prometheus-lab-data
```

**Checkpoint:** Docker reports `active` and shows a server version. Named volumes keep data when containers are recreated.

## 05 · Install Node Exporter on the host

Use the official GitHub release API to select a stable Linux AMD64 build and verify its published checksum. The script exits on download or verification failure. Do not proceed after an error.

```bash
cd /opt/grafana-lab
cat > install-exporter.sh <<'SCRIPT'
#!/usr/bin/env bash
set -euo pipefail
[[ $(uname -m) == x86_64 ]]
curl -fsSL https://api.github.com/repos/prometheus/node_exporter/releases/latest -o release.json
tag=$(python3 -c 'import json; print(json.load(open("release.json"))["tag_name"])')
base="node_exporter-${tag#v}.linux-amd64"
url="https://github.com/prometheus/node_exporter/releases/download/$tag"
curl -fsSL "$url/$base.tar.gz" -o "$base.tar.gz"
curl -fsSL "$url/sha256sums.txt" -o sha256sums.txt
awk -v f="$base.tar.gz" '$2==f {print}' sha256sums.txt | sha256sum -c -
tar -xzf "$base.tar.gz" "$base/node_exporter"
sudo install -m 0755 "$base/node_exporter" /usr/local/bin/node_exporter
/usr/local/bin/node_exporter --version
SCRIPT
bash install-exporter.sh
```

Create a service user without interactive login and a directory for custom metrics:

```bash
id node_exporter >/dev/null 2>&1 || sudo useradd --system --no-create-home --shell /sbin/nologin node_exporter
sudo install -d -m 0755 /var/lib/node_exporter/textfile_collector
sudo tee /etc/systemd/system/node_exporter.service >/dev/null <<'UNIT'
[Unit]
Description=Prometheus Linux Node Exporter
After=network.target

[Service]
User=node_exporter
ExecStart=/usr/local/bin/node_exporter --web.listen-address=127.0.0.1:9100 --collector.textfile.directory=/var/lib/node_exporter/textfile_collector
Restart=on-failure
NoNewPrivileges=true
ProtectSystem=full

[Install]
WantedBy=multi-user.target
UNIT
sudo systemctl daemon-reload
sudo systemctl enable --now node_exporter
sudo systemctl is-active node_exporter
curl -fsS http://127.0.0.1:9100/metrics | grep '^node_memory_MemTotal_bytes '
```

**Expected:** `active` and a metric followed by a number in bytes. If starting up, wait a few seconds and retry the curl command.

## 06 · Configure Prometheus

```bash
cd /opt/grafana-lab
cat > prometheus.yml <<'YAML'
global:
  scrape_interval: 15s
  evaluation_interval: 15s
scrape_configs:
  - job_name: linux
    static_configs:
      - targets: ['127.0.0.1:9100']
        labels:
          environment: lab
  - job_name: prometheus
    static_configs:
      - targets: ['127.0.0.1:9090']
YAML
chmod 644 prometheus.yml
sudo docker pull prom/prometheus:latest
sudo docker pull grafana/grafana:latest
sudo docker image inspect --format '{{index .RepoDigests 0}}' prom/prometheus:latest grafana/grafana:latest | tee image-digests.txt
```

These tags track current releases. Keep `image-digests.txt` for repeatable classroom builds; substitute the corresponding `repository@sha256:…` string for each tag when repeating the lab. Review releases before production use.

Validate the configuration before starting the server:

```bash
sudo docker run --rm --entrypoint /bin/promtool -v /opt/grafana-lab/prometheus.yml:/etc/prometheus/prometheus.yml:ro,Z prom/prometheus:latest check config /etc/prometheus/prometheus.yml
```

**Checkpoint:** Look for `SUCCESS`. YAML uses spaces, not tabs.

## 07 · Start Prometheus and verify collection

```bash
sudo docker run -d --name lab-prometheus \
  --network host --restart unless-stopped \
  -v /opt/grafana-lab/prometheus.yml:/etc/prometheus/prometheus.yml:ro,Z \
  -v prometheus-lab-data:/prometheus \
  prom/prometheus:latest \
  --config.file=/etc/prometheus/prometheus.yml \
  --storage.tsdb.path=/prometheus \
  --storage.tsdb.retention.time=2d \
  --web.listen-address=127.0.0.1:9090
```

Docker host networking lets both containers reach host loopback. It reduces network isolation, so use only trusted images on this dedicated lab VM. The explicit listen addresses keep monitoring ports private.

```bash
curl -fsS --retry 10 --retry-connrefused --retry-delay 2 http://127.0.0.1:9090/-/ready
sleep 20
curl -fsSG http://127.0.0.1:9090/api/v1/query --data-urlencode 'query=up{job="linux"}' | python3 -m json.tool
```

Open [Prometheus targets](http://127.0.0.1:19090/targets) in your **local browser**. Both jobs should show `UP`. A Linux value of `1` means the last scrape succeeded; `0` means the target was configured but the scrape failed. An empty result means there is no matching series yet.

## 08 · Start Grafana and sign in

```bash
sudo docker run -d --name lab-grafana \
  --network host --restart unless-stopped \
  -e GF_SERVER_HTTP_ADDR=127.0.0.1 \
  -e GF_SERVER_HTTP_PORT=3000 \
  -e GF_USERS_ALLOW_SIGN_UP=false \
  -v grafana-lab-data:/var/lib/grafana \
  grafana/grafana:latest
curl -fsS --retry 15 --retry-connrefused --retry-delay 2 http://127.0.0.1:3000/api/health
```

1. Open [Grafana](http://127.0.0.1:13000) locally. Do not use the EC2 public IP in the browser.
2. On a fresh default volume, sign in with `admin` / `admin` and immediately set a strong unique password.
3. Confirm that the home page opens. A reused volume retains its previous password.

```bash
sudo docker ps --format 'table {{.Names}}\t{{.Status}}'
sudo ss -lntp | grep -E ':(3000|9090|9100)\b'
```

Expect both containers running and all three listeners on `127.0.0.1`, not `0.0.0.0`.

## 09 · Connect Grafana to Prometheus

1. Open **Connections → Data sources → Add data source → Prometheus**.
2. Set name to `Lab-Prometheus` and URL to `http://127.0.0.1:9090`.
3. Choose no authentication for this loopback-only lab. Set scrape interval to `15s` if shown.
4. Click **Save & test**. Open **Explore**, select `Lab-Prometheus`, choose **Code** mode and run `up`.

```mermaid
sequenceDiagram
  participant B as Browser
  participant G as Grafana
  participant P as Prometheus
  participant N as Node Exporter
  P->>N: GET /metrics every 15 seconds
  N-->>P: Linux measurements
  B->>G: Open dashboard
  G->>P: Query stored samples
  P-->>G: Time series
  G-->>B: Render panels
```

**Why not port 19090?** That is your laptop's tunnel port. Grafana runs on the EC2 instance and queries its own port 9090.

## 10 · Learn PromQL in Explore

Run each expression separately. Wait at least two minutes after the first scrape before interpreting rates. Use **Last 15 minutes** as the time range.

### A · CPU busy percentage across cores

```promql
100 * (1 - avg by (instance) (rate(node_cpu_seconds_total{job="linux",mode="idle"}[1m])))
```

The raw counter records cumulative idle seconds per CPU. `rate` converts the counter into idle seconds per second. Average across cores before subtracting from one. A busy core on a two-core machine typically produces about 50% total utilization.

### B · Memory utilization

```promql
100 * (1 - node_memory_MemAvailable_bytes{job="linux"} / node_memory_MemTotal_bytes{job="linux"})
```

Use available memory rather than free memory because Linux can reclaim some cache. Compare with `free -h`.

### C · Root filesystem space unavailable to ordinary users

```promql
100 * (1 - node_filesystem_avail_bytes{job="linux",mountpoint="/"} / node_filesystem_size_bytes{job="linux",mountpoint="/"})
```

Compare with `df -h /`. Reserved blocks and rounding can cause differences.

### D · Network throughput in bytes per second

```promql
sum by (instance) (rate(node_network_receive_bytes_total{job="linux",device!~"lo|docker.*|veth.*|br-.*"}[2m]))
```

```promql
sum by (instance) (rate(node_network_transmit_bytes_total{job="linux",device!~"lo|docker.*|veth.*|br-.*"}[2m]))
```

### E · Exporter health and host uptime

```promql
up{job="linux"}
```

```promql
time() - node_boot_time_seconds{job="linux"}
```

`up` is a scrape result, not a guarantee that every application is healthy. Uptime is in seconds.

## 11 · Build a monitoring dashboard

1. Go to **Dashboards → New → New dashboard → Add visualization**. Choose `Lab-Prometheus`.
2. Select **Code**, paste query A and click **Run queries**. Select **Time series**. Title it `CPU busy`.
3. Under **Standard options**, choose **Percent (0–100)**, minimum `0`, maximum `100`. Use absolute thresholds: base green, `50` yellow, `70` red.
4. Apply or return to dashboard and save as `Linux Operations`. Select **Last 15 minutes** and refresh every `15s`.
5. Repeat for the remaining queries using the panel plan below. For network, add two queries in one panel with legends `Receive` and `Transmit`.

| Panel | Query | Visualization | Unit / reducer |
|---|---|---|---|
| CPU busy | A | Time series | Percent 0–100 |
| Memory used | B | Gauge | Percent, last non-null |
| Root disk | C | Gauge | Percent, last non-null |
| Network | D, both expressions | Time series | Bytes/sec |
| Linux scrape | E, first | Stat | Last; map 1 → UP, 0 → DOWN |
| Host uptime | E, second | Stat | Duration in seconds |

```text
┌──────────────────── Linux Operations ─────────────────────┐
│ Linux scrape: UP   │ Host uptime      │ Range: last 15 m  │
├────────────────────┼──────────────────┼───────────────────┤
│ CPU busy           │ Memory used      │ Root disk         │
│ ▁▂▂▃▆▇▆▃▂▁         │       42%        │       28%         │
├────────────────────┴──────────────────┴───────────────────┤
│ Network     Receive ▁▂▅▂▁▃▆▂     Transmit ▁▃▁▂▁▅▃▁         │
└───────────────────────────────────────────────────────────┘
```

*Illustrative layout, not live data.* Panel thresholds change colors only. They do not send alerts.

## 12 · Make the dashboard reusable

Open dashboard settings → **Variables → Add variable**. Choose Query, name `host`, source `Lab-Prometheus`, query type **Label values**, label `instance`, metric `up`, label filter `job = linux`. Leave Multi-value and Include All off. Apply and save.

Update the CPU panel:

```promql
100 * (1 - avg by (instance) (rate(node_cpu_seconds_total{job="linux",instance="$host",mode="idle"}[1m])))
```

Select the available host and check that the graph remains populated. Add `instance="$host"` to each matching selector in the other dashboard queries. For a ratio, filter both numerator and denominator. **Do not use dashboard variables in alert rules.** Use the original expressions from Lab 10.

## 13 · Configure a CPU alert

Go to **Alerts & IRM → Alerting → Alert rules → New alert rule**. Depending on Grafana version, the menu may simply say **Alerting**. Choose a Grafana-managed rule and switch to advanced query mode if necessary.

| Field | Setting |
|---|---|
| Rule | `Lab - High CPU` |
| Folder | Create `Linux Lab` |
| Query A | Lab 10 CPU expression without `$host`, range query, last 5 minutes |
| Expression B | Reduce → Last → input A |
| Expression C | Threshold → input B → Is above 70 |
| Alert condition | C, not A |
| Evaluation group | Create `lab-30s`, every 30 seconds |
| Pending period | 1 minute |
| Keep firing for | None / 0 seconds |
| Label | `severity=warning` |
| Summary | `High CPU on {{ $labels.instance }}` |

Preview the rule, check that B is a percentage, then save. If Grafana supplied default expressions, edit them rather than adding duplicates. Leave No Data and Error handling at their defaults and review those states separately.

```mermaid
stateDiagram-v2
  [*] --> Normal
  Normal --> Pending: Above 70 percent
  Pending --> Normal: Drops before one minute
  Pending --> Firing: Still above after one minute
  Firing --> Normal: At or below 70 percent
```

## 14 · Receive a notification locally

This exercise uses a loopback-only webhook receiver. No SMTP credentials or third-party accounts are needed. It prints only the alert name and state, not the full payload.

```bash
cd /opt/grafana-lab
cat > receiver.py <<'PY'
from http.server import BaseHTTPRequestHandler, HTTPServer
import json
class Receiver(BaseHTTPRequestHandler):
    def do_POST(self):
        if self.path != '/alerts':
            self.send_error(404); return
        size = int(self.headers.get('Content-Length', '0'))
        if not 0 < size <= 1048576:
            self.send_error(400); return
        try:
            payload = json.loads(self.rfile.read(size))
            for alert in payload.get('alerts', []):
                print(alert.get('status'), alert.get('labels', {}).get('alertname'), flush=True)
        except (ValueError, AttributeError):
            self.send_error(400); return
        self.send_response(200); self.end_headers()
        self.wfile.write(b'ok')
HTTPServer(('127.0.0.1', 18080), Receiver).serve_forever()
PY
sudo systemd-run --unit=grafana-lab-hook --property=User=ec2-user /usr/bin/python3 /opt/grafana-lab/receiver.py
sudo systemctl is-active grafana-lab-hook
```

1. Under **Alerting → Contact points**, create `Lab Webhook`. Choose Webhook, URL `http://127.0.0.1:18080/alerts`, method POST. Leave resolved messages enabled.
2. Click **Test → Send test notification**, then save. Verify the journal below.
3. Edit `Lab - High CPU`. In notifications select the contact point directly (`Lab Webhook`) and save. If your UI only offers policies, create a child notification policy matching `severity=warning` and route it to `Lab Webhook`.

```bash
sudo journalctl -u grafana-lab-hook -n 20 --no-pager
```

**Checkpoint:** Expect a POST with status 200. A notification test checks delivery, not whether the CPU rule can fire. The transient receiver ends on reboot; rerun the `systemd-run` command after reboot. If a security policy blocks loopback webhooks, do not disable it; use the alert state history for the remaining labs.

## 15 · Trigger and recover from high CPU

Only run this on the dedicated two-vCPU lab VM. The test can slow SSH and consume burst credits. Check `nproc` first. A transient service contains the workers so you can stop just this exercise without killing unrelated processes.

```bash
nproc
sudo systemd-run --unit=grafana-lab-cpu --property=RuntimeMaxSec=300 --property=KillMode=control-group /bin/bash -c 'yes >/dev/null & yes >/dev/null & wait'
ps -eo pid,comm,%cpu --sort=-%cpu | head
```

Observe the graph and open the rule details. The one-minute moving rate must rise above 70% before the pending minute starts. Allow several evaluations. Inspect the receiver:

```bash
sudo journalctl -u grafana-lab-hook -n 20 --no-pager
```

**Stop immediately once the firing state is observed:**

```bash
sudo systemctl stop grafana-lab-cpu.service
```

The service also times out automatically after five minutes. If it has already disappeared, there is nothing left to stop. Check the graph, wait for the rate window to clear, and verify Normal plus a resolved message. Notification grouping can delay delivery.

| Evidence | Record your observation |
|---|---|
| Baseline CPU | ____ % |
| Highest CPU | ____ % |
| First pending / firing time | ____ / ____ |
| Stop time / recovery time | ____ / ____ |
| Webhook received | Yes / No |

## 16 · Simulate a monitoring outage

Create a second rule using the Lab 13 procedure. Name it `Lab - Exporter unavailable`, query `up{job="linux"}`, Reduce Last, threshold **below 1**, evaluation 30 seconds, pending 30 seconds, same contact point. Confirm it starts Normal.

Schedule automatic recovery **before** stopping the exporter:

```bash
sudo systemd-run --unit=lab-exporter-restore --on-active=3min /usr/bin/systemctl start node_exporter
sudo systemctl is-active lab-exporter-restore.timer
```

Only continue if the timer is active.

```bash
sudo systemctl stop node_exporter
sleep 20
curl -fsSG http://127.0.0.1:9090/api/v1/query --data-urlencode 'query=up{job="linux"}'
```

Check Prometheus Targets, the Linux scrape panel and Grafana alerts. The Linux target should show DOWN while the Prometheus target remains UP. The CPU rule may also show No Data. Restore manually after observing the alert:

```bash
sudo systemctl start node_exporter
sudo systemctl stop lab-exporter-restore.timer 2>/dev/null || true
sudo systemctl is-active node_exporter
```

**Lesson:** The host was reachable by SSH throughout. An exporter failure is not proof that the server crashed. If the entire VM fails, the colocated monitoring stack cannot notify you. Production environments need independent monitoring.

## 17 · Publish a custom application metric

Suppose a batch application has seven jobs waiting. Use the textfile collector enabled in Lab 05 to expose this gauge. Write to a temporary file and rename it so the exporter never reads a partial update.

```bash
cd /opt/grafana-lab
cat > update-queue.sh <<'SH'
#!/usr/bin/env bash
set -euo pipefail
[[ ${1:-} =~ ^[0-9]+$ ]] || { echo 'Provide a non-negative integer'; exit 1; }
dir=/var/lib/node_exporter/textfile_collector
tmp=$(sudo mktemp "$dir/queue.XXXXXX")
printf '# HELP lab_queue_depth Number of waiting jobs.\n# TYPE lab_queue_depth gauge\nlab_queue_depth %s\n' "$1" | sudo tee "$tmp" >/dev/null
sudo chmod 644 "$tmp"
sudo mv "$tmp" "$dir/queue.prom"
SH
bash update-queue.sh 7
curl -fsS http://127.0.0.1:9100/metrics | grep '^lab_queue_depth '
```

After the next scrape, run in Explore:

```promql
lab_queue_depth{job="linux"}
```

Add a **Stat** panel named `Waiting jobs`, last value, unit none. Set an absolute red threshold at 20. Change the value, wait for a scrape and refresh the panel:

```bash
bash /opt/grafana-lab/update-queue.sh 25
```

Restore the simulated queue after recording the result:

```bash
bash /opt/grafana-lab/update-queue.sh 0
```

**Assignment:** Create an alert above 20 for one minute, repeat the simulation and document recovery. The gauge is synthetic, not connected to a real queue.

## 18 · Export, restart and verify persistence

1. Open `Linux Operations` → **Export** or **Share → Export** → download the dashboard JSON. Keep the local data source mapping for reimport into this same instance.
2. Choose **Dashboards → New → Import**, upload the JSON and map `Lab-Prometheus` if prompted. Change the name to `Linux Operations - Restore Test` and choose a new UID before importing. Do not overwrite the original.
3. Check that both dashboards show the same values for the same time range.

```bash
sudo docker volume inspect grafana-lab-data prometheus-lab-data
sudo docker restart lab-prometheus lab-grafana
sudo docker ps
```

Wait until both health checks from Labs 07 and 08 pass, then reload the browser. The saved dashboard should persist. A brief data gap is expected. Docker volumes are persistence, not an independent backup. Dashboard JSON does not back up users, alert rules, contact points or metric history. Never commit secrets or raw data volumes to GitHub.

## 19 · Troubleshooting and incident report

```mermaid
flowchart TD
  A[Dashboard has no data] --> B{Can Grafana open?}
  B -->|No| C[Check SSH tunnel and container]
  B -->|Yes| D{Does Explore return up?}
  D -->|No| E[Check source URL and Prometheus readiness]
  D -->|Yes| F{Is linux target UP?}
  F -->|No| G[Check exporter service and port 9100]
  F -->|Yes| H[Check labels time range and query window]
```

| Symptom | First check | Corrective action |
|---|---|---|
| SSH forwarding failed | Local ports 13000/19090 already used | Close the previous tunnel before reconnecting |
| Browser refuses connection | `sudo docker logs --tail 40 lab-grafana` | Confirm container and tunnel are running |
| Invalid data source | Grafana URL field | Use server port 9090, not local port 19090 |
| Linux target DOWN | `sudo systemctl status node_exporter` | Start the exporter; verify `/metrics` |
| CPU query empty | Explore `up` and metric labels | Wait for samples; select correct job and host |
| Alert remains pending | Rule preview and pending duration | Confirm sustained breach; inspect last value |
| Firing but no message | Contact point test and journal | Check routing, grouping and receiver status |
| Container name already exists | `sudo docker ps -a` | Start existing container instead of repeating `docker run` |
| Release download fails | Check DNS, outbound HTTPS and GitHub rate limits | Retry later; never skip checksum verification |

Useful diagnostic commands:

```bash
sudo journalctl -u node_exporter -n 40 --no-pager
sudo docker logs --tail 40 lab-prometheus
sudo docker logs --tail 40 lab-grafana
sudo docker stats --no-stream
free -h
df -h /
```

### Incident report template

```text
Incident ID:
Reported time and timezone:
Alert name and affected target:
Observed impact:
Evidence (metrics / logs / service status):
Confirmed cause:
Corrective action:
Recovery evidence and timestamp:
Prevention or follow-up:
```

### Interview questions with answers

1. **Does Grafana collect Linux metrics itself in this lab?** No. Node Exporter exposes them, Prometheus scrapes them and Grafana queries Prometheus.
2. **What is a counter?** A cumulative measurement such as CPU seconds that normally increases until reset. Use `rate` for per-second change.
3. **What is a gauge?** A measurement that can rise and fall, such as available memory or queue depth.
4. **What does `up = 0` indicate?** Prometheus failed its last scrape of that configured target.
5. **Why use a pending period?** It prevents a short spike from immediately becoming a firing alert.
6. **What is the difference between a panel threshold and an alert?** A threshold controls display colors. An alert rule evaluates a condition independently of the dashboard.
7. **Why use an SSH tunnel?** It allows authorized access without exposing monitoring interfaces to the public internet.
8. **What is the main weakness of this architecture?** One VM hosts both the monitored resources and the monitoring stack. Losing it removes visibility.

## 20 · Stop, restart or remove the lab

### Pause without deleting dashboards

Stop the monitoring UI before stopping its data source to avoid unnecessary rule evaluations.

```bash
sudo docker stop lab-grafana lab-prometheus
sudo systemctl stop node_exporter
sudo systemctl stop grafana-lab-hook.service 2>/dev/null || true
```

Node Exporter remains enabled at boot. To resume manually:

```bash
sudo systemctl start node_exporter
sudo docker start lab-prometheus lab-grafana
```

Restart the transient webhook receiver using Lab 14. Reconnect the tunnel if needed. Stopping these programs does **not** stop EC2 billing.

### Permanent cleanup — dedicated lab only

Export any evidence first. The commands below delete the two lab containers, their stored dashboards, alert rules and metric history. Do not run them if you want to resume later.

```bash
sudo systemctl stop grafana-lab-cpu.service lab-exporter-restore.timer grafana-lab-hook.service 2>/dev/null || true
sudo docker rm -f lab-grafana lab-prometheus
sudo docker volume rm grafana-lab-data prometheus-lab-data
sudo systemctl disable --now node_exporter
sudo rm -f /etc/systemd/system/node_exporter.service /usr/local/bin/node_exporter
sudo systemctl daemon-reload
sudo rm -f /var/lib/node_exporter/textfile_collector/queue.prom
sudo docker ps -a
```

The working directory, Docker images and service account remain on disk. For a disposable AWS lab, terminate the **correct** EC2 instance in the console, verify attached volumes were deleted as intended and check for retained billable resources. Do not terminate a shared server.

## Student submission checklist

- [ ] Screenshot of both Prometheus targets UP.
- [ ] Dashboard with six working panels and a host selector.
- [ ] CPU alert evidence showing Firing and Normal.
- [ ] Webhook delivery log or documented delivery limitation.
- [ ] Exporter outage report distinguishing host health from scrape health.
- [ ] Custom queue metric showing 7, 25 and 0.
- [ ] Dashboard JSON and successful restore test.
- [ ] Cleanup confirmed. Remove credentials, public IPs and private identifiers from submissions.

## Official references

[Grafana Docker installation](https://grafana.com/docs/grafana/latest/setup-grafana/installation/docker/) · [Prometheus data source](https://grafana.com/docs/grafana/latest/datasources/prometheus/) · [Grafana Alerting](https://grafana.com/docs/grafana/latest/alerting/) · [Prometheus configuration](https://prometheus.io/docs/prometheus/latest/configuration/configuration/) · [Node Exporter](https://github.com/prometheus/node_exporter)

**Validation note:** This guide uses live release channels and a dedicated x86_64 Amazon Linux 2023 instance. UI names may vary by release. Commands and examples have not been executed against a live EC2 deployment. Use the checkpoints before moving to each next lab.

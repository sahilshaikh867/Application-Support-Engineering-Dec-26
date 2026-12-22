# Datadog on AWS EC2 | Beginner to Advanced

**Hands-on workbook • Amazon Linux 2023 • Mumbai (`ap-south-1`) • 20 labs**

**Goal:** Monitor a Linux host, reproduce a performance problem, investigate a website outage, and verify recovery with metrics, logs and traces.

> **Already installed the Agent and stopped it?** Start at Lab 04, Step 2. Do not launch another instance or create a second account. Use the same EC2 terminal throughout. Run shell blocks one at a time, without copying the shell prompt. Paste complete multiline blocks, including their final `EOF` or `PY` line.

## Learning path

| Level | Labs | Deliverable |
|---|---|---|
| Foundation | 01–06 | A reporting EC2 host |
| Monitoring | 07–10 | Three monitors and a dashboard |
| Application support | 11–14 | Apache logs and an outage drill |
| Advanced | 15–17 | Custom metrics, containers and distributed tracing concepts |
| Operations | 18–20 | Incident report, maintenance and cleanup |

> **Cost and safety:** Use a disposable lab instance, never production. EC2, EBS, public IPv4, burst CPU credits and Datadog products can cost money. Check your AWS and Datadog plans first. Logs, custom metrics, containers and APM can be billed separately. Skip paid features if unavailable. Never commit credentials or unredacted logs.

## Lab 01 — Understand the monitoring architecture

```mermaid
flowchart LR
  subgraph EC2[Amazon Linux 2023 on EC2]
    OS[CPU / RAM / Disk] --> A[Datadog Agent]
    W[Apache] -->|Access and error logs| A
    P[Python application] -->|Traces on localhost| A
    D[Docker] -->|Container metrics| A
  end
  A -->|Outbound HTTPS 443| DD[Datadog Cloud]
  DD --> DB[Dashboards]
  DD --> M[Monitors]
  M --> E[Email notification]
  E --> T[Support engineer]
  style A fill:#632ca6,color:#fff
  style DD fill:#432077,color:#fff
  style E fill:#fff0c9,color:#583500
```

| Signal | Question | Example |
|---|---|---|
| Metric | How much? | CPU usage reached 82% |
| Log | What happened? | Apache returned HTTP 404 |
| Trace | Where did the request spend time? | A checkout request took 250 ms |
| Monitor | When should we act? | Average busy CPU above 70% for a minute |
| Dashboard | What changed together? | CPU and response time increased together |

A host is a monitored machine. The Agent is a Linux service that collects data. A tag such as `env:lab` groups related resources. An alert reports a condition; it does not automatically fix the cause.

## Lab 02 — Launch a Linux server

1. Sign in to the [AWS console](https://console.aws.amazon.com/). Select **Asia Pacific (Mumbai)**.
2. Open **EC2 → Instances → Launch instances**. Use the settings below.
3. Create an RSA key pair named `Datadog-Key`, download the PEM file and store it privately.
4. Review the price, launch and wait for status checks to pass.

| Setting | Lab choice |
|---|---|
| Name | `Datadog-Lab-Server` |
| Image | Amazon Linux 2023, x86_64 |
| Type | `t3.small` for the full lab; not assumed free |
| Network | Default VPC, public subnet with internet gateway, public IPv4 enabled |
| Storage | 12 GiB gp3, delete on termination |
| Inbound | TCP 22 from My IP only; TCP 80 from My IP only for browser testing |
| Outbound | Default outbound rules for package downloads and Agent traffic |

No public inbound rule is needed for Datadog, Docker, port 5000, 8080 or 8126. The HTTP check in Lab 13 runs locally.

**On your local Linux computer**, in the key directory:

```bash
chmod 400 Datadog-Key.pem
```

Replace `YOUR_PUBLIC_IP` with the EC2 public IPv4 address:

```bash
ssh -i Datadog-Key.pem ec2-user@YOUR_PUBLIC_IP
```

**From here, run shell commands on EC2.** Verify the server before installing software:

```bash
cat /etc/os-release
hostname
nproc
free -h
df -h /
```

On a fresh server, install the lab utilities. Skip this command on an existing host if all tools are present.

```bash
sudo dnf install -y python3 python3-pip procps-ng
```

**Pass:** Amazon Linux 2023 is displayed. Record CPU count, available RAM and free disk space.

## Lab 03 — Create your Datadog account

1. Open [Datadog](https://www.datadoghq.com/), register or sign in, and verify your email.
2. Check your organization’s Datadog site and billing settings. The Datadog site is not your AWS region.
3. Open **Integrations → Agent** or search for **Install Agent**. Select Amazon Linux.
4. Choose an organization API key and copy the generated Linux installation command privately. An application key is not needed here.

**Pass:** You have the command for your own organization and site. Do not paste it into this Markdown file.

## Lab 04 — Install and verify the Agent

### Step 1 — Fresh installation only

Run the command copied from Datadog in the EC2 terminal. Wait for the installer to finish. Do not substitute a guessed site or API key. The installer command is intentionally omitted because it contains your credential.

### Step 2 — Start or resume monitoring

```bash
sudo systemctl enable --now datadog-agent
```

```bash
sudo systemctl is-active datadog-agent
sudo datadog-agent version
sudo datadog-agent hostname
```

Record the exact Agent hostname; it can differ from the EC2 Name tag.

```bash
sudo datadog-agent status
```

**Pass:** Service is `active`, checks are running, and the forwarder is submitting data without persistent authentication errors. Do not share the full status output publicly.

## Lab 05 — Manage the Agent service

Run each command separately. Stopping the Agent interrupts reporting, not the EC2 server.

| Task | Command | Expected result |
|---|---|---|
| Stop | `sudo systemctl stop datadog-agent` | Reporting pauses |
| Verify | `sudo systemctl is-active datadog-agent` | `inactive` |
| Start | `sudo systemctl start datadog-agent` | Reporting resumes |
| Restart | `sudo systemctl restart datadog-agent` | Configuration reloads |
| Check startup | `sudo systemctl is-enabled datadog-agent` | `enabled` |
| Inspect logs | `sudo journalctl -u datadog-agent -n 30 --no-pager` | Recent service messages |

```mermaid
stateDiagram-v2
  [*] --> Running: Start Agent
  Running --> Stopped: Stop Agent
  Stopped --> Running: Start Agent
  Running --> Running: Restart after configuration change
```

**Pass:** Leave the Agent running for the remaining labs.

## Lab 06 — Find your host and inspect metrics

Open **Infrastructure → Hosts** or **Host List**. Search for the hostname from Lab 04. Allow a few minutes for the first data. Open **Metrics → Explorer**, choose a metric, filter by `host:YOUR_AGENT_HOSTNAME` and select the last 15 minutes.

| Resource | Linux check | Datadog metric | Unit |
|---|---|---|---|
| Idle CPU | `top` | `system.cpu.idle` | Percent, 0–100 |
| User CPU | `top` | `system.cpu.user` | Percent, 0–100 |
| Available RAM | `free -h` | `system.mem.usable` | Bytes |
| Usable RAM ratio | `free -h` | `system.mem.pct_usable` | Fraction, 0–1 |
| Disk used ratio | `df -h /` | `system.disk.in_use` | Fraction, 0–1 |
| Load | `uptime` | `system.load.1` | One-minute load average |
| Received traffic | `ip -s link` | `system.net.bytes_rcvd` | Bytes per second |
| Sent traffic | `ip -s link` | `system.net.bytes_sent` | Bytes per second |

Linux tools and Datadog may sample at different times. Compare trends rather than expecting identical values.

## Lab 07 — Trigger a CPU alert and verify recovery

Use **idle CPU** for this exercise. The `yes` workload consumes both user and kernel time, so user CPU alone can miss an overloaded host.

### A. Configure the monitor before generating load

1. Open **Monitors → New Monitor → Metric → Threshold Alert**.
2. Choose `system.cpu.idle`. Filter to the exact lab host. Use average aggregation and the last 1 minute.
3. Choose **below**. Set the thresholds shown below. Use a simple alert for this single host.
4. Name it `LAB - EC2 CPU busy`. Select your verified email as a notification recipient. Save.

| Condition | Idle CPU | Equivalent busy CPU |
|---|---:|---:|
| Warning | Below 50% | Above 50% |
| Alert | Below 30% | Above 70% |
| Alert recovery | Above 60% | Below 40% |

Example message:

```text
{{#is_alert}}High CPU on the lab host. Investigate the busiest processes.{{/is_alert}}
{{#is_warning}}CPU usage is rising.{{/is_warning}}
{{#is_recovery}}CPU usage has recovered.{{/is_recovery}}
Average idle CPU: {{value}}%. Idle threshold: {{threshold}}%.
```

### B. Generate bounded load

Check the baseline and CPU count:

```bash
nproc
uptime
```

Run this whole block once. Keep this terminal open. It saves only the test process IDs and stops automatically after five minutes.

```bash
cpu_jobs=()
for i in $(seq 1 "$(nproc)"); do
  timeout 300s yes >/dev/null &
  cpu_jobs+=("$!")
done
printf 'Test job: %s\n' "${cpu_jobs[@]}"
```

```bash
ps -eo pid,comm,%cpu --sort=-%cpu | head
```

Open `top`, observe the `yes` processes and press `q`. That exits the viewer, not the load test. Open the monitor and wait for a full evaluation window plus ingestion time. Confirm the alert event and check your email.

### C. Stop the test early

In the **same shell**, while the test is still running:

```bash
for pid in "${cpu_jobs[@]}"; do
  kill -TERM "$pid" 2>/dev/null || true
done
wait "${cpu_jobs[@]}" 2>/dev/null || true
unset cpu_jobs
```

If you disconnected, let the five-minute timeout expire. Do not kill unrelated processes.

```bash
ps -eo pid,comm,%cpu --sort=-%cpu | head
```

```mermaid
sequenceDiagram
  participant E as Engineer
  participant H as EC2
  participant A as Agent
  participant D as Datadog
  E->>H: Start timed CPU load
  H->>A: Idle CPU falls
  A->>D: Submit samples
  D-->>E: Alert after evaluation
  E->>H: Stop test jobs
  H->>A: Idle CPU rises
  A->>D: Submit normal samples
  D-->>E: Recovery notification
```

**Pass:** Save the monitor timeline showing normal, alert and recovery. A quick spike can skip the warning state. Never run this exercise on a shared or production host.

## Lab 08 — Monitor memory safely

Create a metric monitor called `LAB - Low usable memory`. Filter to the lab host, select `system.mem.pct_usable`, average over 1 minute, **below** 0.40 warning and 0.25 alert. These are fractions, not percentages.

```bash
free -h
```

Create a bounded memory test. It allocates at most 200 MiB and aims to leave at least 500 MiB available at the start.

```bash
cat > ~/memory-test.py <<'PY'
import time
with open('/proc/meminfo') as f:
    available = next(int(x.split()[1]) for x in f if x.startswith('MemAvailable:')) // 1024
size = min(200, max(0, available - 500))
if size < 50:
    raise SystemExit('Insufficient memory; test skipped')
print(f'Allocating {size} MiB for 180 seconds', flush=True)
data = bytearray(size * 1024 * 1024)
for i in range(0, len(data), 4096):
    data[i] = 1
time.sleep(180)
PY
```

```bash
python3 ~/memory-test.py &
MEM_PID=$!
```

```bash
free -h
ps -p "$MEM_PID" -o pid,comm,rss
```

Observe `system.mem.usable` before and during the test. To stop early while the test is running:

```bash
kill "$MEM_PID"
```

**Pass:** Available RAM falls and then recovers. The test is not intended to exhaust memory. Use **Test Notifications** to check delivery if the threshold is not crossed; a test message is not a real incident.

## Lab 09 — Monitor disk space

Create `LAB - Root disk usage` using `system.disk.in_use`, average over 1 minute, **above** 0.70 warning and 0.80 alert. Filter by your host and the root filesystem’s actual device or mount tag shown in Metrics Explorer. Do not average unrelated disks.

```bash
df -h "$HOME"
findmnt -T "$HOME"
```

Use a new temporary file only if at least 2 GiB is free. The following block checks that condition:

```bash
if [ "$(df -Pk "$HOME" | awk 'NR==2 {print $4}')" -ge 2097152 ]; then
  DISK_TEST=$(mktemp "$HOME/dd-disk.XXXXXX") && fallocate -l 500M "$DISK_TEST"
  printf 'Test file: %s\n' "$DISK_TEST"
else
  echo 'Not enough free space. Skip this test.'
fi
```

```bash
df -h "$HOME"
```

Observe the same filesystem in Datadog for a few minutes. Remove only the test file in the same terminal:

```bash
if [ -n "${DISK_TEST:-}" ]; then rm -f -- "$DISK_TEST"; unset DISK_TEST; fi
df -h "$HOME"
```

**Pass:** Used space rises by about 500 MiB and returns near baseline. Do not fill a disk to trigger an alert.

## Lab 10 — Build an operations dashboard

Open **Dashboards → New Dashboard**. Name it `LAB - Infrastructure Overview`. Select **Add Widgets**, create each widget below, filter to the lab host and save. For formulas, create query `a` first and enter the formula in the formula editor.

| Widget | Query `a` | Formula or display |
|---|---|---|
| Busy CPU | `system.cpu.idle` | `100 - a`, timeseries, percent |
| Memory used | `system.mem.pct_usable` | `100 * (1 - a)`, timeseries, percent |
| Root disk | `system.disk.in_use` | `100 * a`, gauge, root device only |
| Available RAM | `system.mem.usable` | Query value, bytes |
| System load | `system.load.1` | Timeseries |
| Network in/out | `system.net.bytes_rcvd`, `system.net.bytes_sent` | Two queries on one timeseries |
| Monitor status | Monitor Summary | Filter to lab monitors |

```mermaid
flowchart TB
  subgraph Health[Top row: current health]
    C[Busy CPU] --- R[RAM used] --- S[Disk used]
  end
  subgraph History[Middle row: last 30 minutes]
    L[System load] --- N[Network in and out]
  end
  Health ~~~ History
  History ~~~ M[Bottom row: monitor status]
  style C fill:#e9ddff,color:#382061
  style R fill:#d9efff,color:#14395c
  style S fill:#dcfce7,color:#14532d
```

**Pass:** Select the time range covering Lab 07. The CPU spike should be visible. Check that a fraction such as 0.42 displays as 42%, not 0.42% or 4200%.

## Lab 11 — Deploy a small Apache website

Install and start Apache:

```bash
sudo dnf install -y httpd
sudo systemctl enable --now httpd
```

Create a dedicated practice page without replacing an existing homepage:

```bash
sudo tee /var/www/html/datadog-lab.html >/dev/null <<'HTML'
<!doctype html>
<html lang="en">
<head><meta charset="utf-8"><title>Monitoring Lab</title>
<style>body{background:#171331;color:white;font:20px system-ui;text-align:center;padding:12vh 1rem}h1{color:#c4a5ff}strong{color:#80edac}</style></head>
<body><h1>Datadog Monitoring Lab</h1><strong>Website is running</strong><p>Amazon Linux 2023 · Apache</p></body>
</html>
HTML
```

```bash
curl -I http://127.0.0.1/datadog-lab.html
```

Expected: `HTTP/1.1 200 OK`. On your computer, open `http://YOUR_PUBLIC_IP/datadog-lab.html` if port 80 is allowed from your IP. This static HTTP page is for practice only; do not submit credentials.

## Lab 12 — Collect Apache logs

Logs may be billable. Use only synthetic requests on this disposable host. This procedure assumes a fresh Agent configuration without an existing Apache integration.

### A. Back up the Agent configuration

```bash
sudo cp -n /etc/datadog-agent/datadog.yaml /etc/datadog-agent/datadog.yaml.pre-lab
sudo nano /etc/datadog-agent/datadog.yaml
```

Find the top-level `logs_enabled` setting. Uncomment it and set it to `true`. If absent, add it once at the left margin. Do not duplicate keys or replace the entire file.

```yaml
logs_enabled: true
```

Save with `Ctrl+O`, Enter, `Ctrl+X`.

### B. Give the Agent read-only access to the two log files

```bash
sudo dnf install -y acl
sudo setfacl -m u:dd-agent:rx /var/log/httpd
sudo setfacl -m u:dd-agent:r /var/log/httpd/access_log /var/log/httpd/error_log
sudo -u dd-agent head -n 1 /var/log/httpd/access_log
```

These permissions cover the current files. Rotation can create new files with different permissions; recheck access after rotation. Never use `chmod 777`.

### C. Configure collection

```bash
sudo mkdir -p /etc/datadog-agent/conf.d/apache.d
sudo tee /etc/datadog-agent/conf.d/apache.d/lab-logs.yaml >/dev/null <<'YAML'
logs:
  - type: file
    path: /var/log/httpd/access_log
    source: apache
    service: lab-web
    tags:
      - env:lab
  - type: file
    path: /var/log/httpd/error_log
    source: apache
    service: lab-web
    tags:
      - env:lab
YAML
```

```bash
sudo systemctl restart datadog-agent
sudo datadog-agent status
```

Look under **Logs Agent** for the two file paths. Generate new requests after the Agent starts:

```bash
curl -s -o /dev/null -w '%{http_code}\n' http://127.0.0.1/datadog-lab.html
curl -s -o /dev/null -w '%{http_code}\n' http://127.0.0.1/missing-lab-page
sudo tail -n 5 /var/log/httpd/access_log
```

Open **Logs → Explorer** and search:

```text
service:lab-web source:apache
```

If Apache parsing is active, filter for missing pages:

```text
service:lab-web @http.status_code:404
```

**Pass:** Locate both requests. A 404 is normally visible in the access log; it need not appear in the error log. If the parsed attribute is absent, search the raw message for `missing-lab-page`.

## Lab 13 — Monitor website availability

Use the Agent’s local HTTP check. This tests Apache from inside EC2, not the internet, and does not require a public synthetic monitoring location.

```bash
sudo mkdir -p /etc/datadog-agent/conf.d/http_check.d
sudo tee /etc/datadog-agent/conf.d/http_check.d/lab.yaml >/dev/null <<'YAML'
init_config: {}
instances:
  - name: lab_apache
    url: http://127.0.0.1/datadog-lab.html
    timeout: 5
    http_response_status_code: '200'
    tags:
      - env:lab
      - service:lab-web
YAML
```

```bash
sudo systemctl restart datadog-agent
sudo -u dd-agent datadog-agent check http_check
```

**Expected:** `http.can_connect` reports OK, usually status `0`. Wait for regular Agent submissions before configuring the monitor.

1. Open **Monitors → New Monitor → Service Check**. If prompted for an integration, choose **HTTP Check**.
2. Select `http.can_connect`. Filter to the lab hostname and `service:lab-web`.
3. Set an alert after 2 consecutive critical results and recovery after 2 consecutive OK results.
4. Name it `LAB - Apache unavailable`, select your notification recipient and save.

A local check can pass even when a security group blocks users. External monitoring is a separate test.

## Lab 14 — Simulate and resolve an outage

**Scenario:** Users cannot reach the website. Stop only Apache; keep the monitoring Agent active.

```bash
sudo systemctl stop httpd
```

```bash
curl --max-time 5 -I http://127.0.0.1/datadog-lab.html
sudo systemctl is-active httpd
```

Expected: connection failure and `inactive`. Wait for the `LAB - Apache unavailable` monitor to alert.

Investigate:

```bash
sudo systemctl status httpd --no-pager
sudo journalctl -u httpd -n 30 --no-pager
sudo ss -lntp | grep ':80 ' || echo 'No listener on port 80'
sudo apachectl configtest
```

If the syntax check returns `Syntax OK`, restore service:

```bash
sudo systemctl start httpd
curl -I http://127.0.0.1/datadog-lab.html
```

```mermaid
flowchart TD
  A[Website alert] --> B{Local HTTP 200?}
  B -->|Yes| C[Check external routing and firewall]
  B -->|No| D{Apache active?}
  D -->|No| E[Inspect journal and configuration]
  D -->|Yes| F[Inspect listener and requested path]
  E --> G[Restore service after syntax check]
  G --> H[Verify HTTP 200 and monitor recovery]
  F --> H
  style A fill:#fee2e2,color:#991b1b
  style H fill:#dcfce7,color:#166534
```

**Pass:** Capture the alert, recovery and local HTTP 200. Stopping the Agent instead of Apache would create missing telemetry, not a reliable website failure signal.

## Lab 15 — Send a custom business metric

**Goal:** Send a simulated queue length to DogStatsD on localhost. Use one stable metric name and low-cardinality tags to limit cost.

```bash
sudo ss -lunp | grep ':8125'
```

If port 8125 is not listening, inspect `sudo datadog-agent status` and the DogStatsD configuration before continuing. Do not expose UDP 8125 publicly.

```bash
cat > ~/queue-metric.py <<'PY'
import socket
import time
with socket.socket(socket.AF_INET, socket.SOCK_DGRAM) as sock:
    for value in (2, 4, 8, 20, 35, 18, 6, 2):
        message = f'lab.queue.depth:{value}|g|#env:lab,service:lab-web'
        sock.sendto(message.encode(), ('127.0.0.1', 8125))
        print('Queue depth:', value, flush=True)
        time.sleep(15)
PY
python3 ~/queue-metric.py
```

Open **Metrics → Explorer**, search for `lab.queue.depth`, and filter by `env:lab`. Select the last 15 minutes.

| Message part | Meaning |
|---|---|
| `lab.queue.depth` | Metric name |
| `35` | Simulated number of waiting jobs |
| `g` | Gauge: a current value |
| `env:lab` | Environment tag |

**Pass:** A rising and falling trend appears. UDP delivery is not guaranteed; the printed values alone do not prove ingestion.

## Lab 16 — Monitor a Docker container

**Optional security-sensitive lab:** Access to the Docker socket is effectively root-level access. Use only a disposable, single-user lab VM and a trusted Agent. Do not grant this permission on a shared host without approval.

```bash
sudo dnf install -y docker
sudo systemctl enable --now docker
sudo docker version
```

Start an Nginx container on localhost only, leaving Apache on port 80:

```bash
sudo docker run -d --name dd-lab-nginx -p 127.0.0.1:8080:80 nginx:alpine
```

```bash
sudo docker ps
curl -I http://127.0.0.1:8080
sudo docker stats --no-stream dd-lab-nginx
```

Check existing groups and record whether `docker` is already present:

```bash
id dd-agent
```

On this disposable host, allow the Agent to communicate with Docker:

```bash
sudo usermod -aG docker dd-agent
sudo systemctl restart datadog-agent
sudo datadog-agent status
```

Look for the Docker check. Open **Infrastructure → Containers** and search for `dd-lab-nginx`. If your plan does not include that view, check Metrics Explorer for `docker.cpu.usage` and the Agent’s Docker check status.

```bash
sudo docker stop dd-lab-nginx
sudo docker ps -a --filter name=dd-lab-nginx
sudo docker start dd-lab-nginx
```

**Pass:** Compare local container state with Datadog. Reporting may lag. Container log collection is separate and has not been enabled here.

## Lab 17 — Trace a Python web application with APM

APM means Application Performance Monitoring. This example uses a local Flask application, the Datadog Python tracer and the host Agent. It does not expose Flask publicly.

```mermaid
sequenceDiagram
  participant C as Local curl
  participant F as Flask app
  participant A as Agent on localhost
  participant D as Datadog APM
  C->>F: GET /checkout
  F->>F: Simulate 250 ms of work
  F-->>C: HTTP 200
  F->>A: Trace spans
  A->>D: Forward traces over HTTPS
```

### A. Verify the trace receiver

```bash
sudo datadog-agent status
sudo ss -lntp | grep ':8126'
```

If APM is disabled, edit the existing top-level `apm_config` section in `/etc/datadog-agent/datadog.yaml`. Add it only if absent:

```yaml
apm_config:
  enabled: true
```

```bash
sudo systemctl restart datadog-agent
```

Confirm that the local trace receiver is ready before continuing. No inbound EC2 rule is required.

### B. Create an isolated Python environment

```bash
mkdir -p ~/dd-apm-lab
cd ~/dd-apm-lab
python3 -m venv .venv
.venv/bin/python -m pip install --upgrade pip
.venv/bin/python -m pip install Flask ddtrace
```

### C. Build a sample application

```bash
cat > app.py <<'PY'
import time
from flask import Flask
from ddtrace import tracer

app = Flask(__name__)

@app.get('/')
def home():
    return 'Application is healthy\n'

@app.get('/checkout')
def checkout():
    with tracer.trace('lab.checkout.work'):
        time.sleep(0.25)
    return 'Checkout completed\n'

@app.get('/error')
def error():
    return 'Simulated test failure\n', 500

if __name__ == '__main__':
    app.run(host='127.0.0.1', port=5000, debug=False, use_reloader=False)
PY
```

### D. Start the instrumented application

```bash
DD_SERVICE=lab-checkout DD_ENV=lab DD_VERSION=1.0 \
  .venv/bin/ddtrace-run .venv/bin/python app.py > app.log 2>&1 &
APP_PID=$!
echo "$APP_PID" > app.pid
```

```bash
sleep 3
cat app.log
curl -i http://127.0.0.1:5000/
```

### E. Generate sample traffic

```bash
for i in {1..15}; do
  curl -s -o /dev/null -w 'Checkout: %{http_code} in %{time_total}s\n' http://127.0.0.1:5000/checkout
  sleep 1
done
```

```bash
curl -i http://127.0.0.1:5000/error
```

Open **APM → Services → lab-checkout**. Select `env:lab` and the last 15 minutes. Inspect request count, latency and errors. Open a retained checkout trace and find `lab.checkout.work`.

| Endpoint | Expected response | Learning goal |
|---|---|---|
| `/` | 200 | Healthy request |
| `/checkout` | 200, about 250 ms or longer | Slow span |
| `/error` | 500 | Error investigation |

**Pass:** Find your service and inspect a trace. Sampling and account settings can affect which individual requests appear. Flask’s development server is for this local lab only.

Stop the app in the same shell after verifying it:

```bash
kill "$APP_PID"
```

## Lab 18 — Investigate an incident like a support engineer

**Ticket:** Customers report checkout delays. Reuse the CPU or Apache exercise on your lab host. Never restart all services without identifying the failing component.

| Stage | Action | Evidence |
|---|---|---|
| Detect | Read monitor and timestamp | Alert screenshot |
| Confirm | Test the endpoint | HTTP status and latency |
| Scope | Check affected host and service | Dashboard time range |
| Investigate | Compare CPU, memory, logs and traces | Process ID, log line or span |
| Resolve | Stop only the test process or restore Apache | Action taken |
| Verify | Repeat request and check monitor | HTTP 200 and recovery |
| Document | Record cause and prevention | Incident report |

### Linux investigation toolkit

```bash
date -u
uptime
free -h
df -h /
ps -eo pid,comm,%cpu,%mem --sort=-%cpu | head
sudo systemctl is-active httpd datadog-agent
sudo journalctl -u httpd --since '15 minutes ago' --no-pager
```

### Copy-ready incident report

```text
Incident ID: LAB-001
Title:
Start time (UTC):
Detection time (UTC):
Recovery time (UTC):
Affected host/service:
User impact:
Alert and threshold:
Evidence collected:
Confirmed root cause:
Corrective action:
Verification result:
Preventive action and owner:
```

Calculate recovery duration as recovery time minus incident start time. Distinguish observed symptoms from confirmed root cause.

## Lab 19 — Agent maintenance and troubleshooting

### Add consistent host tags

```bash
sudo nano /etc/datadog-agent/datadog.yaml
```

Merge these entries into the existing top-level `tags` list. Do not duplicate `tags` or erase other configuration.

```yaml
tags:
  - env:lab
  - team:application-support
  - project:datadog-training
```

```bash
sudo systemctl restart datadog-agent
sudo systemctl is-active datadog-agent
sudo datadog-agent configcheck
sudo datadog-agent status
```

Search for `env:lab` in Infrastructure. `configcheck` shows loaded integration configurations; it is not a substitute for checking service health.

### Troubleshooting reference

| Symptom | First check | Corrective action |
|---|---|---|
| Host missing | `sudo datadog-agent status` | Verify site, API key, DNS and outbound HTTPS |
| Agent will not start | `sudo journalctl -u datadog-agent -n 50 --no-pager` | Correct YAML indentation or restore backup |
| CPU alert never fires | Inspect idle CPU chart | Use **below 30**, not above 70, for idle CPU |
| Alert but no email | Inspect monitor event and recipients | Verify email and notification routing |
| Disk chart looks wrong | Inspect device tags | Filter to the correct filesystem |
| Apache logs missing | `sudo -u dd-agent head -n 1 /var/log/httpd/access_log` | Check ACL, log configuration and new requests |
| HTTP check fails | `curl -I http://127.0.0.1/datadog-lab.html` | Check Apache, file path and status code |
| Docker data missing | `id dd-agent` | Check approved socket access and restart Agent |
| Traces missing | `sudo ss -lntp` | Verify port 8126, tracer startup and APM settings |
| No data after stopping Agent | `systemctl is-active datadog-agent` | Restart Agent; missing data is not zero usage |

### Restore the original main configuration if necessary

Only use this rollback if Lab 12 created the backup and you want to discard subsequent main configuration changes. Integration files are separate.

```bash
sudo cp /etc/datadog-agent/datadog.yaml.pre-lab /etc/datadog-agent/datadog.yaml
sudo systemctl restart datadog-agent
sudo systemctl status datadog-agent --no-pager
```

## Lab 20 — Clean up safely

### A. Datadog console

1. Delete or mute only the lab monitors before stopping the Agent. Check for other monitors that may report missing data.
2. Remove the lab dashboard if no longer needed. Check usage and billing for enabled products.
3. Revoke a dedicated lab API key only after confirming no other host uses it. Never revoke a shared key.

### B. EC2 server

Let the timed tests finish or stop them using the lab-specific commands. If the Flask app is still running, verify its command before stopping the recorded PID.

```bash
ps -p "$(cat ~/dd-apm-lab/app.pid)" -o pid,args
```

Only if the displayed command is the lab’s `app.py` process:

```bash
kill "$(cat ~/dd-apm-lab/app.pid)"
```

If you completed Docker monitoring, remove the practice container:

```bash
sudo docker rm -f dd-lab-nginx
```

Remove the Docker group permission only if you added it in Lab 16:

```bash
sudo gpasswd -d dd-agent docker
```

Stop Datadog and disable automatic startup:

```bash
sudo systemctl disable --now datadog-agent
sudo systemctl is-active datadog-agent
sudo systemctl is-enabled datadog-agent
```

Expected: `inactive` and `disabled`. These status commands can return a nonzero exit code, which is expected here.

If keeping the lab VM, remove the two lab integration files and the practice page. Restore the original Agent configuration from Lab 19 if appropriate, but leave the Agent stopped if monitoring is no longer wanted.

```bash
sudo rm -f /etc/datadog-agent/conf.d/apache.d/lab-logs.yaml
sudo rm -f /etc/datadog-agent/conf.d/http_check.d/lab.yaml
sudo rm -f /var/www/html/datadog-lab.html
```

Remove only the ACL entries you added to the fresh host:

```bash
sudo setfacl -x u:dd-agent /var/log/httpd/access_log /var/log/httpd/error_log
sudo setfacl -x u:dd-agent /var/log/httpd
```

For a dedicated lab host only, stop Apache and Docker if no longer needed:

```bash
sudo systemctl disable --now httpd
sudo systemctl disable --now docker.service docker.socket
```

### C. AWS cleanup

Open **EC2 → Instances**, verify the instance ID and name, and terminate only the disposable lab server after saving your evidence. Check for retained EBS volumes, snapshots, reserved public IPs and unused lab security groups. Review AWS Billing. Stopping the Agent does not stop EC2 charges or cancel a Datadog subscription.

---

## Student submission checklist

- [ ] Record the operating system and baseline resource usage.
- [ ] Confirm the Agent is active and the host is visible.
- [ ] Capture the CPU alert and recovery timeline.
- [ ] Explain the difference between a percentage and a fraction.
- [ ] Show memory and disk changes without exhausting the server.
- [ ] Submit one dashboard with a host filter and time range.
- [ ] Find a 200 and a 404 in Apache access logs.
- [ ] Demonstrate Apache failure and recovery.
- [ ] Plot `lab.queue.depth`.
- [ ] Verify Docker monitoring if enabled.
- [ ] Inspect an APM trace and an HTTP 500 response if enabled.
- [ ] Submit an incident report with UTC timestamps.
- [ ] Confirm cleanup and redact all secrets from evidence.

## Interview questions and short answers

| Question | Answer |
|---|---|
| What is Datadog? | A monitoring and observability platform that helps teams correlate system and application data. |
| Why install an Agent? | To collect local metrics and configured application data and forward them to Datadog. |
| Is AWS integration mandatory for this lab? | No. The host Agent reports directly. AWS integration adds AWS service data and metadata. |
| What is the difference between a monitor and a dashboard? | A monitor evaluates a rule; a dashboard visualizes data. |
| Why use idle CPU for this test? | Busy CPU includes kernel work that user CPU alone can miss. |
| Why can CPU alerting take time? | Collection, ingestion and the evaluation window introduce delay. |
| Does no data mean zero usage? | No. The Agent, network or telemetry source could be unavailable. |
| What does a local HTTP check miss? | External DNS, public routing, client-side TLS and firewall problems. |
| Why use tags? | To filter and group telemetry by environment, service or owner. |
| What is a span? | One timed operation within a trace. |
| Why avoid unique customer IDs as custom metric tags? | They increase cardinality, cost and privacy risk. |
| Why is Docker socket access sensitive? | It can allow control over the host through Docker. |
| Does stopping Datadog terminate EC2? | No. They are separate systems. |

## Official references

- [Datadog Agent for Linux](https://docs.datadoghq.com/agent/supported_platforms/linux/)
- [Agent commands](https://docs.datadoghq.com/agent/configuration/agent-commands/)
- [System metrics](https://docs.datadoghq.com/integrations/system/)
- [Metric monitors](https://docs.datadoghq.com/monitors/types/metric/)
- [Apache integration](https://docs.datadoghq.com/integrations/apache/)
- [HTTP check](https://docs.datadoghq.com/integrations/http_check/)
- [DogStatsD](https://docs.datadoghq.com/developers/dogstatsd/)
- [Docker integration](https://docs.datadoghq.com/integrations/docker/)
- [Python application tracing](https://docs.datadoghq.com/tracing/trace_collection/automatic_instrumentation/dd_libraries/python/)

> **Rendering note:** Open this file on GitHub to render the Mermaid architecture and workflow diagrams. Plain-text editors show their editable source. UI labels may vary by account and product version. This workbook is a lab guide, not a record of a live execution.

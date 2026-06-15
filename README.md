# VMware vSphere vCenter Monitoring — Telegraf + InfluxDB 2 + Grafana

A step-by-step guide for collecting vCenter performance metrics with **Telegraf**, storing them in **InfluxDB 2**, and visualizing them in an existing **Grafana** instance.

---

## What are Telegraf and InfluxDB?

**Telegraf** is a lightweight, plugin-driven collector agent. It uses *input plugins* to gather metrics from a source (here, the vSphere API), and *output plugins* to forward them somewhere (here, InfluxDB). Think of it as a courier: it picks up data from vCenter on a schedule and drops it off at the database.

**InfluxDB** is a time-series database — purpose-built to store metrics stamped with a timestamp (CPU usage at 10:00, 10:01, 10:02 …). It's optimized for the kind of "value over time" data that monitoring produces, which makes it far more efficient than a general-purpose database for this use case.

**The data flow:**

```
vCenter (vSphere API) --> Telegraf --> InfluxDB 2 --> Grafana (dashboards)
```

---

## Prerequisites

- A dedicated Linux VM for the monitoring stack (keep it **off** the VCSA appliance).
- Root or `sudo` access.
- Network reachability from the VM to your vCenter FQDN over HTTPS (port 443).
- A vCenter read-only service account for monitoring (e.g. `monitoring@vsphere.local`).
- An existing Grafana instance.

**Versions used in this guide:**

| Component | Version |
|-----------|---------|
| InfluxDB  | 2.x (`influxdb2-2.9.1_linux_amd64`) |
| Telegraf  | `telegraf-1.37.1_linux_amd64` |

---

## Part 1 — Install InfluxDB 2

Download the binary from the official docs:
<https://docs.influxdata.com/influxdb/v2/install/?t=Linux#manually-download-and-install-the-influxd-binary>

### 1.1 Extract the archive

```bash
cd /tmp
tar -xvf influxdb2-2.9.1_linux_amd64.tar.gz
cd influxdb2-2.9.1_linux_amd64
```

You should see:

```
influxd
LICENSE
README.md
```

### 1.2 Install the binary

```bash
sudo cp influxd /usr/local/bin/
sudo chmod +x /usr/local/bin/influxd
```

### 1.3 Create a dedicated service user

```bash
sudo useradd -r -s /sbin/nologin influxdb
```

### 1.4 Create data and config directories

```bash
sudo mkdir -p /var/lib/influxdb2
sudo mkdir -p /etc/influxdb2

sudo chown -R influxdb:influxdb /var/lib/influxdb2
sudo chown -R influxdb:influxdb /etc/influxdb2
```

### 1.5 Create the systemd service

```bash
sudo vi /etc/systemd/system/influxdb.service
```

```ini
[Unit]
Description=InfluxDB 2
After=network.target

[Service]
User=influxdb
Group=influxdb
ExecStart=/usr/local/bin/influxd
Restart=always

[Install]
WantedBy=multi-user.target
```

### 1.6 Start and verify

```bash
sudo systemctl daemon-reload
sudo systemctl enable --now influxdb
sudo systemctl status influxdb

curl http://localhost:8086/health
```

> **Troubleshooting — service won't start:** the `influxdb` user needs a valid home directory it owns. Point it at the data directory:
>
> ```bash
> sudo usermod -d /var/lib/influxdb2 influxdb
> sudo chown -R influxdb:influxdb /var/lib/influxdb2
> sudo systemctl restart influxdb
> sudo systemctl status influxdb
> ```

### 1.7 Initial setup (organization, user, first bucket)

Complete the one-time InfluxDB setup either through the web UI at `http://<VM-IP>:8086` or via the `influx` CLI. This is where you define your **organization** name — you'll need it for the Telegraf config later.

> **Note:** the `influx` CLI is a *separate* binary from `influxd` and is downloaded independently if you prefer the command line over the UI.

---

## Part 2 — Install and Configure Telegraf

### 2.1 Extract the archive

```bash
cd /tmp
tar -xvf telegraf-1.37.1_linux_amd64.tar.gz
```

### 2.2 Install the binary

```bash
sudo cp telegraf-1.37.1/usr/bin/telegraf /usr/local/bin/
sudo chmod +x /usr/local/bin/telegraf
```

### 2.3 Create directories

```bash
sudo mkdir -p /etc/telegraf
sudo mkdir -p /var/log/telegraf
```

### 2.4 Create the InfluxDB bucket and write token

A **bucket** stores your time-series data; a **token** authorizes Telegraf to write to it. Create both before writing the config so you can paste in the real values.

```bash
# Create a bucket
influx bucket create --name <bucket-name>

# Create a write-scoped token for Telegraf
influx auth create \
  --description "Telegraf write token" \
  --write-bucket "<your-bucket-id-or-name>"
```

Keep the generated **token**, **bucket name**, and your **organization** name handy for the next step.

### 2.5 Create the Telegraf config

```bash
sudo vi /etc/telegraf/telegraf.conf
```

```toml
[agent]
  interval = "10s"
  round_interval = true
  metric_batch_size = 1000
  metric_buffer_limit = 10000

# ---------- OUTPUT: InfluxDB 2 ----------
[[outputs.influxdb_v2]]
  urls = ["http://localhost:8086"]
  token = "GENERATED_TOKEN"
  organization = "My-Org"
  bucket = "GENERATED_BUCKET_NAME"

# ---------- INPUT: vSphere / vCenter ----------
[[inputs.vsphere]]
  vcenters = ["https://VCENTER_FQDN/sdk"]
  username = "monitoring@vsphere.local"
  password = "PASSWORD"
  insecure_skip_verify = true
  interval = "60s"

  vm_metric_include = [
    "cpu.usage.average",
    "mem.usage.average"
  ]

# ---------- INPUT: local host metrics (optional) ----------
[[inputs.cpu]]
  percpu = true
  totalcpu = true
  collect_cpu_time = false
  report_active = true

[[inputs.mem]]

[[inputs.disk]]

[[inputs.system]]
```

> **Tips**
> - Use a dedicated read-only vCenter **service account** for `username`, never a personal admin login.
> - `vm_metric_include` accepts many more counters. For the full list of vSphere metrics and recommended dashboards, see:
>   <https://www.influxdata.com/integrations/vsphere-grafana/>
> - Validate the config before starting the service: `telegraf --config /etc/telegraf/telegraf.conf --test`

### 2.6 Create the Telegraf systemd service

```bash
sudo vi /etc/systemd/system/telegraf.service
```

```ini
[Unit]
Description=Telegraf
After=network.target

[Service]
ExecStart=/usr/local/bin/telegraf --config /etc/telegraf/telegraf.conf
Restart=always

[Install]
WantedBy=multi-user.target
```

### 2.7 Start and verify

```bash
sudo systemctl daemon-reload
sudo systemctl enable --now telegraf
sudo systemctl status telegraf
```

Confirm data is flowing into InfluxDB by checking your bucket in the InfluxDB UI (Data Explorer), or watch the Telegraf logs in `/var/log/telegraf`.

---

## Part 3 — Grafana Integration

Grafana can query InfluxDB 2 using either **InfluxQL** (the classic `Database` mode) or **Flux**. This deployment uses **InfluxQL / Database mode**, which requires a DBRP mapping so the InfluxQL "database" name points to your InfluxDB 2 bucket:

```bash
# Map an InfluxQL database name (e.g. "vmware") to your bucket
influx v1 dbrp create \
  --db vmware \
  --bucket-id <your-bucket-id> \
  --default
```

Then add the data source in Grafana:

1. Go to **Connections → Data sources → Add data source → InfluxDB**.
2. Set **Query language** to **InfluxQL**.
3. Configure the connection:
   - **URL:** `http://<influxdb-host>:8086`
   - **Database:** `vmware` (the DBRP database name mapped above)
   - **User:** leave blank when authenticating with a token
   - **Password:** your InfluxDB token (use the **Reset** button to set/replace it)
   - **HTTP Method:** `GET`
   - **Min time interval:** `10s` (match the Telegraf agent interval)
   - **Max series:** `1000`
4. Click **Save & Test**. A successful connection reports the measurements found in the bucket:

![Grafana InfluxDB data source working — 18 measurements found](images/grafana-datasource-success.jpeg)

5. Build a dashboard, or import a community vSphere dashboard from the InfluxData integration page linked above.

> **Alternative — Flux mode:** if you prefer Flux, set **Query language** to **Flux** and provide your **Organization**, **Token**, and **Default Bucket** instead of the `Database` field. No DBRP mapping is required in that case.

---

## Result

vCenter metrics are now collected by Telegraf every 60 seconds, stored in InfluxDB 2, and visualized in Grafana dashboards.

```
vCenter --> Telegraf --> InfluxDB 2 --> Grafana ✅
```

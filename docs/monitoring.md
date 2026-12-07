# Monitoring

Two complementary layers:

| Layer | Tool | Answers |
|---|---|---|
| Metrics | Prometheus + Grafana | *How* is the system doing? CPU, RAM, disk, network, per container, over 30 days |
| Availability | Uptime Kuma + ntfy | *Is* each service up right now? Phone push within ~3 minutes of an outage |

## Metrics pipeline

```mermaid
flowchart LR
    NE["Node Exporter<br/>on PVE host :9100"] --> P["Prometheus<br/>CT107 :9090"]
    API["Proxmox API :8006"] --> X["pve-exporter<br/>CT109 :9221"] --> P
    G["Grafana<br/>CT108 :3000"] -- PromQL --> P
```

| Component | Where | Resources |
|---|---|---|
| Node Exporter | Proxmox host (`apt install prometheus-node-exporter`) | ~20 MB RAM |
| Prometheus | LXC, Debian 13 | 2 GB RAM, 4 GB disk |
| Grafana | LXC, Debian 13 | 512 MB RAM, 4 GB disk |
| PVE exporter | LXC, Debian 13 | 512 MB RAM, 2 GB disk |

Total footprint: roughly 10 GB disk and under 3 GB RAM.

### Configuration in this repo

- [`config/prometheus/prometheus.yml`](../config/prometheus/prometheus.yml): scrape jobs for Prometheus itself, the host, all guests (via the exporter, using relabelling to pass the target as a URL parameter) and Grafana. 30 s interval.
- [`config/prometheus/systemd/override.conf`](../config/prometheus/systemd/override.conf): a systemd drop-in that limits retention to **30 days or 2 GB**, whichever comes first. Using a drop-in instead of editing the unit means community-script updates don't overwrite it.
- [`config/pve-exporter/pve.example.yml`](../config/pve-exporter/pve.example.yml): exporter credentials template. The real file stays on the container.

### Read-only API token

The exporter authenticates with a dedicated user that can read but never change anything:

```bash
pveum user add monitoring@pve
pveum acl modify / --users monitoring@pve --roles PVEAuditor
pveum user token add monitoring@pve prometheus --privsep 0
```

### Dashboards

- [10347 · Proxmox via Prometheus](https://grafana.com/grafana/dashboards/10347): every guest's CPU, memory, disk and network.
- [1860 · Node Exporter Full](https://grafana.com/grafana/dashboards/1860): the physical host in detail.

### Verification

- `http://192.168.1.160:9090/targets` shows all four jobs as **UP**.
- After a week, `du -sh /var/lib/prometheus` stays below 2 GB.

## Uptime and alerting

Uptime Kuma (CT110) runs an HTTP check against every service every 60 seconds, with 2 retries to avoid alerting on a single hiccup. Endpoints use each app's health route where one exists (`/ping`, `/health`, `/-/healthy`, `/api/health`). The full list is in [`config/uptime-kuma/monitors.yml`](../config/uptime-kuma/monitors.yml).

Notifications go through [ntfy](https://ntfy.sh) to my phone. The topic name is long and random, because anyone who knows an ntfy topic can read it.

**Tested failure:** `pct stop 105` (Lidarr) produces a "down" push within about 3 minutes, `pct start 105` an "up" message.

A public-style status page (slug `homelab`) also feeds the Homarr dashboard.

## Next steps

- Grafana alert rule for root filesystem above 85 %.
- Include CT107 to CT110 in the backup job once backups are set up.

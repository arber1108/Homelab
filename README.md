# Homelab

[![lint](https://github.com/arber1108/homelab/actions/workflows/lint.yml/badge.svg)](https://github.com/arber1108/homelab/actions/workflows/lint.yml)
![Proxmox VE 9.2](https://img.shields.io/badge/Proxmox_VE-9.2-E57000?logo=proxmox&logoColor=white)
![Debian 13](https://img.shields.io/badge/Debian-13-A81D33?logo=debian&logoColor=white)
![Prometheus](https://img.shields.io/badge/Prometheus-E6522C?logo=prometheus&logoColor=white)
![Grafana](https://img.shields.io/badge/Grafana-F46800?logo=grafana&logoColor=white)
![Tailscale](https://img.shields.io/badge/Tailscale-242424?logo=tailscale&logoColor=white)
![Bash](https://img.shields.io/badge/Bash-4EAA25?logo=gnubash&logoColor=white)

A self-hosted infrastructure running on a single mini PC: **12 service containers** on Proxmox VE, full **metrics and uptime monitoring** with phone alerts, **zero open ports** thanks to a Tailscale subnet router, and a small **automation tool** that spins up disposable test environments in seconds.

This repository is the documentation, configuration and tooling for that setup. It is where I practise the things I want to do professionally: Linux administration, virtualisation, networking, observability and automation.

---

## Highlights

| | |
|---|---|
| **Virtualisation** | Proxmox VE 9.2 on bare metal, every service isolated in its own unprivileged LXC container |
| **Observability** | Prometheus + Grafana + Proxmox exporter + Node Exporter, with 30-day retention capped at 2 GB |
| **Alerting** | Uptime Kuma checks 11 endpoints every 60 s and pushes outages to my phone via ntfy |
| **Secure remote access** | Tailscale subnet router, no port forwarding, Proxmox root protected with TOTP 2FA |
| **Least privilege** | Monitoring and dashboard use dedicated read-only API tokens (`PVEAuditor` role) |
| **Automation** | [`testbox`](scripts/testbox): a Bash CLI that clones throwaway Debian containers from a template and auto-deletes them after a TTL |
| **CI** | GitHub Actions run ShellCheck, yamllint and gitleaks on every push |

## Architecture

```mermaid
flowchart LR
    subgraph Remote["Anywhere"]
        Phone["📱 Phone / Laptop<br/>(Tailscale client)"]
    end

    subgraph LAN["Home LAN · 192.168.1.0/24"]
        Router["Router<br/>.1"]

        subgraph PVE["Proxmox VE 9.2 · HP EliteDesk 800 G4 Mini · .147"]
            TS["Tailscale<br/>subnet router"]
            NE["Node Exporter :9100"]

            subgraph Media["Media stack"]
                JF["Jellyfin<br/>CT100 · .150"]
                SAB["SABnzbd<br/>CT101 · .151"]
                PR["Prowlarr<br/>CT102 · .152"]
                RA["Radarr<br/>CT103 · .153"]
                SO["Sonarr<br/>CT104 · .154"]
                LI["Lidarr<br/>CT105 · .155"]
                SE["Seerr<br/>CT106 · .156"]
            end

            subgraph Obs["Observability"]
                PROM["Prometheus<br/>CT107 · .160"]
                GRAF["Grafana<br/>CT108 · .161"]
                PVEX["PVE Exporter<br/>CT109 · .162"]
                UK["Uptime Kuma<br/>CT110 · .163"]
            end

            HOM["Homarr dashboard<br/>CT111 · .164"]
            TB["Test boxes<br/>CT900 template → CT901-999"]
        end
    end

    Phone -- "WireGuard (Tailscale)" --> TS
    TS --> LAN
    PROM -- scrape --> NE
    PROM -- scrape --> PVEX
    PVEX -- "API (read-only token)" --> PVE
    GRAF -- query --> PROM
    UK -- "HTTP checks" --> Media
    UK -- "push alerts" --> Phone
    HOM -- "API keys" --> Media
    PR --> RA & SO & LI
    RA & SO & LI --> SAB
    SE --> RA & SO
```

## Hardware

| Component | Spec |
|---|---|
| Host | HP EliteDesk 800 G4 Mini |
| Memory | 32 GB RAM |
| Storage | 256 GB NVMe (root + `local-lvm` thin pool), larger data disk planned |
| Hypervisor | Proxmox VE 9.2 (Debian 13 based) |

## Services

| CT | Service | Purpose | Port |
|---|---|---|---|
| 100 | Jellyfin | Media server | 8096 |
| 101 | SABnzbd | Download client | 7777 |
| 102 | Prowlarr | Indexer manager | 9696 |
| 103 | Radarr | Movie library automation | 7878 |
| 104 | Sonarr | TV library automation | 8989 |
| 105 | Lidarr | Music library automation | 8686 |
| 106 | Seerr | Media request portal | 5055 |
| 107 | Prometheus | Metrics time-series database | 9090 |
| 108 | Grafana | Dashboards | 3000 |
| 109 | prometheus-pve-exporter | Proxmox API → Prometheus metrics | 9221 |
| 110 | Uptime Kuma | Uptime checks and alerting | 3001 |
| 111 | Homarr | Start page with live widgets | 7575 |
| 900 | Debian 13 template | Base for disposable test boxes | – |
| host | Node Exporter, Tailscale | Host metrics, remote access | 9100 |

All containers are unprivileged Debian LXCs with static IPs, installed with the [Proxmox VE community scripts](https://community-scripts.github.io/ProxmoxVE/) and updated in place with each script's `update` command. Media lives on the host under `/srv/data` and is bind-mounted into the containers as `/data`.

## Repository layout

```
.
├── config/
│   ├── cron.d/testbox              # reaper job for expired test boxes
│   ├── prometheus/prometheus.yml   # scrape config (host, guests, Grafana)
│   ├── prometheus/systemd/         # retention drop-in (30 d / 2 GB)
│   ├── pve-exporter/               # exporter config template (no secrets)
│   └── uptime-kuma/monitors.yml    # monitored endpoints
├── docs/
│   ├── adr/                        # architecture decision records
│   ├── monitoring.md
│   ├── remote-access.md
│   ├── dashboard.md
│   └── testbox.md
├── scripts/testbox                 # disposable-container CLI
└── .github/workflows/lint.yml      # ShellCheck, yamllint, gitleaks
```

## Featured: `testbox`

Need a clean Linux box to try something? One command:

```console
root@pve:~# testbox new -t 1
Cloning CT 900 -> CT 901 (test901) ...

  CT 901  test901  192.168.1.87
  ssh root@192.168.1.87      or   pct enter 901
  auto-delete in 1h (testbox reap)
```

- Linked clones of a minimal Debian 13 template, so a new box takes seconds and a few MB of disk.
- Fresh SSH host keys and machine-id per clone (no duplicate DHCP leases or fingerprint warnings).
- **Safety by design:** it only ever touches IDs 901–999 that also carry the `testbox` tag, so production containers are unreachable.
- A cron job reaps boxes once their TTL expires.

Details: [docs/testbox.md](docs/testbox.md)

## Design decisions

Short write-ups of the trade-offs behind the setup:

- [ADR 001: LXC containers instead of Docker](docs/adr/001-lxc-over-docker.md)
- [ADR 002: Monitoring as separate LXCs with read-only tokens](docs/adr/002-monitoring-stack.md)
- [ADR 003: Tailscale subnet router instead of port forwarding](docs/adr/003-remote-access-tailscale.md)

## Roadmap

- [x] Media stack in isolated LXCs
- [x] Prometheus + Grafana monitoring
- [x] Uptime Kuma with phone alerts
- [x] Homarr dashboard
- [x] Disposable test environments (`testbox`)
- [ ] Automated backups (Proxmox Backup Server or `vzdump` to external disk)
- [ ] AdGuard Home for network-wide DNS filtering
- [ ] Nginx Proxy Manager with internal TLS and hostnames
- [ ] Grafana alert rules (disk > 85 %, host temperature)
- [ ] n8n workflows (e.g. trigger `testbox` via SSH)
- [ ] Larger storage (2 TB SSD / 8 TB HDD)

## Skills practised

`Linux (Debian)` · `Proxmox VE / LXC` · `Bash scripting` · `Networking (subnets, DHCP, static addressing, WireGuard)` · `Prometheus & PromQL` · `Grafana` · `systemd` · `cron` · `REST APIs & token auth` · `Least-privilege access control` · `GitHub Actions CI` · `Technical documentation`

---

<sub>IP addresses in this repo are private RFC 1918 addresses on my home LAN and are not reachable from the internet. No credentials, tokens or keys are committed.</sub>

# Homarr dashboard

[Homarr](https://homarr.dev) (CT111, `192.168.1.164:7575`) is the start page for the whole lab: one tile per service plus live widgets fed by each app's API.

| Widget | Source | Shows |
|---|---|---|
| Calendar | Sonarr, Radarr, Lidarr | Upcoming episodes, films and albums |
| Downloads | SABnzbd | Queue, speed, pause button |
| Media server | Jellyfin | Who is streaming what |
| Media requests | Seerr | Open requests with approve button |
| Indexer manager | Prowlarr | Indexer health |
| Health monitoring | Proxmox | CPU, RAM and disk for host and every container |
| Uptime Kuma | Uptime Kuma status page | State of all monitors |

## Integration notes

- Each *arr app and SABnzbd authenticates with its own API key.
- Proxmox uses a dedicated read-only token `homarr@pve!homarr` with the `PVEAuditor` role, so the dashboard cannot change anything on the host. Homarr is told to trust the self-signed Proxmox certificate.
- Uptime Kuma is read through its status page (slug `homelab`), no key needed.
- Grafana stays a link tile; embedding panels would require anonymous access, which isn't worth the trade-off.

## Install

```bash
bash -c "$(curl -fsSL https://raw.githubusercontent.com/community-scripts/ProxmoxVE/main/ct/homarr.sh)"
```

Advanced install, CT 111, 2 cores, 2 GB RAM, 8 GB disk, static IP `192.168.1.164/24`. Updates: run `update` inside the container after taking a snapshot.

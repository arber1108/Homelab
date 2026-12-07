# ADR 003: Tailscale subnet router instead of port forwarding

**Status:** accepted · **Date:** 2026-11

## Context

I want to reach Jellyfin, the dashboards and the Proxmox UI from outside home. Options: forward ports on the router (optionally behind a reverse proxy), a self-hosted WireGuard server, or Tailscale.

## Decision

Run Tailscale on the Proxmox host and advertise `192.168.1.0/24` as a subnet route. No ports are forwarded.

## Consequences

- No public attack surface; only authenticated devices on my tailnet can reach the LAN.
- Works behind CGNAT and without a static public IP.
- Every service is reachable by its LAN IP, so no per-service configuration.
- Depends on Tailscale's coordination service; the data path is still direct WireGuard where possible.
- Hostnames and TLS for internal services are still open: Nginx Proxy Manager is on the roadmap.

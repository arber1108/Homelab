# ADR 002: Monitoring as separate LXCs with read-only tokens

**Status:** accepted · **Date:** 2026-11-20

## Context

I already had a Docker Compose monitoring stack from a university cloud module (Prometheus, Grafana, Node Exporter, cAdvisor). It was designed for one Docker host. On Proxmox there are three options: run that compose file in a Docker LXC, run it in a VM, or run each component natively.

## Decision

Run Prometheus, Grafana and prometheus-pve-exporter as three community-script LXCs, Node Exporter as an apt package directly on the Proxmox host, and authenticate the exporter with a dedicated `PVEAuditor` API token. Uptime Kuma (separate LXC) covers availability, with ntfy for push alerts.

## Consequences

- Consistent with [ADR 001](001-lxc-over-docker.md); no Docker needed.
- cAdvisor is dropped: the PVE exporter already provides per-guest metrics, which is what matters here.
- The useful parts of the old stack carry over: scrape config ideas, a storage cap, and dashboard JSON.
- Prometheus retention is capped at 30 d / 2 GB via a systemd drop-in to protect a small disk.
- The monitoring user cannot modify anything, so a compromised exporter cannot stop or delete guests.

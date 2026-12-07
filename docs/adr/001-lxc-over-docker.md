# ADR 001: LXC containers instead of Docker

**Status:** accepted · **Date:** 2026-11

## Context

All services run on one Proxmox host. The common alternatives are a single VM (or LXC) running Docker Compose, or one LXC per service.

## Decision

Run each service in its own unprivileged Debian LXC, installed with the Proxmox VE community scripts.

## Consequences

**Pros**
- Each service is visible and manageable in Proxmox on its own: start/stop, snapshots, backups, resource limits, per-guest metrics in Grafana.
- A broken update affects one container and can be rolled back from a snapshot.
- No nested container runtime inside a VM, so less overhead on a 32 GB machine.
- Every service updates the same way (`update` inside the container).

**Cons**
- More guests to keep patched than a single Docker host.
- No declarative compose file; the configuration lives in this repo's docs and config files instead.
- Some apps only ship Docker images; those will go into a dedicated Podman/Docker VM (on the roadmap).

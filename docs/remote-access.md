# Remote access and security

## Network

- Single flat LAN `192.168.1.0/24`, gateway `.1`.
- Proxmox host on `.147`, services on fixed addresses `.150` to `.164`, reserved on the router.
- Disposable test boxes use DHCP so they can never collide with a fixed address.

## Tailscale subnet router

Instead of exposing anything to the internet, Tailscale runs on the Proxmox host and advertises the whole LAN:

```bash
tailscale up --advertise-routes=192.168.1.0/24
```

After approving the route in the Tailscale admin console, any of my devices with Tailscale enabled (and "use subnet routes" on) can open `http://192.168.1.150:8096` and so on, exactly as if at home.

**Result:** zero port forwards on the router, no public attack surface, and traffic is end-to-end encrypted with WireGuard.

## Hardening

| Measure | Detail |
|---|---|
| No inbound ports | Router forwards nothing; remote access only over Tailscale |
| 2FA | Proxmox `root@pam` login protected with TOTP |
| Unprivileged containers | Every LXC runs unprivileged, so container root is not host root |
| Least-privilege tokens | Prometheus exporter and Homarr each have their own `PVEAuditor` (read-only) API token |
| Blast-radius limits in tooling | `testbox` refuses to touch any container outside IDs 901–999 or without the `testbox` tag |
| Secrets stay out of git | `.gitignore` for credential files, gitleaks in CI, example files use placeholders |

# testbox: disposable test containers

A one-command way to get a clean Debian 13 machine for experiments, and to make sure it disappears afterwards.

```console
testbox new               # clone the template, start it, print the IP; auto-delete after 4 h
testbox new -t 0 -n web   # named "web", kept until removed
testbox ls                # ID, status, name, IP, expiry
testbox rm 901 902        # remove specific boxes
testbox rm all            # remove every test box
testbox reap              # delete expired boxes (run by cron)
```

Source: [`scripts/testbox`](../scripts/testbox) · Cron: [`config/cron.d/testbox`](../config/cron.d/testbox)

## How it works

```mermaid
sequenceDiagram
    participant U as root@pve
    participant T as testbox
    participant P as pct / Proxmox
    U->>T: testbox new -t 1
    T->>P: find first free ID in 901-999
    T->>P: pct clone 900 → 901 (linked clone)
    T->>P: pct set 901 --tags testbox
    T->>T: write /var/lib/testbox/901.expires
    T->>P: pct start 901, poll for DHCP IP
    T-->>U: CT 901 · 192.168.1.87 · auto-delete in 1h
    Note over T,P: every 10 min cron runs "testbox reap"
    T->>P: stop + destroy boxes past their expiry
```

### The template (CT 900)

- Debian 13 standard image, 1 core, 512 MB RAM, 4 GB disk on `local-lvm`, DHCP, unprivileged, nesting on.
- Preinstalled: `curl`, `nginx`, `python3`, `htop`, my SSH public key.
- A oneshot systemd unit regenerates SSH host keys on first boot of each clone.
- Before templating, host keys are deleted and `/etc/machine-id` is emptied, so clones never share an identity (shared machine-ids lead to identical DHCP leases).

Linked clones share the template's blocks on the LVM thin pool, so a fresh box costs only a few MB until you write to it.

### Safety

Destructive commands go through `is_testbox`, which requires **both**:

1. the ID is inside the 901–999 range, and
2. the container carries the `testbox` tag.

Anything else is skipped with a message, so a typo like `testbox rm 103` cannot delete Radarr.

### Design choices

| Choice | Why |
|---|---|
| Bash, no dependencies | Runs on any Proxmox host as-is |
| `set -euo pipefail` and ShellCheck-clean | Fail fast, no silent errors; checked in CI |
| DHCP by default | No IP planning, no collisions with fixed addresses; static mode is a one-line config change |
| Expiry stored as a file per box | Survives reboots, trivially inspectable, no database |
| ID detection via `/etc/pve/nodes/*/` | Covers both LXCs and VMs, across cluster nodes |

## Refreshing the template

Build the new template next to the old one (`pct clone 900 899 --full 1`), upgrade and clean it, `pct template 899`, then point `TEMPLATE=` at 899. Delete 900 once no linked clones depend on it.

## Future: triggering from n8n

The plan is an n8n SSH node that runs `testbox new -t 1` and parses the IP from the output. This keeps the script's range-and-tag guard in place, which a raw Proxmox API token with `VM.PowerMgmt` on `/` would not.

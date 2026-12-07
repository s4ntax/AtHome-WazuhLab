# 04. Wazuh server

**Goal:** Stand up a SIEM/XDR that I can ingest endpoint and network data into, write detections for, and investigate in.

## VM sizing

Vendor guidance for a quickstart (single-host) deployment at 1 to 25 agents is 4 vCPU, 8 GiB RAM, and 50 GB of storage for 90 days of data. I used more disk to leave headroom.

| Setting | Value |
|---|---|
| OS | Ubuntu Server 26.04.1 LTS (see the note below) |
| CPU | 4 cores, type `host` |
| RAM | 8192 MB, ballooning off |
| Disk | 100GB, SCSI, `local-lvm`, discard and SSD emulation on |
| Network | VirtIO on `vmbr0` |
| Guest agent | `qemu-guest-agent` installed |
| Address | `10.0.50.43`, reserved in Omada |

## OS support note

Ubuntu 26.04 was not on the vendor's list of supported operating systems when I built this. I found independent reports of the all-in-one installer running on 26.04 with a warning about an unlisted OS, and decided to try it with a snapshot as the fallback. If the install had failed, the plan was to rebuild on Ubuntu 24.04 LTS, which is supported. See [troubleshooting 06](../troubleshooting/06-wazuh-unsupported-os.md) and [ADR 0002](decisions/0002-wazuh-first.md).

## Build steps

1. Created the VM, installed Ubuntu Server, enabled OpenSSH, installed no extra snaps.
2. Installed my SSH public key and disabled password authentication on the VM (see [troubleshooting 05](../troubleshooting/05-ssh-key-rejected-username-case.md)).
3. `apt update && apt upgrade`, installed and enabled `qemu-guest-agent`, rebooted.
4. Took a Proxmox snapshot, `ubuntu-clean`, as the rollback point.
5. Downloaded the Wazuh installation assistant for the 4.14 branch, read it, and ran the all-in-one install (`-a`). I stayed on the stable 4.x branch rather than the 5.0 release candidate.
6. Saved the generated `admin` password to a password manager.
7. Logged into the dashboard at `https://10.0.50.43` (self-signed certificate warning expected).
8. Snapshotted again, `wazuh-installed`, and ran a vzdump backup to `hdd1tb`.

## Verification

- `systemctl status wazuh-indexer wazuh-manager wazuh-dashboard` shows all three active.
- Dashboard loads and agents appear (see [05](05-wazuh-agents.md)).

## Capacity planning (to fill in after a week of data)

| Metric | Measured |
|---|---|
| Daily alert volume | _TBD_ |
| Index growth per day | _TBD_ |
| Disk used after 7 days | _TBD_ |
| Retention policy chosen | _TBD_ |

Plan: measure first, then set an index lifecycle policy in the indexer to delete after a chosen number of days. Do not guess retention up front.

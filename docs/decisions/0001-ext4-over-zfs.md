# ADR 0001: ext4 (LVM-thin) instead of ZFS for the Proxmox boot disk

**Status:** Accepted, 2026-12-06

## Context
One 512GB NVMe and 32GB of RAM. The main workload is a SIEM, whose indexer is memory-hungry.

## Decision
Install Proxmox on **ext4 with LVM-thin**.

## Consequences
- ZFS's ARC cache would compete with the SIEM for RAM, and a single-disk ZFS pool gives up most of its redundancy benefits anyway.
- LVM-thin still supports snapshots, which the lab relies on for rollback.
- Gives up ZFS features (checksumming, send/receive replication). Acceptable for a single-node lab; backups go to `hdd1tb` and periodically to the NAS.
- Revisit if the host gets more RAM and a second disk.

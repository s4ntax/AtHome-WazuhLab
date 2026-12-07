# 01. Proxmox install

**Date:** 2026-12-06
**Goal:** Replace Windows on a spare workstation with Proxmox VE on bare metal, so the whole machine is available to VMs.

## Before wiping

1. Took a full-system image with **Veeam Agent for Microsoft Windows (Free)**, backing up the "Entire computer" to an NTFS partition on an external SSD.
2. Created Veeam recovery media on a USB stick.
3. Verified the backup by browsing it for files, and by booting the recovery media to confirm it listed the restore point (without restoring).
4. Copied the backup folder to a second external drive and compared sizes.
5. Noted BIOS settings that would need reverting for a Windows restore (SATA mode, see below).

Lesson: an unverified backup is not a backup, and a restore onto this hardware may need the original BIOS storage mode.

## Installer media

- Downloaded the Proxmox VE ISO and verified its SHA256 against the value on the vendor's downloads page.
- Wrote it to a USB stick with balenaEtcher. A separate stick from the Veeam recovery media, so neither was overwritten.

## BIOS changes (Dell OptiPlex 7060)

| Setting | Change | Why |
|---|---|---|
| SATA Operation | RAID On to **AHCI** | The installer could not see the NVMe in RAID mode. See [troubleshooting 01](../troubleshooting/01-nvme-not-detected-raid-mode.md) |
| Virtualization (VT-x) | Enabled | Required for KVM |
| VT for Direct I/O (VT-d) | Enabled | Device passthrough if needed later |
| Boot mode | UEFI | |

## Install choices

| Choice | Value | Reason |
|---|---|---|
| Target disk | 512GB NVMe | Fast VM storage |
| Filesystem | **ext4** (LVM-thin) | ZFS wants a lot of RAM for cache; RAM is reserved for the SIEM. See [ADR 0001](decisions/0001-ext4-over-zfs.md) |
| Management NIC | Onboard Intel NIC | |
| Management IP | Static, `10.0.50.51/24`, gateway `10.0.50.1` | Outside the DHCP range |
| Other drives | Unplugged during install | So the installer could not select or wipe them |

## After install

1. Logged into the web UI at `https://<host>:8006` as `root` (realm: Linux PAM).
2. Disabled the **enterprise** apt repositories (`pve-enterprise`, `ceph` enterprise) and enabled **no-subscription**. See [troubleshooting 02](../troubleshooting/02-enterprise-repo-update-errors.md).
3. Refreshed, upgraded, and rebooted.
4. Wiped the 1TB HDD, created an ext4 **Directory** storage named `hdd1tb`, and set its content types to ISO images, container templates, and VZDump backups. VM disks stay on NVMe.
5. Uploaded Ubuntu Server and VirtIO driver ISOs.

## Verification

- Web UI reachable and `pveversion` recorded.
- `timedatectl` reports a synchronized clock (accurate timestamps matter for log correlation later).
- Both storages visible under the node.

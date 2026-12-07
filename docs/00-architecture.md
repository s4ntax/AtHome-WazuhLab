# Architecture

## Hardware

| Role | Hardware |
|---|---|
| Hypervisor | Dell OptiPlex 7060, Intel Core i7 (8th gen, vPro), 32GB DDR4 |
| Boot and VM storage | 512GB NVMe (`local-lvm`, ext4 + LVM-thin) |
| Bulk storage | 1TB HDD (`hdd1tb`, ext4): ISOs, templates, backups |
| Router | TP-Link ER605 v2 |
| Switching | TL-SG108PE (PoE, main), TL-SG105E (desk extension) |
| Wireless | Omada EAP653, EAP245, EAP225, managed by an OC300 |

## As built

```mermaid
flowchart TB
    Internet((Internet)) --- ER605[ER605]
    ER605 --- SW[SG108PE]
    SW --- APs[3x Omada APs]
    SW --- NAS[NAS]
    SW --- SW2[SG105E at desk]
    SW2 --- PC[Main desktop]
    SW --- PVE[Proxmox 10.0.50.51]
    PVE --- AG[AdGuard LXC<br/>10.0.50.53]
    PVE --- WZ[Wazuh VM<br/>10.0.50.43]
    PC -. Wazuh agent .-> WZ
```

Network: single LAN, `10.0.50.0/24`, gateway `10.0.50.1`. DHCP hands out AdGuard (`10.0.50.53`) as primary DNS and the router as secondary.

### Proxmox storage

| Storage | Backing | Holds |
|---|---|---|
| `local-lvm` | NVMe, LVM-thin | VM and container disks (fast) |
| `local` | NVMe | Proxmox host files |
| `hdd1tb` | 1TB HDD, ext4 directory | ISOs, CT templates, vzdump backups |

The SIEM's live index stays on NVMe. A spinning disk is a poor fit for an indexer's small random writes.

### Proxmox networking

- `vmbr0`: management and VM traffic, bridged to the onboard NIC
- `vmbr1` (planned): isolated bridge for the attack lab, no physical port, no route to the LAN

### Resource plan (32GB RAM)

| Workload | RAM |
|---|---|
| Proxmox host | ~4GB |
| Wazuh server VM | 8GB |
| AdGuard LXC | 512MB |
| Lab VMs (DC, Windows 11, Kali) | ~4GB each, powered on only during exercises |

## Planned: packet capture sensor

Full packet visibility needs a mirror port, and the mirror destination must be on the same switch as the mirrored source. The plan is a **separate small-form-factor sensor** (a mini PC) running Suricata, connected to a SPAN/mirror port on the SG108PE that mirrors the router uplink in both directions. Alerts and metadata forward to the Wazuh server.

```mermaid
flowchart LR
    ER605[ER605] -- uplink, mirrored --> SW[SG108PE]
    SW -- mirror destination --> Sensor[Sensor mini PC<br/>Suricata, no IP on capture NIC]
    Sensor -- alerts --> WZ[Wazuh VM]
```

Known blind spot: traffic between two devices on the same downstream switch never crosses the uplink, so it is not captured unless that port is also mirrored.

Why a separate sensor: see [ADR 0003](decisions/0003-separate-capture-sensor.md).

# Home SOC Lab

A home security operations lab built on a single Proxmox host. The goal is to operate a detection pipeline the way a small SOC does: collect logs, see DNS and network activity, write detections, investigate alerts, and document what happened.

Everything in this repo uses free or open-source software. All build steps, decisions, and troubleshooting notes are written from the actual build, including the things that went wrong.

> **Status:** Phase 1 (virtualization, DNS visibility, SIEM, first agents) is built. Phase 2 (network capture, detection engineering, attack lab) is planned. See the [roadmap](docs/roadmap.md).

## Architecture at a glance

```mermaid
flowchart LR
    Internet((Internet)) --- ER605[ER605 router]
    ER605 --- SW[TL-SG108PE switch]
    SW --- AP[Omada APs]
    SW --- PVE
    subgraph PVE[Proxmox VE host]
        AG[AdGuard Home<br/>LXC, DNS logging]
        WZ[Wazuh server<br/>VM, SIEM]
    end
    PC[Windows desktop<br/>Wazuh agent] --> WZ
    Clients[LAN clients] -- DNS queries --> AG
    AG -- upstream, encrypted --> Internet
```

Full detail, including the planned packet-capture sensor, is in [docs/00-architecture.md](docs/00-architecture.md).

## What's built so far

| Component | State | Notes |
|---|---|---|
| Proxmox VE on bare metal (Dell OptiPlex 7060) | Built | ext4 on NVMe, 1TB HDD as bulk storage |
| Host hardening (named admin, TOTP, SSH keys only) | Built | [docs/02](docs/02-proxmox-hardening.md) |
| AdGuard Home (LXC) | Built | Network-wide DNS, per-client query logs |
| Wazuh all-in-one (VM) | Built | Indexer, manager, dashboard on one VM |
| Wazuh agents | Built | Windows endpoints enrolled |
| Management firewall, AMT hardening | Planned | [roadmap](docs/roadmap.md) |
| Packet capture (Suricata) | Planned | Separate sensor, mirror port |
| Attack lab (AD, Kali, Atomic Red Team) | Planned | Isolated bridge, no route to LAN |
| Detection-as-code pipeline | Planned | Sigma and Wazuh rules in this repo |

## Repo layout

```
docs/                 Build log, one file per component
docs/decisions/       Short architecture decision records (ADRs)
docs/screenshots/     Screenshot checklist and redacted images
troubleshooting/      Problem, diagnosis, root cause, fix, lesson
detections/           (planned) Sigma and Wazuh rules with ATT&CK mapping
```

## Skills this repo is meant to show

- Standing up and hardening a hypervisor and its management plane
- DNS-layer visibility and filtering with per-client logging
- SIEM deployment, agent enrollment, and capacity planning
- Reading logs to find root cause (see the [SSH key troubleshooting](troubleshooting/05-ssh-key-rejected-username-case.md))
- Researching unsupported configurations and building in a rollback path
- Writing up decisions and incidents clearly

## Start here

1. [Architecture](docs/00-architecture.md)
2. [Decisions](docs/decisions/) (why ext4, why Wazuh first, why a separate sensor)
3. [Troubleshooting write-ups](troubleshooting/)
4. [Roadmap](docs/roadmap.md)

## Privacy and scope

This is a real home network, so some things are deliberately excluded: public IPs, MAC addresses, credentials, key fingerprints, and any data from other household members' devices. Screenshots in this repo come from my own machines and lab VMs, with identifiers redacted. Private RFC 1918 addresses (10.0.50.x) are left in for clarity.

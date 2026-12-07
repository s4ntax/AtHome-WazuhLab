# Roadmap

## Phase 1: Foundation (done)
- [x] Proxmox on bare metal, hardened login (named admin, TOTP, SSH keys)
- [x] Storage layout (NVMe for VMs, HDD for bulk and backups)
- [x] AdGuard Home with network-wide DNS logging
- [x] Wazuh all-in-one server
- [x] First agents enrolled

## Phase 2: Finish the platform
- [ ] Datacenter firewall limiting management access
- [ ] Disable or harden Intel AMT (MEBx)
- [ ] Scheduled vzdump backups, plus periodic off-box copy
- [ ] Force all DNS through AdGuard (redirect port 53, block known DoH), remove the secondary DNS
- [ ] Ship ER605 and Omada syslog to Wazuh
- [ ] Measure a week of ingest and set index retention
- [ ] Sysmon on the analyst workstation, verified end to end

## Phase 3: Network visibility
- [ ] Sensor hardware chosen
- [ ] SG108PE mirror configured (uplink to sensor port)
- [ ] Suricata with the Emerging Threats Open ruleset, alerts into Wazuh
- [ ] IoT on its own VLAN, with alerts on IoT-to-LAN traffic

## Phase 4: Detection engineering and practice
- [ ] Isolated lab bridge (`vmbr1`), Windows Server domain controller, Windows 11, Kali as templates
- [ ] Atomic Red Team runs mapped to MITRE ATT&CK
- [ ] `detections/` folder: Sigma rules plus Wazuh rules, each with ATT&CK mapping, test steps, and a screenshot of it firing
- [ ] CI (GitHub Actions) to lint and test rules against sample logs
- [ ] Infrastructure as code (Terraform or Ansible) to rebuild the lab from the repo
- [ ] ATT&CK Navigator coverage map, including honest gaps

## Phase 5: Analyst workflow
- [ ] Incident write-ups (timeline, evidence, verdict, recommended action), 5 to 10
- [ ] Case management (DFIR-IRIS or TheHive)
- [ ] SOAR with Shuffle: enrich an alert and open a case automatically
- [ ] SPL and KQL practice, with Sigma conversions in the repo

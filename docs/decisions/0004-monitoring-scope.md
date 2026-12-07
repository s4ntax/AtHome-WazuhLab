# ADR 0004: Monitoring scope for household devices

**Status:** Accepted, 2026-12-06

## Context
The lab sits on a family network. Some of the motivation is household awareness and safety, and some is professional learning. Those two aims call for different levels of data collection.

## Decision
- **DNS logging (AdGuard)** covers the whole network. It shows which domains are looked up, not page content.
- **Wazuh agent without Sysmon** on household endpoints other than my own. It provides event logs, inventory, and vulnerability data.
- **Sysmon and attack simulation** only on my workstation and isolated lab VMs.
- **Nothing from other people's devices appears in this repository**, in screenshots, or in write-ups.
- Monitoring is something to discuss openly with the people on the network, not to run covertly.

## Consequences
- Collection is proportionate to the purpose.
- Portfolio evidence comes from my own machines and generated attack traffic, which is also better evidence of skill than real family data.

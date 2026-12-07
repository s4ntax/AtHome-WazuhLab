# ADR 0003: Packet capture on a separate sensor

**Status:** Proposed

## Context
The router cannot mirror traffic. The TL-SG108PE can mirror a port to another port **on the same switch**. The Proxmox host currently has one NIC; an Intel I350 add-in card is not installed yet.

## Options

| Option | For | Against |
|---|---|---|
| Capture NIC inside the Proxmox host | One box | Needs the I350, a cable run to the switch, and ties capture to the VM host |
| Separate mini PC as sensor | Independent of the VM host, can sit next to the switch, easy to rebuild | One more device to power and maintain |
| No capture, rely on DNS and endpoint logs | Works today | No view of non-DNS traffic or IoT devices that never touch an agent |

## Decision
Prefer a **separate sensor** next to the SG108PE, mirroring the router-uplink port (both directions) to the sensor's capture NIC, which has no IP address. Suricata runs there and forwards alerts to Wazuh.

## Consequences
- Sensor outages do not affect the VMs, and vice versa.
- Traffic between two hosts behind the same downstream switch is not captured unless that port is also mirrored.
- Retain alerts and metadata, not full packet capture, to stay within storage limits.

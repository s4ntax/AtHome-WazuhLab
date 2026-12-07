# 04. Omada rejects the DNS server setting

## Symptom
Saving a DNS change in Omada failed with: *"The IP you set for DNS Server conflicts with the IP range of the LAN network."*

## Diagnosis
The screen was **Edit WAN1**, where Primary DNS was set to the AdGuard container's LAN address (`10.0.50.53`). The WAN settings control the DNS the router itself uses to reach the ISP, not what clients are told to use.

## Root cause
Wrong page. A LAN-side address cannot be a WAN-side resolver, so the controller blocked it. Nothing was saved.

## Fix
1. Backed out of WAN1 without saving and confirmed the WAN DNS fields were back to their original values (blank / automatic).
2. Opened the correct place: Network Config > **VLAN** tab (which lists the LAN networks) > edit the LAN > DHCP section > set Primary DNS to AdGuard and Secondary to the router.
3. The **LAN DNS** tab was also a wrong turn: it creates local hostname records, not DHCP DNS servers.

## Verification
Renewed a client's lease (`ipconfig /release`, `/renew`, `/all`). AdGuard was listed first in DNS servers, and the client's queries appeared in AdGuard's query log.

## Lessons
- The controller's validation protected the network. Read the error text before retrying.
- Leave WAN DNS alone so the router keeps working if the DNS container is down.
- Vendor UIs reuse words ("DNS", "VLAN") for different things, so confirm what a setting controls before changing it.

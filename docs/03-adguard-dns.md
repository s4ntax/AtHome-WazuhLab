# 03. AdGuard Home (DNS visibility)

**Goal:** See every domain every device looks up, per client, and have a place to apply filtering later.

DNS logs are the highest-value, lowest-effort telemetry on a home network. HTTPS hides page content and URLs, but the domain a device resolves is still visible here.

## Deployment

| Setting | Value |
|---|---|
| Type | Unprivileged LXC, Debian 13 template |
| Resources | 1 core, 512MB RAM, 512MB swap, 8GB disk on `local-lvm` |
| Address | Static `10.0.50.53/24`, gateway `10.0.50.1` |
| Why Debian, not Ubuntu | Ubuntu's built-in resolver listens on port 53 and can conflict with AdGuard |

### Install

1. `apt update && apt install -y curl`
2. Downloaded the official AdGuard Home install script, **read it** with `less`, then ran it.
3. Completed the web setup wizard: admin UI on port 80, DNS on port 53, admin credentials in a password manager.

### Configuration

| Area | Choice |
|---|---|
| Upstream DNS | Encrypted (DNS-over-HTTPS) resolver, with plain-IP bootstrap servers |
| Blocklists | Default list only. Each additional list raises the false-positive rate |
| Query log | Enabled, 30-day retention |
| Statistics | Enabled |

## Pointing the network at it

In the Omada controller, under the LAN network's DHCP settings (Settings > Wired Networks > the LAN's edit page, not the WAN page):

- Primary DNS: `10.0.50.53` (AdGuard)
- Secondary DNS: `10.0.50.1` (router), as a safety net while testing

Clients pick up the new DNS when their DHCP lease renews.

## Verification

1. `nslookup google.com 10.0.50.53` returned an answer.
2. The query appeared in AdGuard's Query Log with the client IP.
3. After the DHCP change, `ipconfig /release`, `/renew`, `/all` showed AdGuard first in the DNS server list, and the client's lookups appeared in the log.

## Known limits

- **The secondary DNS lets queries bypass AdGuard.** Remove it once AdGuard is proven stable.
- **Devices that ignore DHCP DNS** (browsers with Secure DNS / DoH, some smart TVs and IoT devices with hardcoded resolvers) will not appear. Planned fix: a firewall rule redirecting all outbound port 53 to AdGuard, plus blocking known DoH endpoints.
- Per-client rules need stable addresses, so DHCP reservations are needed for any device that gets its own rules.
- The Proxmox host and the AdGuard container itself use the router for DNS on purpose, so AdGuard does not depend on itself.

## Mistake worth noting

I first entered the AdGuard address on the router's **WAN** DNS page and Omada rejected it, because a LAN address cannot be a WAN-side DNS server. See [troubleshooting 04](../troubleshooting/04-omada-wan-vs-lan-dns.md).

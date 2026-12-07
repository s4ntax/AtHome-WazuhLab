# Troubleshooting write-ups

Each entry follows the same format: **symptom, diagnosis, root cause, fix, verification, lesson.** They are written from problems hit during the build.

| # | Problem | Root cause |
|---|---|---|
| 01 | [Installer only sees the HDD, not the NVMe](01-nvme-not-detected-raid-mode.md) | Storage controller in RAID mode |
| 02 | [Proxmox update errors](02-enterprise-repo-update-errors.md) | Enterprise repo enabled without a subscription |
| 03 | [`401: invalid csrf token`](03-proxmox-401-csrf-token.md) | Stale session after logging in as two users |
| 04 | [Omada rejects the DNS setting](04-omada-wan-vs-lan-dns.md) | Edited WAN DNS instead of LAN DHCP DNS |
| 05 | [SSH key login keeps asking for a password](05-ssh-key-rejected-username-case.md) | Wrong-case username, plus a key that was never installed |
| 06 | [Wazuh on an unsupported Ubuntu release](06-wazuh-unsupported-os.md) | OS newer than the vendor's support list |

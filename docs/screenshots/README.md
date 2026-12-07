# Screenshots

Put **redacted** images here. Keep raw, unredacted captures outside the repo (the `.gitignore` excludes `raw/` folders).

## Redact before committing
Public IPs, MAC addresses, SSH key fingerprints, API tokens, passwords, TOTP QR codes and recovery keys, personal hostnames or usernames, and anything showing another person's activity.

## Checklist

### Proxmox
- [ ] Node Summary
- [ ] Storage list (`local-lvm`, `hdd1tb`)
- [ ] Network page
- [ ] VM and container list with resource usage
- [ ] Task history for the build day
- [ ] Repositories page after the enterprise repos were disabled

### AdGuard
- [ ] Dashboard
- [ ] Query log (client names blurred)
- [ ] Upstream DNS settings

### Wazuh
- [ ] Endpoints Summary
- [ ] An agent detail page
- [ ] An alert view
- [ ] Configuration Assessment results
- [ ] Vulnerability Detection results

### Omada
- [ ] LAN DHCP DNS settings (the correct page)

### Diagrams
- [ ] "As built" architecture (draw.io export)
- [ ] "Planned" architecture

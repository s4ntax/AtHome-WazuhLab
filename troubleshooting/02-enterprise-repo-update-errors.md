# 02. Proxmox update errors (enterprise repository)

## Symptom
The Repositories page in the web UI showed warnings: the enterprise repository was enabled with no active subscription. `apt update` against it returns authorization errors.

## Diagnosis
Datacenter > node > Updates > Repositories listed two enterprise sources enabled alongside the no-subscription one:

- `pve-enterprise.sources`
- a Ceph source with the `enterprise` component

## Root cause
Proxmox enables the subscription-only enterprise repositories by default. Without a subscription key they cannot be used.

## Fix
1. Disabled both enterprise entries (select the row, then Disable).
2. Kept `pve-no-subscription` enabled. Ceph is clustered storage this lab does not use, so its no-subscription entry is optional.
3. Reload, then Updates > Refresh > Upgrade, then reboot.

## Verification
Refresh completed with no errors. The remaining "not recommended for production" warnings about the no-subscription repository are expected on a homelab.

## Lessons
- A warning about production use is a statement about risk tolerance, not a fault. Know which warnings to accept and why.
- Newer Proxmox releases store repositories in deb822 `.sources` files, so the UI is the safer way to edit them than hand-editing old-style `sources.list` instructions.

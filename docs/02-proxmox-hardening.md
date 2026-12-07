# 02. Proxmox hardening

**Goal:** Stop using `root` for daily work, require a second factor, and remove password-based SSH.

## Done

### Named admin account with MFA

1. Created a personal user in the **Proxmox VE authentication server** realm (`user@pve`).
2. Granted it the `Administrator` role on path `/` with propagation. Confirmed under Datacenter > Permissions (the user's "Granted Permissions" view being empty was the cue that the role assignment was missing at first).
3. Added **TOTP** two-factor and stored the recovery keys in a password manager.
4. Kept `root@pam` as the emergency account with a strong password.

### SSH keys only

1. Generated an ed25519 key on the workstation with a passphrase.
2. Installed the public key in `/root/.ssh/authorized_keys` on the host.
3. Tested key login **before** changing anything else, with the web console open as a fallback.
4. Added `/etc/ssh/sshd_config.d/10-hardening.conf`:

```
PasswordAuthentication no
PermitRootLogin prohibit-password
```

5. Validated with `sshd -t`, restarted `ssh`, and confirmed a second session could still log in before closing the first.

Result: password attempts against the host over SSH now fail with `Permission denied (publickey)`.

### Housekeeping

- Fixed update repositories (see [troubleshooting 02](../troubleshooting/02-enterprise-repo-update-errors.md)).
- Confirmed clock synchronization.

## Not done yet

| Item | Plan |
|---|---|
| Datacenter firewall restricting UI and SSH to the admin workstation | Use an IPSet of management addresses, then test with the physical console as the recovery path |
| Intel AMT / vPro | Enter MEBx at boot (Ctrl+P), set a strong password or disable manageability. The default credentials on unprovisioned AMT are a known attack surface |
| Scheduled host backups | vzdump job to `hdd1tb`, with periodic copies off-box to the NAS |

## Notes

- Proxmox UI accounts in the `pve` realm are **not** Linux accounts, so they cannot be used for SSH. Only `root` exists on the host's SSH.
- Browsers share cookies across tabs. Logging in as two users in one browser invalidated the first session's CSRF token. See [troubleshooting 03](../troubleshooting/03-proxmox-401-csrf-token.md).

# 05. SSH key login keeps asking for a password

## Symptom
After installing my public key on a new Ubuntu VM, `ssh user@10.0.50.43` still prompted for the account **password**, never for the key **passphrase**. Earlier, the same command pointed at the Proxmox host failed with `Permission denied (publickey)`.

## Diagnosis

**1. Server side: read the auth log.** On the VM console:

```
sudo tail -n 20 /var/log/auth.log
```

Redacted excerpt (`<user>` is the real lowercase account, `<User>` is the mixed-case name I had been typing):

```
sshd-session[1856]: Failed password for <user> from 10.0.50.38 port 29787 ssh2
sshd-session[1861]: Invalid user <User> from 10.0.50.38 port 22624
sshd-session[1861]: pam_unix(sshd:auth): check pass; user unknown
sshd-session[1861]: Failed password for invalid user <User> from 10.0.50.38 port 22624 ssh2
```

`Invalid user` / `user unknown` means the account name does not exist on the server. For an invalid user, sshd does not check keys at all, so the client falls straight through to a password prompt.

**2. Client side: verbose SSH.** After switching to the exact username:

```
ssh -v <user>@10.0.50.43
```

Key lines (fingerprints redacted):

```
debug1: Authenticating to 10.0.50.43:22 as '<user>'
debug1: Offering public key: ...\.ssh\id_ed25519 ED25519 SHA256:<redacted>
debug1: Authentications that can continue: publickey,password
debug1: Next authentication method: password
```

The client offered the key and the server said no, then moved to password. Now the username was right, so the remaining cause was that the key was not in the server's `authorized_keys`.

**3. Why the key was missing.** My earlier push-the-key commands had used the wrong-case username (and once targeted the Proxmox host instead of the VM), so they never installed the key on this account. A pipe from Windows PowerShell can also add `\r` line endings that make sshd ignore a key.

## Root cause
Two stacked problems:
1. Linux usernames are **case-sensitive**. The Proxmox web login name (`<User>@pve`) is a different identity from the Linux account on the VM.
2. The key had never been installed under the correct account.

## Fix
The Proxmox VM console would not accept pasted text, so I avoided typing a long key by hand and copied the file over SSH instead:

```powershell
scp $env:USERPROFILE\.ssh\id_ed25519.pub <user>@10.0.50.43:mykey.pub
```

Then on the VM, stripping any stray carriage returns and setting strict permissions:

```
mkdir -p ~/.ssh && chmod 700 ~/.ssh
tr -d '\r' < ~/mykey.pub > ~/.ssh/authorized_keys
chmod 600 ~/.ssh/authorized_keys
chmod go-w ~
rm ~/mykey.pub
ssh-keygen -lf ~/.ssh/authorized_keys     # fingerprint must match what the client offers
```

## Verification
A new session showed `Enter passphrase for key`, and the VM's log showed `Accepted publickey`. Only then did I set `PasswordAuthentication no`, validated with `sshd -t`, and confirmed a second session still worked before closing the first.

## Lessons
- **Read both ends.** The server's auth log and the client's `-v` output together pinned the cause in minutes.
- "Invalid user" short-circuits key authentication, so a password prompt is not always a key problem.
- Do not disable password login until the key login is proven. Keep a console as the fallback.
- A web-UI identity and an OS account can share a name and still be different things.

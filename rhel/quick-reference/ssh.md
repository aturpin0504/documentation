---
layout: default
title: SSH & SFTP
parent: Quick Reference
grand_parent: RHEL
nav_order: 15
---

# SSH Management and Hardening

SSH service management, server hardening, key authentication, alternate ports, troubleshooting, and SFTP.

> **Scope:** RHEL 8–10 systems.
>
> **Administrative workflow:** Run server configuration changes from the root shell after `sudo -i`.
>
> **Authentication:** Validate approved key, smart-card, GSSAPI, and password-authentication methods before changing SSH policy.

## SSH Service Management

```bash
# Check SSH service status
systemctl status sshd

# Start and enable SSH
systemctl enable --now sshd

# Reload SSH configuration
systemctl reload sshd

# Restart SSH when required
systemctl restart sshd

# Review current-boot SSH logs
journalctl -u sshd -b
```

> **Note:** Use `reload` for supported configuration changes. Restart `sshd` when required by the change, such as after changing the listening port.

## SSH Configuration and Key Locations

| Location | Purpose |
|---|---|
| `/etc/ssh/sshd_config` | Main SSH server configuration. |
| `/etc/ssh/sshd_config.d/*.conf` | Locally managed server drop-in configuration. |
| `/etc/ssh/ssh_config` | System-wide SSH client configuration. |
| `~/.ssh/` | Per-user SSH directory. |
| `~/.ssh/authorized_keys` | Public keys authorized for login. |
| `~/.ssh/config` | Per-user SSH client configuration. |
| `~/.ssh/known_hosts` | Previously accepted server host keys. |

Verify expected ownership, permissions, and SELinux context after copying, restoring, or replacing SSH files:

```bash
ls -lZ /etc/ssh/sshd_config /etc/ssh/sshd_config.d
matchpathcon /etc/ssh/sshd_config
restorecon -RFv /etc/ssh
```

> **Note:** Editing an existing file in place normally preserves metadata. Use `restorecon`, not `chcon`, when correcting SSH-related SELinux contexts.

## SSH Server Configuration

Use a drop-in file for locally managed SSH settings:

```bash
vi /etc/ssh/sshd_config.d/60-local-hardening.conf
```

Example:

```ini
# /etc/ssh/sshd_config.d/60-local-hardening.conf

PermitRootLogin no
PasswordAuthentication no

ClientAliveInterval 60
ClientAliveCountMax 3
```

| Option | Purpose |
|---|---|
| `Port` | SSH listening port; default is `22`. |
| `PermitRootLogin` | Controls direct root SSH login. |
| `PasswordAuthentication` | Controls password authentication. |
| `KbdInteractiveAuthentication` | Controls keyboard-interactive PAM authentication. |
| `PubkeyAuthentication` | Controls SSH public-key authentication. |
| `AllowUsers` | Space-separated SSH user allowlist. |
| `AllowGroups` | Space-separated SSH group allowlist. |
| `DenyUsers` | Space-separated SSH user denylist. |
| `GSSAPIAuthentication` | Controls Kerberos/GSSAPI authentication. |
| `ClientAliveInterval` | Interval between server keepalive messages. |
| `ClientAliveCountMax` | Number of unanswered keepalives before disconnect. |

Validate before applying:

```bash
sshd -t
systemctl reload sshd
```

{: .warning }
> Keep an existing SSH session open while changing SSH configuration. Test a new connection before closing the original session.
>
> Do not disable `PasswordAuthentication` or `KbdInteractiveAuthentication` until approved alternate authentication methods, such as SSH public keys, smart cards, or GSSAPI, have been tested.

## Login Banners

| File | Purpose |
|---|---|
| `/etc/motd` | Message displayed after shell login. |
| `/etc/issue` | Console-login banner. |
| `/etc/issue.net` | Network-login banner when configured with the SSH `Banner` directive. |

Enable an SSH banner:

```bash
vi /etc/ssh/sshd_config.d/60-login-banner.conf
```

```ini
Banner /etc/issue.net
```

Validate and reload:

```bash
sshd -t
systemctl reload sshd
```

## Change the SSH Port

Configure the new port:

```bash
vi /etc/ssh/sshd_config.d/60-port.conf
```

```ini
Port 2022
```

Label the port for SELinux and allow it through the firewall:

```bash
# Add the SELinux port label
semanage port -a -t ssh_port_t -p tcp 2022

# If the port already has a different SELinux label, modify it
semanage port -m -t ssh_port_t -p tcp 2022

# Allow the port through firewalld
firewall-cmd --add-port=2022/tcp --permanent
firewall-cmd --reload

# Validate and restart SSH
sshd -t
systemctl restart sshd
```

Verify the listener:

```bash
ss -ltnp '( sport = :2022 )'
```

{: .warning }
> Keep at least two SSH sessions open and test the new port before closing existing sessions.

## Manual SSH Public-Key Installation

Perform user SSH key setup as the target user when possible.

```bash
# Create the SSH directory
mkdir -p ~/.ssh
chmod 0700 ~/.ssh

# Add one complete public key on one line
vi ~/.ssh/authorized_keys

# Restrict the authorized key file
chmod 0600 ~/.ssh/authorized_keys

# Restore the expected SELinux context
restorecon -RFv ~/.ssh
```

Verify:

```bash
ls -ldZ ~/.ssh
ls -lZ ~/.ssh/authorized_keys
```

| Item | Recommended Mode |
|---|---|
| `~/.ssh/` | `0700` |
| `~/.ssh/authorized_keys` | `0600` |

> **Note:** The target user's home directory, `.ssh` directory, and `authorized_keys` file must not be writable by untrusted users. SSH can reject key authentication when ownership, mode, or SELinux context is incorrect.

### Active Directory User Accounts

For an AD user, first verify the identity and configured home directory:

```bash
getent passwd 'jdoe@ad.example.com'
```

Install the public key in the home directory returned by `getent passwd`, using the AD account's ownership and policy-defined SELinux context.

> **Note:** Manage AD user status and group membership in Active Directory. Do not use `usermod`, `userdel`, or `gpasswd` to manage AD identities.

### FIPS Key Types

> **FIPS note:** Do not use Ed25519 keys on FIPS-enabled systems. Use an organization-approved FIPS-compatible key type, such as RSA or ECDSA.

## SSH Troubleshooting

```bash
# Enable verbose client-side debugging
ssh -vvv <user>@<host>

# Test a specific SSH port
ssh -p 2022 -vvv <user>@<host>

# Review SSH logs
journalctl -u sshd -b --no-pager -n 100
journalctl -u sshd -f

# Check SSH SELinux port labels
semanage port -l | grep ssh_port_t

# Confirm SSH listeners
ss -ltnp '( sport = :22 )'
ss -ltnp '( sport = :2022 )'

# Check firewall configuration
firewall-cmd --list-all

# Verify name resolution and routing
getent hosts <host>
ip route get <host>
```

> **Note:** Do not assume `/var/log/secure` exists. Use `journalctl -u sshd` first; review rsyslog-managed logs only when local logging configuration provides them.

## Restrict SSH Access

### Disable a Specific Public Key

Remove or comment out the applicable key line in the account's `authorized_keys` file:

```bash
vi ~/.ssh/authorized_keys
```

Test the remaining approved authentication method before closing the active session.

### Restrict a Local Account

```bash
# Lock password authentication only
passwd -l <username>

# Expire the local account
chage -E 0 <username>

# Disable interactive shell access
usermod -s /sbin/nologin <username>
```

> **Warning:** `passwd -l` does not disable SSH public-key access. Use an approved account-expiration, SSH authorization, or access-control method when key-based access must also be restricted.

### Restrict SSH Users or Groups

Example drop-in:

```ini
# /etc/ssh/sshd_config.d/70-access-control.conf

AllowGroups linux-admins
```

Validate and reload:

```bash
sshd -t
systemctl reload sshd
```

> **Caution:** `AllowUsers`, `AllowGroups`, `DenyUsers`, and `DenyGroups` can deny administrative access. Keep an active session open and test an authorized account before ending the session.

## SFTP File Transfer

Start an SFTP session:

```bash
sftp <user>@<host>
```

| Task | SFTP Command |
|---|---|
| Upload a file | `put file` |
| Download a file | `get file` |
| Download a directory recursively | `get -r directory` |
| List remote or local directory | `ls` / `lls` |
| Change remote or local directory | `cd dir` / `lcd dir` |
| Show remote or local working directory | `pwd` / `lpwd` |
| Exit | `quit` |

> **Note:** Commands beginning with `l`, such as `lcd`, `lls`, and `lpwd`, operate on the local workstation.

## Important Tips

- Use `/etc/ssh/sshd_config.d/` drop-ins for locally managed server settings.
- Validate all SSH configuration changes with `sshd -t`.
- Use `systemctl reload sshd` when supported; restart after port changes.
- Keep an existing session open while testing SSH changes.
- Test approved smart-card, GSSAPI, public-key, and password-authentication methods before disabling any authentication mechanism.
- Use `restorecon` after restoring, copying, or replacing SSH files.
- Use `semanage port` and `firewalld` when changing the SSH port.
- Use SFTP instead of legacy SCP workflows when possible.
- Manage Active Directory account status and membership in AD, not with local account-management commands.

## References

- [Red Hat Enterprise Linux 10: Using secure communications with OpenSSH](https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/10/html/securing_networks/)
- [Red Hat Enterprise Linux 10: Configuring OpenSSH using RHEL system roles](https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/10/html/automating_system_administration_by_using_rhel_system_roles/configuring-the-openssh-server-and-client-by-using-rhel-system-roles)
- `man ssh`
- `man sshd`
- `man sshd_config`
- `man ssh_config`
- `man sftp`
- `man ssh-keygen`
- `man ssh-copy-id`
- `man semanage-port`
- `man restorecon`

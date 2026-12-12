---
layout: default
title: SSH & SFTP
parent: Quick Reference
grand_parent: RHEL
nav_order: 15
---

# SSH Management and Hardening

SSH service management, hardening, key authentication, alternate ports, troubleshooting, and SFTP.

> **Scope:** RHEL 8–10 systems.  
> **Administrative workflow:** Run server configuration changes from the root shell after `sudo -i`.  
> **Authentication:** Validate approved key, smart-card, GSSAPI, and password methods before changing SSH policy.

## SSH Service Management

| Task | Command |
|---|---|
| Check `sshd` status | `systemctl status sshd` |
| Enable and start `sshd` | `systemctl enable --now sshd` |
| Reload `sshd` configuration | `systemctl reload sshd` |
| Restart `sshd` | `systemctl restart sshd` |
| Inspect current-boot `sshd` logs | `journalctl -u sshd -b` |

> Use `reload` for supported configuration changes. Restart `sshd` when required, such as after a listening-port change.

## Configuration and Key Locations

| Location | Purpose |
|---|---|
| `/etc/ssh/sshd_config` | Main SSH server configuration. |
| `/etc/ssh/sshd_config.d/*.conf` | Local server drop-ins. |
| `/etc/ssh/ssh_config` | System-wide client configuration. |
| `~/.ssh/` | Per-user SSH directory. |
| `~/.ssh/authorized_keys` | Authorized login public keys. |
| `~/.ssh/config` | Per-user client configuration. |
| `~/.ssh/known_hosts` | Accepted server host keys. |

```bash
# Inspect and restore SELinux contexts on SSH configuration
ls -lZ /etc/ssh/sshd_config /etc/ssh/sshd_config.d
matchpathcon /etc/ssh/sshd_config
restorecon -RFv /etc/ssh
```

> Editing an existing file normally preserves metadata. Use `restorecon`, not `chcon`, to correct SSH-related SELinux labels.

## SSH Server Configuration

Create a local drop-in such as `/etc/ssh/sshd_config.d/60-local-hardening.conf`:

```ini
# /etc/ssh/sshd_config.d/60-local-hardening.conf

PermitRootLogin no
PasswordAuthentication no

ClientAliveInterval 60
ClientAliveCountMax 3
```

| Option | Purpose |
|---|---|
| `Port` | Listening port; default `22`. |
| `PermitRootLogin` | Direct root SSH login. |
| `PasswordAuthentication` | Password authentication. |
| `KbdInteractiveAuthentication` | Keyboard-interactive PAM authentication. |
| `PubkeyAuthentication` | Public-key authentication. |
| `AllowUsers` / `AllowGroups` | Space-separated user/group allowlists. |
| `DenyUsers` / `DenyGroups` | Space-separated user/group denylists. |
| `GSSAPIAuthentication` | Kerberos/GSSAPI authentication. |
| `ClientAliveInterval` | Server keepalive interval. |
| `ClientAliveCountMax` | Unanswered keepalives before disconnect. |

```bash
# Validate syntax and reload sshd
sshd -t
systemctl reload sshd
```

{: .warning }
> Keep an existing SSH session open and test a new connection before ending it.
>
> Do not disable `PasswordAuthentication` or `KbdInteractiveAuthentication` until approved public-key, smart-card, GSSAPI, or other alternate authentication methods are tested.

## Login Banners

| File | Purpose |
|---|---|
| `/etc/motd` | Message after shell login. |
| `/etc/issue` | Console-login banner. |
| `/etc/issue.net` | Network-login banner when configured with `Banner`. |

Create a drop-in such as `/etc/ssh/sshd_config.d/60-login-banner.conf`:

```ini
Banner /etc/issue.net
```

```bash
# Validate syntax and reload sshd
sshd -t
systemctl reload sshd
```

## Change the SSH Port

Configure the port in a drop-in such as `/etc/ssh/sshd_config.d/60-port.conf`:

```ini
Port 2022
```

```bash
# SELinux port label; use -m when the port already has another label
semanage port -a -t ssh_port_t -p tcp 2022
semanage port -m -t ssh_port_t -p tcp 2022

# Firewall and SSH service
firewall-cmd --add-port=2022/tcp --permanent
firewall-cmd --reload
sshd -t
systemctl restart sshd

# Verify listener
ss -ltnp '( sport = :2022 )'
```

{: .warning }
> Keep at least two SSH sessions open and test the new port before closing existing sessions.

## Manual Public-Key Installation

Perform setup as the target user when possible.

```bash
# Create ~/.ssh with required permissions
mkdir -p ~/.ssh
chmod 0700 ~/.ssh

# Add one complete public key per line
vi ~/.ssh/authorized_keys
chmod 0600 ~/.ssh/authorized_keys

# Restore SELinux context and verify
restorecon -RFv ~/.ssh

ls -ldZ ~/.ssh
ls -lZ ~/.ssh/authorized_keys
```

| Item | Recommended mode |
|---|---|
| `~/.ssh/` | `0700` |
| `~/.ssh/authorized_keys` | `0600` |

> The home directory, `.ssh`, and `authorized_keys` must not be writable by untrusted users. SSH can reject key authentication when ownership, mode, or SELinux context is incorrect.

### Active Directory Users

```bash
getent passwd 'jdoe@ad.example.com'
```

Install keys in the home directory returned by `getent passwd`, using AD-account ownership and policy-defined SELinux context.

> Manage AD account status and group membership in Active Directory. Do not use `usermod`, `userdel`, or `gpasswd` for AD identities.

### FIPS Key Types

> **FIPS note:** Do not use Ed25519 keys on FIPS-enabled systems. Use an approved FIPS-compatible type, such as RSA or ECDSA.

## SSH Troubleshooting

| Check | Command |
|---|---|
| Verbose client connection test | `ssh -vvv <user>@<host>`; `ssh -p 2022 -vvv <user>@<host>` |
| Server logs (current boot / live) | `journalctl -u sshd -b --no-pager -n 100`; `journalctl -u sshd -f` |
| SELinux SSH port labels | <code>semanage port -l &#124; grep ssh_port_t</code> |
| Active SSH listeners | `ss -ltnp '( sport = :22 )'`; `ss -ltnp '( sport = :2022 )'` |
| Firewall rules | `firewall-cmd --list-all` |
| Name resolution and routing | `getent hosts <host>`; `ip route get <host>` |

> Do not assume `/var/log/secure` exists. Start with `journalctl -u sshd`; review rsyslog text logs only when configured locally.

## Restrict SSH Access

### Disable One Public Key

Remove or comment out the applicable line in `~/.ssh/authorized_keys`, and test another approved authentication method before closing the active session.

### Restrict a Local Account

```bash
# Password authentication only
passwd -l <username>

# Expire account
chage -E 0 <username>

# Disable interactive shell
usermod -s /sbin/nologin <username>
```

> **Warning:** `passwd -l` does not disable public-key SSH access. Use approved expiration, SSH authorization, or access-control methods when key access must also be restricted.

### Restrict Users or Groups

```ini
# /etc/ssh/sshd_config.d/70-access-control.conf
AllowGroups linux-admins
```

```bash
# Validate syntax and reload sshd
sshd -t
systemctl reload sshd
```

> **Caution:** `AllowUsers`, `AllowGroups`, `DenyUsers`, and `DenyGroups` can deny administrative access. Keep an active session and test an authorized account first.

## SFTP

Connect to a remote host with `sftp <user>@<host>`.

| Task | SFTP command |
|---|---|
| Upload/download file | `put file` / `get file` |
| Download directory recursively | `get -r directory` |
| List remote/local directory | `ls` / `lls` |
| Change remote/local directory | `cd dir` / `lcd dir` |
| Show remote/local directory | `pwd` / `lpwd` |
| Exit | `quit` |

> Commands beginning with `l`, including `lcd`, `lls`, and `lpwd`, operate on the local workstation.

## Important Tips

- Use `/etc/ssh/sshd_config.d/` drop-ins for local server policy.
- Validate every change with `sshd -t`.
- Use `systemctl reload sshd` when supported; restart after port changes.
- Keep a tested session open during SSH changes.
- Test approved smart-card, GSSAPI, public-key, and password methods before disabling an authentication mechanism.
- Use `restorecon` after copying, restoring, or replacing SSH files.
- When changing ports, configure SELinux with `semanage port` and firewall access with `firewalld`.
- Prefer SFTP to legacy SCP workflows when possible.
- Manage AD account status and membership in AD, not through local account commands.

## References

| Topic | Reference |
|---|---|
| Using secure communications with OpenSSH | [Red Hat Enterprise Linux 10: Using secure communications with OpenSSH](https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/10/html/securing_networks/) |
| Configuring OpenSSH using RHEL system roles | [Red Hat Enterprise Linux 10: Configuring OpenSSH using RHEL system roles](https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/10/html/automating_system_administration_by_using_rhel_system_roles/configuring-the-openssh-server-and-client-by-using-rhel-system-roles) |
| SSH client & server | `man ssh`; `man sshd` |
| SSH configuration files | `man sshd_config`; `man ssh_config` |
| SFTP & key tools | `man sftp`; `man ssh-keygen`; `man ssh-copy-id` |
| SELinux ports & contexts | `man semanage-port`; `man restorecon` |

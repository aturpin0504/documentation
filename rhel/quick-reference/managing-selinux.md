---
layout: default
title: SELinux
parent: Quick Reference
grand_parent: RHEL
nav_order: 19
---

# SELinux Fundamentals

SELinux modes, contexts, users, roles, booleans, ports, and troubleshooting.

> **Scope:** RHEL 8–10 systems.  
> **Administrative workflow:** Run SELinux changes from the root shell after `sudo -i`.  
> **Baseline:** Apply approved STIG, organizational, and application requirements. Validate version-specific remediations before implementation.

## SELinux Overview

SELinux provides mandatory access control (MAC): policy denies access unless it permits a process domain to access an object type (for example, `httpd_t` → `httpd_sys_content_t` allows Apache processes in `httpd_t` to read `httpd_sys_content_t` content).

```bash
# Find and install semanage from approved repositories
dnf provides '*/semanage'
dnf install -y policycoreutils-python-utils
```

## Modes

| Mode | Behavior |
|---|---|
| Enforcing | Policy blocks denied access. |
| Permissive | Policy logs denials but does not block them. |
| Disabled | SELinux is inactive; changing enabled/disabled state requires reboot. |

```bash
getenforce
sestatus

# Until reboot
setenforce 0
setenforce 1
```

Set persistent mode in `/etc/selinux/config`:

```ini
SELINUX=enforcing
```

{: .warning }
> Do not disable SELinux as routine troubleshooting. Use permissive mode only for controlled testing and restore enforcing mode immediately.

## Contexts

Contexts use the format `user:role:type:level` (for example, `system_u:object_r:httpd_sys_content_t:s0`). For routine administration, focus primarily on the **type**.

| Field | Purpose |
|---|---|
| `user` | SELinux user identity. |
| `role` | SELinux role. |
| `type` | Type-enforcement label; usually most relevant. |
| `level` | MLS/MCS level when applicable. |

```bash
# File, directory, process, socket, and expected-path contexts
ls -Z /var/www
ls -dZ /var/www
ps -eZ
ss -Z -tul
matchpathcon /var/www/html/index.html
```

## SELinux Users and Roles

An SELinux user is separate from a Linux or Active Directory (AD) identity (`Linux or AD login → SELinux user → SELinux role → SELinux type`).

| SELinux user | Typical role/type | Use |
|---|---|---|
| `unconfined_u` | `unconfined_r:unconfined_t` | Default unconfined mapping. |
| `user_u` | `user_r:user_t` | Restricted standard-user session. |
| `staff_u` | `staff_r:staff_t` | Confined administrator session that can elevate through approved sudo policy. |
| `sysadm_u` | `sysadm_r:sysadm_t` | Direct SELinux administrator session. |

```bash
# Inspect SELinux login mappings, users, and current context
semanage login -l
semanage user -l
id -Z
id <username>
```

Linux and AD identities map to SELinux users through `semanage login`; they are not normally added directly to roles as Linux group members are.

The installed policy defines the default login role, available role transitions, and associated types. For example:

```text
staff_u
    Default login context: staff_u:staff_r:staff_t
    Approved sudo transition: staff_u:sysadm_r:sysadm_t

sysadm_u
    Default login context: sysadm_u:sysadm_r:sysadm_t
```

> Do not routinely alter roles with `semanage user -m -R`; it is an advanced policy change. Do not map Linux users to reserved `system_u` or `system_r`.

## Administrator Context Models

| Model | Login context | Sudo behavior | `ssh_sysadm_login` |
|---|---|---|---|
| Default unconfined | `unconfined_u:unconfined_r:unconfined_t` | Normal sudo can work, but the SELinux transition to `sysadm_r:sysadm_t` is invalid. | Not required. |
| Direct `sysadm_u` | `sysadm_u:sysadm_r:sysadm_t` | Already in SELinux administrator context before `sudo`. | Required for direct SSH login. |
| `staff_u` sudo elevation | `staff_u:staff_r:staff_t` | Approved sudo policy transitions privileged commands to `staff_u:sysadm_r:sysadm_t`. | Not required for normal SSH login. |

### Why `unconfined_u` Cannot Use the Standard `sysadm_r` Sudo Transition

Default RHEL mappings, including `wheel`, commonly use `unconfined_u:unconfined_r:unconfined_t`. The standard policy does not normally authorize `unconfined_u:sysadm_r:sysadm_t`, so a sudoers rule requesting `TYPE=sysadm_t ROLE=sysadm_r` from an `unconfined_u` session can return `sudo: unconfined_u:sysadm_r:sysadm_t:<level> is not a valid context`.

Use `staff_u` for SELinux sudo transition or `sysadm_u` for direct SELinux administrator sessions.

## Direct `sysadm_u` Model

Use when approved policy requires direct `sysadm_r:sysadm_t` logins.

```bash
# Add or modify %wheel mapping
semanage login -a -s sysadm_u %wheel
semanage login -m -s sysadm_u %wheel

# Permit direct sysadm SSH login
getsebool ssh_sysadm_login
setsebool -P ssh_sysadm_login on

# Verify mapping
semanage login -l | grep '%wheel'
```

Expected mapping:

```text
%wheel  sysadm_u  s0-s0:c0.c1023  *
```

After logout and fresh login:

```bash
id -Z
```

Expected:

```text
sysadm_u:sysadm_r:sysadm_t:<level>
```

> In this model, the administrator is already in `sysadm_r:sysadm_t`; `sudo -i` does not perform a `staff_t`-to-`sysadm_t` transition.

## `staff_u` Sudo-Elevation Model

Use when approved policy requires confined `staff_t` logins and elevation to `sysadm_t` only through `sudo`.

### Configure Sudo and Mapping

```bash
visudo -f /etc/sudoers.d/selinux_sudo
```

```sudoers
%wheel ALL=(ALL) TYPE=sysadm_t ROLE=sysadm_r ALL
```

```bash
chown root:root /etc/sudoers.d/selinux_sudo
chmod 0440 /etc/sudoers.d/selinux_sudo
visudo -c

# Add or modify %wheel mapping
semanage login -a -s staff_u %wheel
semanage login -m -s staff_u %wheel

semanage login -l | grep '%wheel'
```

Expected mapping:

```text
%wheel  staff_u  s0-s0:c0.c1023  *
```

Users affected by a changed mapping must log out and back in.

### Verify Elevation

After a fresh SSH login:

```bash
id -Z
```

Expected normal context:

```text
staff_u:staff_r:staff_t:<level>
```

```bash
# Elevate to root and verify sysadm_t transition and sudo rights
sudo -i
id -Z
sudo -l
```

Expected elevated context:

```text
staff_u:sysadm_r:sysadm_t:<level>
```

> `ssh_sysadm_login` is unnecessary for normal `staff_u` SSH login because it enters `staff_r:staff_t`, not direct `sysadm_r:sysadm_t`.

{: .warning }
> Do not change `%wheel → sysadm_u` to `staff_u` without validating the approved model, retaining an administrative session, and testing another administrator. Disabling `ssh_sysadm_login` before validating `staff_u` can block administrators who use direct `sysadm_u` SSH sessions.

## Persistent File Contexts

Use `semanage fcontext` for persistent policy and `restorecon` to apply it.

```bash
# Add or modify a path rule
semanage fcontext -a -t httpd_sys_content_t "/web(/.*)?"
semanage fcontext -m -t httpd_sys_content_t "/web(/.*)?"

# Apply and verify
restorecon -Rv /web
ls -ldZ /web
semanage fcontext -l | grep /web
```

| Command or option | Purpose |
|---|---|
| `semanage fcontext` / `semanage port` / `semanage login` | Manage persistent file rules, port labels, or login mappings. |
| `-a` / `-m` / `-d` | Add / modify / delete a rule. |
| `-t <type>` | Set SELinux type. |
| `restorecon -Rv <path>` | Recursively apply policy-defined labels. |

### Common Types

| Type | Use |
|---|---|
| `httpd_sys_content_t` | Read-only Apache content. |
| `httpd_sys_rw_content_t` | Apache-writable content. |
| `httpd_sys_script_exec_t` | Apache CGI scripts. |
| `ssh_port_t` | SSH service ports. |
| `http_port_t` | HTTP/HTTPS ports. |
| `staff_t` / `sysadm_t` | Confined administrator / SELinux administrator session. |

| Action | Typical context result |
|---|---|
| Create directly in destination | Destination path default context. |
| `cp` into destination | Normally destination default context. |
| Move within same file system | Normally retains original context. |
| Move across file systems | Typically copy/remove; destination can receive default context. |
| Restore or deploy content | Run `restorecon` to apply policy-defined label. |

> Run `restorecon -v <file>` or `restorecon -Rv <directory>` after copying, restoring, moving, or deploying content into policy-controlled paths.

## Port Labels

```bash
# List, add, modify, or delete SELinux port labels
semanage port -l | grep ssh_port_t

semanage port -a -t ssh_port_t -p tcp 2022
semanage port -m -t ssh_port_t -p tcp 2022
semanage port -d -p tcp 2022
```

> SELinux port labeling does not open the port in firewalld. Configure firewall policy separately when required.

## Booleans

Booleans enable or disable existing policy behavior without custom modules.

| Task | Command |
|---|---|
| List all booleans | `getsebool -a` |
| Filter booleans by keyword | <code>getsebool -a &#124; grep &lt;pattern&gt;</code> |
| Query a single boolean | `getsebool <boolean>` |
| Persistently enable a boolean | `setsebool -P <boolean> on` |

{: .warning }
> Verify purpose and security impact before persistently changing a boolean with `-P`.

## Troubleshoot Denials

1. Confirm service configuration and standard Linux permissions.
2. Search AVC denials and identify source/target contexts.
3. Correct file labels, port labels, booleans, login mappings, or service configuration.
4. Retest in enforcing mode.

```bash
ausearch -m AVC,USER_AVC,SELINUX_ERR,USER_SELINUX_ERR -ts recent -i
grep AVC /var/log/audit/audit.log

# When auditd is unavailable
dmesg | grep -i -e type=1300 -e type=1400

# Controlled test only
setenforce 0
# Test the affected service
setenforce 1
```

Optional diagnostic tooling:

```bash
# Install setroubleshoot-server and review denial analysis
dnf install -y setroubleshoot-server
journalctl -t setroubleshoot -b
```

{: .warning }
> AVCs usually indicate configuration or labeling problems. Do not generate or install custom policy modules without reviewing the denial, validating required access, and following approved change procedures.

## Important Tips

- Keep SELinux enforcing unless an approved procedure requires otherwise.
- `wheel` membership does not change SELinux user mappings.
- Use `%wheel → sysadm_u` for direct SELinux administrator sessions and enable `ssh_sysadm_login` for direct SSH.
- Use `%wheel → staff_u` plus SELinux-aware sudoers policy for context elevation.
- Do not expect `unconfined_u` to transition to `sysadm_r:sysadm_t` through standard sudo transition.
- Verify users, mappings, roles, and contexts with `semanage user -l`, `semanage login -l`, and `id -Z`.
- Use `semanage` for persistent file, port, and login changes; use `restorecon`, not `chcon`, for normal label correction.
- Investigate AVCs before disabling SELinux or modifying policy.
- Configure both SELinux labels and firewalld rules for nonstandard service ports.

## References

| Topic | Reference |
|---|---|
| Managing confined and unconfined users | [Red Hat Enterprise Linux 10: Managing confined and unconfined users](https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/10/html/using_selinux/managing-confined-and-unconfined-users) |
| Changing SELinux states and modes | [Red Hat Enterprise Linux 10: Changing SELinux states and modes](https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/10/html/using_selinux/changing-selinux-states-and-modes) |
| SELinux for nonstandard service configurations | [Red Hat Enterprise Linux 10: Configuring SELinux for nonstandard service configurations](https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/10/html/using_selinux/configuring-selinux-for-applications-and-services-with-non-standard-configurations) |
| SELinux sudo role and type transitions | [Red Hat Knowledgebase: SELinux sudo role and type transitions](https://access.redhat.com/kb/6597661) |
| SELinux overview | `man selinux` |
| Policy management | `man semanage`; `man semanage-login`; `man semanage-user` |
| Sudoers policy | `man sudoers` |
| File contexts | `man restorecon`; `man matchpathcon` |
| SELinux booleans | `man getsebool`; `man setsebool` |
| Audit log search | `man ausearch` |

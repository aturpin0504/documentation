---
layout: default
title: SELinux
parent: Quick Reference
grand_parent: RHEL
nav_order: 19
---

# SELinux Fundamentals

SELinux modes, contexts, SELinux users, booleans, ports, and troubleshooting.

> **Scope:** RHEL 8–10 systems.
>
> **Administrative workflow:** Run SELinux changes from the root shell after `sudo -i`.
>
> **Baseline:** Apply approved STIG, organizational, and application SELinux requirements. Validate version-specific remediations before implementation.

## What Is SELinux?

SELinux provides mandatory access control (MAC). Policy denies access unless a rule permits a process domain to access an object type.

Example:

```text
httpd_t → httpd_sys_content_t
```

Apache processes running in `httpd_t` can read content labeled `httpd_sys_content_t` when policy permits it.

## Install SELinux Administration Tools

```bash
# Identify the package that provides semanage
dnf provides '*/semanage'

# Install SELinux administration tools from approved Satellite repositories
dnf install -y policycoreutils-python-utils
```

## SELinux Modes

| Mode | Behavior |
|---|---|
| Enforcing | Policy is active and blocks denied access. |
| Permissive | Policy logs denials but does not block access. |
| Disabled | SELinux is inactive; changing enabled/disabled state requires reboot. |

```bash
# Show SELinux state
getenforce
sestatus

# Temporarily switch mode until reboot
setenforce 0
setenforce 1
```

Persistent mode is configured in:

```text
/etc/selinux/config
```

```ini
SELINUX=enforcing
```

{: .warning }
> Do not disable SELinux as routine troubleshooting. Use permissive mode only for a controlled test, then restore enforcing mode immediately.

## SELinux Contexts

Contexts use this format:

```text
user:role:type:level
```

Example:

```text
system_u:object_r:httpd_sys_content_t:s0
```

For routine administration, focus on the **type** field.

| Field | Purpose |
|---|---|
| `user` | SELinux user identity. |
| `role` | SELinux role. |
| `type` | Type-enforcement label; most relevant for administration. |
| `level` | MLS/MCS level, when applicable. |

View contexts:

```bash
# File and directory contexts
ls -Z /var/www
ls -dZ /var/www

# Process contexts
ps -eZ

# Socket contexts
ss -Z -tul

# Expected context for a path
matchpathcon /var/www/html/index.html
```

## SELinux Users and Roles

An **SELinux user** is a policy identity separate from a Linux or Active Directory account. Linux users and groups are mapped to SELinux users through `semanage login`.

```text
Linux or AD login → SELinux user → SELinux role → SELinux type
```

| SELinux User | Typical Role and Type | Use |
|---|---|---|
| `unconfined_u` | `unconfined_r:unconfined_t` | Default unconfined mapping. |
| `user_u` | `user_r:user_t` | Restricted standard-user session. |
| `staff_u` | `staff_r:staff_t` | Confined administrator session that can elevate through approved sudo policy. |
| `sysadm_u` | `sysadm_r:sysadm_t` | Direct SELinux system-administrator session. |

Inspect current mappings and session context:

```bash
# Show Linux and group mappings to SELinux users
semanage login -l

# Show SELinux users, permitted roles, and MLS/MCS ranges
semanage user -l

# Show the current session context
id -Z

# Show a specific user's identity and groups
id <username>
```

### SELinux User-to-Role Assignment

Linux and AD users are mapped to an SELinux user; they are not normally added directly to SELinux roles like Linux group membership.

The installed SELinux policy defines:

- The default role used when an SELinux user logs in.
- Additional roles that user can transition to.
- The types associated with those roles.

For example:

```text
staff_u
    Default login context: staff_u:staff_r:staff_t
    Approved sudo transition: staff_u:sysadm_r:sysadm_t

sysadm_u
    Default login context: sysadm_u:sysadm_r:sysadm_t
```

> **Note:** `semanage login` maps Linux users or groups to SELinux users. The installed policy determines which roles are available to each SELinux user.
>
> Do not routinely modify authorized SELinux roles with `semanage user -m -R`. That is an advanced policy change.
>
> Do not map Linux users to `system_u` or `system_r`; those identities are reserved for system processes.

## Administrator SELinux Context Models

Choose one approved model for designated administrators.

| Model | Login Context | Sudo Behavior | `ssh_sysadm_login` |
|---|---|---|---|
| Default unconfined | `unconfined_u:unconfined_r:unconfined_t` | Standard sudo can work, but the SELinux sudo transition to `sysadm_r:sysadm_t` is not valid. | Not required. |
| Direct `sysadm_u` | `sysadm_u:sysadm_r:sysadm_t` | The administrator is already in the SELinux administrator context before running `sudo`. | Required for direct SSH login. |
| `staff_u` sudo elevation | `staff_u:staff_r:staff_t` | Approved sudo rules transition privileged commands to `staff_u:sysadm_r:sysadm_t`. | Not required for the normal SSH login. |

### Why `unconfined_u` Cannot Transition to `sysadm_r`

By default, RHEL users, including members of `wheel`, are commonly mapped to:

```text
unconfined_u:unconfined_r:unconfined_t
```

The standard SELinux policy does not normally authorize the following sudo transition:

```text
unconfined_u:sysadm_r:sysadm_t
```

Attempting a sudoers rule that requests `TYPE=sysadm_t ROLE=sysadm_r` from an `unconfined_u` session can produce:

```text
sudo: unconfined_u:sysadm_r:sysadm_t:<level> is not a valid context
```

To use the SELinux sudo transition, map the administrator to `staff_u`. Alternatively, map the administrator directly to `sysadm_u` and use a direct SELinux administrator session.

## Direct `sysadm_u` Administrator Model

Use this model when approved policy requires administrators to log in directly as `sysadm_r:sysadm_t`.

Map the local `wheel` group to `sysadm_u`:

```bash
# Add the mapping if it does not already exist
semanage login -a -s sysadm_u %wheel

# Modify the mapping if it already exists
semanage login -m -s sysadm_u %wheel
```

Enable direct SSH login for `sysadm_u`:

```bash
getsebool ssh_sysadm_login
setsebool -P ssh_sysadm_login on
```

Verify the mapping:

```bash
semanage login -l | grep '%wheel'
```

Expected mapping:

```text
%wheel  sysadm_u  s0-s0:c0.c1023  *
```

After logging out and back in, verify the administrator session:

```bash
id -Z
```

Expected context:

```text
sysadm_u:sysadm_r:sysadm_t:<level>
```

> **Note:** In this model, the administrator is already in `sysadm_r:sysadm_t` before running `sudo -i`. Sudo does not perform the `staff_t` to `sysadm_t` transition.

## `staff_u` Sudo Context-Elevation Model

Use this model when approved policy requires administrators to log in with a confined `staff_t` context and elevate to `sysadm_t` only through `sudo`.

### 1. Create a SELinux Sudoers Rule

Create a dedicated sudoers drop-in:

```bash
visudo -f /etc/sudoers.d/selinux_sudo
```

Add the following rule:

```sudoers
%wheel ALL=(ALL) TYPE=sysadm_t ROLE=sysadm_r ALL
```

Set ownership, mode, and validate:

```bash
chown root:root /etc/sudoers.d/selinux_sudo
chmod 0440 /etc/sudoers.d/selinux_sudo
visudo -c
```

### 2. Map `wheel` to `staff_u`

```bash
# Add the mapping if it does not already exist
semanage login -a -s staff_u %wheel

# Modify the mapping if it already exists
semanage login -m -s staff_u %wheel
```

Verify:

```bash
semanage login -l | grep '%wheel'
```

Expected mapping:

```text
%wheel  staff_u  s0-s0:c0.c1023  *
```

> **Important:** Users affected by a new or changed SELinux login mapping must log out and log back in before the mapping applies.

### 3. Verify the Sudo Context Transition

After a fresh SSH login:

```bash
id -Z
```

Expected normal administrator context:

```text
staff_u:staff_r:staff_t:<level>
```

Start an administrative shell:

```bash
sudo -i
```

Verify the elevated context:

```bash
id -Z
```

Expected elevated context:

```text
staff_u:sysadm_r:sysadm_t:<level>
```

Verify the applicable sudo rule:

```bash
sudo -l
```

> **Note:** `ssh_sysadm_login` is not required for the normal `staff_u` SSH login because the user logs in as `staff_r:staff_t`, not directly as `sysadm_r:sysadm_t`.

{: .warning }
> Do not change an existing `%wheel → sysadm_u` mapping to `staff_u` without first validating the approved model, retaining an active administrative session, and testing a separate administrator account.
>
> If administrators currently use direct `sysadm_u` SSH sessions, disabling `ssh_sysadm_login` before validation can prevent their SSH login.

## Persistent File Contexts

Use `semanage fcontext` to define a persistent policy rule and `restorecon` to apply it.

```bash
# Add a persistent context rule
semanage fcontext -a -t httpd_sys_content_t "/web(/.*)?"

# Apply the policy-defined context
restorecon -Rv /web

# Verify
ls -ldZ /web
semanage fcontext -l | grep /web
```

If the path already has a custom rule, modify it:

```bash
semanage fcontext -m -t httpd_sys_content_t "/web(/.*)?"
restorecon -Rv /web
```

| Command | Purpose |
|---|---|
| `semanage fcontext` | Manage persistent file-context rules. |
| `semanage port` | Manage persistent port labels. |
| `semanage login` | Manage Linux user/group-to-SELinux-user mappings. |
| `-a` / `-m` / `-d` | Add, modify, or delete a rule. |
| `-t <type>` | Specify the SELinux type. |
| `restorecon -Rv <path>` | Apply expected context recursively. |

### Common Types

| Type | Use |
|---|---|
| `httpd_sys_content_t` | Read-only Apache content. |
| `httpd_sys_rw_content_t` | Apache-writable content. |
| `httpd_sys_script_exec_t` | Apache CGI scripts. |
| `ssh_port_t` | SSH service ports. |
| `http_port_t` | HTTP and HTTPS service ports. |
| `staff_t` | Confined administrator login session. |
| `sysadm_t` | SELinux system-administrator session. |

### File-Creation Context Behavior

| Action | Typical Result |
|---|---|
| Create directly in destination | New file receives the destination path's default context. |
| Copy into destination with `cp` | New destination file normally receives the destination path's default context. |
| Move within the same file system | File normally retains its original context. |
| Move across file systems | Typically behaves as copy and remove; destination can receive the destination path's default context. |
| Restore or deploy files | Run `restorecon` to apply the policy-defined context. |

> **Recommendation:** Run `restorecon -v <file>` or `restorecon -Rv <directory>` after copying, restoring, moving, or deploying files into policy-controlled paths.

## Port Labels

Use `semanage port` when a service listens on a nonstandard port.

```bash
# List SSH-related port labels
semanage port -l | grep ssh_port_t

# Add SSH label to TCP port 2022
semanage port -a -t ssh_port_t -p tcp 2022

# Modify an existing port label
semanage port -m -t ssh_port_t -p tcp 2022

# Remove a custom port label
semanage port -d -p tcp 2022
```

> **Note:** Labeling a port for SELinux does not open the port in firewalld. Configure both SELinux and firewall policy when required.

## SELinux Booleans

Booleans enable or disable defined policy behavior without creating a custom policy module.

```bash
# List booleans
getsebool -a

# Search for service-related booleans
getsebool -a | grep httpd

# Display one boolean
getsebool <boolean>

# Set a boolean persistently
setsebool -P <boolean> on
```

{: .warning }
> Verify the purpose and security impact of a boolean before setting it persistently with `-P`.

## Troubleshoot SELinux Denials

1. Confirm service configuration and standard Linux permissions.
2. Search for AVC denials.
3. Identify source and target contexts.
4. Correct the path label, port label, boolean, login mapping, or service configuration.
5. Retest in enforcing mode.

```bash
# Search recent AVC denials
ausearch -m AVC,USER_AVC,SELINUX_ERR,USER_SELINUX_ERR -ts recent -i

# Review AVC entries in audit logs
grep AVC /var/log/audit/audit.log

# If auditd is unavailable, review kernel messages
dmesg | grep -i -e type=1300 -e type=1400

# Controlled permissive-mode test
setenforce 0
# Test the affected service
setenforce 1
```

Optional diagnostic tools:

```bash
# Install when available through Satellite
dnf install -y setroubleshoot-server

# Review setroubleshoot messages
journalctl -t setroubleshoot -b
```

{: .warning }
> An AVC denial usually indicates a configuration or labeling issue. Do not generate or install a custom SELinux policy module without reviewing the denial, validating the required access, and following the approved change process.

## Important Tips

- Keep SELinux enforcing unless an approved procedure requires otherwise.
- Wheel membership does not automatically change the SELinux user mapping.
- Use `%wheel → sysadm_u` for direct SELinux administrator sessions; enable `ssh_sysadm_login` for SSH access.
- Use `%wheel → staff_u` with an SELinux-aware sudoers rule for sudo context elevation.
- Do not expect `unconfined_u` to transition to `sysadm_r:sysadm_t` through the standard sudo transition.
- Use `semanage user -l`, `semanage login -l`, and `id -Z` to verify SELinux users, mappings, roles, and active contexts.
- Use `semanage` for persistent file-context, port-label, and login-mapping changes.
- Use `restorecon`, not `chcon`, for normal context correction.
- Check AVC denials before disabling SELinux or changing policy.
- Configure both SELinux port labels and firewalld rules for nonstandard service ports.

## References

- [Red Hat Enterprise Linux 10: Managing confined and unconfined users](https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/10/html/using_selinux/managing-confined-and-unconfined-users)
- [Red Hat Enterprise Linux 10: Changing SELinux states and modes](https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/10/html/using_selinux/changing-selinux-states-and-modes)
- [Red Hat Enterprise Linux 10: Configuring SELinux for nonstandard service configurations](https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/10/html/using_selinux/configuring-selinux-for-applications-and-services-with-non-standard-configurations)
- [Red Hat Knowledgebase: SELinux sudo role and type transitions](https://access.redhat.com/kb/6597661)
- `man selinux`
- `man semanage`
- `man semanage-login`
- `man semanage-user`
- `man sudoers`
- `man restorecon`
- `man matchpathcon`
- `man getsebool`
- `man setsebool`
- `man ausearch`

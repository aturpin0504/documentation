---
layout: default
title: auditd
parent: Quick Reference
grand_parent: RHEL
nav_order: 11
---

# RHEL Audit System (`auditd`)

Audit policy, rule management, immutable mode, and audit-log investigation.

> **Scope:** RHEL 8–10 systems.
>
> **Administrative workflow:** Run administrative commands from the root shell after `sudo -i`.
>
> **Baseline:** Apply approved STIG, organizational, and application audit rules. Do not substitute this reference for the current approved baseline.

## Overview

The Linux Audit subsystem records security-relevant kernel and user-space events for accountability, investigation, and compliance.

| Tool | Purpose |
|---|---|
| `auditd` | Receives audit events and writes logs, typically to `/var/log/audit/audit.log`. |
| `auditctl` | Views audit status and active kernel rules; can modify mutable runtime rules. |
| `augenrules` | Compiles `/etc/audit/rules.d/*.rules` into `/etc/audit/audit.rules`. |
| `ausearch` | Searches audit events. |
| `aureport` | Creates summary reports from audit logs. |

Audit records can include the originating login identity (`auid`), current user IDs, command, result, path, syscall, time, and SELinux context.

> **Note:** Audit records activity; they do not prevent it. Use SELinux, file permissions, authentication controls, and other security mechanisms to enforce access restrictions.

## Audit Service Management

Use the `service` command for `auditd` actions so the invoking Audit UID (`auid`) is correctly recorded.

```bash
# Display audit daemon status
service auditd status

# Rotate audit logs
service auditd rotate

# Resume logging after a suspension
service auditd resume

# Reload audit daemon configuration
service auditd reload

# Restart auditd during approved maintenance
service auditd restart

# Enable auditd at boot
systemctl enable auditd

# Display systemd service status
systemctl status auditd
```

{: .warning }
> Restarting `auditd` can affect audit collection. Use `service auditd restart` only as part of an approved troubleshooting or maintenance procedure.

## Audit Configuration Files

| Location | Purpose |
|---|---|
| `/etc/audit/auditd.conf` | Audit daemon storage, rotation, disk-space, and failure-action configuration. |
| `/etc/audit/rules.d/*.rules` | Persistent audit rule source files. |
| `/etc/audit/audit.rules` | Compiled audit rules loaded at startup; do not edit directly when using `augenrules`. |
| `/var/log/audit/audit.log` | Default audit log location. |

## Check Audit Status and Active Rules

```bash
# Display active kernel audit status
auditctl -s

# List active kernel audit rules
auditctl -l

# Display audit daemon status
service auditd status

# Check audit-log disk use
du -sh /var/log/audit
```

| `auditctl -s` Field | Meaning |
|---|---|
| `enabled 0` | Auditing disabled. |
| `enabled 1` | Auditing enabled and mutable. |
| `enabled 2` | Auditing enabled and immutable until reboot. |
| `lost` | Number of audit events dropped by the kernel. Investigate nonzero values. |
| `backlog` | Current kernel audit queue depth. |

## Immutable Mode

The `-e` control sets the kernel audit state.

| Rule | Meaning |
|---|---|
| `-e 0` | Disable auditing. |
| `-e 1` | Enable auditing; runtime rules remain mutable. |
| `-e 2` | Enable auditing and lock active kernel rules until reboot. |

In an immutable configuration, the completed persistent ruleset ends with:

```text
-e 2
```

{: .important }
> When `-e 2` is active, the kernel rejects runtime audit-rule changes, including changes made by `auditctl` or `augenrules --load`.
>
> To modify policy:
>
> 1. Update persistent rule files.
> 2. Validate and compile the completed ruleset.
> 3. Schedule an approved reboot.
> 4. Verify the loaded rules after startup.

Do not use `auditctl -e 0` or `auditctl -e 1` to attempt to unlock an immutable configuration.

## Global Audit Controls

| Control | Purpose |
|---|---|
| `-D` | Clear existing rules before loading the approved ruleset. |
| `-b <size>` | Set the kernel audit backlog buffer size. |
| `--backlog_wait_time <milliseconds>` | Set kernel wait time for audit backlog space. |
| `-f <mode>` | Set failure behavior. Validate the approved policy before changing. |
| `--loginuid-immutable` | Prevent processes from changing their Audit UID after login. |
| `-e 2` | Enable and lock audit configuration until reboot. |

Example baseline-control file:

```text
# /etc/audit/rules.d/10-base-config.rules

-D
-b 8192
-f 2
--backlog_wait_time 60000
--loginuid-immutable
```

> **Note:** Keep one approved value for each `-D`, `-b`, `-f`, and `-e` control across the completed policy.

## Audit Rule Components

| Component | Purpose |
|---|---|
| `-a always,exit` | Record a matching system call after completion. |
| `-w <path>` | Legacy file or directory watch. |
| `-F arch=b64` | Apply a syscall rule to the 64-bit ABI. |
| `-S <syscall>` | Identify system calls to monitor. |
| `-F path=<path>` | Limit a syscall rule to a path. |
| `-F perm=wa` | Limit a path rule to write and attribute changes. |
| `-F auid>=1000` | Limit events to interactive-user identities. |
| `-F auid!=unset` | Exclude processes without a login identity. |
| `-F exit=-EACCES` | Match access-denied failures. |
| `-F exit=-EPERM` | Match operation-not-permitted failures. |
| `-C uid!=euid` | Match real/effective UID changes. |
| `-C gid!=egid` | Match real/effective GID changes. |
| `-k <key>` | Add a searchable rule key. |

Example deletion rule:

```text
-a always,exit -F arch=b64 -S unlink -S unlinkat \
-F auid>=1000 -F auid!=unset -F key=delete
```

Example configuration-file watch:

```text
-w /etc/ssh/sshd_config -p wa -k sshd_config
```

> **Note:** `auid` identifies the original login identity and normally remains associated with activity performed through `sudo` or `su`.

## Rule File Organization

Use one documented persistent-rule model per host.

### Unified Model

Use one source file when a single team or baseline owns the complete policy:

```text
/etc/audit/rules.d/audit.rules
```

Requirements:

- Keep one active `.rules` file.
- Maintain the complete approved policy in that file.
- Include global controls and the final `-e 2` directive when required by the applicable STIG.
- Do not manually maintain `/etc/audit/audit.rules`.

Example ending:

```text
# Final rule in /etc/audit/rules.d/audit.rules
-e 2
```

### Modular Model

Use numbered files when baseline, application, and local rules are managed separately:

| File | Purpose |
|---|---|
| `10-base-config.rules` | Global controls, backlog, and failure settings. |
| `30-baseline.rules` | Approved baseline or STIG rules. |
| `50-privileged.rules` | Privileged-command or privilege-change rules. |
| `70-local.rules` | Approved local or application-specific rules. |
| `99-finalize.rules` | Final immutable setting. |

Example final rule file:

```text
# /etc/audit/rules.d/99-finalize.rules

-e 2
```

{: .warning }
> Do not mix independently managed unified and modular rule sources without deliberate review. Conflicting `-D`, `-b`, `-f`, or `-e` directives can produce an unintended compiled policy.

## Compile and Apply Persistent Rules with `augenrules`

After assembling the complete approved ruleset—whether using the unified or modular model—use `augenrules` to validate, compile, and, when possible, load the persistent policy.

```bash
# Confirm the intended source files are present
ls -1 /etc/audit/rules.d/*.rules

# Check whether source files produce a changed compiled ruleset
augenrules --check

# Compile source files and attempt to load the ruleset
augenrules --load

# Review compiled output
cat /etc/audit/audit.rules

# Review active kernel audit status and rules
auditctl -s
auditctl -l
```

| Command | Result |
|---|---|
| `augenrules --check` | Checks whether source files would change `/etc/audit/audit.rules`; does not modify active kernel rules. |
| `augenrules --load` | Compiles source files, updates `/etc/audit/audit.rules` when needed, and attempts to load rules into the kernel. |
| `auditctl -s` | Displays the active audit state, backlog, and lost-event count. |
| `auditctl -l` | Displays rules currently active in kernel memory. |

> **Important:** Run these commands only after all approved source files and global controls are in place.
>
> When required by the applicable STIG, include `-e 2` in the completed persistent ruleset:
>
> - **Unified model:** Make `-e 2` the final rule in `/etc/audit/rules.d/audit.rules`.
> - **Modular model:** Place `-e 2` in `/etc/audit/rules.d/99-finalize.rules`.
>
> If the active audit configuration is already immutable (`enabled 2`), `augenrules --load` can update `/etc/audit/audit.rules` on disk but cannot replace active kernel rules. Schedule an approved reboot to load the revised ruleset.

## Search Audit Logs with `ausearch`

Use `-i` to interpret IDs, timestamps, syscalls, and encoded fields.

| Task | Command |
|---|---|
| Search by rule key | `ausearch -k <key> -i` |
| Search by file path | `ausearch -f <path> -i` |
| Search by Audit UID | `ausearch -ua <auid> -i` |
| Search by event type | `ausearch -m <type> -i` |
| Search by syscall | `ausearch -sc <syscall> -i` |
| Search failed events | `ausearch -sv no -i` |
| Search a time range | `ausearch -ts <start> -te <end> -i` |
| Search one event ID | `ausearch -a <event-id> -i` |

Examples:

```bash
# Failed authentication events today
ausearch -m USER_AUTH -sv no -ts today -i

# Events associated with an audit-rule key
ausearch -k identity -ts today -i

# Failed events involving a sensitive file
ausearch -f /etc/shadow -sv no -ts today -i

# SELinux AVC denials
ausearch -m AVC,USER_AVC,SELINUX_ERR,USER_SELINUX_ERR -ts recent -i
```

## Generate Reports with `aureport`

| Task | Command |
|---|---|
| Overall audit summary | `aureport --summary` |
| Authentication report | `aureport --auth -i` |
| Failed authentications | `aureport --auth --failed -i` |
| Login report | `aureport --login -i` |
| Account and group modifications | `aureport --mods -i` |
| File-access report | `aureport --file --summary` |
| Rule-key report | `aureport --key --summary` |
| Executed-program report | `aureport --executable --summary` |
| Syscall report | `aureport --syscall --summary` |

## Administrative Checklist

1. Confirm the approved audit baseline and source-management model.
2. Assemble all approved rule files and controls.
3. Confirm one approved value for `-D`, `-b`, `-f`, and `-e`.
4. Ensure `-e 2` is the final persistent rule when required.
5. Run `augenrules --check`.
6. Run `augenrules --load` when the active configuration is mutable.
7. If `auditctl -s` shows `enabled 2`, schedule an approved reboot.
8. Verify post-change status with `auditctl -s`.
9. Verify active rules with `auditctl -l`.
10. Investigate nonzero `lost` events and audit-log disk-space conditions.
11. Record the change according to organizational change-control and records procedures.

## References

- [Red Hat Enterprise Linux 10: Auditing the system](https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/10/html/risk_reduction_and_recovery_operations/auditing-the-system)
- [Red Hat Enterprise Linux 10: Troubleshooting SELinux audit events](https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/10/html/using_selinux/troubleshooting-problems-related-to-selinux)
- `man auditd`
- `man auditd.conf`
- `man auditctl`
- `man audit.rules`
- `man augenrules`
- `man ausearch`
- `man aureport`

---
layout: default
title: auditd
parent: Quick Reference
grand_parent: RHEL
nav_order: 11
---

# RHEL Audit System (`auditd`)

Audit policy, rules, immutable mode, and audit-log investigation.

> **Scope:** RHEL 8–10 systems.  
> **Administrative workflow:** Run administrative commands from the root shell after `sudo -i`.  
> **Baseline:** Apply approved STIG, organizational, and application rules. This page does not replace the current approved baseline.

## Overview

The Linux Audit subsystem records security-relevant kernel and user-space events for accountability, investigation, and compliance.

| Tool | Purpose |
|---|---|
| `auditd` | Receives events and writes logs, usually `/var/log/audit/audit.log`. |
| `auditctl` | Views status and active kernel rules; can modify mutable runtime rules. |
| `augenrules` | Compiles `/etc/audit/rules.d/*.rules` into `/etc/audit/audit.rules`. |
| `ausearch` | Searches audit events. |
| `aureport` | Creates audit-log summary reports. |

Audit records can include Audit UID (`auid`), current IDs, command, result, path, syscall, time, and SELinux context.

> Audit records activity; they do not prevent it. Use SELinux, permissions, authentication, and other controls to enforce access restrictions.

## Service Management

Use `service` for `auditd` actions so the invoking Audit UID is recorded correctly.

| Task | Command |
|---|---|
| Check `auditd` status | `service auditd status` |
| Rotate audit logs | `service auditd rotate` |
| Resume audit logging | `service auditd resume` |
| Reload `auditd` configuration | `service auditd reload` |
| Restart `auditd` | `service auditd restart` |
| Enable `auditd` at boot | `systemctl enable auditd` |
| Check systemd unit status | `systemctl status auditd` |

{: .warning }
> Restarting `auditd` can affect audit collection. Use `service auditd restart` only during approved troubleshooting or maintenance.

## Configuration and Status

| Location | Purpose |
|---|---|
| `/etc/audit/auditd.conf` | Storage, rotation, disk-space, and failure-action settings. |
| `/etc/audit/rules.d/*.rules` | Persistent audit-rule source files. |
| `/etc/audit/audit.rules` | Compiled rules loaded at startup; do not edit directly when using `augenrules`. |
| `/var/log/audit/audit.log` | Default audit log. |

| Task | Command |
|---|---|
| Check daemon status | `auditctl -s` |
| List active kernel rules | `auditctl -l` |
| Check service state | `service auditd status` |
| Check audit log disk usage | `du -sh /var/log/audit` |

| `auditctl -s` field | Meaning |
|---|---|
| `enabled 0` | Auditing disabled. |
| `enabled 1` | Auditing enabled; runtime rules mutable. |
| `enabled 2` | Auditing enabled; rules immutable until reboot. |
| `lost` | Kernel-dropped events; investigate nonzero values. |
| `backlog` | Current kernel audit queue depth. |

## Immutable Mode

| Rule | Meaning |
|---|---|
| `-e 0` | Disable auditing. |
| `-e 1` | Enable auditing with mutable runtime rules. |
| `-e 2` | Enable auditing and lock rules until reboot. |

An immutable persistent policy ends with `-e 2`.

{: .important }
> With `-e 2`, the kernel rejects runtime rule changes, including `auditctl` and `augenrules --load`.
>
> To change immutable policy: update persistent rules, validate and compile the complete ruleset, schedule an approved reboot, and verify loaded rules after startup.
>
> Do not use `auditctl -e 0` or `auditctl -e 1` to attempt to unlock an immutable configuration.

## Global Controls and Rule Components

| Control | Purpose |
|---|---|
| `-D` | Clear rules before loading the approved ruleset. |
| `-b <size>` | Set kernel backlog buffer size. |
| `--backlog_wait_time <milliseconds>` | Set wait time for backlog space. |
| `-f <mode>` | Set failure behavior; validate approved policy first. |
| `--loginuid-immutable` | Prevent processes from changing Audit UID after login. |
| `-e 2` | Enable and lock configuration until reboot. |

```text
# /etc/audit/rules.d/10-base-config.rules

-D
-b 8192
-f 2
--backlog_wait_time 60000
--loginuid-immutable
```

> Keep one approved value for each `-D`, `-b`, `-f`, and `-e` control across the completed policy.

| Component | Purpose |
|---|---|
| `-a always,exit` | Record matching syscall after completion. |
| `-w <path>` | Legacy file or directory watch. |
| `-F arch=b64` | Limit syscall rule to 64-bit ABI. |
| `-S <syscall>` | Syscalls to monitor. |
| `-F path=<path>` | Limit syscall rule to a path. |
| `-F perm=wa` | Limit path rule to write and attribute changes. |
| `-F auid>=1000` | Limit to interactive-user identities. |
| `-F auid!=unset` | Exclude processes with no login identity. |
| `-F exit=-EACCES` / `-F exit=-EPERM` | Match access-denied / operation-not-permitted failures. |
| `-C uid!=euid` / `-C gid!=egid` | Match real/effective UID or GID changes. |
| `-k <key>` | Add a searchable rule key. |

```text
# Deletion activity
-a always,exit -F arch=b64 -S unlink -S unlinkat \
-F auid>=1000 -F auid!=unset -F key=delete

# Configuration watch
-w /etc/ssh/sshd_config -p wa -k sshd_config
```

> `auid` identifies the original login identity and normally remains associated with activity performed through `sudo` or `su`.

## Persistent Rule Organization

Use one documented source-management model per host.

### Unified Model

Use one source file (`/etc/audit/rules.d/audit.rules`) when one team or baseline owns the complete policy.

Requirements:

- Keep one active `.rules` file.
- Maintain the complete approved policy there.
- Include global controls and final `-e 2` when required.
- Do not manually maintain `/etc/audit/audit.rules`.

```text
# Final rule in /etc/audit/rules.d/audit.rules
-e 2
```

### Modular Model

Use separate numbered files when baseline, application, and local rules are managed independently:

| File | Purpose |
|---|---|
| `10-base-config.rules` | Global controls, backlog, and failure settings. |
| `30-baseline.rules` | Approved baseline or STIG rules. |
| `50-privileged.rules` | Privileged-command or privilege-change rules. |
| `70-local.rules` | Approved local or application-specific rules. |
| `99-finalize.rules` | Final immutable setting. |

```text
# /etc/audit/rules.d/99-finalize.rules
-e 2
```

{: .warning }
> Do not mix independently managed unified and modular sources without deliberate review. Conflicting `-D`, `-b`, `-f`, or `-e` controls can produce an unintended compiled policy.

## Compile and Apply Rules with `augenrules`

Run only after all approved source files and controls are in place.

```bash
# Review rule files and compile/load with augenrules
ls -1 /etc/audit/rules.d/*.rules
augenrules --check
augenrules --load

# Verify compiled rules and active daemon state
cat /etc/audit/audit.rules
auditctl -s
auditctl -l
```

| Command | Result |
|---|---|
| `augenrules --check` | Checks whether source rules would change `/etc/audit/audit.rules`; does not modify active kernel rules. |
| `augenrules --load` | Compiles rules, updates `/etc/audit/audit.rules` if needed, and attempts to load rules into the kernel. |
| `auditctl -s` | Displays active state, backlog, and lost-event count. |
| `auditctl -l` | Displays active in-memory kernel rules. |

> Where required, make `-e 2` the final rule: `/etc/audit/rules.d/audit.rules` for unified policy or `/etc/audit/rules.d/99-finalize.rules` for modular policy.
>
> If `auditctl -s` reports `enabled 2`, `augenrules --load` can update the compiled on-disk file but cannot replace active kernel rules. Schedule an approved reboot.

## Search Audit Logs with `ausearch`

Use `-i` to interpret IDs, timestamps, syscalls, and encoded fields.

| Task | Command |
|---|---|
| Search by key, path, or Audit UID | `ausearch -k <key> -i`; `ausearch -f <path> -i`; `ausearch -ua <auid> -i` |
| Search by event type or syscall | `ausearch -m <type> -i`; `ausearch -sc <syscall> -i` |
| Search failed events | `ausearch -sv no -i` |
| Search time range or event ID | `ausearch -ts <start> -te <end> -i`; `ausearch -a <event-id> -i` |

```bash
# Failed authentication attempts today
ausearch -m USER_AUTH -sv no -ts today -i

# Events matching the identity key today
ausearch -k identity -ts today -i

# Failed access attempts on /etc/shadow today
ausearch -f /etc/shadow -sv no -ts today -i

# Recent SELinux AVC and policy error events
ausearch -m AVC,USER_AVC,SELINUX_ERR,USER_SELINUX_ERR -ts recent -i
```

## Reports with `aureport`

| Task | Command |
|---|---|
| Overall summary | `aureport --summary` |
| Authentication; failed authentication | `aureport --auth -i`; `aureport --auth --failed -i` |
| Login report | `aureport --login -i` |
| Account/group modifications | `aureport --mods -i` |
| File-access report | `aureport --file --summary` |
| Rule-key report | `aureport --key --summary` |
| Executed-program report | `aureport --executable --summary` |
| Syscall report | `aureport --syscall --summary` |

## Administrative Checklist

1. Confirm the approved baseline and unified or modular model.
2. Assemble approved source rules and controls.
3. Confirm one approved `-D`, `-b`, `-f`, and `-e` value.
4. Make `-e 2` final when required.
5. Run `augenrules --check`.
6. Run `augenrules --load` only when active rules are mutable.
7. If `enabled 2`, schedule an approved reboot.
8. Verify with `auditctl -s` and `auditctl -l`.
9. Investigate nonzero `lost` events and audit-log disk conditions.
10. Record changes under organizational change-control and records procedures.

## References

| Topic | Reference |
|---|---|
| Auditing the system (RHEL 10) | [Red Hat Enterprise Linux 10: Auditing the system](https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/10/html/risk_reduction_and_recovery_operations/auditing-the-system) |
| Troubleshooting SELinux audit events | [Red Hat Enterprise Linux 10: Troubleshooting SELinux audit events](https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/10/html/using_selinux/troubleshooting-problems-related-to-selinux) |
| Audit daemon | `man auditd` |
| Audit daemon configuration | `man auditd.conf` |
| Audit control utility | `man auditctl` |
| Audit rules syntax | `man audit.rules` |
| Audit rules compiler | `man augenrules` |
| Audit log search | `man ausearch` |
| Audit summary reports | `man aureport` |

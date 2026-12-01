---
layout: default
title: auditd
parent: Quick Reference
grand_parent: RHEL
nav_order: 11
---

# RHEL Audit System (`auditd`) Summary and Quick Reference

## Executive Summary

The **Linux Audit subsystem (`auditd`)** provides kernel-level security telemetry across Red Hat Enterprise Linux (RHEL). Guided by configured rules, it monitors system activity and produces audit logs that support accountability, investigation, and compliance activities.

For environments subject to applicable DISA Security Technical Implementation Guide (STIG) requirements, audit rules support accountability for administrative actions, configuration changes, authentication events, and other security-relevant activity.

Audit rules can be managed through either:

1. A **single unified source file**, which is easier to review and maintain when one organization owns the complete audit policy.
2. **Multiple modular rule files**, which is useful when baseline, application, and local policies are maintained separately.

Both approaches produce a consolidated ruleset that is loaded into the kernel.

---

## What Is `auditd`

- **Purpose:** `auditd` records security-relevant activity on RHEL systems to support accountability, incident investigation, and compliance requirements.

- **What it records:** Audit rules can track authentication events, privilege escalation, changes to sensitive files and configurations, kernel-module activity, filesystem mounts, and access to audit logs. Records can include the originating login identity (`auid`), time, command, result, affected file or resource, and relevant SELinux context.

- **How it is used:** Administrators use audit logs to identify who performed an action, what changed, when it occurred, and whether it succeeded or failed. Rules can target specific users, commands, system calls, paths, or security labels.

- **What it does not do:** `auditd` is a detection and recording capability, not an access-control mechanism. It does not block actions, inspect network payloads, capture activity that never reaches the kernel, or record application-specific events unless the application generates audit records.

## Core Tooling

| Tool | Purpose |
| :--- | :--- |
| **`auditd`** | Kernel log-capture daemon that receives audit records and writes them to persistent storage, typically `/var/log/audit/audit.log`. |
| **`auditctl`** | Runtime utility to query kernel audit status, check loaded rules, and dynamically modify in-memory audit rules when the configuration is mutable. |
| **`augenrules`** | Utility that compiles rule source files in `/etc/audit/rules.d/` into `/etc/audit/audit.rules` and can load the compiled rules into the kernel. |
| **`ausearch`** | Forensic search utility to query and filter audit logs by user ID, event type, timestamp, rule key, or outcome. |
| **`aureport`** | Summary-reporting tool that generates tabular metrics and aggregate reports from audit records. |

---

## `auditd` Daemon Administration

### Purpose and Configuration

`auditd` is the user-space daemon responsible for receiving audit event records from the Linux kernel and writing them reliably to persistent storage, typically `/var/log/audit/audit.log`.

Configure the daemon in `/etc/audit/auditd.conf`. The file controls disk thresholds, space actions, buffer settings, and log-file rotation policies.

### Daemon State and Service Management

In a STIG-configured system, audit rules commonly end with `-e 2`, which locks the kernel audit configuration until reboot. Do not use `auditctl -e 0` or `auditctl -e 1` on a system operating in immutable mode; the kernel rejects those changes.

To modify audit rules when immutable mode is active:

1. Update the persistent rule source files.
2. Validate the generated ruleset.
3. Schedule and perform an approved reboot.
4. Verify the loaded kernel configuration after startup.

Use `service auditd <action>` for direct daemon and log-management actions:

| Command | Purpose |
| :--- | :--- |
| `service auditd status` | Displays the current status of the `auditd` daemon. |
| `service auditd rotate` | Rotates log files in `/var/log/audit/`. |
| `service auditd resume` | Resumes logging after a space-related suspension or similar condition. |
| `service auditd reload` or `service auditd force-reload` | Reloads daemon configuration from `/etc/audit/auditd.conf`. |
| `service auditd restart` | Restarts the daemon during approved maintenance. |
| `service auditd condrestart` or `service auditd try-restart` | Restarts the daemon only when it is already running. |

> **Important:** The final compiled audit ruleset must end with the intended `-e` directive. In an immutable configuration, this is normally `-e 2`. Changes to rules or the audit enabled state require updating persistent configuration and rebooting the host.
>
> Use `auditctl -s` after reboot to verify the active kernel audit state. Use the `service` command for direct `auditd` management so the invoking user's Audit UID (`auid`) is recorded properly. Use `systemctl enable auditd` to configure startup at boot and `systemctl status auditd` to view service status.

---

## Audit Rule Reference

Audit rules are defined persistently in source files and loaded into kernel memory at startup. When `augenrules` is used, `/etc/audit/audit.rules` is generated from the source files in `/etc/audit/rules.d/`.

Use `auditctl` primarily to verify the active kernel configuration:

```bash
# View active audit status, including enabled state, backlog, and lost events
sudo auditctl -s

# List rules currently loaded in kernel memory
sudo auditctl -l
```

On a system configured for immutable auditing, verify that `enabled` is `2`. Investigate any nonzero `lost` value because it indicates audit events were dropped.

Do not attempt to change active rules with `auditctl` while immutable mode is enabled.

### Global Audit Controls

These settings apply to the audit subsystem as a whole.

| Parameter | Purpose |
| :--- | :--- |
| `-D` | Clears existing rules before loading the configured ruleset. |
| `-b 8192` | Sets the kernel audit backlog buffer size. A larger buffer can absorb short bursts of audit activity. |
| `--backlog_wait_time 60000` | Sets how long the kernel waits for buffer space during a burst before events can be dropped. The value is in milliseconds. |
| `-f 2` | Sets the kernel audit failure mode to `panic`. |
| `--loginuid-immutable` | Prevents a process from changing its Audit User ID (`auid`) after login. |
| `-e 2` | Enables auditing and locks the active audit configuration until reboot. |

> **Control-directive handling:** When `augenrules` compiles rule files, it emits the final applicable plain `-D` first, the final `-b` second, the final `-f` third, and the final `-e` last. Do not depend solely on source-file order to establish the effective value of these controls.

### Rule Components

Each audit rule identifies activity to monitor and can include filters that limit when a record is generated. Multiple `-F` filters in the same rule are evaluated together; all conditions must match.

| Parameter | Purpose |
| :--- | :--- |
| `-a always,exit` | Creates a system-call rule that records an event after the system call completes. |
| `-w <path>` | Creates a legacy file or directory watch. |
| `-F arch=b32` / `-F arch=b64` | Applies a system-call rule to the 32-bit or 64-bit application binary interface (ABI). Most system-call rules require both on systems that execute both 32-bit and 64-bit binaries. |
| `-S <syscall>` | Identifies system calls to monitor, such as `openat`, `chmod`, `execve`, `unlink`, or `umount2`. |
| `-F path=<path>` | Limits a system-call rule to a specified file or directory path. |
| `-F perm=wa` | Limits a path-based rule to write (`w`) and attribute-change (`a`) activity. |
| `-p wa` | Sets permissions monitored by a legacy `-w` watch: write (`w`) and attribute change (`a`). |
| `-F exit=-EACCES` | Records access failures caused by insufficient permission. |
| `-F exit=-EPERM` | Records failures caused by an operation not being permitted. |
| `-F auid>=1000` | Limits a rule to activity originating from regular interactive users. |
| `-F auid!=unset` | Excludes processes without a login identity, such as many background services. |
| `-F auid=0` | Limits a rule to activity originating from a direct root login. |
| `-C uid!=euid` | Identifies execution where the real user ID differs from the effective user ID, such as a setuid privilege change. |
| `-C gid!=egid` | Identifies execution where the real group ID differs from the effective group ID, such as a setgid privilege change. |
| `-F euid=0` / `-F egid=0` | Limits a privilege-change rule to events where the effective user or group is root. |
| `-k <key>` or `-F key=<key>` | Adds a searchable label to generated events, such as `access`, `identity`, `delete`, or `perm_mod`. |

### Reading a Rule

```bash
-a always,exit -F arch=b64 -S unlink -S unlinkat \
-F auid>=1000 -F auid!=unset -F key=delete
```

This rule records 64-bit file-deletion activity through `unlink` or `unlinkat` when it originates from an interactive user. Matching events are labeled `delete`.

### Key Points

- Global controls configure audit behavior for the entire host.
- Rule components define the activity, users, files, and outcomes to record.
- `auid` identifies the original logged-in user, even after `sudo` or `su`.
- `-k` labels records for later searches with `ausearch`.
- The final effective `-e` directive must lock the configuration only after all ordinary rules have loaded.

---

## `augenrules` Reference

### Purpose

`augenrules` compiles rule source files stored in `/etc/audit/rules.d/*.rules` into the consolidated `/etc/audit/audit.rules` configuration file. It can also load the resulting ruleset into the kernel.

When using `augenrules`, manage policy in `/etc/audit/rules.d/` and treat `/etc/audit/audit.rules` as generated output.

### Key Tasks

- Supports either unified or modular persistent-rule management.
- Compiles source rule files into a single ruleset for the kernel.
- Provides a validation mechanism for configuration-management tools.
- Helps prevent manual edits to the generated `/etc/audit/audit.rules` file from being overwritten.

### Common Syntax

```bash
# Compile source rule files and attempt to load the result into kernel memory
sudo augenrules --load

# Check whether the generated ruleset differs from the current compiled file
sudo augenrules --check
```

### Bottom Line Up Front

- **`augenrules --load`:** Reads all `.rules` files in `/etc/audit/rules.d/`, compiles the effective ruleset, updates `/etc/audit/audit.rules` when needed, and attempts to load the compiled rules into active kernel memory.
- **`augenrules --check`:** Checks whether the source files would produce a different `/etc/audit/audit.rules` file. It does not modify the active kernel rules.
- **`-e 2` immutable mode:** Sets a one-way lock in the Linux kernel. Once set, the kernel rejects additions, modifications, or deletions of audit rules, including requests made by root.
- **Why a reboot is required:** The immutable lock is stored in volatile kernel memory. Rebooting reinitializes the kernel audit subsystem and permits the approved persistent ruleset to load during startup.

### What Happens Under the Hood: `augenrules --load`

At a high level, `augenrules --load` performs the following functions:

1. **Read source files:** Reads all files ending in `.rules` from `/etc/audit/rules.d/` in natural sort order.
2. **Remove non-rule content:** Ignores blank lines and comments.
3. **Apply control-directive ordering:** Uses the final applicable plain `-D`, `-b`, `-f`, and `-e` directives to establish the compiled global controls:
   - Final plain `-D` becomes the first line.
   - Final `-b` becomes the second line.
   - Final `-f` becomes the third line.
   - Final `-e` becomes the last line.
4. **Merge ordinary rules:** Preserves the sorted source-file order for ordinary syscall, watch, and filter rules.
5. **Update generated output:** Replaces `/etc/audit/audit.rules` only when the compiled content differs.
6. **Attempt to load:** Loads the generated or existing ruleset into the kernel.

| Running Kernel State | Result of `augenrules --load` |
| :--- | :--- |
| Auditing enabled and mutable (`-e 1`) | The compiled ruleset can be loaded into kernel memory immediately. |
| Auditing locked (`-e 2`) | The compiled ruleset can be updated on disk, but the kernel rejects attempts to change the active in-memory rules. Reboot is required to apply the revised ruleset. |

### What Happens Under the Hood: `augenrules --check`

`augenrules --check` is a non-destructive verification command intended for use after source-file changes and by configuration-management tools.

It:

1. Reads all `/etc/audit/rules.d/*.rules` files.
2. Compiles the prospective ruleset in temporary storage.
3. Compares the prospective ruleset with `/etc/audit/audit.rules`.
4. Reports whether the generated ruleset requires an update.
5. Does not alter the generated rules file or communicate with the kernel audit subsystem.

**Kernel impact:** None. `augenrules --check` does not inspect active in-memory rules and does not modify loaded rules.

### Immutable Mode: `-e 2`

The `-e` parameter controls the operational state of the kernel audit engine.

| Value | Mode | Kernel Behavior |
| :--- | :--- | :--- |
| `-e 0` | Disabled | The audit subsystem is turned off; configured kernel audit rules do not generate records. |
| `-e 1` | Enabled and mutable | Auditing is active; authorized administrators can add, modify, or delete rules with `auditctl`. |
| `-e 2` | Immutable and locked | Auditing is active and the kernel audit configuration is locked until the next reboot. |

#### Why Immutable Mode Is Used

If an unauthorized user gains elevated privileges, potential audit-evasion actions can include:

- Running `auditctl -D` to remove audit rules.
- Removing monitoring for selected paths, commands, or system calls.
- Attempting to disable audit logging with `auditctl -e 0`.

Setting `-e 2` locks the configuration in kernel memory. The audit subsystem rejects attempts to disable auditing or alter configured rules until the host is rebooted.

### Audit Behavior During a System Restart

A reboot clears volatile kernel memory and permits the system to initialize the audit configuration from persistent storage.

1. **Power cycle or reset:** Volatile kernel memory is cleared, including the immutable lock.
2. **Kernel initialization:** Linux starts with a new audit subsystem state.
3. **Audit service startup:** The system generates or reads `/etc/audit/audit.rules` and loads the configured rules into kernel memory.
4. **Ruleset application:**
   - The effective plain `-D` directive clears previously loaded rules.
   - Global controls establish backlog and failure behavior.
   - Ordinary syscall and watch rules load.
   - The final effective `-e 2` directive locks the active configuration.

### Administrative Summary Table

| Operation | Interacts With | Modifies Running RAM? | Survives Reboot? | Requires Reboot to Apply? |
| :--- | :--- | :--- | :--- | :--- |
| `augenrules --check` | Disk only | No | N/A | No |
| `augenrules --load` | Disk and active kernel rules | Yes, if mutable | Yes, through generated `audit.rules` | Yes, if immutable mode was already active |
| `auditctl -a` / `auditctl -w` | Active kernel rules only | Yes, if mutable | No | No |
| Editing `/etc/audit/rules.d/*.rules` | Disk only | No | Yes | Yes, unless a successful mutable-mode reload applies the update |
| Editing `/etc/audit/audit.rules` directly | Generated output only when using `augenrules` | No | May be overwritten at next compilation or service startup | Not recommended |

---

## Rule File Organization

### Bottom Line Up Front

RHEL supports two valid persistent rule-management models:

1. **Unified-source model:** One source file contains the complete approved ruleset.
2. **Modular-source model:** Multiple source files contain separate policy components that compile into one ruleset.

Both models can use `augenrules` and ultimately produce `/etc/audit/audit.rules`.

Use one documented model per host. Avoid mixing independently managed unified and modular sources unless their combined ownership, content, precedence, and control directives are deliberately designed and tested.

> RHEL supports modular rule-file management and provides sample policy components for selected use cases and baselines. The active files under `/etc/audit/rules.d/` can vary by RHEL release, package version, system image, hardening baseline, and local configuration. Verify the actual contents of each host rather than assuming a default file layout.

### Model 1: Unified-Source Rule Management

The unified-source model stores the complete policy in one source file:

```text
/etc/audit/rules.d/audit.rules
```

This model is appropriate when one administrator, team, or configuration-management baseline owns the complete audit policy.

#### Unified-Source Requirements

- Keep only one active `*.rules` source file in `/etc/audit/rules.d/`.
- Use `/etc/audit/rules.d/audit.rules` as the single source of truth.
- Include all approved global controls and audit rules in the file.
- Ensure the file contains the intended final `-e 2` immutable directive.
- Remove, archive, or otherwise exclude other active `*.rules` source files from `/etc/audit/rules.d/`.
- Do not manually maintain `/etc/audit/audit.rules`; it is compiled output.

Example unified layout:

```text
/etc/audit/rules.d/
└── audit.rules
```

### Model 2: Modular-Source Rule Management

The modular-source model separates policy into multiple source files. This model is appropriate when baseline controls, STIG rules, application-specific monitoring, and local requirements are owned or updated independently.

Use clear, predictable numeric prefixes to support review and maintain ordinary-rule ordering.

### Recommended Numbering Scheme for `/etc/audit/rules.d/`

| Prefix / File Name | Purpose and Contents | Example Rules |
| :--- | :--- | :--- |
| `10-base-config.rules` | Kernel settings, buffers, failure mode, and intended `-D` control. | `-D`, `-b 8192`, `-f 2`, `--backlog_wait_time 60000`, `--loginuid-immutable` |
| `20-access.rules` | Unauthorized file-access and permission-denial events. | `-a always,exit -F arch=b64 -S open,openat ... -F exit=-EACCES -k access` |
| `30-identity.rules` | System user, group, and credential modifications. | `-a always,exit -F arch=b64 -F path=/etc/passwd -F perm=wa -k identity` |
| `35-logins.rules` | Session tracking, failed logons, and login-record tracking. | `-a always,exit -F arch=b64 -F path=/var/log/faillock -k logins` |
| `40-actions.rules` | Administrative actions, sudoers changes, and cron tasks. | `-w /etc/cron.d/ -p wa -k actions`; `-w /var/spool/cron -p wa -k cronjobs` |
| `50-perm_mod.rules` | Discretionary access-control and file-attribute changes. | `-a always,exit -F arch=b64 -S chmod,chown,setxattr ... -k perm_mod` |
| `55-delete.rules` | File deletion and rename operations. | `-a always,exit -F arch=b64 -S unlink,unlinkat,rename,renameat ... -k delete` |
| `60-modules.rules` | Kernel-module loading and unloading. | `-a always,exit -F arch=b64 -S init_module,finit_module,delete_module ... -k modules` |
| `65-privilege.rules` | Execution of privileged setuid/setgid binaries and administrative tools. | `-a always,exit -F path=/usr/bin/sudo -F perm=x -k privileged` |
| `70-local.rules` | Site- or application-specific audit rules. | Local monitoring requirements approved for the host. |
| `99-finalize.rules` | Intended immutable setting. | `-e 2` |

### Control Directives and File Ordering

Numeric file names make the ordinary audit rules easier to review and organize. However, `augenrules` handles certain controls specially:

- The final plain `-D` directive found among source files is emitted first.
- The final `-b` directive found among source files is emitted second.
- The final `-f` directive found among source files is emitted third.
- The final `-e` directive found among source files is emitted last.

Therefore:

- Keep only one intended value for each control directive.
- Do not add competing `-D`, `-b`, `-f`, or `-e` values in local or application files.
- Keep `-e 2` in `99-finalize.rules` as an administrative convention and clear indication of intent.
- Do not rely on a later source file to override an immutable setting unintentionally.

### Handling `/etc/audit/rules.d/audit.rules`

`/etc/audit/rules.d/audit.rules` is a valid `augenrules` source file because its name ends in `.rules`.

It can serve as:

- The sole source file in the unified-source model.
- One component in a modular-source model.

However, using an unnumbered `audit.rules` alongside independently managed numbered files can make policy ownership and review more difficult. It can also introduce unintended precedence if it contains competing global controls.

#### Recommended Action

Choose one model:

1. **Unified-source model**
   - Keep only `/etc/audit/rules.d/audit.rules`.
   - Place the complete approved ruleset in that file.
   - Remove other active `*.rules` files from `/etc/audit/rules.d/`.

2. **Modular-source model**
   - Use consistently named numbered files, such as `10-base-config.rules`, `30-stig.rules`, `70-local.rules`, and `99-finalize.rules`.
   - Do not retain a separately managed catch-all `audit.rules` file unless it is intentionally part of the reviewed modular policy.
   - Ensure only one final value exists for each global control directive.

### Verification Commands

After changing audit-rule source files:

```bash
# Review rule source files
ls -1 /etc/audit/rules.d/*.rules

# Validate whether the generated file requires an update
sudo augenrules --check

# Generate the compiled ruleset and attempt to load it
sudo augenrules --load

# Review active kernel status
sudo auditctl -s

# Review active kernel rules
sudo auditctl -l
```

Confirm that:

1. The intended source-management model is in use.
2. There is one approved value for `-D`, `-b`, `-f`, and `-e`.
3. The intended final immutable state is `enabled 2` after reboot, when required by policy.
4. The active kernel rules match the approved persistent policy.

---

## Anatomy of an Audit Event

A typical file-access event, such as running `cat /etc/ssh/sshd_config`, can consist of several correlated records.

### 1. `type=SYSCALL`: Action and Execution Context

This primary record identifies who ran the command, which system call was requested, and whether it succeeded.

| Field | Meaning | Practical Administrative Insight |
| :--- | :--- | :--- |
| `arch` | CPU architecture | Hex encoded; for example, `c000003e` is `x86_64`. |
| `syscall` | System call ID | Numeric kernel system-call identifier. Check with `ausyscall <number>`. |
| `success` | Call outcome | `yes` or `no`. |
| `exit` | Return code | Return or error code; for example, `-13` is commonly `EACCES` (permission denied). |
| `ppid` / `pid` | Parent / process ID | Process ID of the command and its parent shell. |
| `auid` | Audit UID (login UID) | Original user identity assigned at login and retained through `sudo` or `su`. |
| `uid` / `euid` | Real / effective UID | Current UID and effective UID of the process; `0` indicates root. |
| `comm` / `exe` | Command / binary path | Command name and full executable path. |
| `subj` | SELinux process context | SELinux security context of the process at execution time. |
| `key` | Rule tag | Custom key assigned with `-k`, such as `sshd_config`. |

### 2. `type=CWD`: Current Working Directory

- **Purpose:** Records the directory from which the process was executed, for example `cwd="/home/user"`.
- **Why it matters:** Resolves relative paths in subsequent `PATH` records to reconstruct the true absolute path.

### 3. `type=PATH`: Target Object Details

An event can produce a `PATH` record for each path argument passed to the system call.

| Field | Meaning | Practical Administrative Insight |
| :--- | :--- | :--- |
| `name` | File or directory path | Target passed to the syscall, for example `/etc/ssh/sshd_config`. |
| `inode` | Inode number | Filesystem inode; useful for identifying a file after a rename. |
| `mode` | File permissions | Octal notation; for example, `0100600` represents a regular file with `-rw-------`. |
| `ouid` / `ogid` | Object owner/group UID | Owner and group of the target object; `0` is root. |
| `obj` | SELinux file context | SELinux label on the target file or directory. |
| `nametype` | Operation intent | Type of interaction, such as `NORMAL`, `PARENT`, `CREATE`, or `DELETE`. |

### 4. `type=PROCTITLE`: Raw Command Line

- **Purpose:** Captures the full command-line arguments used to invoke the process.
- **Why it looks scrambled:** The value is hex encoded to prevent control characters from confusing log parsers.
- **Decoded value:** A decoded example might show `cat /etc/ssh/sshd_config`.

---

## Analyzing Logs with `ausearch` and `aureport`

The Linux audit system uses complementary tools for log analysis:

- **`aureport`:** High-level reporting used to find trends, anomalies, and event identifiers.
- **`ausearch`:** Targeted searching used to isolate and inspect individual event transactions.

### `ausearch`: Targeted Forensic Queries

`ausearch` queries `/var/log/audit/audit.log` using specific criteria. Use `-i` (`--interpret`) to convert timestamps, system-call numbers, hexadecimal strings, and UIDs into human-readable text.

#### Essential Search Filters

| Filter Flag | Target | Example |
| :--- | :--- | :--- |
| `-k <key>` | Rule key name | `ausearch -k identity -i` |
| `-f <path>` | File or directory path | `ausearch -f /etc/shadow -i` |
| `-ua <auid>` | Login Audit UID | `ausearch -ua 1000 -i` |
| `-m <type>` | Message or record type | `ausearch -m USER_AUTH -i` |
| `-sc <syscall>` | Syscall name or number | `ausearch -sc openat -i` |
| `-sv <yes\|no>` | Success or failure | `ausearch -k sshd_config -sv no -i` |
| `-ts` / `-te` | Start and end time | `ausearch -ts today -te now -i` |
| `-a <id>` | Specific audit event ID | `ausearch -a 24287 -i` |

#### Common Administrative Queries

```bash
# Find all failed authentications logged today
sudo ausearch -m USER_AUTH -sv no -ts today -i

# Track user and group management activity today
sudo ausearch -m ADD_USER -m DEL_USER -m ADD_GROUP -m DEL_GROUP -ts today -i

# Inspect access attempts to a sensitive file by a specific user
sudo ausearch -f /etc/passwd -ua 1000 -ts today -i

# Find failed events associated with a monitored key
sudo ausearch -k identity -sv no -ts today -i
```

#### Output Formatting Options

```bash
# Interpreted, human-readable output
sudo ausearch -k identity -i

# Raw format, useful for piping to SELinux audit-analysis tools
sudo ausearch -m AVC --raw

# CSV format for scripting or spreadsheet ingestion
sudo ausearch -k identity --format csv
```

### `aureport`: Summary and Compliance Reporting

`aureport` parses audit logs and produces structured, column-based reports and aggregate counts.

#### Useful Report Flags

| Report Command | Generates Report On | Common Modifier |
| :--- | :--- | :--- |
| `aureport --summary` | System-wide audit event totals | N/A |
| `aureport -au` or `aureport --auth` | Authentication attempts | `--failed -i` |
| `aureport -l` or `aureport --login` | User logins | `--failed -i` |
| `aureport -f` or `aureport --file` | File-access events | `--summary` |
| `aureport -m` or `aureport --mods` | Account and group modifications | `-i` |
| `aureport -k` | Triggered rule keys | `--summary` to identify noisy rules |
| `aureport -x` | Executables run | `--summary` |
| `aureport -s` | Syscalls invoked | `--failed -i` |

#### Common Reporting Commands

```bash
# View overall system event summary
sudo aureport --summary

# Review failed authentication attempts with decoded names
sudo aureport -au --failed -i

# View event counts grouped by rule key
sudo aureport -k --summary

# Generate an authentication report for a specific time window
sudo aureport --auth -ts yesterday -te today -i
```

### Recommended Administrative Investigation Workflow

1. **Spot anomalies with `aureport`:** Run `aureport -au --failed -i` or `aureport --summary` to identify suspicious spikes or failed operations.
2. **Identify the event:** Note the relevant event identifier or time window from the report.
3. **Drill down with `ausearch`:** Query the event with `ausearch -a <event_id> -i` to display related `SYSCALL`, `CWD`, `PATH`, and `PROCTITLE` records.
4. **Limit scope:** Append a time range, such as `-ts today` or `-ts recent`, when investigating active systems to avoid scanning unnecessary historical audit data.
5. **Preserve evidence:** Follow applicable organizational incident-response, records, handling, and escalation procedures before changing rules or rotating logs.

---

## Administrative Checklist

Use this checklist when modifying a persistent audit policy:

1. Identify whether the host uses the unified-source or modular-source model.
2. Confirm the approved source file or files in `/etc/audit/rules.d/`.
3. Ensure only one intended final value exists for `-D`, `-b`, `-f`, and `-e`.
4. Run `sudo augenrules --check`.
5. Run `sudo augenrules --load` when the active configuration is mutable.
6. If immutable mode is active, schedule an approved reboot to apply the updated ruleset.
7. Run `sudo auditctl -s` after the change or reboot.
8. Run `sudo auditctl -l` and compare the active rules with the approved policy.
9. Review `lost` events and audit-log disk-space conditions.
10. Record the change in accordance with local configuration-management and change-control procedures.

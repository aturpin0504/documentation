---
layout: default
title: auditd
parent: Quick Reference
grand_parent: RHEL
nav_order: 11
---

# RHEL 9+ Linux Audit Administration Guide

## Purpose

This guide provides baseline procedures for configuring, administering, validating, and reviewing the Linux Audit framework (`auditd`) on Red Hat Enterprise Linux (RHEL) 9 and later.

The Linux Audit system records security-relevant activity, including:

- Authentication and login events
- Changes to privileged files and security configuration
- System-call activity
- Execution of selected commands
- Software installation and update activity
- Changes to audit configuration and audit rules

Audit logging supports incident investigation, accountability, configuration-control monitoring, and compliance validation.

---

## 1. Components and Files

| Component | Purpose |
|---|---|
| `auditd` | Audit daemon; receives events from the kernel and writes audit logs |
| `auditctl` | Views and temporarily manages active kernel audit rules |
| `augenrules` | Compiles persistent rule fragments into the active rules file |
| `ausearch` | Searches audit logs for matching events |
| `aureport` | Produces summarized audit reports |
| `aulast` | Formats login and session data from audit records |
| `/etc/audit/auditd.conf` | Main audit daemon configuration |
| `/etc/audit/rules.d/*.rules` | Persistent audit-rule fragments |
| `/etc/audit/audit.rules` | Generated compiled rule set, normally managed by `augenrules` |
| `/var/log/audit/audit.log` | Default audit log location |

---

## 2. Install and Enable Audit

Verify that the audit packages are installed:

```bash
rpm -q audit
```

Install the package if required:

```bash
dnf install -y audit
```

Enable audit logging at boot:

```bash
systemctl enable auditd
```

Check service status:

```bash
systemctl status auditd
```

> Use `service auditd <action>` for lifecycle actions such as `start`, `restart`, `reload`, `rotate`, and `resume`. Use `systemctl` primarily for `enable` and `status`.

Examples:

```bash
service auditd start
service auditd restart
service auditd reload
service auditd rotate
service auditd status
```

---

## 3. Configure Secure Audit Log Handling

Edit the audit daemon configuration:

```bash
vi /etc/audit/auditd.conf
```

### Recommended Secure-Environment Settings

Ensure the audit log path is protected and capacity is planned appropriately. Where practical, store audit logs on a dedicated filesystem.

Example configuration:

```ini
log_file = /var/log/audit/audit.log

# Set according to available storage and retention requirements.
max_log_file = 100

# Retain logs rather than overwriting historical evidence.
max_log_file_action = keep_logs

# Set values appropriate to filesystem size and expected event volume.
space_left = 10%
space_left_action = email

admin_space_left = 5%
admin_space_left_action = single

# Select the action required by the approved security baseline.
disk_full_action = halt
disk_error_action = halt

# Balance durability and performance.
flush = incremental_async
freq = 100
```

### Administration Considerations

- Size the audit-log filesystem for normal operations, retention, event spikes, and investigation requirements.
- Ensure `space_left` provides enough time for administrators to respond before logging is impaired.
- Set `admin_space_left` lower than `space_left`.
- Use actions consistent with the approved security baseline and operational risk decision.
- Test full-disk and low-space behavior during a maintenance window or in a non-production environment.

Reload or restart the service after changing daemon settings:

```bash
service auditd restart
```

---

## 4. Manage Audit Rules

Audit rules determine what events the kernel sends to `auditd`.

### View Current Rules

```bash
auditctl -l
```

### Check Audit Status

```bash
auditctl -s
```

Key status values include:

- `enabled 1` — audit collection enabled
- `enabled 0` — audit collection disabled
- `enabled 2` — audit configuration is immutable until reboot

### Temporarily Enable or Disable Auditing

```bash
auditctl -e 1
auditctl -e 0
```

Do not use temporary rule changes as a substitute for persistent configuration.

---

## 5. Define Persistent Rules with `augenrules`

Store local rule fragments under:

```text
/etc/audit/rules.d/
```

Files must end in `.rules`. `augenrules` reads the fragments in natural-sort order and compiles them into:

```text
/etc/audit/audit.rules
```

Load persistent rules:

```bash
augenrules --load
```

Recommended file-order convention:

| Prefix | Typical Use |
|---|---|
| `10-` | Kernel and base audit configuration |
| `20-` | Rule overrides or special matching logic |
| `30-` | Primary compliance rules |
| `40-` | Optional rules |
| `50-` | Server or role-specific rules |
| `70-` | Locally developed rules |
| `90-` / `99-` | Finalization and immutable settings |

Example workflow:

```bash
vi /etc/audit/rules.d/70-local.rules
augenrules --load
auditctl -l
```

---

## 6. STIG-Oriented Starting Point

RHEL includes sample rule files that can be used as a reference or starting point:

```text
/usr/share/audit/sample-rules/
```

Common files include:

```text
10-base-config.rules
30-stig.rules
31-privileged.rules
99-finalize.rules
```

Example deployment:

```bash
cd /usr/share/audit/sample-rules/

cp 10-base-config.rules \
   30-stig.rules \
   31-privileged.rules \
   99-finalize.rules \
   /etc/audit/rules.d/

augenrules --load
auditctl -l
```

### Caution

Do not assume that these samples satisfy the current RHEL STIG or your enclave baseline. Review all deployed rules for:

- Current DISA STIG applicability and version
- System architecture and operating role
- Required audit capacity and retention
- Local authorization and operational impact
- Compatibility with automation, agents, and workload requirements
- Current SCAP/OSCAP findings

If immutable rules are enabled, changes may require a reboot.

---

## 7. Common Rule Types

### 7.1 Watch a Critical File

Log write and attribute-change activity for `/etc/passwd`:

```bash
auditctl -w /etc/passwd -p wa -k passwd_changes
```

Persistent equivalent:

```bash
cat <<'EOF' > /etc/audit/rules.d/70-passwd.rules
-w /etc/passwd -p wa -k passwd_changes
EOF

augenrules --load
```

### 7.2 Watch an SELinux Configuration Directory

```bash
-w /etc/selinux/ -p wa -k selinux_changes
```

### 7.3 Monitor System Time Changes

For 64-bit systems:

```bash
-a always,exit -F arch=b64 \
  -S adjtimex \
  -S settimeofday \
  -k time_change
```

For systems supporting both 32-bit and 64-bit applications, determine whether equivalent 32-bit rules are required by the applicable baseline.

### 7.4 Monitor File Deletion or Renaming by Regular Users

```bash
-a always,exit -F arch=b64 \
  -S unlink -S unlinkat -S rename -S renameat \
  -F auid>=1000 \
  -F auid!=4294967295 \
  -k delete
```

The unset audit user ID value excludes processes without an assigned login identity.

### 7.5 Monitor Execution of a Specific Binary

```bash
-a always,exit \
  -F exe=/bin/id \
  -F arch=b64 \
  -S execve \
  -k execution_bin_id
```

Use targeted executable rules where they support a defined control objective. Avoid indiscriminate command-execution auditing unless capacity and performance have been evaluated.

---

## 8. Monitor Software Installation Activity

RHEL provides an example installer-monitoring rule file:

```bash
cp /usr/share/audit/sample-rules/44-installers.rules \
   /etc/audit/rules.d/

augenrules --load
auditctl -l
```

The sample rules monitor common package and language-package tools, such as `dnf`, `yum`, `pip`, `npm`, `gem`, and others.

On RHEL systems where `dnf` is a symbolic link, verify that the rule uses the correct target executable path.

To monitor RPM package events, install the audit plugin:

```bash
dnf install -y rpm-plugin-audit
```

Search package update events:

```bash
ausearch -m SOFTWARE_UPDATE -i
```

Search events associated with the installer rule key:

```bash
ausearch -ts recent -k software-installer -i
```

---

## 9. Review Audit Logs

### Search by Rule Key

```bash
ausearch -k passwd_changes -i
```

### Search Recent Events

```bash
ausearch -ts recent -i
```

### Search Failed Login Events

```bash
ausearch -m USER_LOGIN -sv no -i
```

### Search Successful Login Events

```bash
ausearch -m USER_LOGIN -sv yes -i
```

### Search a Specific Time Range

```bash
ausearch -ts '11/30/2026 00:00:00' \
         -te '11/30/2026 23:59:59' \
         -i
```

### Interpret Numeric and Hexadecimal Values

```bash
ausearch -i
```

The `-i` option makes fields such as architecture identifiers, user IDs, system-call values, and encoded command data easier to interpret.

---

## 10. Generate Reports

Generate a general summary:

```bash
aureport
```

Generate an authentication report:

```bash
aureport --auth -i
```

Generate a login report:

```bash
aureport --login -i
```

Generate an executable report:

```bash
aureport --executable -i
```

Generate a file report:

```bash
aureport --file -i
```

Review session-style output:

```bash
ausearch --raw | aulast --stdin
```

---

## 11. Interpret an Audit Event

A single event commonly includes multiple records with the same timestamp and event serial number.

Common record types include:

| Record Type | Purpose |
|---|---|
| `SYSCALL` | System call, result, identity, executable, and rule key |
| `PATH` | Files or paths involved in the event |
| `CWD` | Current working directory of the process |
| `EXECVE` | Program arguments used at execution |
| `PROCTITLE` | Encoded full command line |
| `USER_LOGIN` | Login attempt or login event |
| `SOFTWARE_UPDATE` | Software package installation or update event |

Important fields include:

| Field | Meaning |
|---|---|
| `auid` | Original authenticated login identity; retained across `su` or privilege changes |
| `uid` / `euid` | Real and effective user identity of the process |
| `exe` | Executable path |
| `comm` | Command name |
| `key` | Administrator-defined rule key |
| `success` | Whether the system call succeeded |
| `exit` | System-call return value |
| `ses` | Audit session identifier |
| `tty` | Terminal associated with the event |
| `subj` | SELinux security context of the process |
| `obj` | SELinux security context of the object |

---

## 12. Validate the Configuration

Use the following checklist after rule or configuration changes.

```bash
# Confirm the service is running.
service auditd status

# Confirm auditing is enabled.
auditctl -s

# Verify loaded rules.
auditctl -l

# Check generated persistent rules.
cat /etc/audit/audit.rules

# Confirm audit log location and available space.
df -h /var/log/audit
ls -l /var/log/audit/

# Review recent audit events.
ausearch -ts recent -i
```

Test a selected rule using an approved, non-destructive action. For example, after deploying a watch rule for a configuration file:

```bash
cat /etc/ssh/sshd_config
ausearch -k sshd_config -ts recent -i
```

---

## 13. Operational Practices

- Manage audit configuration through approved configuration-management processes.
- Maintain audit rules as version-controlled text files.
- Use clear, consistent keys to support investigations and automated reporting.
- Test rule changes before production deployment.
- Monitor audit-log capacity and alerting.
- Protect audit configuration, logs, backups, and forwarding paths from unauthorized modification.
- Review failures, daemon errors, low-space events, and unexpected configuration changes.
- Coordinate audit policy changes with cybersecurity, system owners, and the responsible authorization officials.
- Revalidate against the currently applicable STIG and approved SCAP content after major RHEL updates or baseline changes.

---

## References

- Red Hat Enterprise Linux 9 Security Hardening: *Auditing the system*
- Local manual pages:

```bash
man auditd
man auditd.conf
man auditctl
man audit.rules
man augenrules
man ausearch
man aureport
man aulast
man ausyscall
```
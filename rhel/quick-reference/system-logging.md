---
layout: default
title: System Logging
parent: Quick Reference
grand_parent: RHEL
nav_order: 10
---

# System Logging Services

## Logging Services Overview

| Service | Description |
|---|---|
| `rsyslogd` | Enhanced syslog daemon that writes persistent text log files under `/var/log`. |
| `systemd-journald` | `systemd` integrated logging service that stores messages in binary journal format. |
| `auditd` | Auditing service for detailed event tracing; SELinux audit events are recorded through the Linux audit subsystem. |

### When to Use Each Logging Tool

| Tool | Primary Use Case |
|---|---|
| `journalctl` | Troubleshooting services, boot issues, and real-time system events. |
| `/var/log/*` files | Persistent logs, scripts, and text processing with tools such as `grep`, `awk`, and `sed`. |
| `ausearch` / `aureport` | Security events, SELinux denials, compliance auditing, and STIG-related review. |

1. **`systemd-journald`** collects messages from `systemd` services, kernel messages, and application `stdout`/`stderr`.
2. **`rsyslog`** receives messages forwarded from `journald` and writes them to persistent text logs under `/var/log`.
3. **`auditd`** operates through the kernel audit subsystem and records audit events in `/var/log/audit/audit.log`.

## Common Log Files

| Log File | Contents |
|---|---|
| `/var/log/messages` | Generic system log; many system messages are written here. |
| `/var/log/secure` | Authentication-related messages and errors. |
| `/var/log/audit/audit.log` | Linux audit messages, including SELinux audit events. |
| `/var/log/boot.log` | System startup messages. |
| `/var/log/dmesg` | Kernel log messages. |
| `/var/log/maillog` | Mail-related messages. |
| `/var/log/cron` | Cron job messages. |
| `/var/log/httpd/` | Apache HTTP Server logs. |

## Log File Monitoring

```bash
# Monitor a log file in real time
tail -f /var/log/messages

# Show the last 20 lines of a log file
tail -20 /var/log/secure

# View a log file with a pager
less /var/log/messages

# Search a log file
grep "Failed password" /var/log/secure
```

## `logger`: Write Messages to Syslog

```bash
# Write a message to syslog
logger "Maintenance task completed"

# Log using a specific facility and priority
logger -p user.notice "Custom application status message"
```

## `journalctl`: Query the System Journal

### Common `journalctl` Options

| Option | Purpose |
|---|---|
| `-f` | Follow new messages in real time |
| `-n <num>` | Show the last `<num>` lines |
| `-p <priority>` | Filter by priority, such as `err`, `warning`, or `crit` |
| `-u <unit>` | Show messages for a specific `systemd` unit |
| `--since` / `--until` | Filter by relative or absolute time |
| `-k` / `--dmesg` | Show kernel messages only |
| `-b` / `-b -1` | Show messages from the current boot or previous boot |
| `-o <format>` | Set the output format; for example, `-o verbose` displays all available journal fields for each entry |
| `--disk-usage` | Show disk space used by persistent and runtime journals |
| `--flush` | Move volatile journal entries to persistent storage when configured |

```bash
# View the entire journal
journalctl

# Follow new messages in real time
journalctl -f

# Follow new messages for a specific service
journalctl -u sshd.service -f

# Show the last 20 lines
journalctl -n 20

# Show only error-level messages
journalctl -p err

# Show errors since the current boot
journalctl -b -p err

# Show kernel messages
journalctl -k

# Show kernel messages using the long option
journalctl --dmesg

# Show messages from the previous boot
journalctl -b -1

# Display entries with all available journal fields
journalctl -o verbose

# Display entries as JSON
journalctl -o json

# Display entries in a more compact format
journalctl -o short-iso

# Filter by time
journalctl --since yesterday
journalctl --since today
journalctl --since "2019-06-08 09:00:00"
journalctl --since "09:00:00" --until "15:00:00"

# Show logs for a service since a specific time
journalctl -u sshd.service --since "1 hour ago"

# Show the last 50 kernel messages from the current boot
journalctl -k -b -n 50

# Show warnings and higher-priority messages
journalctl -p warning

# Display journal disk usage
journalctl --disk-usage

# Rotate journal files, then remove archived journals older than seven days
journalctl --rotate
journalctl --vacuum-time=7d

# Remove archived journals until they use no more than 500 MB
journalctl --vacuum-size=500M
```

## Making `journald` Persistent

Persistent journal storage saves logs under `/var/log/journal/` so they remain available after a reboot.

{: .note }
> Verify the approved organizational logging baseline before making changes. On RHEL 9, use `journalctl --flush` after enabling persistent storage to move current runtime journal entries to disk.

### Enable Persistent Storage

Prefer a drop-in file rather than editing `/etc/systemd/journald.conf` directly.

```bash
# Create the journald drop-in directory if needed
mkdir -p /etc/systemd/journald.conf.d

# Configure persistent journal storage
cat > /etc/systemd/journald.conf.d/60-persistent-storage.conf <<'EOF'
[Journal]
Storage=persistent
EOF

# Apply the configuration change
systemctl restart systemd-journald

# Move current runtime journal entries to persistent storage
journalctl --flush
```

### Verify Persistent Storage

```bash
# Confirm the persistent journal directory exists
ls -ldZ /var/log/journal

# Confirm persistent journal files exist
find /var/log/journal -type f -name '*.journal' -ls

# Display journal disk usage
journalctl --disk-usage

# List available boots; multiple entries indicate persistent journals
journalctl --list-boots
```

{: .note }
> Do not normally set ownership, permissions, or SELinux labels on `/var/log/journal` manually. When `Storage=persistent` is configured, `systemd-journald` creates and manages the persistent journal hierarchy as needed.

## `rsyslogd` Configuration

`rsyslogd` processes messages using rules that generally contain three parts:

1. **Facility** — the message source or category.
2. **Priority** — the severity threshold for messages to match.
3. **Destination** — where matching messages are written or forwarded.

The general rule format is:

```text
facility.priority    destination
```

For example:

```rsyslog
authpriv.*    /var/log/secure
```

This rule writes all priorities (`*`) from the `authpriv` facility to `/var/log/secure`.

| File or Directory | Purpose |
|---|---|
| `/etc/rsyslog.conf` | Main `rsyslogd` configuration file. |
| `/etc/rsyslog.d/` | Directory for custom `rsyslogd` configuration files. Local drop-in configuration files are commonly stored here. |

### `rsyslogd` Facilities

| Facility | Common Use |
|---|---|
| `auth` / `authpriv` | Authentication and authorization messages. |
| `cron` | Cron service messages. |
| `daemon` | Generic daemon messages. |
| `kern` | Kernel messages. |
| `mail` | Email-related messages. |
| `syslog` | Messages generated by the syslog service itself. |
| `user` | User-space application messages. |
| `local0` through `local7` | Custom application or organizational facility assignments. |

### `rsyslogd` Priorities

Priorities are ordered from most severe (`emerg`) to least severe (`debug`). A selector such as `*.warning` matches `warning` messages and all more-severe priorities.

| Priority | Description |
|---|---|
| `emerg` | System is unusable. |
| `alert` | Immediate action is required. |
| `crit` | Critical condition. |
| `err` | Error condition. |
| `warning` | Warning condition. |
| `notice` | Normal but significant condition. |
| `info` | Informational message. |
| `debug` | Debug-level message; maximum detail. |

### `rsyslogd` Destinations

| Destination Type | Example | Purpose |
|---|---|---|
| Local log file | `/var/log/custom.log` | Write matching messages to a local file. |
| Remote syslog server over UDP | `@logserver.example.mil:514` | Forward matching messages using UDP. |
| Remote syslog server over TCP | `@@logserver.example.mil:514` | Forward matching messages using TCP. |
| User terminal | `root` | Send matching messages to a logged-in user. |
| All logged-in users | `*` | Send matching messages to all logged-in users. |

### `rsyslog.conf` Rule Examples

```rsyslog
# Write all authentication and authorization messages to /var/log/secure
authpriv.*    /var/log/secure

# Write all mail messages to /var/log/maillog
mail.*        /var/log/maillog

# Write all cron messages to /var/log/cron
cron.*        /var/log/cron

# Write local1 errors and more-severe messages to a custom log
local1.err    /var/log/custom.log

# Write all facilities at warning priority and higher to a custom log
*.warning     /var/log/warnings.log

# Forward local0 messages to a remote syslog server using TCP
local0.*      @@logserver.example.mil:514
```

{: .note }
> A priority selector normally includes the specified priority and all more-severe priorities. For example, `local1.err` matches `err`, `crit`, `alert`, and `emerg`. Use `local1.=err` to match only the `err` priority.

Restart `rsyslog` after modifying its configuration:

```bash
systemctl restart rsyslog
```

## Log Rotation with `logrotate`

`logrotate` manages log-file growth by periodically rotating, compressing, retaining, and removing older log files. This helps prevent logs from consuming all available disk space while retaining logs for the period required by the approved logging baseline.

| Configuration | Purpose |
|---|---|
| `/etc/logrotate.conf` | Main `logrotate` configuration file. |
| `/etc/logrotate.d/` | Directory containing service-specific log rotation settings. |
| `/etc/logrotate.d/rsyslog` | Common location for the `rsyslog` log rotation policy. |

Common `logrotate` directives include:

| Directive | Purpose |
|---|---|
| `daily`, `weekly`, `monthly` | Set the rotation frequency. |
| `rotate <count>` | Retain the specified number of rotated log files. |
| `size <size>` | Rotate a log after it reaches a specified size. |
| `compress` | Compress rotated log files. |
| `missingok` | Do not treat a missing log file as an error. |
| `notifempty` | Do not rotate an empty log file. |
| `create <mode> <owner> <group>` | Create a new log file with the specified permissions and ownership after rotation. |

Example custom rotation policy:

```conf
/var/log/custom.log {
    weekly
    rotate 8
    compress
    missingok
    notifempty
    create 0640 root root
}
```

Test a `logrotate` configuration without making changes:

```bash
logrotate -d /etc/logrotate.conf
```

Force rotation for testing only when authorized:

```bash
logrotate -f /etc/logrotate.conf
```

{: .note }
> Use the approved retention period, disk-space limits, permissions, and centralized logging requirements for the system. Do not replace an organization-managed `logrotate` policy without coordination.

## Audit Log Commands

```bash
# Search for SELinux denials
ausearch -m AVC
ausearch -m AVC -ts recent -i

# Search for login attempts
ausearch -m USER_LOGIN
ausearch -m USER_LOGIN -ts today -i
ausearch -ts recent -m USER_LOGIN -i

# Search access to a specific file
ausearch -f /etc/passwd -i

# Search activity by UID
ausearch -ui 1000

# Show today's or recent audit events
ausearch -ts today
ausearch -ts recent -i

# Generate summary, authentication, failed, or executable reports
aureport
aureport --auth
aureport --auth --failed
aureport --failed
aureport -x --summary
```
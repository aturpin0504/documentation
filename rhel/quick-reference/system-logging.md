---
layout: default
title: System Logging
parent: Quick Reference
grand_parent: RHEL
nav_order: 10
---

# System Logging Services

Use `journalctl` for systemd journal queries and `rsyslog` for configured text logs and remote forwarding.

> **Scope:** RHEL 8–10 systems.
>
> **Administrative workflow:** Run configuration changes from the root shell after `sudo -i`.

## Logging Services

| Service | Purpose |
|---|---|
| `systemd-journald` | Collects kernel, boot, service, syslog, and daemon `stdout`/`stderr` messages. |
| `rsyslog` | Processes journal/syslog messages, writes configured text logs under `/var/log`, and can forward logs remotely. |

> **Note:** `journalctl` is available whether or not `rsyslog` is installed. Files such as `/var/log/messages` and `/var/log/secure` exist only when `rsyslog` is installed and configured to write them.

## Common Log Locations

| Log Location | Contents |
|---|---|
| Journal | Query with `journalctl`; persistent only when configured. |
| `/var/log/messages` | General system messages when written by `rsyslog`. |
| `/var/log/secure` | Authentication and authorization messages when written by `rsyslog`. |
| `/var/log/cron` | Cron messages when written by `rsyslog`. |
| `/var/log/maillog` | Mail-service messages when written by `rsyslog`. |
| `/var/log/httpd/` | Apache HTTP Server logs. |
| `/var/log/nginx/` | nginx logs. |

## View and Monitor Logs

```bash
# View a file with a pager
less /var/log/messages

# Show the last 20 lines
tail -n 20 /var/log/secure

# Follow a log file by name after rotation
tail -F /var/log/messages

# Search a log file
grep "Failed password" /var/log/secure

# Write a test syslog message
logger "Maintenance task completed"

# Write a message with facility and priority
logger -p user.notice "Custom application status message"
```

## `journalctl` Quick Reference

| Task | Command |
|---|---|
| View all available journal entries | `journalctl` |
| View current-boot entries | `journalctl -b` |
| View previous-boot entries | `journalctl -b -1` |
| Follow new entries | `journalctl -f` |
| View service logs for the current boot | `journalctl -u <unit> -b` |
| Follow service logs | `journalctl -u <unit> -f` |
| Show the last entries | `journalctl -n <number>` |
| Show error-level entries and higher | `journalctl -p err` |
| Show kernel messages | `journalctl -k` |
| Filter by time | `journalctl --since "<time>" --until "<time>"` |
| Show journal disk usage | `journalctl --disk-usage` |
| List retained boots | `journalctl --list-boots` |
| Display detailed fields | `journalctl -o verbose` |
| Display JSON output | `journalctl -o json` |

Examples:

```bash
# Current-boot errors
journalctl -b -p err

# SSH service logs for the last hour
journalctl -u sshd.service --since "1 hour ago"

# Kernel messages from the current boot
journalctl -k -b

# Logs between two times
journalctl --since "2026-12-04 09:00:00" --until "2026-12-04 15:00:00"

# Follow a service while troubleshooting
journalctl -u httpd.service -f
```

## Persistent Journal Storage

By default, the journal is stored under `/run/log/journal` and is removed at reboot. Configure persistent storage to retain logs under `/var/log/journal`.

Create a drop-in instead of editing `/etc/systemd/journald.conf` directly:

```bash
mkdir -p /etc/systemd/journald.conf.d

cat > /etc/systemd/journald.conf.d/60-persistent-storage.conf <<'EOF'
[Journal]
Storage=persistent
EOF

systemctl restart systemd-journald
journalctl --flush
```

Verify persistent storage:

```bash
ls -ldZ /var/log/journal
journalctl --disk-usage
journalctl --list-boots
```

> **Note:** Do not normally set ownership, mode, or SELinux labels on `/var/log/journal` manually. `systemd-journald` creates and manages the directory when persistent storage is enabled.

### Journal Retention

```bash
# Rotate active journal files
journalctl --rotate

# Remove archived journals older than seven days
journalctl --vacuum-time=7d

# Reduce archived journals to 500 MB or less
journalctl --vacuum-size=500M
```

{: .warning }
> Journal cleanup removes retained log data. Follow the approved retention baseline and preserve required records before using `--vacuum-time` or `--vacuum-size`.

## `rsyslog` Configuration

`rsyslog` rules use this format:

```text
facility.priority    destination
```

Example:

```rsyslog
authpriv.*    /var/log/secure
```

| Location | Purpose |
|---|---|
| `/etc/rsyslog.conf` | Main configuration file. |
| `/etc/rsyslog.d/` | Local drop-in configuration directory. |

> **Note:** In an `rsyslog` selector, `*` means all values for that field.
>
> - `authpriv.*` matches messages from the `authpriv` facility at **all priorities**.
> - `*.warning` matches messages from **all facilities** at `warning` priority and higher.

### Common Facilities and Priorities

| Facility | Typical Use |
|---|---|
| `auth` / `authpriv` | Authentication and authorization messages. |
| `cron` | Cron messages. |
| `daemon` | Generic daemon messages. |
| `kern` | Kernel messages. |
| `mail` | Mail-service messages. |
| `local0`–`local7` | Custom application or organizational facilities. |

| Priority | Meaning |
|---|---|
| `emerg` | System unusable. |
| `alert` | Immediate action required. |
| `crit` | Critical condition. |
| `err` | Error condition. |
| `warning` | Warning condition. |
| `notice` | Normal but significant condition. |
| `info` | Informational message. |
| `debug` | Debug-level detail. |

A priority selector includes the specified priority and more-severe priorities. For example, `local1.err` matches `err`, `crit`, `alert`, and `emerg`. Use `local1.=err` to match only `err`.

### `rsyslog` Destinations

| Destination Type | Example | Purpose |
|---|---|---|
| Local log file | `/var/log/custom.log` | Write matching messages to a local file. |
| Remote syslog server over UDP | `@logserver.example.internal:514` | Forward messages using UDP. Faster, but messages can be lost. |
| Remote syslog server over TCP | `@@logserver.example.internal:514` | Forward messages using TCP. Use when more reliable delivery is required. |
| Remote syslog server over TLS | Organization-specific TLS action configuration | Forward messages using encrypted TCP. Use the approved centralized logging configuration. |
| User terminal | `root` | Send matching messages to a logged-in user. |
| All logged-in users | `*` | Send matching messages to all logged-in users. |

> **Note:** In a destination, a single `@` indicates UDP and a double `@@` indicates TCP.
>
> Use the approved remote logging architecture for transport, port, certificate, authentication, firewall, queueing, and retention settings. Prefer TCP or TLS when message integrity or confidentiality is required.

### `rsyslog` Examples

```rsyslog
# Write authentication messages to a local log
authpriv.*    /var/log/secure

# Write local application errors to a custom log
local1.err    /var/log/custom.log

# Write all warning-level and more-severe messages to a custom log
*.warning     /var/log/warnings.log

# Forward local0 messages to a remote server over TCP
local0.*      @@logserver.example.internal:514
```

Validate the configuration before restarting `rsyslog`:

```bash
rsyslogd -N 1
systemctl restart rsyslog
systemctl status rsyslog
```

{: .warning }
> Validate remote logging destinations, transport, TLS requirements, firewall rules, and retention requirements through the approved logging architecture. Do not use an unencrypted or unauthenticated forwarding configuration unless explicitly authorized.

## Log Rotation

`logrotate` rotates, compresses, retains, and removes text logs according to policy.

| Location | Purpose |
|---|---|
| `/etc/logrotate.conf` | Main configuration file. |
| `/etc/logrotate.d/` | Service-specific rotation policies. |

Example custom policy:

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

Test without changing files:

```bash
logrotate -d /etc/logrotate.conf
```

Force rotation only when authorized:

```bash
logrotate -f /etc/logrotate.conf
```

## Troubleshooting Sequence

```bash
# Check journald and rsyslog service state
systemctl status systemd-journald
systemctl status rsyslog

# Review current-boot errors
journalctl -b -p err

# Review one service
journalctl -u <unit> -b --no-pager -n 100

# Check journal storage use
journalctl --disk-usage

# Validate rsyslog configuration before restarting
rsyslogd -N 1
```

## Important Tips

- Use `journalctl` first for service, boot, kernel, and systemd troubleshooting.
- Use `tail -F` for text logs that can rotate.
- Treat `/var/log/messages`, `/var/log/secure`, and similar files as rsyslog-dependent.
- Configure persistent journaling when reboot-to-reboot journal retention is required.
- Validate `rsyslog` syntax with `rsyslogd -N 1` before restarting the service.
- Test `logrotate` with `-d` before forcing rotation.
- Follow approved retention, protection, and centralized-logging requirements.
- Audit logging is covered separately.

## References

- [Red Hat Enterprise Linux 10: Troubleshooting problems by using log files](https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/10/html/risk_reduction_and_recovery_operations/troubleshooting-problems-by-using-log-files)
- [Red Hat Enterprise Linux 10: Configuring a remote logging solution](https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/10/html/risk_reduction_and_recovery_operations/configuring-a-remote-logging-solution)
- [Red Hat Enterprise Linux 10: Configuring the systemd journal](https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/10/html/risk_reduction_and_recovery_operations/configuring-the-systemd-journal-by-using-rhel-system-roles)
- `man journalctl`
- `man systemd-journald`
- `man journald.conf`
- `man rsyslog.conf`
- `man rsyslogd`
- `man logger`
- `man logrotate`

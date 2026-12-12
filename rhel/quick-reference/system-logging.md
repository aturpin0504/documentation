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
> **Administrative workflow:** Run configuration changes from the root shell after `sudo -i`.

## Logging Services and Locations

| Service | Purpose |
|---|---|
| `systemd-journald` | Collects kernel, boot, service, syslog, and daemon `stdout`/`stderr` messages. |
| `rsyslog` | Processes journal/syslog messages, writes configured `/var/log` text logs, and can forward logs remotely. |

> `journalctl` is available whether or not `rsyslog` is installed. `/var/log/messages`, `/var/log/secure`, and similar text logs exist only when `rsyslog` or another configured service writes them.

| Location | Contents |
|---|---|
| Journal | Query with `journalctl`; retained across reboot only when configured persistently. |
| `/var/log/messages` | General system messages when written by `rsyslog`. |
| `/var/log/secure` | Authentication and authorization messages when written by `rsyslog`. |
| `/var/log/cron` | Cron messages when written by `rsyslog`. |
| `/var/log/maillog` | Mail-service messages when written by `rsyslog`. |
| `/var/log/httpd/` | Apache HTTP Server logs. |
| `/var/log/nginx/` | nginx logs. |

## View and Monitor Logs

| Task | Command |
|---|---|
| Page a log file | `less <log-file>` |
| Show final `n` lines of a log | `tail -n <number> <log-file>` |
| Follow a rotating text log | `tail -F <log-file>` |
| Search a log file for a pattern | `grep "<pattern>" <log-file>` |
| Write a test entry to syslog | `logger "<message>"`; `logger -p <facility>.<priority> "<message>"` |

Examples:

```bash
tail -n 20 /var/log/secure
tail -F /var/log/messages
grep "Failed password" /var/log/secure
logger -p user.notice "Custom application status message"
```

Use `tail -F`, rather than `tail -f`, when a text log can rotate.

## `journalctl`

| Task | Command |
|---|---|
| View all available entries | `journalctl` |
| Current or previous boot | `journalctl -b`; `journalctl -b -1` |
| Follow new entries | `journalctl -f` |
| View or follow a unit | `journalctl -u <unit> -b`; `journalctl -u <unit> -f` |
| Show final entries | `journalctl -n <number>` |
| Errors and higher | `journalctl -p err` |
| Kernel messages | `journalctl -k` |
| Filter by time | `journalctl --since "<time>" --until "<time>"` |
| Show journal disk use | `journalctl --disk-usage` |
| List retained boots | `journalctl --list-boots` |
| Verbose or JSON output | `journalctl -o verbose`; `journalctl -o json` |

```bash
# Filter journal entries by priority, unit, kernel, or time window
journalctl -b -p err
journalctl -u sshd.service --since "1 hour ago"
journalctl -k -b
journalctl --since "2026-12-04 09:00:00" --until "2026-12-04 15:00:00"
journalctl -u httpd.service -f
```

## Persistent Journal Storage and Retention

The default journal location is `/run/log/journal`, which is removed at reboot. Configure persistent storage under `/var/log/journal` with a drop-in rather than editing `/etc/systemd/journald.conf` directly.

```bash
# Configure persistent journal storage
mkdir -p /etc/systemd/journald.conf.d

cat > /etc/systemd/journald.conf.d/60-persistent-storage.conf <<'EOF'
[Journal]
Storage=persistent
EOF

# Restart journald and flush volatile logs to disk
systemctl restart systemd-journald
journalctl --flush

# Verify storage directory, disk usage, and boot history
ls -ldZ /var/log/journal
journalctl --disk-usage
journalctl --list-boots
```

> Do not normally set ownership, mode, or SELinux labels on `/var/log/journal` manually. `systemd-journald` creates and manages it.

```bash
# Rotate active journal files
journalctl --rotate

# Remove archived journals older than seven days
journalctl --vacuum-time=7d

# Limit archived journals to 500 MB
journalctl --vacuum-size=500M
```

{: .warning }
> Journal vacuum operations remove retained data. Follow approved retention requirements and preserve required records before using `--vacuum-time` or `--vacuum-size`.

## `rsyslog` Configuration

`rsyslog` rules use the syntax `facility.priority    destination` (for example, `authpriv.*    /var/log/secure`).

| Location | Purpose |
|---|---|
| `/etc/rsyslog.conf` | Main configuration. |
| `/etc/rsyslog.d/` | Local drop-in configuration. |

In selectors, `*` means all values for that field:

- `authpriv.*` matches all priorities from `authpriv`.
- `*.warning` matches `warning` and more-severe messages from all facilities.
- `local1.err` matches `err`, `crit`, `alert`, and `emerg`.
- `local1.=err` matches only `err`.

### Facilities and Priorities

| Facility | Typical use |
|---|---|
| `auth` / `authpriv` | Authentication and authorization. |
| `cron` | Cron messages. |
| `daemon` | Generic daemons. |
| `kern` | Kernel messages. |
| `mail` | Mail services. |
| `local0`–`local7` | Custom applications or organizational use. |

| Priority | Meaning |
|---|---|
| `emerg` | System unusable. |
| `alert` | Immediate action required. |
| `crit` | Critical condition. |
| `err` | Error condition. |
| `warning` | Warning condition. |
| `notice` | Normal but significant condition. |
| `info` | Informational message. |
| `debug` | Debug detail. |

### Destinations

| Destination | Example | Purpose |
|---|---|---|
| Local file | `/var/log/custom.log` | Write matching messages locally. |
| UDP remote server | `@logserver.example.internal:514` | Faster but can lose messages. |
| TCP remote server | `@@logserver.example.internal:514` | More reliable delivery. |
| TLS remote server | Organization-specific TLS action | Encrypted TCP forwarding through approved configuration. |
| User terminal | `root` | Send to a logged-in user. |
| All user terminals | `*` | Send to all logged-in users. |

> A single `@` uses UDP; `@@` uses TCP. Use approved centralized-logging settings for transport, ports, certificates, authentication, firewalls, queueing, and retention. Prefer TCP or TLS when integrity or confidentiality is required.

### Examples and Validation

```rsyslog
# Authentication log
authpriv.*    /var/log/secure

# Application errors
local1.err    /var/log/custom.log

# Warnings and higher
*.warning     /var/log/warnings.log

# Forward local0 messages over TCP
local0.*      @@logserver.example.internal:514
```

```bash
# Validate rsyslog syntax, restart service, and check status
rsyslogd -N 1
systemctl restart rsyslog
systemctl status rsyslog
```

{: .warning }
> Validate remote destinations, transport, TLS, firewall, and retention requirements through the approved logging architecture. Do not use unencrypted or unauthenticated forwarding unless explicitly authorized.

## Log Rotation

`logrotate` rotates, compresses, retains, and removes text logs according to policy.

| Location | Purpose |
|---|---|
| `/etc/logrotate.conf` | Main configuration. |
| `/etc/logrotate.d/` | Service-specific policies. |

```conf
# Example logrotate policy for /var/log/custom.log
/var/log/custom.log {
    weekly
    rotate 8
    compress
    missingok
    notifempty
    create 0640 root root
}
```

```bash
# Test without changing files
logrotate -d /etc/logrotate.conf

# Force rotation only when authorized
logrotate -f /etc/logrotate.conf
```

## Troubleshooting

| Check | Command |
|---|---|
| Journal and rsyslog service status | `systemctl status systemd-journald`; `systemctl status rsyslog` |
| Recent current-boot errors | `journalctl -b -p err` |
| Recent unit logs | `journalctl -u <unit> -b --no-pager -n 100` |
| Journal disk usage | `journalctl --disk-usage` |
| Validate `rsyslog` syntax | `rsyslogd -N 1` |

## Important Tips

- Start service, boot, kernel, and systemd troubleshooting with `journalctl`.
- Use `tail -F` for rotating text logs.
- Treat `/var/log/messages`, `/var/log/secure`, and similar paths as `rsyslog`-dependent.
- Enable persistent journaling when reboot-to-reboot retention is required.
- Validate `rsyslog` with `rsyslogd -N 1` before restarting it.
- Test `logrotate` with `-d` before using `-f`.
- Follow approved retention, protection, and centralized-logging requirements.
- Audit logging is covered separately.

## References

| Topic | Reference |
|---|---|
| Troubleshooting with log files | [Red Hat Enterprise Linux 10: Troubleshooting problems by using log files](https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/10/html/risk_reduction_and_recovery_operations/troubleshooting-problems-by-using-log-files) |
| Remote logging | [Red Hat Enterprise Linux 10: Configuring a remote logging solution](https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/10/html/risk_reduction_and_recovery_operations/configuring-a-remote-logging-solution) |
| Configuring the systemd journal | [Red Hat Enterprise Linux 10: Configuring the systemd journal](https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/10/html/risk_reduction_and_recovery_operations/configuring-the-systemd-journal-by-using-rhel-system-roles) |
| Journalctl & journald | `man journalctl`; `man systemd-journald`; `man journald.conf` |
| Rsyslog | `man rsyslog.conf`; `man rsyslogd` |
| Syslog & log rotation | `man logger`; `man logrotate` |

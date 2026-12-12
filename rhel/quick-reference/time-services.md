---
layout: default
title: Time Services
parent: Quick Reference
grand_parent: RHEL
nav_order: 13
---

# Time Synchronization with `timedatectl` and Chrony

Time-zone, NTP client, and NTP server configuration.

> **Scope:** RHEL 8–10 systems.  
> **Administrative workflow:** Run configuration changes from the root shell after `sudo -i`.  
> **Baseline:** Validate Chrony configuration against the applicable STIG, organizational baseline, and approved internal time-source architecture.

## `timedatectl`

| Task | Command |
|---|---|
| Display current time and NTP settings | `timedatectl` |
| List available time zones | `timedatectl list-timezones` |
| Set local display time zone | `timedatectl set-timezone <timezone>` |
| Enable NTP synchronization | `timedatectl set-ntp true` |
| Convert a Unix timestamp | `date -d @<timestamp>` |

Examples:

```bash
timedatectl set-timezone America/New_York
date -d @1732032000
```

> The time zone affects local display and log timestamps. NTP synchronizes the clock; it does not change the configured time zone.

## Chrony Service Management

Chrony provides the `chronyd` NTP client/server daemon and `chronyc` monitoring utility.

| Task | Command |
|---|---|
| Check `chronyd` service status | `systemctl status chronyd` |
| Enable and start `chronyd` | `systemctl enable --now chronyd` |
| Restart `chronyd` | `systemctl restart chronyd` |
| Inspect time sources | `chronyc sources -v` |
| Show synchronization tracking | `chronyc tracking` |
| Show active/inactive source count | `chronyc activity` |

## Configure an NTP Client

Edit `/etc/chrony.conf` and use approved internal time sources:

```ini
# /etc/chrony.conf
server <approved-ntp-server-1> iburst maxpoll 16
server <approved-ntp-server-2> iburst maxpoll 16
```

| Option | Purpose |
|---|---|
| `server` | Defines an NTP source. |
| `iburst` | Speeds initial synchronization. |
| `maxpoll 16` | Limits maximum poll interval to 65,536 seconds, about 18.2 hours. |

> **STIG note:** Applicable RHEL 9 and RHEL 10 STIG content uses `maxpoll 16` to ensure comparison with an approved source at least every 24 hours. Validate the required value for the applicable RHEL version and STIG release.

```bash
# Restart chronyd and verify synchronization
systemctl restart chronyd
systemctl status chronyd --no-pager
chronyc sources -v
chronyc tracking
```

A synchronized time source is normally marked `^*` in `chronyc sources` output.

### Verify `/etc/chrony.conf` Metadata

Use when the file is replaced, restored, or deployed through automation.

```bash
# Inspect ownership, permissions, and SELinux context
stat -c '%U:%G %a %n' /etc/chrony.conf

ls -lZ /etc/chrony.conf
matchpathcon /etc/chrony.conf

# Restore expected metadata if needed
chown root:root /etc/chrony.conf
chmod 0644 /etc/chrony.conf
restorecon -v /etc/chrony.conf
```

> Editing `/etc/chrony.conf` in place normally preserves metadata. Use `restorecon`, not `chcon`, to correct SELinux contexts.

## Configure an NTP Server

Configure an NTP server only when it must provide time to other systems.

### Allow Specific Client Networks

Use one `allow` directive per approved network:

```ini
# /etc/chrony.conf
server <approved-upstream-ntp-server-1> iburst maxpoll 16
server <approved-upstream-ntp-server-2> iburst maxpoll 16

allow 192.168.0.0/16
allow 10.10.20.0/24
allow 2001:db8:1234::/48
```

### Allow All Reachable Clients

Use argument-free `allow` only when firewall policy controls access to UDP `123`:

```ini
# /etc/chrony.conf
server <approved-upstream-ntp-server-1> iburst maxpoll 16
server <approved-upstream-ntp-server-2> iburst maxpoll 16

allow
```

| Directive | Purpose |
|---|---|
| `server` | Defines an upstream NTP source. |
| `allow <network>` | Permits NTP clients from a specific IPv4 or IPv6 address, subnet, or network. |
| `allow` | Permits all reachable IPv4 and IPv6 clients. |

> Without `allow`, `chronyd` is an NTP client only.
>
> With argument-free `allow`, the firewall is the only client-access restriction. Limit UDP `123` to approved networks and hosts.
>
> Do not manually set stratum for an upstream-synchronized NTP server; Chrony determines it from the selected reference source.

```bash
# Restart chronyd and verify sources, tracking, and connected clients
systemctl restart chronyd
chronyc sources -v
chronyc tracking
chronyc clients
```

## Firewall Configuration for NTP Servers

NTP uses UDP `123`. Open it only when the system serves time.

```bash
# Allow NTP service permanently and reload firewalld
firewall-cmd --add-service=ntp --permanent
firewall-cmd --reload
```

Or:

```bash
# Allow UDP port 123 permanently and reload firewalld
firewall-cmd --add-port=123/udp --permanent
firewall-cmd --reload
```

{: .warning }
> Do not open UDP `123` on an NTP client-only system. Limit NTP access to approved networks and hosts.

## Troubleshooting

| Check | Command |
|---|---|
| Check `chronyd` service status | `systemctl status chronyd` |
| Inspect active `chrony.conf` directives | `grep -E '^(server|pool|allow|makestep|rtcsync)' /etc/chrony.conf` |
| Inspect sources, tracking, and activity | `chronyc sources -v`; `chronyc tracking`; `chronyc activity` |
| Review recent `chronyd` logs | `journalctl -u chronyd -b --no-pager -n 100` |
| Check NTP-server firewall rules | `firewall-cmd --list-services`; `firewall-cmd --list-ports` |

## Important Tips

- Use approved internal time sources; do not assume public NTP access.
- Configure at least two approved sources when required by the approved architecture.
- Use `iburst` for faster initial synchronization.
- Use `maxpoll 16` when required by the applicable baseline.
- Verify synchronization with `chronyc sources -v` and `chronyc tracking`.
- Open UDP `123` only on NTP servers.
- Use `allow` to limit clients to approved networks.
- Preserve or restore `root:root`, mode `0644`, and policy-defined SELinux context for `/etc/chrony.conf`.

## References

| Topic | Reference |
|---|---|
| Configuring time synchronization | [Red Hat Enterprise Linux 10: Configuring time synchronization](https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/10/html/configuring_time_synchronization/) |
| Security baselines | [DISA STIGs and SRGs](https://public.cyber.mil/stigs/) |
| Time and date CLI | `man timedatectl` |
| Chrony configuration | `man chrony.conf` |
| Chrony daemon & CLI | `man chronyd`; `man chronyc` |
| Firewall CLI | `man firewall-cmd` |

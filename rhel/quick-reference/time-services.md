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
>
> **Administrative workflow:** Run configuration changes from the root shell after `sudo -i`.
>
> **Baseline:** Validate Chrony settings against the applicable STIG, organizational baseline, and approved internal time-source architecture.

## `timedatectl`

```bash
# Display current time settings
timedatectl

# List available time zones
timedatectl list-timezones

# Set the local display time zone
timedatectl set-timezone America/New_York

# Enable NTP synchronization when supported by the configured service
timedatectl set-ntp true

# Convert a Unix timestamp to a date
date -d @1732032000
```

> **Note:** The time zone affects local time display and log timestamps. NTP synchronizes the system clock; it does not change the configured time zone.

## Chrony Service Management

Chrony provides the `chronyd` NTP client/server daemon and the `chronyc` monitoring utility.

```bash
# Check Chrony status
systemctl status chronyd

# Enable and start Chrony
systemctl enable --now chronyd

# Restart Chrony after configuration changes
systemctl restart chronyd

# Display NTP sources
chronyc sources -v

# Display synchronization and clock-tracking details
chronyc tracking

# Display Chrony activity
chronyc activity
```

## Configure an NTP Client

Edit `/etc/chrony.conf` and use approved internal NTP sources.

```bash
vi /etc/chrony.conf
```

Example:

```ini
# /etc/chrony.conf

server <approved-ntp-server-1> iburst maxpoll 16
server <approved-ntp-server-2> iburst maxpoll 16
```

| Option | Purpose |
|---|---|
| `server` | Defines an NTP source. |
| `iburst` | Speeds initial synchronization. |
| `maxpoll 16` | Limits the maximum poll interval to 65,536 seconds, approximately 18.2 hours. |

> **STIG note:** The applicable RHEL 9 and RHEL 10 STIG content uses `maxpoll 16` to ensure systems compare time with an approved source at least every 24 hours. Validate the required setting for the applicable RHEL version and STIG release before implementation.

Apply and verify:

```bash
systemctl restart chronyd
systemctl status chronyd --no-pager
chronyc sources -v
chronyc tracking
```

A synchronized source is normally marked with `^*` in `chronyc sources` output.

## Verify `/etc/chrony.conf` Metadata

Use these commands when `/etc/chrony.conf` has been replaced, restored, or deployed through automation.

```bash
# Check owner and permissions
stat -c '%U:%G %a %n' /etc/chrony.conf

# Check current and policy-defined SELinux context
ls -lZ /etc/chrony.conf
matchpathcon /etc/chrony.conf

# Restore expected ownership, mode, and SELinux context
chown root:root /etc/chrony.conf
chmod 0644 /etc/chrony.conf
restorecon -v /etc/chrony.conf
```

> **Note:** Editing `/etc/chrony.conf` in place normally preserves metadata. Use `restorecon`, not `chcon`, when correcting SELinux context.

## Configure an NTP Server

Configure this system as an NTP server only when it must provide time to other systems.

### Allow Specific Client Networks

Use one `allow` directive for each approved client network:

```ini
# /etc/chrony.conf

server <approved-upstream-ntp-server-1> iburst maxpoll 16
server <approved-upstream-ntp-server-2> iburst maxpoll 16

# Permit specific IPv4 and IPv6 client networks
allow 192.168.0.0/16
allow 10.10.20.0/24
allow 2001:db8:1234::/48
```

### Allow All Clients Reaching the Server

Use `allow` with no argument when network firewalls control which clients can reach UDP port `123`:

```ini
# /etc/chrony.conf

server <approved-upstream-ntp-server-1> iburst maxpoll 16
server <approved-upstream-ntp-server-2> iburst maxpoll 16

# Permit all IPv4 and IPv6 clients that can reach this server
allow
```

| Directive | Purpose |
|---|---|
| `server` | Defines an upstream NTP source. |
| `allow <network>` | Permits NTP clients from a specific IPv4 or IPv6 address, subnet, or network. |
| `allow` | Permits all IPv4 and IPv6 NTP clients that can reach the server. |

> **Note:** Without an `allow` directive, `chronyd` operates as an NTP client only.
>
> When using `allow` with no network, firewall policy is the only client-access restriction. Limit UDP port `123` to approved networks and hosts through the approved firewall architecture.
>
> Do not manually set stratum for an upstream-synchronized NTP server. Chrony determines stratum from its selected reference source.

Apply and verify:

```bash
systemctl restart chronyd
chronyc sources -v
chronyc tracking
chronyc clients
```

## Firewall Configuration for NTP Servers

NTP uses UDP port `123`. Open it only when the system serves time to other clients.

```bash
# Allow NTP service traffic
firewall-cmd --add-service=ntp --permanent
firewall-cmd --reload
```

Or:

```bash
firewall-cmd --add-port=123/udp --permanent
firewall-cmd --reload
```

{: .warning }
> Do not open UDP port `123` on an NTP client-only system. Limit NTP service access to approved networks and hosts.

## Troubleshooting

```bash
# Confirm service state
systemctl status chronyd

# Review the active configuration
grep -E '^(server|pool|allow|makestep|rtcsync)' /etc/chrony.conf

# Review sources and synchronization state
chronyc sources -v
chronyc tracking
chronyc activity

# Review Chrony logs
journalctl -u chronyd -b --no-pager -n 100

# Check firewall rules when operating as an NTP server
firewall-cmd --list-services
firewall-cmd --list-ports
```

## Important Tips

- Use approved internal time sources; do not assume public NTP access from managed hosts.
- Configure at least two approved time sources when required by the approved architecture.
- Use `iburst` to speed initial synchronization.
- Use `maxpoll 16` when required by the applicable STIG or organizational baseline.
- Use `chronyc sources -v` and `chronyc tracking` to verify synchronization.
- Open UDP port `123` only on systems serving NTP to other hosts.
- Use `allow` to restrict NTP clients to approved networks.
- Preserve or restore `root:root`, mode `0644`, and the policy-defined SELinux context for `/etc/chrony.conf`.

## References

- [Red Hat Enterprise Linux 10: Configuring time synchronization](https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/10/html/configuring_time_synchronization/)
- [DISA STIGs and SRGs](https://public.cyber.mil/stigs/)
- `man timedatectl`
- `man chrony.conf`
- `man chronyd`
- `man chronyc`
- `man firewall-cmd`

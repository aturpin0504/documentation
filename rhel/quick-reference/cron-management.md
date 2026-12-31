---
layout: default
title: Cron
parent: Quick Reference
grand_parent: RHEL
nav_order: 12
---

# Cron Service Management

Scheduled jobs with `crond`, `run-parts`, and anacron.

> **Scope:** RHEL 8–10 systems.  
> **Administrative workflow:** Run system-wide changes from the root shell after `sudo -i`.

## Cron Service

`crond` evaluates schedules every minute and runs matching jobs as the designated user.

| Task | Command |
|---|---|
| Check `crond` status | `systemctl status crond` |
| Enable and start `crond` | `systemctl enable --now crond` |
| Inspect current-boot `crond` logs | `journalctl -u crond -b` |

> User crontab and `/etc/cron.d/` changes normally do not require restarting `crond`. Use `crontab -e`; do not edit `/var/spool/cron/` directly.

## Crontab Format

User crontabs run as their owner and omit the username (`minute hour day-of-month month day-of-week command`), whereas `/etc/crontab` and `/etc/cron.d/*` include the user field (`minute hour day-of-month month day-of-week user command`).

| Field | Valid values | Example |
|---|---|---|
| Minute | `0-59` | `0`, `*/15` |
| Hour | `0-23` | `2`, `8-17` |
| Day of month | `1-31` | `1,15` |
| Month | `1-12` or names | `jan-mar` |
| Day of week | `0-7` or names | `mon-fri` |
| User | System crontabs only | `root` |
| Command | Absolute command or script path | `/usr/local/sbin/job` |

```cron
# Every 15 minutes
*/15 * * * * /usr/local/bin/check-status

# 02:00 Monday through Friday
0 2 * * 1-5 /usr/local/bin/weekday-task

# System crontab: minute 11 each hour as root
11 * * * * root /usr/bin/logger -t example-cron "hourly job completed"
```

### Time Syntax and Nicknames

| Syntax | Meaning |
|---|---|
| `*` | Every valid value |
| `,` | List of values |
| `-` | Inclusive range |
| `/` | Step value |
| `mon-fri` / `jan-dec` | Three-letter day or month names |

When day-of-month and day-of-week are both restricted, cron runs when **either** matches:

```cron
30 4 1,15 * 5 /usr/local/bin/example-job
```

This runs at 04:30 on the first and fifteenth and every Friday.

| Nickname | Equivalent schedule |
|---|---|
| `@reboot` | Run when `crond` starts |
| `@yearly` or `@annually` | `0 0 1 1 *` |
| `@monthly` | `0 0 1 * *` |
| `@weekly` | `0 0 * * 0` |
| `@daily` | `0 0 * * *` |
| `@hourly` | `0 * * * *` |

## Cron Command Requirements

- Use absolute paths for commands, scripts, files, and logs.
- Set required environment variables explicitly.
- Redirect output intentionally.
- Escape `%` as `\%`; an unescaped percent becomes a newline and passes remaining text to STDIN.
- Do not append inline comments to commands; cron treats them as command text.
- End each crontab with a newline.

```cron
0 2 * * * /usr/local/sbin/backup-job >> /var/log/backup-job.log 2>&1
```

## Cron Locations and Environment

| Location | Purpose |
|---|---|
| User crontab | User-owned jobs; manage with `crontab -e`. |
| `/etc/cron.d/` | Locally managed system-wide schedules with a username field. |
| `/etc/crontab` | Main system crontab; avoid changing unless required. |
| `/etc/cron.hourly/` | Hourly scripts. |
| `/etc/cron.daily/` | Daily scripts. |
| `/etc/cron.weekly/` | Weekly scripts. |
| `/etc/cron.monthly/` | Monthly scripts. |
| `/etc/anacrontab` | Anacron schedule and periodic-job configuration. |

> **Recommendation:** Use a dedicated root-owned `/etc/cron.d/` file for exact system-wide schedules. Use periodic directories for simple hourly, daily, weekly, or monthly maintenance.

Cron has a minimal environment. Define required values at the top of the crontab:

```cron
# Explicit environment variables for cron jobs
SHELL=/bin/bash
HOME=/root
PATH=/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
MAILTO=root
CRON_TZ=UTC

# Run daily at 02:00 UTC
0 2 * * * /usr/local/sbin/example-maintenance
```

> `MAILTO` requires a functioning local mail transport or relay. Redirect output to a managed log when mail delivery is not assured.

## Manage User Cron Jobs

| Task | Command |
|---|---|
| Edit root's crontab | `crontab -e` |
| List root's crontab | `crontab -l` |
| Edit another user's crontab | `crontab -e -u <username>` |
| List another user's crontab | `crontab -l -u <username>` |
| Remove root's crontab | `crontab -r` |
| Remove another user's crontab | `crontab -r -u <username>` |

{: .warning }
> `crontab -r` deletes the selected crontab without opening an editor. List it first when practical.

## Create a System Cron Job

```bash
# Create the system cron drop-in file
cat > /etc/cron.d/example-maintenance <<'EOF'
SHELL=/bin/bash
PATH=/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
MAILTO=root

15 2 * * * root /usr/local/sbin/example-maintenance
EOF

# Set ownership, permissions, and SELinux context
chown root:root /etc/cron.d/example-maintenance
chmod 0644 /etc/cron.d/example-maintenance
restorecon -v /etc/cron.d/example-maintenance

# Verify file metadata, contents, and crond logs
ls -lZ /etc/cron.d/example-maintenance
cat /etc/cron.d/example-maintenance
journalctl -u crond --since today
```

{: .warning }
> `/etc/cron.d/` jobs run with the privileges in the username field. Keep these files owned by `root` and not writable by group or other users.

## Daily Automated `dnf` Updates

To apply package updates automatically every day at **02:00**, create a root-owned `/etc/cron.d/` drop-in with output logged to `/var/log/dnf-daily-update.log`:

```bash
cat > /etc/cron.d/dnf-daily-update <<'EOF'
SHELL=/bin/bash
PATH=/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin

0 2 * * * root /usr/bin/dnf update -y >> /var/log/dnf-daily-update.log 2>&1
EOF

chown root:root /etc/cron.d/dnf-daily-update
chmod 0644 /etc/cron.d/dnf-daily-update
restorecon -v /etc/cron.d/dnf-daily-update
```

If using root's user crontab (`crontab -e`) instead of `/etc/cron.d/`, omit the `root` username field:

```cron
0 2 * * * /usr/bin/dnf update -y >> /var/log/dnf-daily-update.log 2>&1
```

{: .warning }
> - **Do not use on Satellite servers:** Red Hat Satellite requires `satellite-maintain` for updates rather than direct `dnf update -y` (see [Satellite Management]({{ '/rhel/quick-reference/satellite-management/' | relative_url }})).
> - **Kernel updates require a reboot:** Automated `dnf update -y` installs new kernels without rebooting. Pair with a scheduled maintenance window or the conditional kernel reboot script in [Satellite Remote Execution Scripts]({{ '/rhel/satellite-remote-execution-scripts/' | relative_url }}#2-reboot-if-not-running-the-latest-kernel).

## Periodic Scripts and `run-parts`

Periodic-directory scripts run through local periodic-job configuration, commonly `run-parts`. Create the script in the target directory (for example, `vi /etc/cron.daily/example-maintenance`):

```bash
#!/bin/bash
#
# /etc/cron.daily/example-maintenance
#

/usr/bin/logger -t example-maintenance "Daily maintenance started"

# Add maintenance commands here

/usr/bin/logger -t example-maintenance "Daily maintenance completed"
```

```bash
# Set ownership, executable permissions, and SELinux context
chown root:root /etc/cron.daily/example-maintenance
chmod 0755 /etc/cron.daily/example-maintenance
restorecon -v /etc/cron.daily/example-maintenance

# Confirm accepted filename; does not execute the script
run-parts --test /etc/cron.daily

# Test directly
/etc/cron.daily/example-maintenance

# Verify permissions and SELinux label
ls -lZ /etc/cron.daily/example-maintenance
```

| Setting | Recommended value |
|---|---|
| Owner/group | `root:root` |
| Mode | `0755` |
| Interpreter | Shebang, such as `#!/bin/bash` |
| SELinux context | Verify with `matchpathcon`; correct with `restorecon` |

Optional installation method for an existing script:

```bash
# Install the script with root ownership and 0755 permissions
install -o root -g root -m 0755 \
  ./example-maintenance \
  /etc/cron.daily/example-maintenance
```

## Anacron and Periodic Jobs

For standard maintenance, place executable scripts in periodic directories. Change `/etc/anacrontab` only when the standard directories cannot meet the required schedule.

| Requirement | Recommended location |
|---|---|
| Exact schedule | `/etc/cron.d/` |
| User-owned job | User crontab |
| Hourly maintenance | `/etc/cron.hourly/` |
| Daily, weekly, or monthly maintenance with catch-up | Corresponding `/etc/cron.daily/`, `/etc/cron.weekly/`, or `/etc/cron.monthly/` directory |
| Nonstandard catch-up interval | `/etc/anacrontab` |

Typical RHEL systems use anacron and `run-parts` for daily, weekly, and monthly directories; do not add a separate anacron entry for a script already in one of those locations.

```bash
# Verify anacron package and configuration
rpm -q cronie-anacron
cat /etc/anacrontab
cat /etc/cron.hourly/0anacron
cat /etc/cron.d/0hourly
```

{: .warning }
> Do not use `/etc/cron.daily/`, `/etc/cron.weekly/`, or `/etc/cron.monthly/` when execution must occur at an exact clock time. Anacron can delay execution and apply randomized delays.

## Operational Checks

| Check | Command |
|---|---|
| Cron daemon status | `systemctl status crond` |
| List root's user crontab | `crontab -l` |
| View main system crontab | `cat /etc/crontab` |
| List `/etc/cron.d/` drop-ins | `ls -la /etc/cron.d/` |
| List periodic script directories | `ls -la /etc/cron.hourly/ /etc/cron.daily/ /etc/cron.weekly/ /etc/cron.monthly/` |
| View anacron schedule | `cat /etc/anacrontab` |
| View today's `crond` logs | `journalctl -u crond --since today` |

## Important Tips

- Use `/etc/cron.d/` for exact system-wide schedules.
- Use `crontab -e`; never edit `/var/spool/cron/` directly.
- User crontabs omit usernames; `/etc/crontab` and `/etc/cron.d/*` include them.
- Use absolute paths and explicit `PATH` values.
- Run `run-parts --test` before depending on periodic-directory scripts.
- Verify SELinux contexts with `matchpathcon` and correct them with `restorecon`.
- Start troubleshooting with `journalctl`; do not assume `/var/log/messages` or `/var/log/cron` exists.
- Consider a systemd timer for new jobs requiring service dependencies, retries, or other systemd-specific controls.

## References

| Topic | Reference |
|---|---|
| User crontab management | `man crontab` |
| Cron daemon | `man crond` |
| Anacron command | `man anacron` |
| Anacron configuration | `man anacrontab` |
| Periodic script runner | `man run-parts` |
| Systemd timer units | `man systemd.timer` |
| Journal logs | `man journalctl` |
| Restore SELinux contexts | `man restorecon` |
| Default SELinux file contexts | `man matchpathcon` |

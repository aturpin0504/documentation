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
>
> **Administrative workflow:** Run system-wide changes from the root shell after `sudo -i`.

## Cron Service

`crond` evaluates schedules every minute and runs matching jobs as the designated user.

```bash
# Check cron service state
systemctl status crond

# Start now and enable at boot
systemctl enable --now crond

# Review current-boot cron logs
journalctl -u crond -b
```

> **Note:** Standard user-crontab and `/etc/cron.d/` changes normally do not require a `crond` restart. Use `crontab -e` for user crontabs; do not edit `/var/spool/cron/` files directly.

## Crontab Format

### User Crontabs

User crontabs run as the crontab owner and do not include a username field.

```text
minute hour day-of-month month day-of-week command
```

### System Crontabs

`/etc/crontab` and `/etc/cron.d/*` files include a username field.

```text
minute hour day-of-month month day-of-week user command
```

| Field | Valid Values | Example |
|---|---|---|
| Minute | `0-59` | `0`, `*/15` |
| Hour | `0-23` | `2`, `8-17` |
| Day of month | `1-31` | `1,15` |
| Month | `1-12` or names | `jan-mar` |
| Day of week | `0-7` or names | `mon-fri` |
| User | System crontabs only | `root` |
| Command | Absolute command or script path | `/usr/local/sbin/job` |

Examples:

```cron
# Run every 15 minutes
*/15 * * * * /usr/local/bin/check-status

# Run at 02:00 Monday through Friday
0 2 * * 1-5 /usr/local/bin/weekday-task

# System job: run at minute 11 every hour as root
11 * * * * root /usr/bin/logger -t example-cron "hourly job completed"
```

### Time Syntax

| Syntax | Meaning |
|---|---|
| `*` | Every valid value |
| `,` | List of values |
| `-` | Inclusive range |
| `/` | Step value |
| `mon-fri` / `jan-dec` | Three-letter day or month names |

> **Day matching:** When both day-of-month and day-of-week are restricted, cron runs the job when **either** field matches.
>
> ```cron
> 30 4 1,15 * 5 /usr/local/bin/example-job
> ```
>
> This runs at 04:30 on the first and fifteenth of each month and every Friday.

### Cron Nicknames

| Nickname | Equivalent Schedule |
|---|---|
| `@reboot` | Run when `crond` starts |
| `@yearly` or `@annually` | `0 0 1 1 *` |
| `@monthly` | `0 0 1 * *` |
| `@weekly` | `0 0 * * 0` |
| `@daily` | `0 0 * * *` |
| `@hourly` | `0 * * * *` |

## Cron Command Requirements

- Use absolute paths for commands, scripts, files, and logs.
- Define required environment variables explicitly.
- Redirect output intentionally.
- Escape percent signs as `\%`; unescaped `%` becomes a newline and passes remaining text to standard input.
- Do not use inline comments after a command; cron treats them as command text.
- End each crontab file with a newline.

Example with logging:

```cron
0 2 * * * /usr/local/sbin/backup-job >> /var/log/backup-job.log 2>&1
```

## Cron Locations

| Location | Purpose |
|---|---|
| User crontab | User-owned scheduled jobs; manage with `crontab -e`. |
| `/etc/cron.d/` | Locally managed system-wide schedules; includes a username field. |
| `/etc/crontab` | Main system crontab; avoid modifying unless required. |
| `/etc/cron.hourly/` | Periodic hourly scripts. |
| `/etc/cron.daily/` | Periodic daily scripts. |
| `/etc/cron.weekly/` | Periodic weekly scripts. |
| `/etc/cron.monthly/` | Periodic monthly scripts. |
| `/etc/anacrontab` | Anacron schedule and periodic-job settings. |

> **Recommendation:** Use a dedicated root-owned file in `/etc/cron.d/` for a system-wide job requiring an exact schedule. Use periodic directories for simple hourly, daily, weekly, or monthly maintenance scripts.

## Environment Variables

Cron has a minimal environment. Define required values at the top of the crontab.

```cron
SHELL=/bin/bash
HOME=/root
PATH=/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
MAILTO=root
CRON_TZ=UTC

0 2 * * * /usr/local/sbin/example-maintenance
```

> **Note:** `MAILTO` requires a functioning local mail transport or relay. Redirect output to a managed log file when mail delivery is not assured.

## Manage User Cron Jobs

```bash
# Edit or list root's cron jobs
crontab -e
crontab -l

# Edit or list another user's cron jobs
crontab -e -u <username>
crontab -l -u <username>

# Remove a crontab
crontab -r
crontab -r -u <username>
```

{: .warning }
> `crontab -r` deletes the selected user's crontab without opening an editor. List the crontab first when practical.

## Create a System Cron Job

Create a dedicated file in `/etc/cron.d/`:

```bash
cat > /etc/cron.d/example-maintenance <<'EOF'
SHELL=/bin/bash
PATH=/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
MAILTO=root

15 2 * * * root /usr/local/sbin/example-maintenance
EOF

chown root:root /etc/cron.d/example-maintenance
chmod 0644 /etc/cron.d/example-maintenance
restorecon -v /etc/cron.d/example-maintenance
```

Verify the file:

```bash
ls -lZ /etc/cron.d/example-maintenance
cat /etc/cron.d/example-maintenance
journalctl -u crond --since today
```

{: .warning }
> `/etc/cron.d/` jobs run with the privileges of the username field. Keep these files owned by `root` and not writable by group or other users.

## Periodic Scripts and `run-parts`

Scripts in periodic directories are run by the local periodic-job configuration, commonly through `run-parts`.

Create a daily script:

```bash
vi /etc/cron.daily/example-maintenance
```

Example content:

```bash
#!/bin/bash
#
# /etc/cron.daily/example-maintenance
#

/usr/bin/logger -t example-maintenance "Daily maintenance started"

# Add maintenance commands here

/usr/bin/logger -t example-maintenance "Daily maintenance completed"
```

Set ownership, permissions, and the policy-defined SELinux context:

```bash
chown root:root /etc/cron.daily/example-maintenance
chmod 0755 /etc/cron.daily/example-maintenance
restorecon -v /etc/cron.daily/example-maintenance
```

Verify the script:

```bash
# Confirm run-parts accepts the script name
run-parts --test /etc/cron.daily

# Test the script directly
/etc/cron.daily/example-maintenance

# Review owner, permissions, and SELinux context
ls -lZ /etc/cron.daily/example-maintenance
```

| Setting | Recommended Value |
|---|---|
| Owner and group | `root:root` |
| Script mode | `0755` |
| Interpreter | Shebang, such as `#!/bin/bash` |
| SELinux context | Verify with `matchpathcon`; correct with `restorecon` |

> **Note:** `run-parts --test <directory>` confirms whether the local `run-parts` configuration accepts the script name. It does not execute the script.
>
> The `install` command is an optional alternative when copying an existing script into a periodic directory:
>
> ```bash
> install -o root -g root -m 0755 \
>   ./example-maintenance \
>   /etc/cron.daily/example-maintenance
> ```

## Anacron and Periodic Jobs

For normal maintenance scripts, place executable scripts in the appropriate periodic directory. Do not modify `/etc/anacrontab` unless the required schedule cannot be met with the standard directories.

| Requirement | Recommended Location |
|---|---|
| Exact schedule | `/etc/cron.d/` |
| User-owned job | User crontab |
| Hourly maintenance | `/etc/cron.hourly/` |
| Daily maintenance with catch-up behavior | `/etc/cron.daily/` |
| Weekly maintenance with catch-up behavior | `/etc/cron.weekly/` |
| Monthly maintenance with catch-up behavior | `/etc/cron.monthly/` |
| Nonstandard catch-up interval | `/etc/anacrontab` |

> **Note:** On typical RHEL systems, anacron runs the daily, weekly, and monthly periodic directories through `run-parts`. You do not need to add a separate anacron entry for a script already placed in one of those directories.

Review the local configuration only when verifying schedule behavior or troubleshooting:

```bash
rpm -q cronie-anacron
cat /etc/anacrontab
cat /etc/cron.hourly/0anacron
cat /etc/cron.d/0hourly
```

{: .warning }
> Do not use `/etc/cron.daily/`, `/etc/cron.weekly/`, or `/etc/cron.monthly/` for work that must run at an exact clock time. Anacron can delay execution and apply randomized delays.

## Operational Checks

```bash
# Review cron service state
systemctl status crond

# Review root cron jobs
crontab -l

# Review system cron schedules
cat /etc/crontab
ls -la /etc/cron.d/

# Review periodic scripts
ls -la /etc/cron.hourly/
ls -la /etc/cron.daily/
ls -la /etc/cron.weekly/
ls -la /etc/cron.monthly/

# Review anacron configuration
cat /etc/anacrontab

# Review cron daemon logs
journalctl -u crond --since today
```

## Important Tips

- Use `/etc/cron.d/` for exact system-wide schedules.
- Use `crontab -e`; do not edit `/var/spool/cron/` directly.
- User crontabs do not include a username; `/etc/crontab` and `/etc/cron.d/*` files do.
- Use absolute paths and an explicit `PATH`.
- Use `run-parts --test` before relying on periodic-directory scripts.
- Use `matchpathcon` and `restorecon` for SELinux context verification and correction.
- Use `journalctl` first; do not assume `/var/log/messages` or `/var/log/cron` exists.
- Consider a systemd timer for new work that requires service dependencies, retries, or systemd-specific controls.

## References

- `man crontab`
- `man crond`
- `man anacron`
- `man anacrontab`
- `man run-parts`
- `man systemd.timer`
- `man journalctl`
- `man restorecon`
- `man matchpathcon`

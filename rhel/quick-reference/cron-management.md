---
layout: default
title: Cron
parent: Quick Reference
grand_parent: RHEL
nav_order: 12
---

# Cron Service Management

## Cron Service Overview

`cron` is a service for running processes automatically at scheduled times. On RHEL, the `crond` daemon reads system and user crontab files, then runs matching jobs under the designated user account.

```bash
# Check the current status of the cron service
systemctl status crond

# Show current service state with full output
systemctl status crond -l

# Ensure cron starts at boot
sudo systemctl enable crond

# Start cron if it is not already running
sudo systemctl start crond
```

{: .note }
> `crond` evaluates cron schedules every minute. Native crontab changes normally do not require a daemon reload or restart. Use `crontab -e` to edit user crontabs rather than modifying spool files directly.

{: .note }
> A traditional cron job runs only if the system is running at the scheduled time. For periodic work that should run after a missed schedule when the system becomes available, use the RHEL anacron-managed daily, weekly, or monthly job framework when appropriate.

---

## Crontab Format

A cron entry is either an environment-variable assignment or a scheduled command.

### User Crontab Format

User crontabs do **not** include a username field because the job runs as the owner of the crontab.

```text
minute hour day-of-month month day-of-week command
```

| Field | Valid Range | Examples |
|---|---|---|
| Minute | `0-59` | `0`, `15`, `*/5` |
| Hour | `0-23` | `2`, `8-17`, `*/2` |
| Day of month | `1-31` | `1`, `1,15`, `*/10` |
| Month | `1-12` or names | `1`, `jan`, `jan-mar` |
| Day of week | `0-7` or names | `0` or `7` for Sunday; `mon-fri` |
| Command | Shell command or script | `/usr/local/bin/example-job` |

Example user crontab entry that runs at 2:00 AM Monday through Friday:

```cron
0 2 * * 1-5 /usr/bin/logger -t example-cron "weekday job completed"
```

### System Crontab and `/etc/cron.d/` Format

`/etc/crontab` and files under `/etc/cron.d/` include an additional **username** field. The command runs as that user.

```text
minute hour day-of-month month day-of-week username command
```

Example system job that runs at minute 11 of every hour as `root`:

```cron
11 * * * * root /usr/bin/logger -t example-cron "hourly system job completed"
```

### Time-Field Syntax

| Syntax | Meaning | Example |
|---|---|---|
| `*` | Every valid value | `* * * * *` |
| `,` | List of values | `1,15,30` |
| `-` | Inclusive range | `1-5` |
| `/` | Step value | `*/15`, `1-10/2` |
| Three-letter names | Month or weekday name | `mon-fri`, `jan,jul` |

Examples:

```cron
# Run every 15 minutes
*/15 * * * * /usr/local/bin/check-status

# Run at 01:30 every day
30 1 * * * /usr/local/bin/daily-task

# Run at 18:00 on weekdays
0 18 * * mon-fri /usr/local/bin/weekday-task

# Run at 04:30 on the first and fifteenth of each month
30 4 1,15 * * /usr/local/bin/semi-monthly-task
```

### Day-of-Month and Day-of-Week Behavior

When both **day-of-month** and **day-of-week** are restricted rather than `*`, cron runs the job when **either** field matches.

For example:

```cron
30 4 1,15 * 5 /usr/local/bin/example-job
```

This runs at 4:30 AM on:

- The first day of the month.
- The fifteenth day of the month.
- Every Friday.

Use `*` in one of the two day fields when the other field is intended to be the only day selector.

### Cron Nicknames

Cron supports the following schedule nicknames:

| Nickname | Equivalent Schedule |
|---|---|
| `@reboot` | Run once when `crond` starts. |
| `@yearly` or `@annually` | `0 0 1 1 *` |
| `@monthly` | `0 0 1 * *` |
| `@weekly` | `0 0 * * 0` |
| `@daily` | `0 0 * * *` |
| `@hourly` | `0 * * * *` |

Example:

```cron
@daily /usr/local/bin/daily-task
```

### Command Handling Considerations

- Use absolute paths for commands, interpreters, input files, output files, and log files.
- Redirect standard output and standard error intentionally.
- A percent sign (`%`) in a cron command is treated as a newline and passes subsequent text to the command's standard input unless escaped as `\%`.
- Cron does not process inline comments after commands. Text after the command is part of the command itself.
- Ensure the final line of a crontab ends with a newline.

Example with explicit logging:

```cron
0 2 * * * /usr/local/bin/backup-job >> /var/log/backup-job.log 2>&1
```

---

## Cron Configuration Locations

| Location | Description |
|---|---|
| `/etc/crontab` | Main system-wide crontab. It is editable by authorized administrators, but locally managed system jobs should generally be placed in `/etc/cron.d/` to avoid conflicts with package or baseline content. |
| `/etc/cron.d/` | Drop-in system crontab files. Files use the system crontab format and include a username field. Recommended location for locally managed system-wide schedules. |
| `/etc/cron.hourly/` | Executable scripts run through the system hourly-job framework. |
| `/etc/cron.daily/` | Executable scripts run through the system daily-job framework. |
| `/etc/cron.weekly/` | Executable scripts run through the system weekly-job framework. |
| `/etc/cron.monthly/` | Executable scripts run through the system monthly-job framework. |
| `/etc/anacrontab` | Defines anacron-managed periodic jobs. On typical RHEL installations, it controls daily, weekly, and monthly `run-parts` execution. |
| `/var/spool/cron/` | User-specific cron files. Do not edit directly; use `crontab -e`. |
| `/etc/cron.allow` | If present, only listed users can use `crontab`. |
| `/etc/cron.deny` | If `cron.allow` is absent, listed users cannot use `crontab`. |

{: .note }
> RHEL commonly uses `run-parts` for hourly jobs and anacron for daily, weekly, and monthly jobs. The exact schedule, delay, and randomization settings are host-specific; review `/etc/cron.d/`, `/etc/anacrontab`, and related installed package configuration before relying on a precise execution time.

---

### Selecting the Appropriate Cron Location

Use the location that matches the job's ownership and scheduling requirement:

| Use Case | Recommended Location |
|---|---|
| User-owned scheduled task | User crontab managed with `crontab -e` |
| Locally managed system-wide job with a specific schedule and run-as account | A dedicated root-owned file in `/etc/cron.d/` |
| Existing system-wide schedule already managed in the main crontab | `/etc/crontab`; review carefully before modifying |
| Simple hourly maintenance script | `/etc/cron.hourly/` |
| Simple daily, weekly, or monthly maintenance script | `/etc/cron.daily/`, `/etc/cron.weekly/`, or `/etc/cron.monthly/` |
| Periodic work that should catch up after the host was unavailable | `/etc/anacrontab` or the applicable anacron-managed periodic directory |

{: .note }
> For locally managed system-wide cron jobs, prefer a dedicated file in `/etc/cron.d/` rather than modifying `/etc/crontab`. Files in `/etc/cron.d/` use the system crontab format and must include a username field:
>
> ```cron
> # minute hour day-of-month month day-of-week user command
> 15 2 * * * root /usr/local/bin/example-maintenance
> ```
>
> Keep `/etc/cron.d/` files owned by `root` and not writable by group or other users.

---

## Environment Variables in Crontab

Cron provides a minimal execution environment. Define needed environment variables explicitly rather than relying on interactive shell profiles.

| Variable | Purpose |
|---|---|
| `SHELL` | Shell used to execute cron commands. For user crontabs, the default is typically `/bin/sh`. |
| `HOME` | Home directory used by the job. Defaults to the crontab owner's home directory. |
| `PATH` | Search path used to locate commands. Define it explicitly when commands are not invoked with absolute paths. |
| `MAILTO` | Recipient for cron job output, if a functioning local mail transport is configured. |
| `CRON_TZ` | Time zone used to interpret schedules in that crontab. |

Set variables at the top of the crontab:

```cron
SHELL=/bin/bash
HOME=/root
PATH=/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
MAILTO=root
CRON_TZ=UTC

0 2 * * * /usr/local/bin/example-maintenance
```

{: .note }
> `MAILTO` only controls where cron sends output. Successful delivery requires an appropriately configured local mail transport or relay. Redirect command output to a managed log file when mail delivery is not assured.

---

## Managing User Cron Jobs

```bash
# Edit or list the current user's cron jobs
crontab -e
crontab -l

# Edit or list a specific user's cron jobs (run as root)
sudo crontab -e -u username
sudo crontab -l -u username

# Remove the current user's or a specific user's crontab
crontab -r
sudo crontab -r -u username
```

{: .warning }
> `crontab -r` deletes the crontab without opening an editor. Verify the intended user before running it.

{: .note }
> User crontabs are stored under `/var/spool/cron/`, but those files are not intended for direct editing. The `crontab` command performs validation, ownership handling, and installation of the updated crontab.

---

## Managing System Cron Jobs

For a locally managed system-wide job, create a dedicated file in `/etc/cron.d/` rather than modifying `/etc/crontab`.

Example:

```bash
sudo tee /etc/cron.d/example-maintenance > /dev/null <<'EOF'
SHELL=/bin/bash
PATH=/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
MAILTO=root

15 2 * * * root /usr/local/bin/example-maintenance
EOF
```

Set secure ownership and permissions:

```bash
sudo chown root:root /etc/cron.d/example-maintenance
sudo chmod 0644 /etc/cron.d/example-maintenance
```

Verify the file:

```bash
sudo ls -lZ /etc/cron.d/example-maintenance
sudo cat /etc/cron.d/example-maintenance
```

{: .warning }
> Files in `/etc/cron.d/` run commands with the privileges of the username field. Keep them owned by `root`, and do not permit group-write or world-write access.

---

## Adding Scripts to Cron Directories

Scripts placed in `/etc/cron.hourly/`, `/etc/cron.daily/`, `/etc/cron.weekly/`, or `/etc/cron.monthly/` are executed by `run-parts` through the installed RHEL periodic-job framework.

Use a simple filename consisting of letters, numbers, underscores, or hyphens. Avoid periods and filename extensions.

Use:

```text
/etc/cron.daily/example-maintenance
```

Do not use:

```text
/etc/cron.daily/example-maintenance.sh
/etc/cron.daily/example.maintenance
```

### Create a Daily Cron Script

Create the script with an interpreter line and use absolute paths for commands and files.

```bash
#!/bin/bash
#
# /etc/cron.daily/example-maintenance
#

/usr/bin/logger -t example-maintenance "Daily maintenance script started"

# Add maintenance commands here

/usr/bin/logger -t example-maintenance "Daily maintenance script completed"
```

Install the script with root ownership and executable permissions:

```bash
# Install a local script into cron.daily
sudo install -o root -g root -m 0755 \
  ./example-maintenance \
  /etc/cron.daily/example-maintenance
```

Or, if the file already exists:

```bash
sudo chown root:root /etc/cron.daily/example-maintenance
sudo chmod 0755 /etc/cron.daily/example-maintenance
```

### Required Ownership and Permissions

| Setting | Recommended Value | Purpose |
|---|---|---|
| Owner | `root` | Prevents unprivileged users from modifying a root-executed script. |
| Group | `root` | Prevents group members from modifying the script. |
| Mode | `0755` | Allows root to modify the script and allows execution by the periodic-job framework. |
| Filename | Letters, numbers, underscores, and hyphens only | Ensures compatibility with the RHEL `run-parts` filename filter. |
| Interpreter | Shebang, such as `#!/bin/bash` | Identifies the interpreter used to run the script. |

{: .warning }
> Scripts in `/etc/cron.hourly/`, `/etc/cron.daily/`, `/etc/cron.weekly/`, and `/etc/cron.monthly/` normally run with root privileges through the system periodic-job framework. Do not make these scripts writable by non-root users, groups, or service accounts.

### SELinux Context

Verify the expected SELinux context before and after installing the script:

```bash
# Display the policy-defined context expected for this path
matchpathcon /etc/cron.daily/example-maintenance

# Display the file's current context
ls -lZ /etc/cron.daily/example-maintenance

# Restore the policy-defined context
sudo restorecon -v /etc/cron.daily/example-maintenance
```

On a standard targeted-policy RHEL system, files under `/etc/cron.daily/` commonly use the `bin_t` file type. Do not hard-code the type with `chcon`; use `restorecon` so the system applies the context defined by the installed SELinux policy.

```bash
# Verify the context after restoration
ls -lZ /etc/cron.daily/example-maintenance
```

{: .note }
> Use `restorecon`, not `chcon`, for normal context correction. `restorecon` applies the policy-defined label and remains correct after a full filesystem relabel. A `chcon` change can be overwritten by a later relabel.

### Validate Before Waiting for the Scheduled Run

```bash
# Confirm run-parts accepts the script name and would run it
run-parts --test /etc/cron.daily

# Run the script manually for functional testing
sudo /etc/cron.daily/example-maintenance

# Review the script's owner, permissions, and SELinux context
ls -lZ /etc/cron.daily/example-maintenance

# Review cron daemon messages from the system journal
sudo journalctl -u crond --since today

# Review script-specific messages from the system journal
sudo journalctl -t example-maintenance --since today
```

> `run-parts --test` validates whether `run-parts` recognizes the script name. It does not execute the script.

---

## Anacron and Periodic Jobs

### Purpose

`anacron` runs periodic jobs that do not require an exact time of day. It can run a job that was missed while the host was unavailable when anacron next runs, subject to the local anacron configuration, including any configured execution window.

This makes anacron appropriate for routine maintenance activities, such as cleanup, log processing, reports, or integrity checks, where completing the work is more important than executing at an exact time.

### Cron Versus Anacron

| Requirement | Recommended Method |
|---|---|
| Run at an exact time, such as 02:15 every day | User crontab, `/etc/cron.d/`, or `/etc/crontab` |
| Run every hour while the system is operating | `/etc/cron.hourly/` or a cron schedule |
| Run daily, weekly, or monthly with anacron-style catch-up behavior | `/etc/cron.daily/`, `/etc/cron.weekly/`, or `/etc/cron.monthly/`, after confirming the local anacron configuration |
| Run on a custom interval with catch-up behavior, such as every three days | `/etc/anacrontab` |
| Run as a non-root user | User crontab or `/etc/cron.d/` with an explicit username |
| Require a dedicated configuration-managed system schedule | `/etc/cron.d/` |

### Preferred Use of the Periodic Directories

For standard host-maintenance scripts, prefer the periodic directories instead of adding equivalent entries directly to `/etc/anacrontab`.

| Job Frequency | Preferred Location | Execution Characteristics |
|---|---|---|
| Hourly | `/etc/cron.hourly/` | Runs through the system hourly-job framework while the host is running. |
| Daily | `/etc/cron.daily/` | Typically run by anacron; can run after the host was unavailable at the normal schedule. |
| Weekly | `/etc/cron.weekly/` | Typically run by anacron; can run after the host was unavailable at the normal schedule. |
| Monthly | `/etc/cron.monthly/` | Typically run by anacron; can run after the host was unavailable at the normal schedule. |

{: .note }
> The periodic directories are preferred for simple, standard maintenance jobs because they keep the script separate from scheduling policy. The system's anacron configuration determines the delay, permitted execution window, and scheduling behavior for daily, weekly, and monthly jobs.

{: .warning }
> Do not use `/etc/cron.daily/`, `/etc/cron.weekly/`, or `/etc/cron.monthly/` for work that must occur at an exact clock time. Anacron can delay execution and can apply randomized start delays. Use a dedicated file in `/etc/cron.d/` when exact scheduling is required.

### Review the Local Anacron Configuration

Review the host configuration before relying on a periodic directory's execution time:

```bash
# Verify that the anacron package is installed
rpm -q cronie-anacron

# Review the anacron schedule and delay settings
sudo cat /etc/anacrontab

# Review the hourly trigger that starts anacron on typical RHEL systems
sudo cat /etc/cron.hourly/0anacron

# Review the hourly cron framework
sudo cat /etc/cron.d/0hourly
```

A typical `/etc/anacrontab` contains entries similar to:

```text
# period-in-days delay-in-minutes job-identifier command
1         5              cron.daily      nice run-parts /etc/cron.daily
7         25             cron.weekly     nice run-parts /etc/cron.weekly
@monthly  45             cron.monthly    nice run-parts /etc/cron.monthly
```

The fields are:

| Field | Meaning |
|---|---|
| Period | Number of days between runs, or `@monthly`. |
| Delay | Minimum number of minutes to wait before running the job. |
| Job identifier | Unique name used to track successful execution. |
| Command | Command anacron runs. |

Anacron can also use settings such as:

| Setting | Purpose |
|---|---|
| `RANDOM_DELAY` | Adds a randomized delay to help avoid simultaneous execution across many systems. |
| `START_HOURS_RANGE` | Restricts execution to a defined local-time window. |
| `SHELL` | Shell used for anacron commands. |
| `PATH` | Search path used by anacron jobs. |
| `MAILTO` | Recipient for anacron job output, if mail delivery is configured. |

### Adding a Custom Anacron Job

Add a direct `/etc/anacrontab` entry only when the standard periodic directories do not meet the requirement.

Example: run a script every three days, with a minimum 30-minute delay after anacron determines that it is due:

```text
3 30 example-maintenance /usr/local/sbin/example-maintenance
```

Use a unique job identifier. Anacron records job completion by identifier; changing the identifier can cause the job to be treated as new.

After changing `/etc/anacrontab`, verify the file contents and test the script directly:

```bash
# Validate anacrontab syntax without running jobs
sudo anacron -T -t /etc/anacrontab

# Review the updated anacron configuration
sudo cat /etc/anacrontab

# Test the underlying script directly
sudo /usr/local/sbin/example-maintenance

# Review recent cron and anacron activity
sudo journalctl -u crond --since today
```

### Selection Guidance

Use this decision rule:

1. **Exact schedule required:** Use `/etc/cron.d/`.
2. **Simple host maintenance at an hourly, daily, weekly, or monthly cadence:** Use the applicable `/etc/cron.*` directory.
3. **Catch-up execution with a nonstandard interval:** Add a controlled entry to `/etc/anacrontab`.
4. **User-owned work:** Use the user's crontab with `crontab -e`.

## Cron Access Control

| File | Purpose |
|---|---|
| `/etc/cron.allow` | If present, only users listed in this file can use `crontab`. |
| `/etc/cron.deny` | If `/etc/cron.allow` is absent, users listed in this file cannot use `crontab`. |

{: .note }
> Cron access control affects a user's ability to create, edit, list, or remove a crontab. It does not stop jobs that are already installed in an existing user crontab from executing.
>
> - If `/etc/cron.allow` exists, only users listed in that file can use `crontab`; `/etc/cron.deny` is ignored.
> - If `/etc/cron.allow` does not exist but `/etc/cron.deny` exists, users not listed in `/etc/cron.deny` can use `crontab`.
> - If neither file exists, only `root` can use `crontab`.
> - `root` can use `crontab` regardless of the access-control files.

---

## Cron Operational Checks

- Allow at least a two- to three-minute margin between saving a configuration and the intended execution time.
- Use `crontab -e` for user jobs; do not edit files in `/var/spool/cron/` directly.
- Prefer a dedicated root-owned file in `/etc/cron.d/` for locally managed system-wide cron jobs.
- Remember that `/etc/cron.d/` and `/etc/crontab` entries require a username field; user crontabs do not.
- Define absolute paths and an explicit `PATH` for production cron jobs.
- Confirm whether the workload must run at an exact time or whether anacron-style catch-up behavior is appropriate.
- Scripts in `/etc/cron.hourly/`, `/etc/cron.daily/`, `/etc/cron.weekly/`, and `/etc/cron.monthly/` must be executable and should use filenames compatible with `run-parts`.
- Use `root:root` ownership and mode `0755` for periodic scripts that run with root privileges.
- Use `matchpathcon` and `restorecon` to verify and apply the expected SELinux context.
- Do not assume `/var/log/messages` exists or receives cron messages. Use `journalctl` first; consult `/var/log/cron` or other rsyslog-managed logs only when local logging configuration supports them.
- No single command displays every scheduled cron job. Review user crontabs, `/etc/crontab`, `/etc/cron.d/`, periodic directories, and `/etc/anacrontab`.

```bash
# Review the cron daemon state
systemctl status crond

# List the current user's cron jobs
crontab -l

# List root's cron jobs
sudo crontab -l

# Review system cron files
sudo cat /etc/crontab
sudo ls -la /etc/cron.d/

# Review periodic-script directories
sudo ls -la /etc/cron.hourly/
sudo ls -la /etc/cron.daily/
sudo ls -la /etc/cron.weekly/
sudo ls -la /etc/cron.monthly/

# Review anacron configuration
sudo cat /etc/anacrontab

# Preview scripts accepted by run-parts
run-parts --test /etc/cron.daily

# Review recent cron daemon activity
sudo journalctl -u crond --since today
```

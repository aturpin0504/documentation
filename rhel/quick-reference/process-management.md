---
layout: default
title: Process Management
parent: Quick Reference
grand_parent: RHEL
nav_order: 6
---

# Process Management and Performance Monitoring

Process inspection, systemd services, resource monitoring, signals, and priority management for RHEL.

> **Scope:** RHEL 8–10 systems using Bash.  
> **Administrative workflow:** Authorized administrators begin administrative work with `sudo -i`. Unless noted otherwise, state-changing commands run from the resulting root shell.  
> **Content source:** Managed systems use approved repositories synchronized through Satellite or another approved internal source. Do not assume direct internet access.

## Process Types and Shell Jobs

- **Shell jobs:** Interactive commands started from the current terminal.
- **Daemons:** Background services managed by systemd, such as `httpd`, `sshd`, and `chronyd`.
- **Kernel threads:** Kernel-managed tasks, commonly bracketed, such as `[kthreadd]`; do not terminate them directly.
- **Zombie processes:** Exited processes whose parent has not collected their exit status.

| Task | Command |
|---|---|
| List current-shell jobs | `jobs` |
| Run in the background | `command &` |
| Resume most recent stopped job in background | `bg` |
| Foreground most recent job | `fg` |
| Foreground or background a specific job | `fg %<job-number>` / `bg %<job-number>` |
| Continue after logout | `nohup command > command.log 2>&1 &` |

```bash
# Start a background job, list jobs, and bring job 1 to the foreground
long-running-command > command.log 2>&1 &
jobs -l
fg %1
```

> **Note:** Shell jobs belong to the current shell. Use `tmux` for long-running administrative work that must remain accessible after an SSH disconnect.

## Viewing Processes

| Task | Command |
|---|---|
| List current user/terminal processes | `ps` |
| List all processes (BSD / POSIX / tree) | `ps aux`; `ps -ef`; `ps -ef --forest` |
| List custom fields sorted by CPU | `ps -eo pid,ppid,user,stat,%cpu,%mem,etime,comm --sort=-%cpu` |
| Find processes by name / exact name / full cmdline | `pgrep -l <pattern>`; `pgrep -lx <name>`; `pgrep -af "<pattern>"` |

Examples:

```bash
pgrep dd
pgrep -l httpd
pgrep -lx dd
pgrep -af "app.py"
```

> Prefer `pgrep` to <code>ps aux &#124; grep &lt;process-name&gt;</code>; `grep` can match itself.

| Command | Style | Useful information |
|---|---|---|
| `ps aux` | BSD | State, `%CPU`, `%MEM`, virtual size (`VSZ`), resident memory (`RSS`), full command line. |
| `ps -ef` | POSIX | Parent PID (`PPID`), start time, full command line. |
| `ps -eo <fields>` | Custom | Only requested investigation fields. |

### `pgrep` and `pkill`

| Option | Purpose |
|---|---|
| `-l` | PID and process name (`comm`) |
| `-x` | Exact process-name match |
| `-f` | Match full command line rather than `comm` |
| `-a` | Print full command line; commonly `-af` |
| `-u <user>` | Match process owner |
| `-P <ppid>` | Match child processes of a parent PID |

> **Note:** `pgrep` and `pkill` perform substring process-name matching by default. For example, `pgrep dd` can match `sshd` and `httpd`. Preview with `pgrep -l`, `pgrep -lx`, or `pgrep -af` before `pkill`.

## Process States

View process state with `ps -eo pid,ppid,user,state,stat,comm`, `ps aux` (`STAT`), or `top`.

| State | Code | Meaning |
|---|---|---|
| Running/runnable | `R` | Running or waiting for CPU. |
| Interruptible sleep | `S` | Waiting for an event. |
| Uninterruptible sleep | `D` | Usually waiting for I/O. |
| Stopped | `T` | Stopped, often by `Ctrl-z` or a signal. |
| Zombie | `Z` | Exited but not reaped by parent. |
| Idle kernel thread | `I` | Idle kernel thread. |

View `STAT` modifiers in `ps aux`, an explicit `state` or `stat` field, or `top`.

| `STAT` modifier | Meaning |
|---|---|
| `<` / `N` | High / low priority |
| `s` | Session leader |
| `l` | Multithreaded process |
| `+` | Foreground process group |

## systemd Services

Use `systemctl`, rather than `kill`, `pkill`, or `killall`, for systemd-managed daemons whenever possible.

| Task | Command |
|---|---|
| Status, start, stop, restart, or reload | `systemctl status <service>`; `systemctl start <service>`; `systemctl stop <service>`; `systemctl restart <service>`; `systemctl reload <service>` |
| Enable or disable at boot | `systemctl enable <service>`; `systemctl disable <service>` |
| View or follow current-boot logs | `journalctl -u <service> -b`; `journalctl -u <service> -f` |

```bash
# Inspect service status and current-boot logs
systemctl status httpd
journalctl -u httpd -b --no-pager -n 100
```

> **Caution:** `systemctl restart <service>` can interrupt dependent workloads. Prefer `reload` when supported and when a configuration-only change does not require restart.

## Signals and Process Termination

| Signal | Number | Purpose |
|---|---:|---|
| `SIGHUP` | 1 | Traditionally requests configuration reload or terminal-hangup handling; application behavior varies. |
| `SIGINT` | 2 | Interrupt; commonly `Ctrl-c`. |
| `SIGKILL` | 9 | Force-stop; cannot be handled or ignored. |
| `SIGTERM` | 15 | Graceful-stop request; default for `kill` and `pkill`. |

```bash
# Signals to one PID
kill 1234
kill -15 1234
kill -1 1234
kill -l

# Exact-name process actions
pgrep -lx dd
pkill -x dd
pkill -9 -x dd

# User-owned processes
pgrep -a -u <username>
pkill -u <username>
```

{: .warning }
> `kill -9` sends `SIGKILL`. It can cause data loss and prevents file closing, data flushing, temporary-file removal, and other cleanup. Try service-specific stop commands, `kill`, or `kill -15` first.

{: .warning }
> `pkill -u <username>` can terminate all processes owned by that user, including SSH sessions, shells, and services. Always preview with `pgrep -a -u <username>`.

### `killall`

```bash
# Preview matching processes, then terminate by exact name
pgrep -lx dd
killall dd
killall -i dd
killall -e <process-name>
```

> **Caution:** Prefer `pkill -x <process-name>` after previewing with `pgrep -lx <process-name>`. `killall` can be less predictable with long or similarly named process names.

## `top`

Run `top` to view real-time process activity, CPU, memory, load average, and uptime.

| Key | Action |
|---|---|
| `k` / `r` | Send a signal / renice a process |
| `M` / `P` | Sort by memory / CPU |
| `1` / `H` | Toggle logical CPUs / individual threads |
| `m` | Cycle memory-summary display |
| `f` | Select or remove fields |
| `h` / `q` | Help / quit |

## Memory Monitoring

```bash
# Memory and swap
free -h
free -h -s 1
cat /proc/meminfo
grep -E 'MemTotal|MemAvailable|SwapTotal|SwapFree' /proc/meminfo

# Memory, paging, I/O, and CPU
vmstat 1
vmstat 1 10
vmstat -y 1

# Largest resident and virtual memory consumers
ps -eo pid,user,comm,%mem,rss --sort=-rss | head -n 11
ps -eo pid,user,comm,vsz,rss --sort=-vsz | head -n 11
```

> **Note:** The first `vmstat` line shows averages since boot; later lines show interval measurements. Use `vmstat -y 1` to omit the since-boot report.

| Field | Meaning |
|---|---|
| `MemTotal` / `MemAvailable` | Installed physical memory / estimated memory available for workloads without significant swapping. |
| `SwapTotal` / `SwapFree` | Configured / unused swap. |
| `%MEM` | Percentage of physical memory used by a process. |
| `RSS` or `RES` | Resident Set Size: physical RAM used by a process; shared pages can appear in multiple processes' RSS. |
| `VSZ` or `VIRT` | Virtual address space; not equivalent to physical memory use. |

> **Interpretation:** `RSS` is physical memory resident in RAM; `VSZ` includes allocated-but-unused memory, mapped files, shared libraries, and swapped memory. Large `VSZ` does not necessarily mean equivalent RAM consumption.
>
> Low free memory alone is not necessarily a problem because Linux uses idle RAM for cache. Assess `MemAvailable`, swap activity, sustained paging, I/O wait, and application behavior.

In `top`, use `M` for memory sorting, `m` for memory-summary modes, `f` for fields, and `q` to quit.

## Load Average and CPU Monitoring

```bash
# Load, users, processes, and CPU topology
uptime
w -u
nproc
lscpu

# Largest CPU consumers and interactive/system statistics
ps -eo pid,user,comm,%cpu,time --sort=-%cpu | head -n 11
top
vmstat 1
```

> **Note:** Use `w -u` after `sudo -i` or `su`; `-u` ignores the current username while preserving useful terminal-process and CPU-time output.

Load average is the average number of runnable (`R`) or uninterruptible (`D`) processes over 1, 5, and 15 minutes. Sustained load well above the processing units available to the workload can indicate CPU contention, I/O wait, or another bottleneck. For example, a four-CPU system with sustained load `8.0` warrants investigation.

### Optional `sysstat` Tools

If `sysstat` is available through enabled approved repositories, install it from the root shell:

```bash
# Install sysstat and sample per-CPU and disk I/O statistics
dnf install -y sysstat

mpstat 1
mpstat -P ALL 1
iostat -xz 1
```

> If unavailable, confirm the package is present in enabled Satellite repositories; where Content Views are used, confirm the applicable Content View includes it before changing host repository configuration.

| Field | Meaning |
|---|---|
| `%CPU` | Process CPU use. In `ps`, CPU time divided by elapsed runtime; not instantaneous. |
| `TIME` or `TIME+` | Cumulative process CPU time. |
| `us` / `sy` / `id` | User-space / kernel / idle CPU time. |
| `wa` | CPU time waiting for I/O. |
| `st` | Hypervisor-stolen CPU time on virtual machines. |

In `top`, use `P` to sort by CPU, `1` for logical CPUs, `H` for threads, `f` for fields, and `q` to quit.

## Process Priority

| Nice value | Meaning |
|---:|---|
| `-20` | Highest scheduling priority |
| `0` | Default |
| `+19` | Lowest scheduling priority |

Negative values generally require root privileges or the appropriate capability. Higher nice values mean **lower** scheduling priority.

```bash
# Start with adjusted niceness, inspect, or renice a running PID
nice -n 10 command
nice -n -10 command
ps -o pid,ni,pri,comm -p 1234
renice -n 5 -p 1234
```

{: .warning }
> Confirm the PID and workload effect before `renice`. Increasing nice lowers CPU priority; decreasing nice raises priority and can adversely affect other workloads.

## Troubleshooting Sequence

```bash
# 1. Identify the process and parent
ps -eo pid,ppid,user,stat,%cpu,%mem,etime,comm --sort=-%cpu | head -n 20

# 2. Inspect command line and open files
ps -fp <pid>
lsof -p <pid>

# 3. For systemd services, review status and logs
systemctl status <service>
journalctl -u <service> -b --no-pager -n 100

# 4. Attempt graceful termination
systemctl stop <service>
kill -15 <pid>

# 5. Reassess before SIGKILL
ps -fp <pid>
```

> **Note:** `lsof` might not be installed on minimal systems. Obtain it only from approved repositories.

## Important Tips

- Prefer `systemctl stop`, `restart`, or `reload` for systemd services.
- Preview `pgrep` matches before `pkill`, `killall`, `renice`, or command substitution; use `pgrep -x` and `pkill -x` for exact names.
- Use `w -u` after privilege changes and `vmstat -y` for current interval data only.
- Interpret high load with CPU use, I/O wait, memory availability, swap activity, and application behavior.
- Use `free -h` and `MemAvailable`, not `MemFree` alone, to evaluate memory availability.
- Use `top` for interactive analysis and `ps -eo` for repeatable snapshots.
- Install optional tools, including `sysstat` and `lsof`, only from approved repositories.

## References

| Topic | Reference |
|---|---|
| RHEL 8 documentation | [Red Hat Enterprise Linux 8 documentation](https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/8/) |
| RHEL 9 documentation | [Red Hat Enterprise Linux 9 documentation](https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/9/) |
| Monitoring system status and performance | [Red Hat Enterprise Linux 10: Monitoring and managing system status and performance](https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/10/html/monitoring_and_managing_system_status_and_performance/) |
| Process listing and search | `man ps`; `man pgrep`; `man pkill` |
| Signals and termination | `man kill`; `man killall` |
| Interactive & memory monitoring | `man top`; `man free`; `man vmstat` |
| Load and CPU info | `man uptime`; `man w`; `man nproc`; `man lscpu` |
| Scheduling priority | `man nice`; `man renice` |
| Systemd and journal logs | `man systemctl`; `man journalctl` |
| `sysstat` & open files | `man mpstat`; `man iostat`; `man lsof` |

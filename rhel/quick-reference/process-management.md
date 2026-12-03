---
layout: default
title: Process Management
parent: Quick Reference
grand_parent: RHEL
nav_order: 6
---

# Process Management and Performance Monitoring

Process inspection, service management, resource monitoring, process signals, and priority management for RHEL.

> **Scope:** RHEL 8–10 systems using Bash.
>
> **Administrative workflow:** Authorized administrators begin administrative work with `sudo -i`. Unless otherwise noted, commands that modify system state are intended to run from the resulting root shell.
>
> **Content source:** Managed systems use approved repositories and content views provided through Satellite. Do not assume direct internet access from managed hosts.

## Process Types

- **Shell jobs:** Interactive commands started from a terminal session.
- **Daemons:** Background services managed by systemd, such as `httpd`, `sshd`, and `chronyd`.
- **Kernel threads:** Kernel-managed tasks, commonly shown with bracketed names such as `[kthreadd]`. Do not attempt to terminate them directly.
- **Zombie processes:** Processes that have exited but whose parent has not collected their exit status.

## Shell Jobs

| Task | Command |
|---|---|
| List jobs started from the current shell | `jobs` |
| Run a command in the background | `command &` |
| Resume the most recent stopped job in the background | `bg` |
| Bring the most recent background or stopped job to the foreground | `fg` |
| Bring a specific job to the foreground | `fg %<job-number>` |
| Resume a specific stopped job in the background | `bg %<job-number>` |
| Start a command that continues after logout | `nohup command > command.log 2>&1 &` |

Example:

```bash
# Start a long-running command in the background
long-running-command > command.log 2>&1 &

# List jobs in the current shell
jobs -l

# Return job 1 to the foreground
fg %1
```

> **Note:** Shell jobs belong to the current shell session. Use `tmux` for long-running administrative tasks that must remain available after an SSH disconnect.

## Viewing Processes

```bash
# Show processes for the current user and terminal
ps

# Show all processes with CPU and memory usage
ps aux

# Show all processes with parent process IDs
ps -ef

# Show process hierarchy in tree format
ps -ef --forest

# Show selected process fields, sorted by CPU use
ps -eo pid,ppid,user,stat,%cpu,%mem,etime,comm --sort=-%cpu

# Find process IDs by name
pgrep dd

# Show PID and process name for all processes
ps -eo pid,comm

# Preview pgrep matches
pgrep -l httpd
pgrep -lx dd
pgrep -af "app.py"
```

> Prefer `pgrep` over <code>ps aux &#124; grep &lt;process-name&gt;</code> when possible. The `grep` command can appear in its own search results.

### `ps aux` vs. `ps -ef`

| Command | Style | Useful Information |
|---|---|---|
| `ps aux` | BSD | Process state, `%CPU`, `%MEM`, virtual memory size (`VSZ`), resident memory (`RSS`), and full command line. |
| `ps -ef` | POSIX | Parent process ID (`PPID`), process start time, and full command line. |
| `ps -eo <fields>` | Custom | Select only the fields needed for the investigation. |

### `pgrep` and `pkill` Matching Options

| Option | Purpose |
|---|---|
| `-l` | List PID and process name (`comm`) |
| `-x` | Match the exact process name only |
| `-f` | Match against the full command line instead of `comm` |
| `-a` | Print the full command line; commonly combined as `-af` |
| `-u <user>` | Match processes owned by a specified user |
| `-P <ppid>` | Match child processes of a specified parent process |

{: .note }
> `pgrep` and `pkill` perform substring matching on the process name by default. For example, `pgrep dd` can also match processes such as `sshd` and `httpd`.
>
> Preview matches with `pgrep -l`, `pgrep -lx`, or `pgrep -af` before running `pkill`.

## Process States

Use an explicit `state` or `stat` field to inspect process state:

```bash
ps -eo pid,ppid,user,state,stat,comm
```

| State | Code | Meaning |
|---|---|---|
| Running or runnable | `R` | Running or waiting for CPU time. |
| Interruptible sleep | `S` | Waiting for an event. |
| Uninterruptible sleep | `D` | Usually waiting for I/O. |
| Stopped | `T` | Stopped, often with `Ctrl-z` or a signal. |
| Zombie | `Z` | Process has exited but has not yet been reaped by its parent. |
| Idle kernel thread | `I` | Idle kernel thread. |

View process states in:

- The `STAT` column of `ps aux`
- An explicit `state` or `stat` column, such as `ps -eo pid,state,stat,comm`
- The process list in `top`

The `STAT` field can include modifiers:

| Modifier | Meaning |
|---|---|
| `<` | High-priority process |
| `N` | Low-priority process |
| `s` | Session leader |
| `l` | Multi-threaded process |
| `+` | Process is in the foreground process group |

## Managing systemd Services

For daemons managed by systemd, use `systemctl` instead of `kill`, `pkill`, or `killall` whenever possible.

| Task | Command |
|---|---|
| Show service status | `systemctl status <service>` |
| Start a service | `systemctl start <service>` |
| Stop a service gracefully | `systemctl stop <service>` |
| Restart a service | `systemctl restart <service>` |
| Reload service configuration, if supported | `systemctl reload <service>` |
| Enable a service at boot | `systemctl enable <service>` |
| Disable a service at boot | `systemctl disable <service>` |
| View current service logs | `journalctl -u <service> -b` |
| Follow service logs | `journalctl -u <service> -f` |

Example:

```bash
systemctl status httpd
journalctl -u httpd -b --no-pager -n 100
```

> **Caution:** `systemctl restart <service>` can interrupt dependent workloads. Prefer `reload` when the service supports it and a configuration-only change does not require a full restart.

## Process Signals and Terminating Processes

| Signal | Number | Purpose |
|---|---:|---|
| `SIGHUP` | 1 | Traditionally requests a configuration reload or terminal-hangup handling. Actual behavior is application-specific. |
| `SIGINT` | 2 | Interrupt signal, commonly generated with `Ctrl-c`. |
| `SIGKILL` | 9 | Force-stops a process; cannot be ignored or handled by the process. |
| `SIGTERM` | 15 | Requests a graceful stop; default signal sent by `kill` and `pkill`. |

```bash
# Send SIGTERM to one process
kill 1234
kill -15 1234

# Send SIGHUP to one process
kill -1 1234

# List all supported signals
kill -l

# Preview processes with an exact name
pgrep -lx dd

# Send SIGTERM to processes with an exact name
pkill -x dd

# Send SIGKILL to processes with an exact name
pkill -9 -x dd

# Preview processes owned by a user
pgrep -a -u <username>

# Send SIGTERM to all processes owned by a user
pkill -u <username>
```

{: .warning }
> `kill -9` sends `SIGKILL`, which can cause data loss and does not allow the process to close files, flush data, remove temporary files, or perform cleanup actions.
>
> Always try a service-specific stop command, `kill`, or `kill -15` before using `SIGKILL`.

{: .warning }
> `pkill -u <username>` can terminate all processes owned by the specified user, including active SSH sessions, shells, and service processes. Preview matches with `pgrep -a -u <username>` before running it.

### `killall` Considerations

```bash
# Preview exact process-name matches before using killall
pgrep -lx dd

# Send SIGTERM to processes named dd
killall dd

# Prompt before sending signals
killall -i dd

# Require exact matching for long process names
killall -e <process-name>
```

> **Caution:** Prefer `pkill -x <process-name>` after previewing with `pgrep -lx <process-name>`. `killall` can be less predictable for long process names or similarly named processes.

## `top`: Interactive Process Monitor

```bash
top
```

`top` provides a real-time view of processes, CPU activity, memory use, load average, and system uptime.

### Common `top` Keys

| Key | Action |
|---|---|
| `k` | Send a signal to a process |
| `r` | Renice a process |
| `M` | Sort by memory usage |
| `P` | Sort by CPU usage |
| `1` | Toggle individual logical CPU statistics |
| `H` | Toggle individual threads |
| `m` | Cycle memory-summary display modes |
| `f` | Select or remove displayed fields |
| `h` | Show help |
| `q` | Quit |

## Memory Monitoring

Use memory commands to determine installed RAM, currently available memory, swap use, and the processes consuming the most resident memory.

```bash
# Show total, used, available, and swap memory in human-readable units
free -h

# Refresh memory statistics every second
free -h -s 1

# Display detailed kernel memory statistics
cat /proc/meminfo

# Display selected memory and swap values
grep -E 'MemTotal|MemAvailable|SwapTotal|SwapFree' /proc/meminfo

# Display memory, paging, I/O, and CPU statistics every second
vmstat 1

# Display current interval statistics only
vmstat 1 10

# Omit the first since-boot vmstat report
vmstat -y 1

# Show processes using the most resident memory
ps -eo pid,user,comm,%mem,rss --sort=-rss | head -n 11

# Show processes using the most virtual memory
ps -eo pid,user,comm,vsz,rss --sort=-vsz | head -n 11
```

> **Note:** The first `vmstat` report shows averages since the last reboot. Additional reports show measurements for each sampling interval. Use `vmstat -y 1` when only current interval data is needed.

### Memory Fields

| Field | Meaning |
|---|---|
| `MemTotal` | Total installed physical memory. |
| `MemAvailable` | Estimated memory available for new workloads without significant swapping. |
| `SwapTotal` | Total configured swap space. |
| `SwapFree` | Unused swap space. |
| `%MEM` | Percentage of physical memory used by a process. |
| `RSS` or `RES` | Resident Set Size: physical memory currently used by a process. Shared pages can appear in multiple processes' RSS values. |
| `VSZ` or `VIRT` | Total virtual address space assigned to a process; not the same as physical memory consumption. |

{: .note }
> **Resident versus virtual memory:** `RSS` is the portion of a process's memory currently resident in physical RAM. `VSZ` is the process's total virtual address space, which can include allocated-but-unused memory, mapped files, shared libraries, and swapped memory.
>
> A large `VSZ` value does not necessarily mean the process consumes that amount of physical RAM.

{: .note }
> **Interpretation:** Low `free` memory alone is not necessarily a problem. Linux uses otherwise idle RAM for filesystem cache. Focus on `available` memory, swap activity, sustained paging, I/O wait, and application behavior when evaluating memory pressure.

### Memory Usage in `top`

| Key | Action |
|---|---|
| `M` | Sort processes by memory usage. |
| `m` | Cycle memory-summary display modes. |
| `f` | Select or remove displayed fields. |
| `q` | Quit. |

## Load Average

```bash
# Show logged-in users, uptime, and load average
uptime

# Show logged-in users, uptime, load average, and active processes
w -u

# Show the number of processing units available to the current environment
nproc

# Show detailed CPU architecture and topology information
lscpu
```

> **Note:** Because administrators work through `sudo -i`, use `w -u`. The `-u` option ignores the current username while `w` identifies terminal processes and CPU times, which provides more useful output after switching users.

Load average represents the average number of processes in runnable (`R`) or uninterruptible (`D`) state over the previous 1, 5, and 15 minutes.

As a general rule, sustained load significantly higher than the number of processing units available to the workload can indicate CPU contention, I/O waits, or another system bottleneck.

For example, a system with four available CPUs and a sustained load average of `8.0` warrants investigation.

## CPU Monitoring

Use CPU commands to identify available processors, overall CPU activity, and processes consuming the most CPU time.

```bash
# Show detailed CPU architecture and topology information
lscpu

# Show the number of processing units available to the current environment
nproc

# Show processes using the most CPU
ps -eo pid,user,comm,%cpu,time --sort=-%cpu | head -n 11

# Display process and overall CPU activity interactively
top

# Display process, memory, paging, I/O, and CPU activity every second
vmstat 1

# Display load average for the previous 1, 5, and 15 minutes
uptime
```

### Optional `sysstat` Tools

If the `sysstat` package is available through the host's assigned Satellite content view, install it from the root shell:

```bash
dnf install -y sysstat
```

Use `mpstat` for CPU utilization and `iostat` for disk I/O utilization:

```bash
# Display CPU utilization summary every second
mpstat 1

# Display utilization for each logical CPU every second
mpstat -P ALL 1

# Display extended disk I/O statistics every second
iostat -xz 1
```

> **Note:** If `sysstat` is unavailable, confirm that the package is included in an enabled Satellite repository and content view before modifying host repository configuration.

### CPU Fields

| Field | Meaning |
|---|---|
| `%CPU` | CPU utilization attributed to a process. In `ps`, this is based on CPU time divided by elapsed process runtime and is not an instantaneous measurement. |
| `TIME` or `TIME+` | Cumulative CPU time consumed by the process. |
| `us` | CPU time spent running user-space processes. |
| `sy` | CPU time spent running kernel code. |
| `id` | Idle CPU time. |
| `wa` | CPU time spent waiting for I/O operations. |
| `st` | CPU time taken by the hypervisor on a virtual machine. |

### CPU Usage in `top`

| Key | Action |
|---|---|
| `P` | Sort processes by CPU usage. |
| `1` | Toggle individual logical CPU statistics. |
| `H` | Toggle individual threads. |
| `f` | Select or remove displayed fields. |
| `q` | Quit. |

## Process Priority

### Nice Values

| Value | Meaning |
|---:|---|
| `-20` | Highest scheduling priority |
| `0` | Default priority |
| `+19` | Lowest scheduling priority |

Negative nice values generally require root privileges or the appropriate capability. Higher nice values mean **lower** scheduling priority.

```bash
# Start a command with lower CPU scheduling priority
nice -n 10 command

# Start a command with higher CPU scheduling priority
nice -n -10 command

# Display the current nice value for a process
ps -o pid,ni,pri,comm -p 1234

# Change the priority of a running process
renice -n 5 -p 1234
```

{: .warning }
> Use `renice` only after confirming the target PID and workload impact. Increasing a process's nice value lowers its CPU scheduling priority; decreasing the nice value raises its priority and can negatively affect other workloads.

## Troubleshooting Sequence

Use this sequence for a suspected runaway, stalled, or resource-intensive process:

```bash
# 1. Identify the process and parent process
ps -eo pid,ppid,user,stat,%cpu,%mem,etime,comm --sort=-%cpu | head -n 20

# 2. Inspect the process command line and open files
ps -fp <pid>
lsof -p <pid>

# 3. Review service status and recent logs, if systemd-managed
systemctl status <service>
journalctl -u <service> -b --no-pager -n 100

# 4. Attempt graceful service or process termination
systemctl stop <service>
kill -15 <pid>

# 5. Reassess before escalating to SIGKILL
ps -fp <pid>
```

> **Note:** `lsof` might not be installed on minimal systems. If needed, obtain it through the approved Satellite content view.

## Important Tips

- Prefer `systemctl stop`, `restart`, or `reload` for systemd-managed services.
- Preview `pgrep` matches before using `pkill`, `killall`, `renice`, or command substitution.
- Use `pgrep -x` and `pkill -x` for exact process-name matching.
- Use `w -u` after `sudo -i` or `su`.
- Use `vmstat -y` to omit the initial since-boot statistics report.
- Interpret high load average together with CPU utilization, I/O wait, memory availability, swap activity, and application behavior.
- Use `free -h` and `MemAvailable`, not `MemFree` alone, to assess available memory.
- Use `top` for interactive analysis and `ps -eo` for repeatable command-line snapshots.
- Install optional tools such as `sysstat` and `lsof` only from approved Satellite repositories.

## References

- [Red Hat Enterprise Linux 8 documentation](https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/8/)
- [Red Hat Enterprise Linux 9 documentation](https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/9/)
- [Red Hat Enterprise Linux 10: Monitoring and managing system status and performance](https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/10/html/monitoring_and_managing_system_status_and_performance/)
- `man ps`
- `man pgrep`
- `man pkill`
- `man kill`
- `man killall`
- `man top`
- `man free`
- `man vmstat`
- `man uptime`
- `man w`
- `man nproc`
- `man lscpu`
- `man nice`
- `man renice`
- `man systemctl`
- `man journalctl`
- `man mpstat`
- `man iostat`
- `man lsof`

---
layout: default
title: systemd
parent: Quick Reference
grand_parent: RHEL
nav_order: 9
---

# systemd Units and Targets

Manage services, unit files, overrides, logs, and boot targets.

> **Scope:** RHEL 8–10 systems.
>
> **Administrative workflow:** Run state-changing commands from the root shell after `sudo -i`.

## Units

A **unit** is a resource managed by `systemd`. Unit files define how systemd manages that resource.

| Unit Type | Purpose | Example |
|---|---|---|
| Service | Manages a process or daemon | `sshd.service` |
| Socket | Activates a service when traffic arrives | `sshd.socket` |
| Timer | Schedules a unit | `dnf-makecache.timer` |
| Mount | Mounts a file system | `mnt-data.mount` |
| Target | Groups related units into a system state | `multi-user.target` |

## Manage Service State

```bash
# Start, stop, restart, or reload a unit
systemctl start <unit>
systemctl stop <unit>
systemctl restart <unit>
systemctl reload <unit>

# Enable or disable a unit at boot
systemctl enable <unit>
systemctl enable --now <unit>
systemctl disable <unit>

# Prevent a unit from starting, or remove the block
systemctl mask <unit>
systemctl unmask <unit>

# Check current runtime and boot-time state
systemctl is-active <unit>
systemctl is-enabled <unit>
```

> **Note:** `active` and `inactive` describe current runtime state. `enabled` and `disabled` describe boot-time configuration.
>
> `systemctl reload <unit>` reloads the service's own configuration, such as `httpd.conf`. It does **not** reload a changed systemd unit file.

| State | Meaning |
|---|---|
| `active (running)` | Service is running. |
| `active (exited)` | One-time task completed successfully. |
| `inactive (dead)` | Unit is not running. |
| `failed` | Unit failed to start or terminated unexpectedly. |
| `enabled` | Unit is configured to start automatically. |
| `disabled` | Unit is not configured to start automatically. |
| `masked` | Unit cannot be started until unmasked. |

## Inspect Units and Logs

```bash
# Show unit status
systemctl status <unit>
systemctl status -l <unit>

# List active units or all service units
systemctl list-units
systemctl list-units --type=service --all

# List available service unit files and their enablement state
systemctl list-unit-files --type=service

# List failed units
systemctl --failed

# Display unit files and drop-in overrides
systemctl cat <unit>

# Display effective properties
systemctl show <unit>
systemctl show -p MainPID --value <unit>

# Display dependencies
systemctl list-dependencies <unit>

# Review current-boot service logs
journalctl -u <unit> -b

# Follow service logs
journalctl -u <unit> -f
```

| Command | Use |
|---|---|
| `systemctl cat <unit>` | View the unit file and drop-in overrides stored on disk. |
| `systemctl show <unit>` | View effective properties, runtime state, and resolved values. |
| `journalctl -u <unit> -b` | Review logs for the unit since the current boot. |

## Create and Modify Unit Overrides

Use `systemctl edit` to create a drop-in override. Do not edit package-provided unit files under `/usr/lib/systemd/system/`.

| Location | Purpose |
|---|---|
| `/etc/systemd/system/` | Administrator-created unit files and local overrides. |
| `/run/systemd/system/` | Runtime unit files; removed at reboot. |
| `/usr/lib/systemd/system/` | Unit files installed by RPM packages. |

```bash
# Create or edit a drop-in override
systemctl edit <unit>

# View the resulting unit and overrides
systemctl cat <unit>

# Reload unit files after manually editing or creating unit files
systemctl daemon-reload

# Apply changed unit configuration
systemctl restart <unit>
```

> **Note:** `systemctl edit` runs a daemon reload after the editor exits successfully. Run `systemctl daemon-reload` after manually creating or editing a unit file or drop-in under `/etc/systemd/system/`.

Example override:

```ini
# systemctl edit sshd.service

[Service]
Restart=on-failure
RestartSec=5
```

Remove local drop-in overrides and restore the package default:

```bash
systemctl revert <unit>
systemctl daemon-reload
```

{: .warning }
> Restarting a service can interrupt dependent workloads. Validate the override with `systemctl cat <unit>`, then restart or reload the service only during an approved maintenance activity.

## Working with Targets

A **target** is a group of related units that represents a system operating state.

| Target | Description |
|---|---|
| `multi-user.target` | Multi-user, non-graphical mode; common server default. |
| `graphical.target` | Multi-user mode with a graphical interface. |
| `rescue.target` | Recovery mode with limited services. |
| `emergency.target` | Minimal emergency shell. |
| `reboot.target` | Reboots the system. |
| `poweroff.target` | Powers off the system. |

```bash
# Show the default boot target
systemctl get-default

# Set the target for future boots
systemctl set-default multi-user.target
systemctl set-default graphical.target

# Switch immediately to a target
systemctl isolate <target>

# Apply the configured default target immediately
systemctl isolate default.target

# List active targets
systemctl list-units --type=target

# Show units associated with a target
systemctl list-dependencies multi-user.target
```

{: .warning }
> `systemctl isolate <target>` starts the target and can stop units not required by it. Use it only from console access or an approved recovery/maintenance procedure.
>
> `systemctl set-default <target>` changes the next boot target but does not change the current session until reboot or `systemctl isolate default.target`.

## Troubleshooting Sequence

```bash
# Check service state and recent logs
systemctl status <unit>
journalctl -u <unit> -b --no-pager -n 100

# Check for failed units
systemctl --failed

# Validate the unit configuration currently on disk
systemctl cat <unit>

# Review effective unit properties
systemctl show <unit>

# Reload manually changed unit files and retry
systemctl daemon-reload
systemctl restart <unit>

# Clear a failed state after resolving the cause
systemctl reset-failed <unit>
```

## Important Tips

- Use `systemctl` rather than `kill` or `pkill` for systemd-managed services.
- Use `systemctl edit` for persistent local overrides.
- Do not edit RPM-provided unit files under `/usr/lib/systemd/system/`.
- Use `systemctl daemon-reload` after manually changing unit files.
- Use `systemctl reload` only when the service supports configuration reload.
- Use `systemctl cat` to confirm the unit file and active drop-ins.
- Use `journalctl -u <unit> -b` to troubleshoot service failures.
- Use `systemctl isolate` carefully because it can stop unrelated services.

## References

- [Red Hat Enterprise Linux 10: Using systemd unit files](https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/10/html/using_systemd_unit_files_to_customize_and_optimize_your_system/)
- `man systemctl`
- `man systemd.unit`
- `man systemd.service`
- `man systemd.target`
- `man systemd.timer`
- `man journalctl`

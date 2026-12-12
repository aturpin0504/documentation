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
> **Administrative workflow:** Run state-changing commands from the root shell after `sudo -i`.

## Units

A **unit** is a `systemd`-managed resource. Unit files define how `systemd` manages it.

| Unit Type | Purpose | Example |
|---|---|---|
| Service | Process or daemon | `sshd.service` |
| Socket | Activates a service when traffic arrives | `sshd.socket` |
| Timer | Schedules a unit | `dnf-makecache.timer` |
| Mount | Mounts a file system | `mnt-data.mount` |
| Target | Groups units into a system state | `multi-user.target` |

## Service State

| Task | Command |
|---|---|
| Start / stop / restart / reload a unit | `systemctl start <unit>`; `systemctl stop <unit>`; `systemctl restart <unit>`; `systemctl reload <unit>` |
| Enable / enable & start / disable at boot | `systemctl enable <unit>`; `systemctl enable --now <unit>`; `systemctl disable <unit>` |
| Mask / unmask a unit | `systemctl mask <unit>`; `systemctl unmask <unit>` |
| Check runtime / boot-time state | `systemctl is-active <unit>`; `systemctl is-enabled <unit>` |

> `active` and `inactive` describe current runtime state. `enabled` and `disabled` describe boot-time configuration.
>
> `systemctl reload <unit>` reloads the service's own configuration, such as `httpd.conf`; it does **not** reload a changed `systemd` unit file.

| State | Meaning |
|---|---|
| `active (running)` | Service is running. |
| `active (exited)` | One-time task completed successfully. |
| `inactive (dead)` | Unit is not running. |
| `failed` | Unit did not start or ended unexpectedly. |
| `enabled` / `disabled` | Configured / not configured to start automatically. |
| `masked` | Cannot start until unmasked. |

## Inspect Units and Logs

| Task | Command |
|---|---|
| Check unit status (full lines) | `systemctl status <unit>`; `systemctl status -l <unit>` |
| List active / all service units | `systemctl list-units`; `systemctl list-units --type=service --all` |
| List installed service unit files | `systemctl list-unit-files --type=service` |
| List failed units | `systemctl --failed` |
| View unit file and drop-in overrides | `systemctl cat <unit>` |
| View effective properties / MainPID | `systemctl show <unit>`; `systemctl show -p MainPID --value <unit>` |
| List unit dependencies | `systemctl list-dependencies <unit>` |
| View current-boot / live unit logs | `journalctl -u <unit> -b`; `journalctl -u <unit> -f` |

| Command | Use |
|---|---|
| `systemctl cat <unit>` | View unit files and on-disk drop-in overrides. |
| `systemctl show <unit>` | View effective properties, runtime state, and resolved values. |
| `journalctl -u <unit> -b` | Review unit logs since the current boot. |

## Unit Files and Overrides

Use `systemctl edit` for persistent local overrides. Do not edit RPM-provided unit files under `/usr/lib/systemd/system/`.

| Location | Purpose |
|---|---|
| `/etc/systemd/system/` | Administrator-created unit files and local overrides. |
| `/run/systemd/system/` | Runtime unit files; removed at reboot. |
| `/usr/lib/systemd/system/` | RPM-installed unit files. |

```bash
# Create or edit a drop-in
systemctl edit <unit>

# Review the resulting unit and overrides
systemctl cat <unit>

# Reload manually created or edited units/drop-ins
systemctl daemon-reload

# Apply changed configuration
systemctl restart <unit>
```

> `systemctl edit` performs a daemon reload after the editor exits successfully. Run `systemctl daemon-reload` after manually creating or editing files below `/etc/systemd/system/`.

Example override:

```ini
# systemctl edit sshd.service

[Service]
Restart=on-failure
RestartSec=5
```

Remove local drop-ins and restore package defaults:

```bash
# Remove drop-in overrides and reload systemd
systemctl revert <unit>
systemctl daemon-reload
```

{: .warning }
> Restarting can interrupt dependent workloads. Validate overrides with `systemctl cat <unit>`, then restart or reload only during approved maintenance.

## Targets

A **target** groups related units into a system operating state.

| Target | Description |
|---|---|
| `multi-user.target` | Multi-user, non-graphical mode; common server default. |
| `graphical.target` | Multi-user mode with a graphical interface. |
| `rescue.target` | Recovery mode with limited services. |
| `emergency.target` | Minimal emergency shell. |
| `reboot.target` | Reboots the system. |
| `poweroff.target` | Powers off the system. |

```bash
# Display or set future default target
systemctl get-default
systemctl set-default multi-user.target
systemctl set-default graphical.target

# Switch targets immediately
systemctl isolate <target>
systemctl isolate default.target

# Inspect targets and dependencies
systemctl list-units --type=target
systemctl list-dependencies multi-user.target
```

{: .warning }
> `systemctl isolate <target>` can stop units not required by the target. Use only from console access or an approved recovery/maintenance procedure.
>
> `systemctl set-default <target>` affects future boots only; use reboot or `systemctl isolate default.target` to apply it immediately.

## Troubleshooting

| Check | Command |
|---|---|
| Unit status and current-boot logs | `systemctl status <unit>`; `journalctl -u <unit> -b --no-pager -n 100` |
| List failed units | `systemctl --failed` |
| Inspect unit file and effective properties | `systemctl cat <unit>`; `systemctl show <unit>` |
| Reload modified unit files and restart | `systemctl daemon-reload`; `systemctl restart <unit>` |
| Clear failed state after fixing cause | `systemctl reset-failed <unit>` |

## Important Tips

- Use `systemctl`, not `kill` or `pkill`, for systemd-managed services.
- Use `systemctl edit` for persistent local overrides.
- Do not edit RPM-provided files under `/usr/lib/systemd/system/`.
- Run `systemctl daemon-reload` after manual unit-file changes.
- Use `systemctl reload` only when supported by the service.
- Use `systemctl cat` to confirm the active unit and drop-ins.
- Use `journalctl -u <unit> -b` to troubleshoot failures.
- Use `systemctl isolate` carefully because it can stop unrelated services.

## References

| Topic | Reference |
|---|---|
| Using systemd unit files | [Red Hat Enterprise Linux 10: Using systemd unit files](https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/10/html/using_systemd_unit_files_to_customize_and_optimize_your_system/) |
| Systemd control | `man systemctl` |
| Unit & service syntax | `man systemd.unit`; `man systemd.service` |
| Targets & timers | `man systemd.target`; `man systemd.timer` |
| Journal logs | `man journalctl` |

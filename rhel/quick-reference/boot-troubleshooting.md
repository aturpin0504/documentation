---
layout: default
title: Boot Troubleshooting
parent: Quick Reference
grand_parent: RHEL
nav_order: 22
---

# Boot Procedure and Troubleshooting

GRUB, kernel, `initramfs`, systemd targets, and common boot recovery procedures.

> **Scope:** RHEL 8–10 systems using standard GRUB/BLS boot entries unless otherwise noted.
>
> **Administrative workflow:** Boot recovery, password recovery, and boot-loader changes require authorized console access.

{: .warning }
> Boot, GRUB, kernel-argument, `initramfs`, and root-password changes can prevent normal startup. Retain console access and follow approved recovery procedures.

## Boot Sequence

| Phase | Purpose | Common Failure |
|---|---|---|
| BIOS or UEFI | Initializes hardware and selects a boot device. | Boot order, firmware, or storage failure. |
| GRUB 2 | Loads the selected kernel and `initramfs`. | Missing or invalid boot entry. |
| Kernel | Initializes CPU, memory, and drivers. | Kernel panic, driver, or argument failure. |
| `initramfs` | Locates and mounts the real root filesystem. | Missing LVM, storage, encryption, or filesystem support. |
| `systemd` | Starts services and reaches the default target. | Failed mount, service, or target dependency. |

## Boot Diagnostics

```bash
# Current-boot messages
journalctl -b

# Current-boot errors
journalctl -b -p err

# Kernel messages
journalctl -k -b

# Failed systemd units
systemctl --failed

# Default systemd target
systemctl get-default

# GRUB boot entries and default kernel
grubby --info=ALL
grubby --default-kernel
```

## GRUB Menu Controls

| Key | Action |
|---|---|
| `e` | Temporarily edit the selected boot entry. |
| `c` | Open the GRUB command prompt. |
| `Ctrl-x` | Boot with temporary changes. |
| `Esc` | Return to the previous GRUB menu, when supported. |

> **Note:** GRUB edits made from the boot menu apply only to the current boot.

## Temporary Boot Arguments

At the GRUB menu:

1. Select the intended boot entry.
2. Press `e`.
3. Locate the kernel command line.
4. Add or remove the required argument.
5. Press `Ctrl-x` to boot.

Common temporary arguments:

| Argument | Purpose |
|---|---|
| `rd.break` | Stop in the `initramfs` before normal root filesystem startup. |
| `systemd.unit=rescue.target` | Boot to rescue mode. |
| `systemd.unit=emergency.target` | Boot to minimal emergency mode. |
| Remove `rhgb quiet` | Display detailed boot messages. |

{: .warning }
> Do not remove required root, LVM, encryption, or storage arguments such as `root=`, `rd.lvm.lv=`, or `rd.luks.uuid=` unless troubleshooting a known boot-configuration issue.

## Persistent Kernel Arguments

Use `grubby` for persistent kernel-argument changes on standard GRUB/BLS systems.

```bash
# Review boot entries and current arguments
grubby --info=ALL

# Add an argument to all installed kernel entries
grubby --update-kernel=ALL --args="<kernel-argument>"

# Remove an argument from all installed kernel entries
grubby --update-kernel=ALL --remove-args="<kernel-argument>"

# Show the default boot kernel
grubby --default-kernel
```

> **RHEL 10 UKI note:** Unified Kernel Image deployments use a different boot-entry and kernel-argument workflow. Do not assume `grubby` applies to a UKI-based deployment; use the applicable UKI procedure.

## GRUB Authentication

GRUB authentication is separate from Linux user and root passwords.

| Action | Authentication Requirement |
|---|---|
| Boot an unrestricted default entry | Normally none. |
| Edit a boot entry with `e` | Required when GRUB edit protection is configured. |
| Open the GRUB command prompt with `c` | Required when GRUB command access is protected. |
| Boot a restricted entry | Required when configured. |

> **Note:** Follow the approved baseline for GRUB password configuration. Do not remove GRUB authentication controls as a troubleshooting shortcut.

## `initramfs` and `initrd.target`

The `initramfs` is a temporary root filesystem loaded during early boot. It contains the tools and drivers needed to locate and mount the real root filesystem.

It can include:

- Storage-controller and filesystem drivers.
- LVM and device-mapper tools.
- Encryption support.
- Network support for network-backed root storage.
- The `dracut` environment and early `systemd` services.

`initrd.target` is the systemd target used while the system is still operating in the `initramfs`.

## Recovery Targets

| Target | Purpose |
|---|---|
| `emergency.target` | Minimal recovery shell. |
| `rescue.target` | Recovery shell with more services available. |
| `multi-user.target` | Normal non-graphical server mode. |
| `graphical.target` | Normal graphical mode. |

```bash
# Show or set the default target
systemctl get-default
systemctl set-default multi-user.target

# Switch immediately to a recovery target
systemctl isolate rescue.target
```

{: .warning }
> `systemctl isolate` can stop services, mounts, applications, and network connectivity. Use it only when the recovery impact is understood.

## Authorized Root Password Recovery

Use `rd.break` for authorized root-password recovery.

1. Reboot and press `e` at the GRUB menu.
2. Add `rd.break` to the kernel command line.
3. Press `Ctrl-x`.
4. At the `initramfs` prompt, run:

```bash
# Remount the installed root filesystem read-write
mount -o remount,rw /sysroot

# Enter the installed system
chroot /sysroot

# Set the root password
passwd

# Request SELinux relabeling on the next boot
touch /.autorelabel

# Leave the chroot and initramfs environments
exit
exit
```

{: .note }
> The next boot can take longer while SELinux relabels the filesystem.
>
> Use `touch /.autorelabel` exactly as shown. The file is created in the installed root filesystem after `chroot /sysroot`.

## Troubleshoot `/etc/fstab`

An invalid `/etc/fstab` entry can delay boot or cause emergency mode.

```bash
# Review boot errors
journalctl -xb

# Remount root read-write, if needed
mount -o remount,rw /

# Correct fstab
vi /etc/fstab

# Validate and test entries
findmnt --verify --verbose
mount -a

# Reboot after correction
reboot
```

> **Tip:** Use UUIDs or labels for persistent mounts. Test `/etc/fstab` before rebooting whenever possible.

## Rebuild an `initramfs` with Dracut

Rebuild the `initramfs` only after identifying a missing, damaged, or misconfigured early-boot component.

```bash
# Show the running kernel
uname -r

# Rebuild initramfs for the running kernel
dracut --force --kver "$(uname -r)"

# Verify the resulting image
ls -lh /boot/initramfs-"$(uname -r)".img
```

For another installed kernel:

```bash
# List installed kernel releases
rpm -q kernel-core

# Rebuild initramfs for a specified release
dracut --force --kver <kernel-release>

# Verify
ls -lh /boot/initramfs-<kernel-release>.img
```

## UEFI GRUB Repair

On UEFI systems, repair GRUB, shim, and EFI components through supported package procedures. Do not use `grub2-install` as a routine repair action, particularly when Secure Boot is enabled.

```bash
# Confirm UEFI boot mode
ls /sys/firmware/efi

# Identify installed GRUB and shim packages
rpm -qa | grep -E '^(grub2|shim)'

# Reinstall an identified affected package
dnf reinstall <package-name>

# Review boot entries
grubby --info=ALL
```

{: .warning }
> GRUB and shim package names vary by RHEL release, architecture, and boot mode. Identify installed packages before reinstalling them, and use the applicable version-specific RHEL recovery procedure.

## Set or Boot an Alternate Kernel

```bash
# List installed boot entries
grubby --info=ALL

# Set an installed kernel as the future default
grubby --set-default /boot/vmlinuz-<kernel-release>

# Set an entry for the next boot only
grub2-reboot <index-or-title>
```

After booting:

```bash
uname -r
grubby --default-kernel
```

{: .warning }
> Do not remove the currently running kernel or the only remaining known-good kernel.

## Key Points

- Use `journalctl -b`, `journalctl -k -b`, and `systemctl --failed` for boot diagnosis.
- Use temporary GRUB edits only for the current boot.
- Use `grubby` for persistent kernel-argument changes on standard GRUB/BLS systems.
- Use `rd.break` for authorized root-password recovery.
- Use `findmnt --verify --verbose` and `mount -a` to validate `/etc/fstab`.
- Use `dracut --force --kver <kernel-release>` to rebuild an affected `initramfs`.
- Use package reinstallation, not `grub2-install`, for routine UEFI GRUB repair.
- Keep the full systemd target reference in the Systemd guide.

## References

- [Red Hat Enterprise Linux 10: Managing, monitoring, and updating the kernel](https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/10/html/managing_monitoring_and_updating_the_kernel/)
- [Red Hat Enterprise Linux 10: Booting into a target system state](https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/10/html/using_systemd_unit_files_to_customize_and_optimize_your_system/booting-into-a-target-system-state)
- `man grubby`
- `man grub2-reboot`
- `man dracut`
- `man systemctl`
- `man findmnt`
- `man mount`

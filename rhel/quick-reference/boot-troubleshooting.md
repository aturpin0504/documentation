---
layout: default
title: Boot Troubleshooting
parent: Quick Reference
grand_parent: RHEL
nav_order: 22
---

# Boot Procedure and Troubleshooting

GRUB, kernel, `initramfs`, systemd targets, and common recovery procedures.

> **Scope:** RHEL 8–10 systems using standard GRUB/BLS boot entries unless noted otherwise.  
> **Administrative workflow:** Boot recovery, password recovery, and boot-loader changes require authorized console access.

{: .warning }
> Boot, GRUB, kernel-argument, `initramfs`, and root-password changes can prevent normal startup. Retain console access and follow approved recovery procedures.

## Boot Sequence

| Phase | Purpose | Common failure |
|---|---|---|
| BIOS or UEFI | Initializes hardware and selects boot device. | Firmware, boot-order, or storage failure. |
| GRUB 2 | Loads selected kernel and `initramfs`. | Missing or invalid boot entry. |
| Kernel | Initializes CPU, memory, and drivers. | Kernel panic, driver, or argument failure. |
| `initramfs` | Locates and mounts real root filesystem. | Missing LVM, storage, encryption, or filesystem support. |
| `systemd` | Starts services and reaches default target. | Failed mount, service, or target dependency. |

## Boot Diagnostics

| Task | Command |
|---|---|
| View current-boot logs | `journalctl -b` |
| View current-boot errors | `journalctl -b -p err` |
| View current-boot kernel messages | `journalctl -k -b` |
| List failed systemd units | `systemctl --failed` |
| Display default boot target | `systemctl get-default` |
| List all boot entries | `grubby --info=ALL` |
| Display default kernel | `grubby --default-kernel` |

## GRUB Menu and Temporary Arguments

| Key | Action |
|---|---|
| `e` | Temporarily edit selected boot entry. |
| `c` | Open GRUB command prompt. |
| `Ctrl-x` | Boot with temporary changes. |
| `Esc` | Return to previous menu when supported. |

GRUB menu edits apply only to the current boot.

To use a temporary argument: select the entry, press `e`, locate the kernel command line, add or remove the argument, then press `Ctrl-x`.

| Argument | Purpose |
|---|---|
| `rd.break` | Stop in `initramfs` before normal root startup. |
| `systemd.unit=rescue.target` | Boot to rescue mode. |
| `systemd.unit=emergency.target` | Boot to minimal emergency mode. |
| Remove `rhgb quiet` | Show detailed boot messages. |

{: .warning }
> Do not remove required root, LVM, encryption, or storage arguments such as `root=`, `rd.lvm.lv=`, or `rd.luks.uuid=` unless troubleshooting a known boot-configuration issue.

## Persistent Kernel Arguments

Use `grubby` on standard GRUB/BLS systems.

| Task | Command |
|---|---|
| Inspect current boot entries | `grubby --info=ALL` |
| Add a persistent kernel argument | `grubby --update-kernel=ALL --args="<kernel-argument>"` |
| Remove a persistent kernel argument | `grubby --update-kernel=ALL --remove-args="<kernel-argument>"` |
| Verify default kernel | `grubby --default-kernel` |

> **RHEL 10 UKI note:** Unified Kernel Image deployments use a different boot-entry and kernel-argument workflow. Do not assume `grubby` applies to UKI-based systems.

## GRUB Authentication

GRUB authentication is separate from Linux user and root passwords.

| Action | Authentication requirement |
|---|---|
| Boot unrestricted default entry | Normally none. |
| Edit an entry with `e` | Required when edit protection is configured. |
| Open command prompt with `c` | Required when command access is protected. |
| Boot a restricted entry | Required when configured. |

> Follow the approved baseline for GRUB password configuration. Do not remove GRUB authentication as a troubleshooting shortcut.

## `initramfs` and Recovery Targets

`initramfs` is the temporary root filesystem used during early boot. It can include storage and filesystem drivers, LVM/device-mapper tools, encryption, network support for network-backed roots, Dracut, and early systemd services.

`initrd.target` is the systemd target used while the system operates in `initramfs`.

| Target | Purpose |
|---|---|
| `emergency.target` | Minimal recovery shell. |
| `rescue.target` | Recovery shell with additional services. |
| `multi-user.target` | Normal non-graphical server mode. |
| `graphical.target` | Normal graphical mode. |

```bash
# Check or change default target, or enter rescue mode immediately
systemctl get-default
systemctl set-default multi-user.target
systemctl isolate rescue.target
```

{: .warning }
> `systemctl isolate` can stop services, mounts, applications, and network connectivity. Use it only when the recovery impact is understood.

## Authorized Root Password Recovery

Use `rd.break` only for authorized recovery:

1. Reboot, select the intended entry, and press `e`.
2. Add `rd.break` to the kernel command line.
3. Press `Ctrl-x`.
4. At the `initramfs` prompt:

```bash
# Remount sysroot read-write and chroot into the installed system
mount -o remount,rw /sysroot
chroot /sysroot

# Reset root password and schedule SELinux relabel on next boot
passwd
touch /.autorelabel

# Exit chroot and initramfs shell to continue booting
exit
exit
```

> The next boot can take longer while SELinux relabels the filesystem.
>
> Run `touch /.autorelabel` exactly as shown after `chroot /sysroot`; this creates it in the installed root filesystem.

## Troubleshoot `/etc/fstab`

Invalid entries can delay boot or cause emergency mode.

```bash
# Inspect boot failure logs
journalctl -xb

# Remount root read-write if needed
mount -o remount,rw /

# Edit, validate, and test /etc/fstab
vi /etc/fstab
findmnt --verify --verbose
mount -a

# Reboot after verification succeeds
reboot
```

> Prefer UUIDs or labels for persistent mounts. Test `/etc/fstab` before rebooting whenever possible.

## Rebuild `initramfs` with Dracut

Rebuild only after identifying a missing, damaged, or misconfigured early-boot component.

```bash
# Running kernel
uname -r
dracut --force --kver "$(uname -r)"
ls -lh /boot/initramfs-"$(uname -r)".img

# Another installed kernel
rpm -q kernel-core
dracut --force --kver <kernel-release>
ls -lh /boot/initramfs-<kernel-release>.img
```

## UEFI GRUB Repair

On UEFI systems, repair GRUB, shim, and EFI components through supported package procedures. Do not routinely use `grub2-install`, especially with Secure Boot.

```bash
# Confirm UEFI mode
ls /sys/firmware/efi

# Identify installed GRUB and shim packages
rpm -qa | grep -E '^(grub2|shim)'

# Reinstall an identified affected package
dnf reinstall <package-name>

grubby --info=ALL
```

{: .warning }
> GRUB and shim package names vary by RHEL release, architecture, and boot mode. Identify installed packages first and use the applicable version-specific recovery procedure.

## Alternate Kernel Selection

```bash
grubby --info=ALL

# Future default
grubby --set-default /boot/vmlinuz-<kernel-release>

# Next boot only
grub2-reboot <index-or-title>

# Verify after boot
uname -r
grubby --default-kernel
```

{: .warning }
> Do not remove the running kernel or the only remaining known-good kernel.

## Key Points

- Use `journalctl -b`, `journalctl -k -b`, and `systemctl --failed` for diagnosis.
- GRUB menu edits affect only the current boot.
- Use `grubby` for persistent kernel arguments on standard GRUB/BLS systems.
- Use `rd.break` only for authorized root-password recovery.
- Validate `/etc/fstab` with `findmnt --verify --verbose` and `mount -a`.
- Use `dracut --force --kver <kernel-release>` to rebuild an affected `initramfs`.
- Prefer package reinstallation over `grub2-install` for routine UEFI GRUB repair.
- See the Systemd reference for the complete target guide.

## References

| Topic | Reference |
|---|---|
| Managing, monitoring, and updating the kernel | [Red Hat Enterprise Linux 10: Managing, monitoring, and updating the kernel](https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/10/html/managing_monitoring_and_updating_the_kernel/) |
| Booting into a target system state | [Red Hat Enterprise Linux 10: Booting into a target system state](https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/10/html/using_systemd_unit_files_to_customize_and_optimize_your_system/booting-into-a-target-system-state) |
| Bootloader configuration | `man grubby` |
| One-time boot selection | `man grub2-reboot` |
| `initramfs` image creation | `man dracut` |
| Systemd control | `man systemctl` |
| Mount inspection and verification | `man findmnt` |
| Mounting filesystems | `man mount` |

---
layout: default
title: Kernel Management
parent: Quick Reference
grand_parent: RHEL
nav_order: 21
---

# Kernel Information and Management

Kernel information, modules, devices, logs, and update verification.

> **Scope:** RHEL 8–10 systems.  
> **Administrative workflow:** Run kernel, module, and boot changes from the root shell after `sudo -i`.  
> **Content source:** Install kernel packages and updates from approved Satellite repositories.

## Kernel Overview

The Linux kernel manages CPU scheduling, memory, storage, networking, drivers, and hardware access.

| Component | Purpose |
|---|---|
| Kernel | Core operating-system component. |
| System call | Application request for kernel services. |
| Kernel module | Loadable code, such as a driver or file-system feature. |
| `/proc` | Runtime kernel and process information. |
| `/sys` | Devices, drivers, buses, and kernel objects. |
| `udev` | Userspace device manager for hardware events. |

## Kernel and System Information

| Task | Command |
|---|---|
| Show running kernel release | `uname -r` |
| Show full system/kernel info | `uname -a` |
| Show RHEL release | `cat /etc/redhat-release` |
| Show OS release metadata | `cat /etc/os-release` |
| Show host status | `hostnamectl status` |
| Show kernel boot command line | `cat /proc/cmdline` |

## Kernel Messages

Use `journalctl -k` for timestamped kernel logs and `dmesg` for the current kernel ring buffer.

| Task | Command |
|---|---|
| View kernel ring buffer | `dmesg` |
| View ring buffer with human-readable timestamps | `dmesg -T` |
| View current-boot kernel journal | `journalctl -k -b` |
| View current-boot kernel errors | `journalctl -k -b -p err` |
| Follow live kernel journal | `journalctl -k -f` |
| Filter kernel logs by keyword | <code>journalctl -k -b &#124; grep -Ei 'error&#124;fail&#124;warn&#124;driver&#124;firmware'</code> |
| View logs for a device node | `journalctl /dev/sda` |

> Normal `dmesg` timestamps are seconds since boot. Use `journalctl -k` when wall-clock timestamps or persistent logs are needed.

## Kernel Threads

Kernel threads perform internal tasks such as memory reclaim, writeback, work queues, and software interrupts, and appear in bracketed names in `ps aux`.

| Thread | Purpose |
|---|---|
| `[kthreadd]` | Parent for many kernel threads. |
| `[kworker/*]` | Deferred kernel work. |
| `[kswapd0]` | Memory reclamation. |
| `[ksoftirqd/*]` | Deferred software-interrupt work. |

> Kernel threads are not normal user-space processes. Do not kill or renice them for troubleshooting.

## Kernel Modules

Modules add optional functionality without rebooting, including drivers, storage, networking, and file systems.

| Task | Command |
|---|---|
| List loaded modules | `lsmod` |
| Check if a module is loaded | <code>lsmod &#124; grep -w &lt;module-name&gt;</code> |
| Show module metadata | `modinfo <module-name>` |
| Show module file path | `modinfo -n <module-name>` |
| Show module parameters | `modinfo -p <module-name>` |
| Dry-run loading a module | `modprobe -n -v <module-name>` |
| Load a module | `modprobe <module-name>` |
| Unload a module | `modprobe -r <module-name>` |

> Use module names without `.ko`, `.ko.xz`, or other filename extensions.

### Persistent Module Parameters

```bash
# Supported and active parameters
modinfo -p <module-name>
ls /sys/module/<module-name>/parameters/
cat /sys/module/<module-name>/parameters/<parameter-name>

# Persistent configuration
vi /etc/modprobe.d/<module-name>.conf
```

```ini
options <module-name> <parameter>=<value>
```

```bash
modprobe -c | grep -E '^(options|blacklist).*<module-name>'
```

{: .warning }
> Do not remove modules supporting active storage, networking, mounted file systems, virtual machines, or required services. Unloading a network driver can terminate SSH; use console or alternate management access first.

## PCI, USB, Drivers, and udev

| Task | Command |
|---|---|
| List PCI devices | `lspci` |
| Show PCI vendor/device IDs | `lspci -nn` |
| Show PCI kernel drivers and modules | `lspci -k` |
| Inspect a specific PCI device | `lspci -k -s <bus-address>` |
| Filter Ethernet controllers and drivers | <code>lspci -nnk &#124; grep -A 3 -i ethernet</code> |
| Filter storage controllers and drivers | <code>lspci -nnk &#124; grep -A 3 -Ei 'storage&#124;sata&#124;scsi&#124;raid&#124;nvme'</code> |
| List USB devices | `lsusb` |
| Show USB device tree | `lsusb -t` |

| `lspci -k` field | Meaning |
|---|---|
| `Kernel driver in use` | Driver currently bound to the device. |
| `Kernel modules` | Modules that can support the device. |

If hardware lacks a driver:

```bash
# Correlate PCI devices, module metadata, dry-run load, and kernel logs
lspci -nnk
modinfo <module-name>
modprobe -n -v <module-name>
journalctl -k -b | grep -Ei '<module-name>|firmware|error|fail'
```

> `lspci` and `lsusb` can require `pciutils` and `usbutils`. Install them only from approved Satellite repositories.

`systemd-udevd` creates device nodes and processes hardware events.

```bash
# Inspect udev service, device properties, and live udev events
systemctl status systemd-udevd
udevadm info --query=property --name=/dev/sda
udevadm monitor --kernel --udev --property
```

Use `udevadm monitor` for device-detection, storage, USB, NIC, hot-plug, or custom udev-rule troubleshooting.

## `/proc`, `/sys`, and Kernel Tuning

Use standard commands for normal administration; use `/proc` and `/sys` for lower-level troubleshooting.

| Location | Purpose | Preferred command |
|---|---|---|
| `/proc/cpuinfo` | CPU details | `lscpu` |
| `/proc/meminfo` | Memory details | `free -h` |
| `/proc/modules` | Loaded modules | `lsmod` |
| `/proc/cmdline` | Boot parameters | `cat /proc/cmdline` |
| `/proc/sys/` | Runtime tunables | `sysctl` |
| `/proc/sys/kernel/tainted` | Kernel taint bitmask | `cat /proc/sys/kernel/tainted` |
| `/sys/module/` | Loaded-module details | `modinfo` and module parameter files |
| `/sys/class/` | Device classes | `lsblk`, `ip link`, and `udevadm` |

```bash
# Read sysctl parameters
sysctl kernel.hostname
sysctl -a | less

# Inspect memory and kernel taint status
cat /proc/meminfo
free -h

cat /proc/sys/kernel/tainted
```

## Kernel Taint

A tainted kernel can result from proprietary, unsupported, externally built, force-loaded, or other nonstandard components.

```bash
# Check taint bitmask, kernel messages, and loaded modules
cat /proc/sys/kernel/tainted
dmesg | grep -i taint
lsmod
```

> A taint value of `0` means no taint flags are set. Taint does not necessarily mean the kernel is broken, but it can complicate troubleshooting and vendor support.

## Kernel Updates and Reboots

```bash
# Update through approved package workflow
dnf upgrade kernel

# Installed and running versions
rpm -q kernel
rpm -q kernel-core
uname -r

# Default boot kernel and boot entries
grubby --default-kernel
grubby --info=ALL
```

If `uname -r` differs from `grubby --default-kernel`, the updated kernel is installed but not running.

```bash
# Reboot only when approved
reboot

# Verify after reboot
uname -r
grubby --default-kernel
```

{: .warning }
> Reboots interrupt users and workloads; use approved maintenance processes.
>
> On Satellite servers, use the approved `satellite-maintain` workflow. Do not run direct `dnf upgrade kernel` unless directed by the applicable Satellite procedure.

### Reboot Only When the Default Kernel Differs

Use only in an approved maintenance workflow. The script assumes `grubby` and standard `vmlinuz`-based GRUB entries.

```bash
#!/usr/bin/env bash
#
# Reboot only when the configured default kernel is not running.
#

RUNNING_KERNEL=$(uname -r)
DEFAULT_KERNEL_PATH=$(grubby --default-kernel)

if [[ -z "$DEFAULT_KERNEL_PATH" ]]; then
    echo "Unable to determine the default boot kernel."
    exit 1
fi

DEFAULT_KERNEL=${DEFAULT_KERNEL_PATH##*/}
DEFAULT_KERNEL=${DEFAULT_KERNEL#vmlinuz-}

if [[ "$RUNNING_KERNEL" != "$DEFAULT_KERNEL" ]]; then
    echo "Running kernel:      $RUNNING_KERNEL"
    echo "Default boot kernel: $DEFAULT_KERNEL"
    echo "Scheduling reboot in 1 minute."

    shutdown -r +1 \
      "Scheduled reboot: kernel changed from $RUNNING_KERNEL to $DEFAULT_KERNEL"
else
    echo "Running kernel matches the default boot kernel. No reboot required."
fi
```

| Command or expression | Purpose |
|---|---|
| `uname -r` | Running kernel release. |
| `grubby --default-kernel` | Kernel selected for next normal boot. |
| `${DEFAULT_KERNEL_PATH##*/}` | Remove directory path. |
| `${DEFAULT_KERNEL#vmlinuz-}` | Remove `vmlinuz-` prefix. |
| `shutdown -r +1` | Schedule reboot in one minute. |

{: .warning }
> This can interrupt users, transactions, backups, databases, and critical services. It also schedules a reboot when an administrator intentionally selects another existing kernel as default.

## Remove and Reinstall a Non-Running Kernel

Use removal only as a last resort if `dnf reinstall <kernel-package>` fails and the affected kernel is **not** running.

```bash
# Identify target kernel release and confirm it is not running
KERNEL_RELEASE=<kernel-release>

uname -r
rpm -qa | grep -F "${KERNEL_RELEASE}"
grubby --info=ALL
```

Before removal, confirm:

1. `KERNEL_RELEASE` differs from `uname -r`.
2. Another known-good kernel remains installed.
3. The affected kernel is not the only viable boot entry.
4. Required packages are available through enabled approved repositories.
5. The full DNF transaction is reviewed.

```bash
# Remove non-running kernel packages
dnf remove \
  kernel-${KERNEL_RELEASE} \
  kernel-core-${KERNEL_RELEASE} \
  kernel-modules-core-${KERNEL_RELEASE} \
  kernel-modules-${KERNEL_RELEASE}

# If installed
dnf remove kernel-modules-extra-${KERNEL_RELEASE}

# Reinstall intended version
dnf install kernel-${KERNEL_RELEASE}

# Verify package set and boot entries
rpm -qa | grep -F "${KERNEL_RELEASE}"
grubby --info=ALL
```

{: .warning }
> Never remove the running kernel or only remaining known-good kernel. Kernel sets can include `kernel-core`, `kernel-modules-core`, `kernel-modules`, and `kernel-modules-extra`.
>
> On Satellite, use approved `satellite-maintain` procedures rather than direct DNF operations.

## Select an Alternate Kernel

```bash
grubby --info=ALL

# Default for future boots
grubby --set-default /boot/vmlinuz-<kernel-release>

# Next reboot only
grub2-reboot <index-or-title>

# Verify after reboot
uname -r
grubby --default-kernel
```

{: .warning }
> Do not remove the running kernel or the only remaining known-good kernel.

## Reinstall a Kernel Package

Use only for approved repair actions.

```bash
# Identify running kernel and installed kernel packages
uname -r
rpm -qa | grep -E '^kernel(|-core|-modules|-modules-core|-modules-extra)-'

# Reinstall and verify package files
dnf reinstall <kernel-package-name>

rpm -V <kernel-package-name>
rpm -ql <kernel-package-name>

# Verify boot entries, reboot when approved, and confirm running kernel
grubby --info=ALL
reboot
uname -r
```

## Important Tips

- Use `journalctl -k -b` for current-boot kernel troubleshooting.
- Use `modinfo` before module changes and `modprobe -n -v` to preview operations.
- Use `lspci -k` for PCI device and driver identification.
- Use `udevadm monitor` only for hardware-event troubleshooting.
- Prefer standard commands to direct `/proc` or `/sys` access for routine tasks.
- Retain multiple known-good kernels for rollback.
- Verify `uname -r` after every approved kernel reboot.
- Treat third-party and out-of-tree modules as support and change-management concerns.

## References

| Topic | Reference |
|---|---|
| Managing, monitoring, and updating the kernel | [Red Hat Enterprise Linux 10: Managing, monitoring, and updating the kernel](https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/10/html/managing_monitoring_and_updating_the_kernel/) |
| Managing kernel modules | [Red Hat Enterprise Linux 10: Managing kernel modules](https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/10/html/managing_monitoring_and_updating_the_kernel/managing-kernel-modules) |
| Getting started with kernel logging | [Red Hat Enterprise Linux 10: Getting started with kernel logging](https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/10/html/managing_monitoring_and_updating_the_kernel/getting-started-with-kernel-logging) |
| System/kernel release | `man uname` |
| Kernel ring buffer | `man dmesg` |
| Journal logs | `man journalctl` |
| List loaded modules | `man lsmod` |
| Module metadata | `man modinfo` |
| Load/unload modules | `man modprobe` |
| Bootloader configuration | `man grubby` |
| PCI devices | `man lspci` |
| Udev device management | `man udevadm` |
| Kernel runtime parameters | `man sysctl` |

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
>
> **Administrative workflow:** Run kernel, module, and boot changes from the root shell after `sudo -i`.
>
> **Content source:** Install packages and kernel updates from approved Satellite repositories.

## Kernel Overview

The Linux kernel manages CPU scheduling, memory, storage, networking, device drivers, and hardware access.

| Component | Purpose |
|---|---|
| Kernel | Core operating-system component. |
| System call | Application request for kernel services. |
| Kernel module | Loadable kernel code, such as a driver or file-system feature. |
| `/proc` | Runtime kernel and process information. |
| `/sys` | Devices, drivers, buses, and kernel objects. |
| `udev` | Userspace device manager that processes hardware events. |

## Kernel and System Information

```bash
# Show running kernel release
uname -r

# Show kernel, hostname, and architecture
uname -a

# Show installed RHEL release
cat /etc/redhat-release
cat /etc/os-release

# Show host and virtualization details
hostnamectl status

# Show kernel boot parameters
cat /proc/cmdline
```

## Kernel Messages

Use `journalctl -k` for timestamped kernel logs. Use `dmesg` for the current kernel ring buffer.

```bash
# Kernel messages
dmesg
dmesg -T

# Current-boot kernel messages
journalctl -k -b

# Current-boot kernel errors
journalctl -k -b -p err

# Follow kernel messages
journalctl -k -f

# Search current-boot kernel messages
journalctl -k -b | grep -Ei 'error|fail|warn|driver|firmware'

# Show logs related to a device
journalctl /dev/sda
```

> **Note:** Normal `dmesg` timestamps are seconds since kernel boot. Use `journalctl -k` when wall-clock timestamps or persistent logs are needed.

## Kernel Threads

Kernel threads perform internal work such as memory reclaim, writeback, work queues, and software interrupts.

Common examples:

```text
[kthreadd]
[kworker/0:1]
[kswapd0]
[ksoftirqd/0]
```

```bash
# Display all processes, including kernel threads
ps aux
```

| Kernel Thread | Purpose |
|---|---|
| `[kthreadd]` | Parent task for many kernel threads. |
| `[kworker/*]` | Deferred kernel work. |
| `[kswapd0]` | Memory reclamation. |
| `[ksoftirqd/*]` | Deferred software interrupt work. |

{: .note }
> Kernel threads are not normal user-space processes. Do not kill or renice them as a troubleshooting action.

## Kernel Modules

Kernel modules add optional functionality without rebooting, such as drivers, file systems, storage, or networking features.

```bash
# List loaded modules
lsmod

# Check whether a module is loaded
lsmod | grep -w <module-name>

# Display module information
modinfo <module-name>

# Show module file path
modinfo -n <module-name>

# Show module parameters
modinfo -p <module-name>

# Preview a module load
modprobe -n -v <module-name>

# Load or remove a module
modprobe <module-name>
modprobe -r <module-name>
```

> **Note:** Use module names without `.ko`, `.ko.xz`, or another filename extension.

### Persistent Module Parameters

View supported and active module parameters:

```bash
# Show supported parameters
modinfo -p <module-name>

# Show active parameters for a loaded module
ls /sys/module/<module-name>/parameters/
cat /sys/module/<module-name>/parameters/<parameter-name>
```

Create persistent module settings:

```bash
vi /etc/modprobe.d/<module-name>.conf
```

```ini
options <module-name> <parameter>=<value>
```

Review configured module options:

```bash
modprobe -c | grep -E '^(options|blacklist).*<module-name>'
```

{: .warning }
> Do not remove a module supporting an active storage device, network interface, mounted file system, virtual machine, or required service.
>
> Unloading a NIC driver can terminate the current SSH session. Use console access or another management interface before changing an active network driver.

## PCI, USB, and Device Drivers

```bash
# List PCI devices
lspci
lspci -nn
lspci -k

# Inspect one PCI device
lspci -k -s <bus-address>

# Search for Ethernet or storage controllers
lspci -nnk | grep -A 3 -i ethernet
lspci -nnk | grep -A 3 -Ei 'storage|sata|scsi|raid|nvme'

# List USB devices and drivers
lsusb
lsusb -t
```

`lspci -k` displays:

| Field | Meaning |
|---|---|
| `Kernel driver in use` | Driver currently bound to the device. |
| `Kernel modules` | Modules that can support the device. |

If hardware lacks a driver:

```bash
# Identify the device and expected driver
lspci -nnk

# Check module availability
modinfo <module-name>
modprobe -n -v <module-name>

# Review driver and firmware logs
journalctl -k -b | grep -Ei '<module-name>|firmware|error|fail'
```

> **Note:** `lspci` and `lsusb` might require the `pciutils` and `usbutils` packages. Install them only from approved Satellite repositories.

## `systemd-udevd` and Hardware Events

`systemd-udevd` manages device nodes and processes hardware events.

```bash
# Check udev service state
systemctl status systemd-udevd

# Display device properties
udevadm info --query=property --name=/dev/sda

# Monitor kernel and udev events
udevadm monitor --kernel --udev --property
```

Use `udevadm monitor` when troubleshooting device detection, storage, USB, NIC, hot-plug, or custom udev rules.

## `/proc` and `/sys`

Use standard commands for routine administration. Use `/proc` and `/sys` for lower-level troubleshooting.

| Location | Purpose | Preferred Command |
|---|---|---|
| `/proc/cpuinfo` | CPU details | `lscpu` |
| `/proc/meminfo` | Memory details | `free -h` |
| `/proc/modules` | Loaded modules | `lsmod` |
| `/proc/cmdline` | Kernel boot parameters | `cat /proc/cmdline` |
| `/proc/sys/` | Runtime kernel tunables | `sysctl` |
| `/proc/sys/kernel/tainted` | Kernel taint bitmask | `cat /proc/sys/kernel/tainted` |
| `/sys/module/` | Loaded-module details | `modinfo` and `/sys/module/<module>/parameters/` |
| `/sys/class/` | Device classes | `lsblk`, `ip link`, and `udevadm` |

```bash
# Display a kernel tunable
sysctl kernel.hostname

# Display all tunables
sysctl -a | less

# Display memory details
cat /proc/meminfo
free -h

# Display kernel taint bitmask
cat /proc/sys/kernel/tainted
```

## Kernel Taint

A tainted kernel can result from proprietary, unsupported, externally built, force-loaded, or other nonstandard components.

```bash
# Check kernel taint status
cat /proc/sys/kernel/tainted

# Search logs for taint messages
dmesg | grep -i taint

# Inspect loaded modules
lsmod
```

> **Note:** A taint value of `0` means no taint flags are set.
>
> A tainted kernel is not automatically broken, but it can complicate troubleshooting and vendor support.

## Kernel Updates and Reboot Checks

Update the kernel through the approved package-management workflow:

```bash
# Update kernel packages
dnf upgrade kernel

# List installed kernel packages
rpm -q kernel
rpm -q kernel-core

# Show running kernel
uname -r

# Show default boot kernel
grubby --default-kernel

# List boot entries
grubby --info=ALL
```

Compare the running kernel to the default boot kernel. If they differ, the updated kernel is installed but not running.

```bash
# Reboot when approved
reboot

# Verify the running kernel after reboot
uname -r

# Confirm the default boot kernel
grubby --default-kernel
```

{: .warning }
> A reboot can interrupt users and workloads. Schedule kernel reboots through the approved maintenance process.
>
> On a Satellite server, use the approved `satellite-maintain` workflow for package updates. Do not run direct `dnf upgrade kernel` unless specifically directed by the applicable Satellite procedure.

## Automatic Reboot Check After a Kernel Update

Use this script during an approved maintenance workflow to reboot only when the running kernel differs from the kernel configured for the next normal boot.

```bash
#!/usr/bin/env bash
#
# Reboot only when the configured default kernel is not running.
# Requires grubby and a standard vmlinuz-based GRUB boot entry.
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

| Command | Purpose |
|---|---|
| `uname -r` | Displays the currently running kernel release. |
| `grubby --default-kernel` | Displays the kernel configured for the next normal boot. |
| `${DEFAULT_KERNEL_PATH##*/}` | Removes the directory path. |
| `${DEFAULT_KERNEL#vmlinuz-}` | Removes the `vmlinuz-` filename prefix. |
| `shutdown -r +1` | Schedules a reboot one minute from now. |

{: .warning }
> Run a reboot-scheduling script only through an approved maintenance workflow. A scheduled reboot can interrupt active users, package transactions, backups, database activity, and critical services.
>
> This script also schedules a reboot when an administrator intentionally configures a different existing kernel as the default boot entry.

## Remove and Reinstall a Non-Running Kernel

Use removal only as a last resort when a normal `dnf reinstall <kernel-package>` action fails and the affected kernel is **not** currently running.

```bash
# Set the affected, non-running kernel release
KERNEL_RELEASE=<kernel-release>

# Confirm the running kernel is different
uname -r

# List all installed packages matching the affected release
rpm -qa | grep -F "${KERNEL_RELEASE}"

# Review all boot entries
grubby --info=ALL
```

Confirm all of the following before removal:

1. `KERNEL_RELEASE` does not match `uname -r`.
2. At least one other known-good kernel remains installed.
3. The affected kernel is not configured as the only viable boot entry.
4. The required kernel packages are available through enabled Satellite repositories.
5. The full DNF transaction has been reviewed.

Remove the affected kernel package set:

```bash
dnf remove \
  kernel-${KERNEL_RELEASE} \
  kernel-core-${KERNEL_RELEASE} \
  kernel-modules-core-${KERNEL_RELEASE} \
  kernel-modules-${KERNEL_RELEASE}
```

If installed for that release, remove the extra-modules package also:

```bash
dnf remove kernel-modules-extra-${KERNEL_RELEASE}
```

Reinstall the intended kernel version:

```bash
dnf install kernel-${KERNEL_RELEASE}
```

Verify the restored kernel packages and boot entries:

```bash
rpm -qa | grep -F "${KERNEL_RELEASE}"
grubby --info=ALL
```

{: .warning }
> Do not remove the currently running kernel or the only remaining known-good kernel.
>
> Review all packages matching the affected release before removal. Kernel package sets can include `kernel-core`, `kernel-modules-core`, `kernel-modules`, and `kernel-modules-extra`.
>
> On a Satellite server, use the approved `satellite-maintain` maintenance procedure instead of direct DNF package operations.

## Set or Boot an Alternate Kernel

List available boot entries:

```bash
grubby --info=ALL
```

Set a kernel as the default for future boots:

```bash
grubby --set-default /boot/vmlinuz-<kernel-release>
```

Set a kernel for the next reboot only:

```bash
grub2-reboot <index-or-title>
```

Verify after reboot:

```bash
uname -r
grubby --default-kernel
```

{: .warning }
> Do not remove the running kernel or the only remaining known-good kernel.

## Reinstall a Kernel Package

Use `dnf reinstall` only for an approved repair action.

```bash
# Identify the running and installed kernel packages
uname -r
rpm -qa | grep -E '^kernel(|-core|-modules|-modules-core|-modules-extra)-'

# Reinstall a specific affected package
dnf reinstall <kernel-package-name>

# Verify installed package ownership and files
rpm -V <kernel-package-name>
rpm -ql <kernel-package-name>
```

After an approved repair:

```bash
grubby --info=ALL
reboot
uname -r
```

## Important Tips

- Use `journalctl -k -b` for current-boot kernel troubleshooting.
- Use `modinfo` before loading or removing a module.
- Use `modprobe -n -v` to preview a module operation.
- Use `lspci -k` to identify PCI devices and bound drivers.
- Use `udevadm monitor` only for device-event troubleshooting.
- Prefer standard commands over raw `/proc` and `/sys` files for routine work.
- Keep multiple known-good kernels installed for rollback.
- Verify the running kernel with `uname -r` after every approved kernel reboot.
- Treat third-party and out-of-tree kernel modules as a support and change-management concern.

## References

- [Red Hat Enterprise Linux 10: Managing, monitoring, and updating the kernel](https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/10/html/managing_monitoring_and_updating_the_kernel/)
- [Red Hat Enterprise Linux 10: Managing kernel modules](https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/10/html/managing_monitoring_and_updating_the_kernel/managing-kernel-modules)
- [Red Hat Enterprise Linux 10: Getting started with kernel logging](https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/10/html/managing_monitoring_and_updating_the_kernel/getting-started-with-kernel-logging)
- `man uname`
- `man dmesg`
- `man journalctl`
- `man lsmod`
- `man modinfo`
- `man modprobe`
- `man grubby`
- `man lspci`
- `man udevadm`
- `man sysctl`

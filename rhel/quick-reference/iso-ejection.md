---
layout: default
title: ISO Ejection
parent: Quick Reference
grand_parent: RHEL
nav_order: 25
---

# Proper ISO Ejection Procedure (RHEL 9)

Unmount, remove `/etc/fstab` entries, and eject virtual ISO media in the proper order so the Linux kernel releases the hardware lock and clears cached media metadata.

> **Scope:** RHEL 8–10 virtual machines (such as VMware vSphere guests) using `/dev/sr0`.  
> **Workflow:** Run commands from the root shell after `sudo -i`.

## Order of Operations

| Step | Action | Command |
|---|---|---|
| **1** | **Unmount:** Stop the OS from using the files. | `umount /mnt/RHEL_ISO` |
| **2** | **Clean Config:** Remove the entry from `/etc/fstab` to prevent remounting on reboot. | `vi /etc/fstab` |
| **3** | **Eject:** Tell the kernel to unlock the virtual tray and release the ISO. | `eject /dev/sr0` |

{: .note }
> You can combine unmounting and ejecting into a single command using the `-m` flag:
> ```bash
> eject -m /dev/sr0
> ```

## Why Order Matters

- **Hardware lock:** The Linux kernel locks the virtual drive door. Running `eject` inside the guest OS instructs the kernel to release this lock; disconnecting the ISO in the hypervisor (e.g., vSphere) first leaves the OS in a locked state and can cause system errors.
- **Stale metadata:** Pulling the media from the hypervisor while the OS still references it leaves cached ISO size metadata (for example, `12.7G`), requiring manual device deletion and a SCSI bus rescan to clear the stale path.

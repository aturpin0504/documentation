---
layout: default
title: GParted Disk Expansion and Recovery Partition Move
parent: VMware vSphere
nav_order: 2
---

# GParted Disk Expansion and Recovery Partition Move

Expand a Windows virtual machine's primary `C:` partition when the Windows Recovery partition sits immediately after it and blocks extension.

> **Scope:** Windows VMs using GParted Live ISO and `diskpart`.  
> **Prerequisites:** Expand the virtual disk in vSphere before booting into GParted.

{: .warning }
> **Decryption warning:** Decrypt the drive completely (disable BitLocker) before modifying partition layouts.

## Relocation Steps

1. Boot the target VM using the **GParted Live ISO**.
2. Open GParted and locate the **Recovery** partition.
3. Right-click the Recovery partition, select **Resize/Move**, and drag the partition block all the way to the **far right**.
4. Click the green checkmark (**Apply**) to commit the changes.
5. Reboot into Windows.
6. Open an Administrator Command Prompt and run `diskpart` to extend the `C:` volume:

```cmd
diskpart
list volume
select volume X
extend
exit
```

Replace `X` with the volume number of your `C:` drive from `list volume`.

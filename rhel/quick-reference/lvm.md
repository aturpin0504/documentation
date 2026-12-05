---
layout: default
title: LVM
parent: Quick Reference
grand_parent: RHEL
nav_order: 18
---

# Logical Volume Manager (LVM)

Create, extend, inspect, and mount LVM storage.

> **Scope:** RHEL 8–10 systems.
>
> **Administrative workflow:** Run storage changes from the root shell after `sudo -i`.

{: .warning }
> LVM, partitioning, formatting, and `/etc/fstab` changes can cause data loss or boot failures. Verify every target device, partition, volume group, and logical volume before making changes.

## LVM Layers

| Layer | Description |
|---|---|
| Physical Volume (PV) | Disk or partition initialized for LVM. |
| Volume Group (VG) | Storage pool created from one or more PVs. |
| Logical Volume (LV) | Virtual block device created from VG capacity. |

```text
Disk or partition → PV → VG → LV → File system → Mount point
```

## Inspect Storage

```bash
# Show disks, partitions, file systems, and mount points
lsblk -f

# Show LVM summaries
pvs
vgs
lvs

# Show detailed LVM information
pvdisplay
vgdisplay
lvdisplay

# Show file system UUIDs
blkid

# Show mounted file system capacity and sources
df -h
findmnt
```

## Create New LVM Storage

Example: create a 10 GB XFS logical volume from a new empty disk.

```bash
# 1. Confirm the new disk is correct and unused
lsblk -f

# 2. Initialize the disk as an LVM physical volume
pvcreate /dev/sdb

# 3. Create a volume group
vgcreate vgdata /dev/sdb

# 4. Create a logical volume
lvcreate -n lvdata -L 10G vgdata

# 5. Create an XFS file system
mkfs.xfs /dev/vgdata/lvdata

# 6. Create a mount point
mkdir -p /data

# 7. Obtain the UUID
blkid /dev/vgdata/lvdata
```

Add the UUID-based entry to `/etc/fstab`:

```fstab
UUID=<uuid> /data xfs defaults 0 0
```

Validate and mount:

```bash
findmnt --verify --verbose
mount -a
findmnt -M /data
df -h /data
```

## Extend an Existing Logical Volume

Use available free space in the existing volume group:

```bash
# Check free space
vgs
lvs

# Extend the LV by 5 GB and grow the file system
lvextend -L +5G -r /dev/<vg-name>/<lv-name>

# Extend the LV using all remaining VG free space
lvextend -l +100%FREE -r /dev/<vg-name>/<lv-name>

# Verify
lvs
df -h <mount-point>
```

| Option | Purpose |
|---|---|
| `-r` | Resize the file system after resizing the logical volume. |
| `-L` | Specify an absolute size or increase, such as `+5G`. |
| `-l` | Specify extents or a percentage, such as `+100%FREE`. |

> **Tip:** Use `-r` with `lvextend` when increasing an LV with an XFS or ext4 file system.

## Extend a VMware VMDK Backing an Existing PV

After expanding a VMDK in vSphere, identify the physical disk that backs the target logical volume, rescan the disk, expand the PV, then extend the LV and file system.

### Identify the Backing Disk

Trace the mount point to its logical volume, physical volume, and parent disk:

```bash
# Identify the source device for the affected mount point
findmnt -no SOURCE <mount-point>

# Identify the LV and backing PV device or partition
lvs -o lv_path,vg_name,devices

# Confirm PV size and free space
pvs -o pv_name,vg_name,pv_size,pv_free

# Identify the parent disk of the PV
lsblk -o NAME,PKNAME,SIZE,TYPE,MOUNTPOINTS
```

For example, if `lvs` shows the LV uses `/dev/sda2`, rescan the parent disk `sda`, not the partition `sda2`.

### Rescan and Expand Storage

```bash
# Rescan the parent VMware SCSI disk
echo 1 > /sys/class/block/<disk>/device/rescan

# Verify the updated disk size
lsblk
```

If the PV uses the entire disk:

```bash
pvresize /dev/<disk>
```

If the PV uses a partition, expand the partition using the approved partition-management procedure, then re-read the partition table and resize the PV:

```bash
# Re-read the updated partition table
partprobe /dev/<disk>

# Expand the PV after the partition has been extended
pvresize /dev/<disk-partition>
```

Confirm available VG capacity:

```bash
pvs
vgs
```

Extend the logical volume and file system:

```bash
lvextend -l +100%FREE -r /dev/<vg-name>/<lv-name>
df -h <mount-point>
```

> **Note:** `<disk>` is the parent disk name, such as `sda`, `sdb`, or `vda`. `<disk-partition>` is the LVM PV path, such as `/dev/sda2`.
>
> If the PV uses a partition, expanding the VMDK alone does not make new space available to LVM. Extend the partition before running `pvresize`.

## Add a New VMware Disk to an Existing VG

After adding a new disk in vSphere, verify that RHEL detects it:

```bash
lsblk -f
```

If the disk does not appear, rescan SCSI hosts:

```bash
for host in /sys/class/scsi_host/host*; do
    echo "- - -" > "${host}/scan"
done

lsblk -f
```

Initialize the new disk and extend the existing VG:

```bash
# Initialize the new disk as a PV
pvcreate /dev/sdc

# Add the PV to the existing VG
vgextend <vg-name> /dev/sdc

# Verify free space
pvs
vgs
```

Extend an existing LV:

```bash
lvextend -l +100%FREE -r /dev/<vg-name>/<lv-name>
```

Or create a new LV:

```bash
lvcreate -n lvdata2 -L 20G <vg-name>
mkfs.xfs /dev/<vg-name>/lvdata2
```

## Common LVM Commands

```bash
# Physical volumes
pvcreate /dev/sdb
pvresize /dev/sda2
pvs
pvdisplay
pvremove /dev/sdb

# Volume groups
vgcreate vgdata /dev/sdb
vgextend vgdata /dev/sdc
vgreduce vgdata /dev/sdc
vgs
vgdisplay
vgremove vgdata

# Logical volumes
lvcreate -n lvdata -L 10G vgdata
lvcreate -n lvdata -l 50%FREE vgdata
lvcreate -n lvdata -l 100%FREE vgdata
lvextend -L +5G -r /dev/vgdata/lvdata
lvextend -l +100%FREE -r /dev/vgdata/lvdata
lvs
lvdisplay
lvremove /dev/vgdata/lvdata
```

{: .warning }
> `pvremove`, `vgremove`, and `lvremove` destroy LVM metadata or logical volumes.
>
> Before `pvremove`, remove the PV from its volume group with `vgreduce <vg-name> <pv-path>`. Before `vgremove`, remove or deactivate all logical volumes in that VG. Confirm targets are unused, unmounted, and no longer required.

## File Systems

| Type | Notes |
|---|---|
| `xfs` | Default RHEL file system; can grow but cannot shrink. |
| `ext4` | Can grow and shrink; shrinking requires an offline procedure. |
| `swap` | Swap space for virtual memory. |
| `tmpfs` | Temporary memory-backed file system. |

```bash
# Create file systems
mkfs.xfs /dev/<vg-name>/<lv-name>
mkfs.ext4 /dev/<vg-name>/<lv-name>
mkswap /dev/<vg-name>/<swap-lv>
```

{: .warning }
> `mkfs.xfs`, `mkfs.ext4`, and `mkswap` overwrite existing file-system metadata. Verify the target with `lsblk -f`, `pvs`, `vgs`, and `lvs` before running them.

## Mounting and `/etc/fstab`

### File System Logical Volumes

Use these commands for an LV formatted with a file system, such as XFS or ext4.

```bash
# Temporarily mount a file system
mount /dev/<vg-name>/<lv-name> <mount-point>

# Unmount a file system
umount <mount-point>

# Verify mounted file systems
findmnt
df -h
```

Add persistent file-system mounts to `/etc/fstab`:

```fstab
# XFS logical volume
UUID=<uuid> /data xfs defaults 0 0

# ext4 logical volume
UUID=<uuid> /data ext4 defaults 0 2
```

### Swap Logical Volumes

Swap is not mounted with `mount`. Create, activate, and persist it separately.

```bash
# Create swap metadata on a new logical volume
mkswap /dev/<vg-name>/<swap-lv>

# Display the swap UUID
lsblk -no UUID /dev/<vg-name>/<swap-lv>

# Activate the swap LV immediately
swapon -v /dev/<vg-name>/<swap-lv>

# Verify active swap
swapon --show
free -h
```

Add persistent swap activation to `/etc/fstab`:

```fstab
UUID=<uuid> none swap defaults 0 0
```

To remove swap:

```bash
# Disable the active swap LV
swapoff -v /dev/<vg-name>/<swap-lv>

# Remove the corresponding /etc/fstab entry
vi /etc/fstab

# Verify active swap
swapon --show
```

{: .warning }
> Before running `swapoff`, confirm sufficient available RAM. Disabling active swap can cause memory pressure or trigger the OOM killer if the system cannot move swapped pages back into memory.

### `/etc/fstab` Reference

| File System Type | Example Entry |
|---|---|
| XFS | `UUID=<uuid> /data xfs defaults 0 0` |
| ext4 | `UUID=<uuid> /data ext4 defaults 0 2` |
| Swap | `UUID=<uuid> none swap defaults 0 0` |

Validate persistent storage changes before rebooting:

```bash
findmnt --verify --verbose
mount -a
swapon -a
findmnt
swapon --show
```

{: .warning }
> `mkswap` overwrites existing file-system metadata. Confirm the target logical volume before running it.
>
> Test `/etc/fstab` with `findmnt --verify --verbose`, `mount -a`, and `swapon -a` before rebooting.

## Important Tips

- Run `pvcreate` before `vgcreate` or `vgextend`.
- Use UUIDs in `/etc/fstab` for persistent mounts and swap.
- Confirm available VG capacity with `vgs` before extending an LV.
- Use `lvextend -r` to grow the LV and supported file system together.
- Expand a VMware-backed PV partition before running `pvresize` when the PV does not occupy the full disk.
- XFS can grow but cannot shrink.
- Swap uses `mkswap`, `swapon`, `swapoff`, and `/etc/fstab`; do not use `mount` or `umount`.
- Use `lsblk -f`, `pvs`, `vgs`, `lvs`, and `findmnt` to verify targets before destructive actions.

## References

- [Red Hat Enterprise Linux 10: Configuring and managing logical volumes](https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/10/html/configuring_and_managing_logical_volumes/)
- [Red Hat Enterprise Linux 10: Managing file systems](https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/10/html/managing_file_systems/)
- [Red Hat Enterprise Linux 10: Getting started with swap](https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/10/html/managing_storage_devices/getting-started-with-swap)
- `man lvm`
- `man pvcreate`
- `man pvresize`
- `man vgcreate`
- `man vgextend`
- `man vgreduce`
- `man lvcreate`
- `man lvextend`
- `man mkfs.xfs`
- `man mkfs.ext4`
- `man mkswap`
- `man swapon`
- `man swapoff`
- `man fstab`
- `man findmnt`

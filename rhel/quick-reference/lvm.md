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
> **Administrative workflow:** Run storage changes from the root shell after `sudo -i`.

{: .warning }
> LVM, partitioning, formatting, swap, and `/etc/fstab` changes can cause data loss or boot failures. Verify every target disk, partition, PV, VG, LV, file system, and mount point before changing storage.

## LVM Layers

| Layer | Description |
|---|---|
| Physical Volume (PV) | Disk or partition initialized for LVM. |
| Volume Group (VG) | Storage pool created from one or more PVs. |
| Logical Volume (LV) | Virtual block device allocated from VG capacity. |

Storage stacks in order: Disk or partition → PV → VG → LV → File system → Mount point.

## Inspect Storage

| Task | Command |
|---|---|
| List disks, partitions, file systems, and mount points | `lsblk -f` |
| Summarize PVs, VGs, and LVs | `pvs`; `vgs`; `lvs` |
| Detailed PV, VG, and LV properties | `pvdisplay`; `vgdisplay`; `lvdisplay` |
| Show block device UUIDs and types | `blkid` |
| Show mounted capacity and sources | `df -h`; `findmnt` |

## Create New LVM Storage

Example: create a 10 GB XFS LV from a new, empty disk.

```bash
# Verify the correct unused disk
lsblk -f

# Create PV, VG, and LV
pvcreate /dev/sdb
vgcreate vgdata /dev/sdb
lvcreate -n lvdata -L 10G vgdata

# Format and prepare mount point
mkfs.xfs /dev/vgdata/lvdata
mkdir -p /data
blkid /dev/vgdata/lvdata
```

Add the returned UUID to `/etc/fstab`:

```fstab
UUID=<uuid> /data xfs defaults 0 0
```

Validate and mount:

```bash
# Validate /etc/fstab, mount, and verify
findmnt --verify --verbose
mount -a
findmnt -M /data
df -h /data
```

## Extend an Existing LV

```bash
# Confirm VG free space
vgs
lvs

# Add 5 GB and grow the file system
lvextend -L +5G -r /dev/<vg-name>/<lv-name>

# Use all remaining VG space and grow the file system
lvextend -l +100%FREE -r /dev/<vg-name>/<lv-name>

# Verify
lvs
df -h <mount-point>
```

| Option | Purpose |
|---|---|
| `-r` | Resize supported file system after LV resize. |
| `-L` | Absolute size or increment, such as `+5G`. |
| `-l` | Extents or percentage, such as `+100%FREE`. |

> **Tip:** Use `lvextend -r` when growing XFS or ext4 LVs.

## Expand a VMware VMDK Backing an Existing PV

After expanding a VMDK in vSphere, identify the backing disk, rescan it, expand the PV, then grow the LV and file system.

### Identify the Backing Disk

```bash
# Mount source
findmnt -no SOURCE <mount-point>

# LV, VG, and backing PV
lvs -o lv_path,vg_name,devices

# PV capacity and free space
pvs -o pv_name,vg_name,pv_size,pv_free

# Parent disk
lsblk -o NAME,PKNAME,SIZE,TYPE,MOUNTPOINTS
```

If `lvs` shows `/dev/sda2`, rescan parent disk `sda`, not partition `sda2`.

### Rescan and Resize

```bash
# Rescan the parent VMware SCSI disk
echo 1 > /sys/class/block/<disk>/device/rescan

# Confirm updated disk size
lsblk
```

If the PV uses the entire disk:

```bash
pvresize /dev/<disk>
```

If the PV uses a partition, confirm the partition is the last one on the disk with unallocated space immediately after it (`parted /dev/<disk> unit s print free`), then split the PV path into the parent disk and trailing partition number (separated by a space) for `growpart`:

| PV path (`pvs` / `lvs`) | Parent disk | Partition number | `growpart` command |
|---|---|---|---|
| `/dev/sda2` | `/dev/sda` | `2` | `growpart /dev/sda 2` |
| `/dev/nvme0n1p3` | `/dev/nvme0n1` | `3` | `growpart /dev/nvme0n1 3` |

```bash
# Install growpart from standard RHEL repositories if not already present
dnf install cloud-utils-growpart

# Confirm free space sits immediately after the target partition
parted /dev/<disk> unit s print free

# Dry run, then expand the partition (space between disk and partition number)
growpart --dry-run /dev/<disk> <partition-number>
growpart /dev/<disk> <partition-number>

# Reload partition table and resize PV
partprobe /dev/<disk>
pvresize /dev/<disk-partition>
```

{: .note }
> `growpart` requires contiguous unallocated space immediately after the target partition. If another partition follows it, use an approved partition-management procedure before running `pvresize`.

```bash
# Verify updated PV/VG space, extend LV, and confirm capacity
pvs
vgs

lvextend -l +100%FREE -r /dev/<vg-name>/<lv-name>
df -h <mount-point>
```

> `<disk>` is a parent disk name, such as `sda` or `sdb`; `<disk-partition>` is the partition name, such as `sda2` or `nvme0n1p3`.
>
> Expanding a VMDK does not provide new LVM space when the PV uses a partition. Expand the partition before `pvresize`.

## Add a VMware Disk to an Existing VG

```bash
# Confirm RHEL detects the disk
lsblk -f

# If absent, rescan all SCSI hosts
for host in /sys/class/scsi_host/host*; do
    echo "- - -" > "${host}/scan"
done

lsblk -f

# Initialize disk and add to existing VG
pvcreate /dev/sdc
vgextend <vg-name> /dev/sdc

# Verify capacity
pvs
vgs
```

Extend an LV:

```bash
lvextend -l +100%FREE -r /dev/<vg-name>/<lv-name>
```

Or create a new one:

```bash
# Create a new LV and format with XFS
lvcreate -n lvdata2 -L 20G <vg-name>
mkfs.xfs /dev/<vg-name>/lvdata2
```

## Common LVM Commands

| Layer | Task | Command |
|---|---|---|
| PV | Initialize a PV | `pvcreate <device>` |
| PV | Resize a PV after disk/partition expansion | `pvresize <device>` |
| PV | List / inspect PVs | `pvs`; `pvdisplay` |
| PV | Remove PV metadata | `pvremove <device>` |
| VG | Create a VG | `vgcreate <vg-name> <pv-path>` |
| VG | Add / remove a PV from a VG | `vgextend <vg-name> <pv-path>`; `vgreduce <vg-name> <pv-path>` |
| VG | List / inspect VGs | `vgs`; `vgdisplay` |
| VG | Remove a VG | `vgremove <vg-name>` |
| LV | Create a fixed-size LV | `lvcreate -n <lv-name> -L <size> <vg-name>` |
| LV | Create an LV using percentage of free VG space | `lvcreate -n <lv-name> -l 100%FREE <vg-name>` |
| LV | Extend an LV and resize its file system | `lvextend -L +<size> -r /dev/<vg-name>/<lv-name>` |
| LV | Extend an LV to all free VG space and resize | `lvextend -l +100%FREE -r /dev/<vg-name>/<lv-name>` |
| LV | List / inspect LVs | `lvs`; `lvdisplay` |
| LV | Remove an LV | `lvremove /dev/<vg-name>/<lv-name>` |

{: .warning }
> `pvremove`, `vgremove`, and `lvremove` destroy LVM metadata or LVs.
>
> Before `pvremove`, remove the PV from its VG with `vgreduce <vg-name> <pv-path>`. Before `vgremove`, remove or deactivate every LV in the VG. Confirm targets are unused, unmounted, and no longer required.

## File Systems

| Type | Notes |
|---|---|
| `xfs` | Default RHEL file system; grows but cannot shrink. |
| `ext4` | Grows and shrinks; shrinking requires an offline procedure. |
| `swap` | Virtual-memory swap space. |
| `tmpfs` | Temporary memory-backed file system. |

```bash
# Format LVs as XFS, ext4, or swap
mkfs.xfs /dev/<vg-name>/<lv-name>
mkfs.ext4 /dev/<vg-name>/<lv-name>
mkswap /dev/<vg-name>/<swap-lv>
```

{: .warning }
> `mkfs.xfs`, `mkfs.ext4`, and `mkswap` overwrite existing file-system metadata. Confirm targets with `lsblk -f`, `pvs`, `vgs`, and `lvs` first.

## Mount LVs and Configure `/etc/fstab`

### File-System LVs

```bash
# Mount, unmount, and verify
mount /dev/<vg-name>/<lv-name> <mount-point>
umount <mount-point>

findmnt
df -h
```

```fstab
# XFS
UUID=<uuid> /data xfs defaults 0 0

# ext4
UUID=<uuid> /data ext4 defaults 0 2
```

### Swap LVs

Swap is not mounted with `mount`.

```bash
# Create and activate swap
mkswap /dev/<vg-name>/<swap-lv>
lsblk -no UUID /dev/<vg-name>/<swap-lv>
swapon -v /dev/<vg-name>/<swap-lv>

# Verify
swapon --show
free -h
```

```fstab
UUID=<uuid> none swap defaults 0 0
```

Remove swap:

```bash
# Disable swap, remove /etc/fstab entry, and verify
swapoff -v /dev/<vg-name>/<swap-lv>
vi /etc/fstab
swapon --show
```

{: .warning }
> Before `swapoff`, confirm sufficient available RAM. Disabling active swap can cause memory pressure or invoke the OOM killer if swapped pages cannot return to RAM.

### `/etc/fstab` Validation

| Type | Example entry |
|---|---|
| XFS | `UUID=<uuid> /data xfs defaults 0 0` |
| ext4 | `UUID=<uuid> /data ext4 defaults 0 2` |
| Swap | `UUID=<uuid> none swap defaults 0 0` |

```bash
# Validate /etc/fstab, test mounts/swap, and verify active state
findmnt --verify --verbose
mount -a
swapon -a
findmnt
swapon --show
```

{: .warning }
> Test persistent mounts and swap with `findmnt --verify --verbose`, `mount -a`, and `swapon -a` before rebooting.

## Important Tips

- Run `pvcreate` before `vgcreate` or `vgextend`.
- Use UUIDs for persistent file-system and swap entries.
- Confirm free VG capacity with `vgs` before extending an LV.
- Use `lvextend -r` to grow supported LVs and file systems together.
- Expand VMware PV partitions before `pvresize` when the PV does not use the full disk.
- XFS can grow but cannot shrink.
- Swap uses `mkswap`, `swapon`, `swapoff`, and `/etc/fstab`; do not use `mount` or `umount`.
- Verify targets before destructive actions with `lsblk -f`, `pvs`, `vgs`, `lvs`, and `findmnt`.

## References

| Topic | Reference |
|---|---|
| Configuring and managing logical volumes | [Red Hat Enterprise Linux 10: Configuring and managing logical volumes](https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/10/html/configuring_and_managing_logical_volumes/) |
| Managing file systems | [Red Hat Enterprise Linux 10: Managing file systems](https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/10/html/managing_file_systems/) |
| Getting started with swap | [Red Hat Enterprise Linux 10: Getting started with swap](https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/10/html/managing_storage_devices/getting-started-with-swap) |
| LVM overview | `man lvm` |
| Physical volumes | `man pvcreate`; `man pvresize` |
| Volume groups | `man vgcreate`; `man vgextend`; `man vgreduce` |
| Logical volumes | `man lvcreate`; `man lvextend` |
| File systems | `man mkfs.xfs`; `man mkfs.ext4`; `man mkswap` |
| Swap activation | `man swapon`; `man swapoff` |
| Mount table and verification | `man fstab`; `man findmnt` |

---
layout: default
title: Migrate Application Data to a New Disk
parent: RHEL
nav_order: 10
permalink: /rhel/migrate-data-to-new-disk/
---

# Migrate Application Data to a New Disk (LVM)

Move a growing application data directory (such as `/elasticsearch_storage`) off a filling root disk onto a new VMware virtual disk using LVM and XFS, while preserving file ownership, permissions, ACLs, and SELinux contexts.

> **Scope:** RHEL 8–10 systems using LVM, XFS, `rsync`, and `systemd`.  
> **Workflow:** Run all storage commands from the root shell after `sudo -i`.  
> **LVM reference:** For general LVM commands and resizing existing VMDKs, see [LVM]({{ '/rhel/quick-reference/lvm/' | relative_url }}).

{: .warning }
> Verify the new disk name with `lsblk` before running `pvcreate` or `mkfs.xfs`. Running `pvcreate` or `mkfs.xfs` against an existing disk destroys data.

---

## 1. Identify the New Disk

After adding the new virtual disk in VMware, confirm the kernel sees it and verify it has no existing partitions or filesystems:

```bash
lsblk -f
```

If the new disk does not appear immediately without rebooting, rescan the SCSI host:

```bash
for host in /sys/class/scsi_host/host*/scan; do echo "- - -" > "$host"; done
lsblk -f
```

Assume the new unused disk is `/dev/sdb` in the steps below.

---

## 2. Create the LVM Volume and XFS Filesystem

Create the physical volume, volume group (`elastic`), logical volume (`data`), and XFS filesystem:

```bash
pvcreate /dev/sdb
vgcreate elastic /dev/sdb
lvcreate -n data -l 100%FREE elastic

lvs
mkfs.xfs /dev/mapper/elastic-data
```

---

## 3. Mount Temporarily and Run Initial Warm Copy

Mount the new logical volume to a temporary directory and run an initial `rsync` while Elasticsearch is still running to copy the bulk of the data without downtime:

```bash
mkdir -p /tmp/elastic
mount /dev/mapper/elastic-data /tmp/elastic

rsync -aHAXv --progress /elasticsearch_storage/ /tmp/elastic/
```

{: .important }
> Keep the trailing slash on `/elasticsearch_storage/` so the contents are copied directly into `/tmp/elastic/` rather than creating `/tmp/elastic/elasticsearch_storage/`.

---

## 4. Stop the Application and Run Final Delta Sync

Stop Elasticsearch briefly so the source data is quiescent, then run a second `rsync` with `--delete` to pick up final changes and remove any Lucene segment files that were merged or deleted during the first pass:

```bash
systemctl stop elasticsearch

rsync -aHAXv --delete --progress /elasticsearch_storage/ /tmp/elastic/
```

Verify that ownership, permissions, and SELinux labels match:

```bash
ls -laZ /elasticsearch_storage
ls -laZ /tmp/elastic
```

---

## 5. Swap Mount Points and Persist in `/etc/fstab`

Unmount the temporary path, rename the original directory on the root disk (so you can safely fall back if needed before deleting it), create the new mount point, and match its ownership and SELinux context:

```bash
umount /tmp/elastic
rmdir /tmp/elastic

mv /elasticsearch_storage /elasticsearch_storage.old
mkdir -p /elasticsearch_storage
chown --reference=/elasticsearch_storage.old /elasticsearch_storage
chmod --reference=/elasticsearch_storage.old /elasticsearch_storage
chcon --reference=/elasticsearch_storage.old /elasticsearch_storage
```

Add the persistent mount to `/etc/fstab` (you can use `/dev/mapper/elastic-data` or `UUID=<uuid>` from `blkid /dev/mapper/elastic-data`):

```fstab
/dev/mapper/elastic-data  /elasticsearch_storage  xfs  defaults  0 0
```

Reload `systemd` mount units, validate `/etc/fstab`, and mount:

```bash
systemctl daemon-reload
findmnt --verify --verbose
mount -a

findmnt -M /elasticsearch_storage
df -h /elasticsearch_storage
```

---

## 6. Restart the Service and Remove the Old Data

Start Elasticsearch so it opens its indices and handles on the new disk, then verify service health:

```bash
systemctl start elasticsearch
systemctl status elasticsearch --no-pager
```

Once you confirm Elasticsearch is healthy and serving requests from the new filesystem, remove the old copy from the primary disk to reclaim root space:

```bash
rm -rf /elasticsearch_storage.old
df -h / /elasticsearch_storage
```

{: .warning }
> Do **not** skip renaming or removing `/elasticsearch_storage.old`. If you mount `/dev/mapper/elastic-data` directly over a non-empty `/elasticsearch_storage` directory, the old files remain hidden underneath on the primary disk and continue consuming space.

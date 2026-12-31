---
layout: default
title: Move Satellite Pulp Storage to NFS
parent: RHEL
nav_order: 7
permalink: /rhel/satellite-pulp-nfs-migration/
---

# Move Red Hat Satellite Pulp Storage to NFS

Migrate Red Hat Satellite's `/var/lib/pulp` content directory (for example, 1.5 TB of synced RPMs and metadata) off a full local disk onto an NFS share across **RHEL 8–10**, using a two-pass `rsync` to minimize Satellite downtime.

> **Scope:** Red Hat Satellite / Capsule servers on RHEL 8–10 (Pulp 3 under `/var/lib/pulp`).  
> **Workflow:** Run all commands from the root shell after `sudo -i`, inside a `tmux` session.  
> **Maintenance rule:** Always use `satellite-maintain` to stop, start, and health-check Satellite services.

{: .warning }
> **Block storage vs. NFS:** Red Hat generally recommends block storage (LVM on VMDK/SAN) for `/var/lib/pulp` when available for best sync performance. If you use NFS, use **NFSv4.1+** with `hard` mounts, low-latency storage, and `no_root_squash` (or matching `pulp` permissions). **Never** place `/var/lib/pgsql` (PostgreSQL) on NFS.

---

## 1. Required Ports and Firewall Rules

Use **NFSv4 / NFSv4.1+** whenever possible—it requires only a single TCP port (`2049`), avoiding `rpcbind` and dynamic ports across RHEL 8–10 firewalls.

| Protocol | Ports | Required On | Notes |
|---|---|---|---|
| **NFSv4 / v4.1 / v4.2 (Recommended)** | **TCP `2049`** | NFS server (inbound) / Satellite (outbound) | Single port; no `rpcbind` or `mountd` needed. |
| **NFSv3 (Legacy fallback)** | **TCP/UDP `111` (`rpcbind`), `2049` (`nfs`), `20048` (`mountd`)** | NFS server (inbound) / Satellite (outbound) | Also requires static `statd`/`nlockmgr` ports if file locking is enabled. |

If the NFS server is a RHEL 8–10 host using `firewalld`:

```bash
# NFSv4 only
firewall-cmd --permanent --add-service=nfs
firewall-cmd --reload

# Add these only if legacy NFSv3 is required
firewall-cmd --permanent --add-service=rpc-bind --add-service=mountd
firewall-cmd --reload
```

On the Satellite server, verify outbound connectivity to TCP `2049` before proceeding:

```bash
nc -z -v -w 5 <nfs-server> 2049
```

---

## 2. NFS Server Export and SELinux Requirements

1. **Export options on the NFS server:** Ensure the export allows the Satellite server read/write access without squashing `root` or `pulp` ownership (`rw,sync,no_root_squash`).
2. **SELinux on the Satellite server (RHEL 8–10):** Standard NFS mounts do not store local XFS/ext4 `security.selinux` extended attributes (unless using NFSv4.2 with `security_label`). Without labeled NFSv4.2, files on the NFS mount appear as `nfs_t`, and SELinux will block Apache (`httpd_t`) and Pulp from serving content until you enable `httpd_use_nfs`:

```bash
setsebool -P httpd_use_nfs on
```

---

## 3. Install `nfs-utils` and Mount Temporarily

Install the NFS client utilities on the Satellite server (if not already present) and test-mount the share to a temporary directory:

```bash
dnf install -y nfs-utils

mkdir -p /mnt/pulp-nfs
mount -t nfs4 -o rw,hard,noatime <nfs-server>:/<export-path> /mnt/pulp-nfs
df -h /mnt/pulp-nfs
```

Check current `/var/lib/pulp` size and `pulp` user ownership before copying:

```bash
du -sh /var/lib/pulp
id pulp
```

---

## 4. Two-Pass `rsync` Migration

### Pass 1: Initial Warm Copy (Satellite Running)

Run the first `rsync` while Satellite remains online to copy the bulk of the 1.5 TB dataset without downtime:

```bash
tmux new -s pulp-migration
rsync -aHAv --progress /var/lib/pulp/ /mnt/pulp-nfs/
```

{: .note }
> `-X` (`--xattrs`) is omitted here because standard NFSv4 mounts do not support writing local `security.selinux` xattrs and will emit warnings. If your NFS server exports NFSv4.2 with `security_label`, you can include `-X` (`-aHAXv`). Keep the trailing slash on `/var/lib/pulp/`.

### Pass 2: Stop Satellite and Run Final Delta Sync

Stop Satellite services so `/var/lib/pulp` is quiescent, then run a second `rsync` with `--delete` to sync any packages added during Pass 1 and remove stale temporary/deleted files:

```bash
satellite-maintain service stop

rsync -aHAv --delete --progress /var/lib/pulp/ /mnt/pulp-nfs/
```

---

## 5. Swap Mount Points and Persist in `/etc/fstab`

Unmount the temporary path, rename the original `/var/lib/pulp` directory (keeping it as a temporary fallback until Satellite is verified), and recreate the empty mount point with matching ownership and permissions:

```bash
umount /mnt/pulp-nfs
rmdir /mnt/pulp-nfs

mv /var/lib/pulp /var/lib/pulp.old
mkdir -p /var/lib/pulp
chown --reference=/var/lib/pulp.old /var/lib/pulp
chmod --reference=/var/lib/pulp.old /var/lib/pulp
```

Add the persistent NFSv4 mount to `/etc/fstab`. Include `_netdev` and `x-systemd.requires=network-online.target` so `systemd` waits for the network before mounting `/var/lib/pulp` at boot:

```fstab
<nfs-server>:/<export-path>  /var/lib/pulp  nfs4  defaults,_netdev,hard,noatime,x-systemd.requires=network-online.target  0 0
```

Reload `systemd`, validate `/etc/fstab`, and mount:

```bash
systemctl daemon-reload
findmnt --verify --verbose
mount -a

findmnt -M /var/lib/pulp
df -h /var/lib/pulp
ls -laZ /var/lib/pulp
```

---

## 6. Start Satellite, Verify, and Reclaim Local Space

Confirm the SELinux boolean is enabled, start Satellite services, and run a health check:

```bash
setsebool -P httpd_use_nfs on
satellite-maintain service start
satellite-maintain health check
```

Test downloading package metadata or syncing a small repository to confirm Pulp and Apache (`httpd`) can read and write to `/var/lib/pulp` on the NFS share.

Once Satellite is confirmed healthy, remove `/var/lib/pulp.old` to reclaim the 1.5 TB on the local disk:

```bash
rm -rf /var/lib/pulp.old
df -h / /var/lib/pulp
```

{: .warning }
> Do **not** skip renaming or removing `/var/lib/pulp.old`. Mounting NFS over a non-empty `/var/lib/pulp` directory leaves the old 1.5 TB hidden underneath on the local disk, still consuming space.

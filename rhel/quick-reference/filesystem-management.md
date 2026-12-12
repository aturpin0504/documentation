---
layout: default
title: File System Management
parent: Quick Reference
grand_parent: RHEL
nav_order: 2
---

# File System Management

File-system hierarchy, storage inspection, mounting, navigation, permissions, SELinux contexts, searching, links, archiving, and compression for RHEL.

> **Scope:** RHEL 8–10 systems using Bash.  
> **Administrative workflow:** Authorized administrators begin administrative work with `sudo -i`. Unless noted otherwise, state-changing commands run from the resulting root shell.  
> **Content source:** Managed systems use approved repositories synchronized through Satellite or another approved internal source. Do not assume direct internet access.

## RHEL File System Hierarchy

| Directory | Purpose |
|---|---|
| `/` | Root of the file-system hierarchy. |
| `/boot` | Kernel, `initramfs`, bootloader, and related boot files. |
| `/boot/efi` | Common UEFI EFI System Partition mount point. |
| `/dev` | Device files, including disks, terminals, `/dev/null`, and `/dev/urandom`. |
| `/etc` | System-wide configuration. |
| `/home` | Standard user home directories. |
| `/root` | `root` user's home directory. |
| `/media` | Temporary removable-media mount points. |
| `/mnt` | Temporary manually mounted file systems. |
| `/opt` | Optional or third-party software. |
| `/proc` | Virtual file system exposing kernel and process state. |
| `/run` | Runtime data since boot, including PID files and sockets; typically `tmpfs`. |
| `/srv` | Data for services provided by the system, such as web or FTP services. |
| `/sys` | Virtual file system exposing hardware and kernel-subsystem information. |
| `/tmp` | Temporary files; cleanup follows system configuration and `systemd-tmpfiles` policy. |
| `/usr` | User/admin binaries, libraries, and program files. On RHEL 8–10, `/bin`, `/sbin`, `/lib`, and `/lib64` commonly link into `/usr`. |
| `/var` | Variable data, including logs, caches, spool files, databases, and `/var/tmp`. |

## Disk Usage

Use `df` for file-system capacity and free space; use `du` to locate space-consuming files or directories.

| Task | Command |
|---|---|
| Show mounted file-system usage | `df -h` |
| Show usage and file-system types | `df -Th` |
| Show directory total size | `du -sh <directory>` |
| Stay on the current file system | `du -xsh <directory>` |
| Size immediate subdirectories | `du -sh -- */` |
| Sort first-level subdirectories by size | <code>du -xsh /var/* &#124; sort -h</code> |
| Find ten largest files and directories | <code>du -xah /var &#124; sort -h &#124; tail -n 10</code> |

Examples:

```bash
du -sh .
du -sh /var/log
du -xsh /var/* | sort -h
```

{: .important }
> Use `df -h` to identify a full file system, then use `du -xsh <mount-point>` and `du -xsh <mount-point>/*` to identify consumers. `-x` prevents `du` from crossing into mounted file systems below the target path.

## Mounting, Unmounting, and `/etc/fstab`

A **mount point** is the directory where Linux attaches a file system to the existing directory tree. Before mounting, `/mnt/data` is an ordinary directory in `/`; after mounting `/dev/sdb1` there, it is the access point for that file system.

| Task | Command or configuration |
|---|---|
| View block devices, file systems, UUIDs, and mount points | `lsblk -f` |
| List mounted file systems | `findmnt` |
| Show the file system containing a path | `findmnt -T /home` |
| Verify an exact mount point | `findmnt -M /mnt/data` |
| Display mount options | `findmnt -o TARGET,SOURCE,FSTYPE,OPTIONS` |
| Create a mount point | `mkdir -p /mnt/data` |
| Temporarily mount a device | `mount /dev/sdb1 /mnt/data` |
| Unmount by mount point | `umount /mnt/data` |
| Unmount by source device | `umount /dev/sdb1` |
| Define a persistent mount | Add `UUID=<uuid> /mnt/data <fstype> defaults 0 0` to `/etc/fstab` |
| Validate `/etc/fstab` | `findmnt --verify --verbose` |
| Reload systemd mount units after editing `/etc/fstab` | `systemctl daemon-reload` |
| Mount applicable `/etc/fstab` entries | `mount -a` |

### `findmnt -T` and `findmnt -M`

| Question | Command | Meaning |
|---|---|---|
| Which file system contains this path? | `findmnt -T /mnt/data` | Shows the file system containing `/mnt/data`; if it is an ordinary directory, this may be `/`. |
| Is this directory itself a mount point? | `findmnt -M /mnt/data` | Shows output only when `/mnt/data` itself is mounted. |
| What is mounted there? | `findmnt -M /mnt/data -o TARGET,SOURCE,FSTYPE,OPTIONS` | Shows target, source, type, and options. |

| Condition | `findmnt -T /mnt/data` | `findmnt -M /mnt/data` |
|---|---|---|
| `/mnt/data` is an ordinary directory under `/` | Shows `/` | No result |
| `/dev/sdb1` is mounted on `/mnt/data` | Shows `/dev/sdb1` on `/mnt/data` | Shows `/dev/sdb1` on `/mnt/data` |

{: .warning }
> **Verify before mounting:** Run `findmnt -M /mnt/data`. If it returns mount information, something is already mounted there; do not mount over it unless intentional and approved. Mounting over a directory hides, but does not delete, its existing contents until unmounted.

### Temporary Device Mounts

| Step | Task | Command |
|---|---|---|
| 1 | Identify device, type, and UUID | `lsblk -f` |
| 2 | Create mount point if needed | `mkdir -p /mnt/data` |
| 3 | Confirm it is not already mounted | `findmnt -M /mnt/data` |
| 4 | Mount the device | `mount /dev/sdb1 /mnt/data` |
| 5 | Confirm source, type, and options | `findmnt -M /mnt/data -o TARGET,SOURCE,FSTYPE,OPTIONS` |
| 6 | Confirm space | `df -h /mnt/data` |
| 7 | Unmount when finished | `umount /mnt/data` |

Temporary mounts do not persist across reboot unless configured in `/etc/fstab`.

### Persistent `/etc/fstab` Mounts

Use UUIDs rather than `/dev/sdX` paths; device names can change when storage is added, removed, or detected in a different order.

```bash
# Identify UUID and file-system type
lsblk -f

# Create mount point and back up fstab
mkdir -p /mnt/data
cp -a /etc/fstab /etc/fstab.$(date +%Y%m%d-%H%M%S)

# Add the persistent mount
vi /etc/fstab
```

Example entry:

```fstab
UUID=<uuid> /mnt/data <fstype> defaults 0 0
```

Validate, apply, and verify:

```bash
# Validate fstab, reload systemd units, mount, and verify
findmnt --verify --verbose
systemctl daemon-reload
mount -a
findmnt -M /mnt/data -o TARGET,SOURCE,FSTYPE,OPTIONS
df -h /mnt/data
```

{: .warning }
> **`/etc/fstab` errors can affect boot.** Invalid entries can delay boot or cause emergency mode. Validate with `findmnt --verify --verbose`, test with `mount -a` before rebooting, and retain a known-good backup.

### Temporary Mounts and `tmpfs`

| Type | Description | Example |
|---|---|---|
| Temporary device mount | Disk, partition, USB device, or volume mounted without `/etc/fstab`; does not persist after unmount or reboot. | `mount /dev/sdb1 /mnt/data` |
| Persistent device mount | `/etc/fstab` entry mounts automatically at boot; prefer UUIDs to `/dev/sdX`. | `UUID=<uuid> /mnt/data <fstype> defaults 0 0` |
| `tmpfs` | Memory-backed temporary file system; contents normally disappear at reboot. | `mount -t tmpfs tmpfs /mnt/ramdisk` |

```bash
# Create mount point, mount tmpfs, verify size, and unmount
mkdir -p /mnt/ramdisk
mount -t tmpfs -o size=1G tmpfs /mnt/ramdisk
df -h /mnt/ramdisk
umount /mnt/ramdisk
```

## Security Baseline Partitioning and Mount Options

Mount points and options vary by RHEL version, STIG release, organizational baseline, and system role. Validate the current approved baseline and application requirements before changing `/etc/fstab`. The following are common hardening considerations, not universal requirements.

| Mount Point | Options to evaluate | Considerations |
|---|---|---|
| `/boot` | `nodev,nosuid` | Often separate. |
| `/boot/efi` | `nodev,nosuid,umask=0077,shortname=winnt` | UEFI systems with a FAT-based EFI System Partition. |
| `/home` | `nodev,nosuid,noexec` | Confirm user and application requirements before `noexec`. |
| `/tmp` | `nodev,nosuid,noexec` | Confirm applications do not require direct execution from `/tmp`. |
| `/var` | `nodev` | Often separate. |
| `/var/log` | `nodev,nosuid,noexec` | Often separate to protect log storage. |
| `/var/log/audit` | `nodev,nosuid,noexec` | Often separate for audit records. |
| `/var/tmp` | `nodev,nosuid,noexec` | Confirm temporary-file and application requirements. |
| `/dev/shm` | `nodev,nosuid,noexec` | Confirm applications do not require executable shared memory. |

| Task | Command or configuration |
|---|---|
| View all mount options | `findmnt -o TARGET,SOURCE,FSTYPE,OPTIONS` |
| View options for one path | `findmnt -T /tmp -o TARGET,SOURCE,FSTYPE,OPTIONS` |
| Example persistent `/tmp` entry | `UUID=<uuid> /tmp xfs defaults,nodev,nosuid,noexec 0 0` |

> **Note:** Current RHEL STIG content includes partitioning and mount-option findings. Validate each requirement against the applicable approved benchmark and organizational baseline; do not apply options solely because they appear in a generic example.

## Inspecting and Navigating

| Task | Command |
|---|---|
| Print current directory | `pwd` |
| Display detailed metadata | `stat /etc/hosts` |
| Identify file type by content | `file /usr/bin/passwd` |
| Display SELinux context | `ls -Z /etc/hosts` |
| Display a directory's own SELinux context | `ls -dZ /etc` |
| Display the default SELinux context rule for a path | `matchpathcon /var/www/html/index.html` |
| Change to `root`'s home directory | `cd` |
| Change to a directory | `cd /etc` |
| Change to the parent directory | `cd ..` |
| Change to the previous directory | `cd -` |

## Directory Management and Wildcards

| Task | Command |
|---|---|
| Create a directory | `mkdir newdir` |
| Create parent directories as needed | `mkdir -p parent/child/grandchild` |
| Remove an empty directory | `rmdir directory` |
| Remove a directory recursively | `rm -r directory` |
| Force recursive removal without prompts | `rm -rf directory` |

{: .warning }
> **Use `rm -rf` carefully.** Recursive deletion has no undo. Confirm the current directory, target path, and wildcard expansion. Prefer a review step:
>
> ```bash
> find /path/to/parent -maxdepth 1 -mindepth 1 -print
> ```

| Wildcard | Description | Example |
|---|---|---|
| `*` | Zero or more characters | `*.log` |
| `?` | Exactly one character | `file?.txt` |
| `[auo]` | One character from a set | `gr[auo]p` |
| `[a-e]` | One character from a range | `file[a-e]` |

> **Note:** The shell expands wildcards before most commands run. Quote patterns when a command such as `find` must receive the pattern literally.

## Listing and Managing Files

### `ls`

| Task | Command |
|---|---|
| List contents | `ls` |
| Long listing | `ls -l` |
| Include hidden files | `ls -a` |
| Long listing with hidden files | `ls -la` |
| Human-readable sizes | `ls -lh` |
| Newest first | `ls -lt` |
| Oldest first | `ls -lrt` |
| Largest first | `ls -lS` |
| Recursive listing | `ls -R` |
| List the directory entry itself | `ls -d /etc/` |
| Show SELinux context | `ls -Z` |
| Long, hidden, and SELinux context | `ls -laZ` |

### Create, Copy, Move, and Remove

| Task | Command |
|---|---|
| Create an empty file or update timestamp | `touch newfile` |
| Copy a file | `cp source destination` |
| Copy a directory recursively | `cp -r source_dir destination_dir` |
| Copy recursively and preserve attributes | `cp -a source destination` |
| Copy verbosely | `cp -v source destination` |
| Copy with overwrite prompts | `cp -i source destination` |
| Rename or move | `mv oldname newname` |
| Move to another directory | `mv file1 /tmp/` |
| Remove a file | `rm file1` |
| Remove without prompting | `rm -f file1` |

{: .tip }
> **SELinux contexts with `cp` and `mv`**
>
> - Normal `cp` generally applies the destination directory's expected context.
> - `cp -a` preserves source attributes, including the source SELinux context when possible; it may not match destination policy.
> - Moves within the same file system normally retain the source context.
> - Use `cp -Z` or `mv -Z` to apply the destination's default context.
> - Use `restorecon -v /path/to/file`, or `restorecon -RFv /path/to/directory`, to restore policy-defined contexts.

```bash
# Copy using the web root's default context
cp -Z /tmp/index.html /var/www/html/index.html

# Restore policy-defined labels below the web root
restorecon -RFv /var/www/html
```

## File Search with `find`

Quote wildcard patterns such as `"*.log"` to prevent shell expansion before `find` runs.

| Task | Command |
|---|---|
| Find by name | `find /etc -name "*.conf"` |
| Find by name, case-insensitive | `find /etc -iname "*.conf"` |
| Find files owned by a user or group | `find / -user <username>` / `find / -group <groupname>` |
| Find by UID or GID | `find / -uid <uid>` / `find / -gid <gid>` |
| Find regular files larger than 100 MB | `find /var -type f -size +100M` |
| Find files smaller than 10 KB | `find /path -type f -size -10k` |
| Modified in the last 7 days | `find /path -type f -mtime -7` |
| Modified more than 30 days ago | `find /path -type f -mtime +30` |
| Accessed today | `find /path -type f -atime 0` |
| Find regular files or directories | `find /path -type f` / `find /path -type d` |
| Find files with exact mode `0644` | `find /path -type f -perm 0644` |
| Find SUID files | `find / -xdev -type f -perm -4000` |
| Find SGID files | `find / -xdev -type f -perm -2000` |
| Find world-writable files | `find / -xdev -type f -perm -002` |
| Run a read-only command against matches | `find /var/log -name "*.log" -exec ls -lh {} +` |
| Confirm each action | `find /path -name "*.tmp" -ok rm -- {} \;` |
| Delete matching files | `find /tmp -type f -mtime +30 -delete` |

{: .warning }
> **Destructive `find` actions:** Before `-delete` or `-exec rm`, review the equivalent results:
>
> ```bash
> find /tmp -type f -mtime +30 -print
> ```
>
> Run the command with `-delete` only after review and authorization.

## Hard and Symbolic Links

| Task | Command |
|---|---|
| Create a hard link | `ln /path/to/target /path/to/hardlink` |
| Create a symbolic link | `ln -s /path/to/target /path/to/symlink` |
| Remove a link | `rm link` |
| Inspect link target and metadata | `ls -l link` |
| Display a symbolic link's stored path | `readlink link` |
| Resolve to a canonical path | `readlink -f link` |

| Feature | Hard Link: `ln` | Symbolic Link: `ln -s` |
|---|---|---|
| Points to | Same inode and file data | File-system path |
| Cross file systems | No | Yes |
| Link to directories | Normally no | Yes |
| Original path deleted | Data remains through the hard link | Link becomes broken/dangling |
| Typical use | Multiple paths without duplicating data | Administrative, directory, versioned, and cross-file-system links |

### Link Considerations

- Prefer absolute symbolic-link paths when practical.
- Relative targets are evaluated from the symbolic link's directory.
- Do not use a trailing slash when removing a symbolic link to a directory.
- Use `rm mylink` or `unlink mylink`; do not use `rm -rf mylink/`.
- Hard-linked disk space is released only when the link count is zero and no process still has the file open.

## Archiving with `tar`

### Common Operations

| Task | Command |
|---|---|
| Create an uncompressed archive of `/etc` | `tar -cvf archive.tar -C / etc` |
| Extract an uncompressed archive | `tar -xvf archive.tar` |
| Extract to a directory | `tar -xvf archive.tar -C /tmp/restore` |
| List archive contents | `tar -tvf archive.tar` |
| Append to an uncompressed archive | `tar -rvf archive.tar newfile` |
| Update an uncompressed archive with newer files | `tar -uvf archive.tar /home` |
| Create gzip archive | `tar -czvf archive.tar.gz -C / etc` |
| Extract gzip archive | `tar -xzvf archive.tar.gz` |
| Create bzip2 archive | `tar -cjvf archive.tar.bz2 -C / etc` |
| Extract bzip2 archive | `tar -xjvf archive.tar.bz2` |
| Create xz archive | `tar -cJvf archive.tar.xz -C / etc` |
| Extract xz archive | `tar -xJvf archive.tar.xz` |
| List gzip archive contents | `tar -tzvf archive.tar.gz` |
| Preserve SELinux contexts and extended attributes | `tar --selinux --xattrs -czvf archive.tar.gz -C / etc` |

| Option | Description |
|---|---|
| `c` / `x` / `t` | Create / extract / list. |
| `v` / `f` | Verbose output / archive filename. |
| `z` / `j` / `J` | gzip / bzip2 / xz compression. |
| `C` | Change to a directory before processing paths. |
| `r` / `u` | Append / update an uncompressed archive. |
| `--selinux` | Preserve or restore SELinux contexts when supported. |
| `--xattrs` | Preserve extended attributes when supported. |

{: .warning }
> **Inspect before extraction:** Run `tar -tvf archive.tar` before extracting. Extract untrusted or unfamiliar archives into an empty staging directory before restoring content into system paths.

{: .tip }
> For content requiring SELinux contexts or extended attributes, use `tar --selinux --xattrs` during creation and extraction as appropriate. If restored files should receive the destination path's default labels, run `restorecon` after extraction.

## Compression Tools

| Use case | Command | Notes |
|---|---|---|
| General single-file compression | `gzip file` | Compresses `file` and removes the uncompressed source by default. |
| Compress and retain source | `gzip -k file` | Creates `file.gz` and keeps `file`. |
| Decompress gzip | `gunzip file.gz` | Restores the original file. |
| Long-term, maximum-ratio compression | `xz file` | Usually smaller than gzip but slower and more CPU-intensive. |
| Decompress xz | `unxz file.xz` | Restores the original file. |
| Existing bzip2 workflow/archive compatibility | `bzip2 file` | Use when required by established workflows or archive format. |
| Decompress bzip2 | `bunzip2 file.bz2` | Restores the original file. |

## Important Tips

- Prefer `findmnt` to `mount` for inspecting mounted file systems.
- Use `findmnt -T` for the file system containing a path; use `findmnt -M` to verify an exact mount point.
- Create mount-point directories before mounting when needed.
- Prefer UUIDs for persistent `/etc/fstab` entries.
- Back up, validate, and test `/etc/fstab` before rebooting.
- Use `du -x` for capacity troubleshooting on one mounted file system.
- Use `cp -a` to preserve permissions, timestamps, symbolic links, and SELinux context when possible.
- Use `restorecon` after moving or restoring files that should receive destination policy-defined contexts.
- Use `rm -rf`, `find -delete`, and `find -exec rm` only after confirming the target set.
- Inspect archives with `tar -tvf archive.tar` before extraction.
- Do not use a trailing slash when removing a symbolic link to a directory.
- Use `gzip` by default; use `xz` when smaller files justify slower compression and extraction.

## References

| Topic | Reference |
|---|---|
| RHEL 8 documentation | [Red Hat Enterprise Linux 8 documentation](https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/8/) |
| RHEL 9 documentation | [Red Hat Enterprise Linux 9 documentation](https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/9/) |
| Managing file systems (RHEL 10) | [Red Hat Enterprise Linux 10: Managing file systems](https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/10/html/managing_file_systems/) |
| Using SELinux (RHEL 10) | [Red Hat Enterprise Linux 10: Using SELinux](https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/10/html/using_selinux/) |
| Security baselines | [DISA STIGs and SRGs](https://public.cyber.mil/stigs/) |
| File system disk space | `man df` |
| Directory space usage | `man du` |
| Find mounted filesystems | `man findmnt` |
| Static filesystem table | `man fstab` |
| Mount filesystems | `man mount` |
| Unmount filesystems | `man umount` |
| List block devices | `man lsblk` |
| Search files | `man find` |
| Copy files | `man cp` |
| Move files | `man mv` |
| Restore SELinux contexts | `man restorecon` |
| Tape archiver | `man tar` |
| Gzip compression | `man gzip` |
| XZ compression | `man xz` |

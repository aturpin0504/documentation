---
layout: default
title: File System Management
parent: Quick Reference
grand_parent: RHEL
nav_order: 2
---

# File System Management

File system hierarchy, storage inspection, mounting, navigation, permissions, SELinux contexts, searching, links, archiving, and compression essentials for RHEL.

> **Scope:** RHEL 8–10 systems using Bash.
>
> **Administrative workflow:** Authorized administrators begin administrative work with `sudo -i`. Unless otherwise noted, commands that modify system state are intended to run from the resulting root shell.
>
> **Content source:** Managed systems use approved repositories and content views provided through Satellite. Do not assume direct internet access from managed hosts.

## RHEL File System Hierarchy

| Directory | Purpose |
|---|---|
| `/` | Root of the entire file system hierarchy. |
| `/boot` | Kernel, `initramfs`, bootloader, and related boot files. |
| `/boot/efi` | Common mount point for the EFI System Partition on UEFI systems. |
| `/dev` | Device files, including disks, terminals, `/dev/null`, and `/dev/urandom`. |
| `/etc` | System-wide configuration files. |
| `/home` | Standard user home directories. |
| `/root` | Home directory for the `root` user. |
| `/media` | Temporary mount points for removable media. |
| `/mnt` | Temporary mount points for manually mounted file systems. |
| `/opt` | Optional or third-party add-on software packages. |
| `/proc` | Virtual file system exposing kernel and process state. |
| `/run` | Runtime data since the last boot, including PID files and sockets; typically a `tmpfs`. |
| `/srv` | Data for services provided by the system, such as web or FTP services. |
| `/sys` | Virtual file system exposing hardware and kernel-subsystem information. |
| `/tmp` | Temporary files. Cleanup behavior is controlled by system configuration and `systemd-tmpfiles` policy. |
| `/usr` | User binaries, administrative binaries, libraries, and related program files. On RHEL 8–10, `/bin`, `/sbin`, `/lib`, and `/lib64` are commonly symbolic links into `/usr`. |
| `/var` | Variable data, including logs, caches, spool files, databases, and `/var/tmp`. |

## Disk Usage

Use `df` to identify file system capacity and free space. Use `du` to identify directories or files consuming space.

```bash
# Show disk-space usage for mounted file systems
df -h

# Show disk-space usage and file system types
df -Th

# Show total size of the current directory
du -sh .

# Show size of a specific directory
du -sh /var/log

# Show sizes of immediate subdirectories in the current directory
du -sh -- */

# Show first-level directories under /var, sorted from smallest to largest
du -xsh /var/* | sort -h

# Show the 10 largest files and directories under /var
du -xah /var | sort -h | tail -n 10

# Stay on the current file system; do not cross into mounted file systems
du -xsh /var
```

{: .important }
> Use `df -h` to identify a full file system, then use `du -xsh <mount-point>` and `du -xsh <mount-point>/*` to identify the directories consuming space on that file system.
>
> The `-x` option prevents `du` from traversing into other mounted file systems below the target path.

## Mounting, Unmounting, and `/etc/fstab`

A **mount point** is a directory where Linux attaches another file system to the existing directory tree.

For example, before mounting a device, `/mnt/data` is an ordinary directory in the root (`/`) file system. After mounting `/dev/sdb1` on `/mnt/data`, that directory becomes the access point for the file system on `/dev/sdb1`.

| Task | Command or configuration |
|---|---|
| View block devices, file system types, UUIDs, and mount points | `lsblk -f` |
| List mounted file systems in a tree view | `findmnt` |
| Show the file system containing a path | `findmnt -T /home` |
| Verify that a directory is an exact mount point | `findmnt -M /mnt/data` |
| Display current mount options | `findmnt -o TARGET,SOURCE,FSTYPE,OPTIONS` |
| Create a mount-point directory if needed | `mkdir -p /mnt/data` |
| Temporarily mount a device | `mount /dev/sdb1 /mnt/data` |
| Unmount by mount point | `umount /mnt/data` |
| Unmount by source device | `umount /dev/sdb1` |
| Define a persistent mount | Add `UUID=<uuid> /mnt/data <fstype> defaults 0 0` to `/etc/fstab` |
| Validate `/etc/fstab` syntax and entries | `findmnt --verify --verbose` |
| Reload generated systemd mount units after editing `/etc/fstab` | `systemctl daemon-reload` |
| Attempt to mount applicable `/etc/fstab` entries | `mount -a` |

### Understanding `findmnt -T` and `findmnt -M`

| Question | Command | Meaning |
|---|---|---|
| Which file system contains this path? | `findmnt -T /mnt/data` | Displays the mounted file system that contains `/mnt/data`. If `/mnt/data` is an ordinary directory, this might show the root (`/`) file system. |
| Is this exact directory a mount point? | `findmnt -M /mnt/data` | Displays information only if `/mnt/data` itself is a mount point. |
| What is mounted on this directory? | `findmnt -M /mnt/data -o TARGET,SOURCE,FSTYPE,OPTIONS` | Displays the mount point, source device, file system type, and mount options. |

For example:

| Condition | `findmnt -T /mnt/data` | `findmnt -M /mnt/data` |
|---|---|---|
| `/mnt/data` is an ordinary directory under `/` | Shows the root (`/`) file system | Shows no result |
| `/dev/sdb1` is mounted on `/mnt/data` | Shows `/dev/sdb1` mounted on `/mnt/data` | Shows `/dev/sdb1` mounted on `/mnt/data` |

{: .warning }
> **Verify the mount point before mounting**
>
> Use `findmnt -M /mnt/data` before mounting a device.
>
> If the command returns mount information, something is already mounted on `/mnt/data`. Do not mount another file system there unless that is intentional and approved.
>
> Mounting a file system over a directory hides that directory's existing contents until the file system is unmounted. The contents are not deleted, but they are inaccessible while the new file system remains mounted.

### Temporary Device-Mount Workflow

Use this workflow when you need to mount a device for the current session without making it persistent across reboots.

| Step | Task | Command |
|---|---|---|
| 1 | Identify the intended device, file system type, and UUID | `lsblk -f` |
| 2 | Create the mount-point directory, if necessary | `mkdir -p /mnt/data` |
| 3 | Confirm that the directory is not already a mount point | `findmnt -M /mnt/data` |
| 4 | Temporarily mount the device | `mount /dev/sdb1 /mnt/data` |
| 5 | Confirm mount source, type, and options | `findmnt -M /mnt/data -o TARGET,SOURCE,FSTYPE,OPTIONS` |
| 6 | Confirm available space | `df -h /mnt/data` |
| 7 | Unmount the device when finished | `umount /mnt/data` |

A temporary device mount does not persist after a reboot unless you create an appropriate `/etc/fstab` entry.

### Persistent `/etc/fstab` Mount Workflow

Use UUIDs rather than `/dev/sdX` paths for persistent mounts. Device names can change when storage is added, removed, or detected in a different order.

```bash
# Identify the UUID and file system type
lsblk -f

# Create the mount point
mkdir -p /mnt/data

# Back up the current fstab file
cp -a /etc/fstab /etc/fstab.$(date +%Y%m%d-%H%M%S)

# Edit the persistent mount configuration
vi /etc/fstab
```

Example entry:

```fstab
UUID=<uuid> /mnt/data <fstype> defaults 0 0
```

Validate and apply the change:

```bash
# Validate fstab entries before attempting mounts
findmnt --verify --verbose

# Regenerate systemd mount units from fstab
systemctl daemon-reload

# Attempt to mount fstab entries that are not already mounted
mount -a

# Verify the intended mount
findmnt -M /mnt/data -o TARGET,SOURCE,FSTYPE,OPTIONS
df -h /mnt/data
```

{: .warning }
> **`/etc/fstab` errors can affect boot**
>
> An invalid `/etc/fstab` entry can delay boot or cause a system to enter emergency mode. Validate entries with `findmnt --verify --verbose`, use `mount -a` to test them before rebooting, and retain a known-good backup of `/etc/fstab`.

### Temporary Mounts and `tmpfs`

| Type | Description | Example |
|---|---|---|
| Temporary device mount | Mount a disk, partition, USB device, or volume without adding it to `/etc/fstab`. The mount does not persist after unmounting or rebooting. | `mount /dev/sdb1 /mnt/data` |
| Persistent device mount | Configure a mount in `/etc/fstab` so the file system mounts automatically at boot. Prefer a UUID rather than a `/dev/sdX` path. | `UUID=<uuid> /mnt/data <fstype> defaults 0 0` |
| `tmpfs` | A memory-backed file system intended for temporary data. Its contents are normally lost at reboot. | `mount -t tmpfs tmpfs /mnt/ramdisk` |

Example temporary `tmpfs` mount:

```bash
mkdir -p /mnt/ramdisk
mount -t tmpfs -o size=1G tmpfs /mnt/ramdisk
df -h /mnt/ramdisk
```

Unmount the temporary `tmpfs` mount when finished:

```bash
umount /mnt/ramdisk
```

## Security Baseline Partitioning and Mount Options

Mount-point requirements and required options vary by applicable RHEL version, STIG release, organizational baseline, and system role. Validate the exact current baseline and application requirements before modifying `/etc/fstab`.

The options below are common hardening considerations, not universal configuration requirements.

| Mount Point | Common hardening options to evaluate | Considerations |
|---|---|---|
| `/boot` | `nodev,nosuid` | Often configured as a separate file system. |
| `/boot/efi` | `nodev,nosuid,umask=0077,shortname=winnt` | Applicable to UEFI systems using a FAT-based EFI System Partition. |
| `/home` | `nodev,nosuid,noexec` | Confirm user and application requirements before applying `noexec`. |
| `/tmp` | `nodev,nosuid,noexec` | Confirm that applications do not require direct execution from `/tmp`. |
| `/var` | `nodev` | Often configured as a separate file system. |
| `/var/log` | `nodev,nosuid,noexec` | Often configured separately to protect log storage. |
| `/var/log/audit` | `nodev,nosuid,noexec` | Often configured separately for audit records. |
| `/var/tmp` | `nodev,nosuid,noexec` | Confirm temporary-file and application requirements. |
| `/dev/shm` | `nodev,nosuid,noexec` | Confirm that applications do not require executable shared memory. |

| Task | Command or configuration |
|---|---|
| View current mount options | `findmnt -o TARGET,SOURCE,FSTYPE,OPTIONS` |
| View options for one mount point | `findmnt -T /tmp -o TARGET,SOURCE,FSTYPE,OPTIONS` |
| Example persistent `/tmp` entry | `UUID=<uuid> /tmp xfs defaults,nodev,nosuid,noexec 0 0` |

> **Note:** Current RHEL STIG content includes partitioning and mount-option findings. Validate the exact requirement against the applicable approved benchmark and organizational baseline; do not apply hardening options solely because they appear in a generic example. 

## Inspecting Files and Directories

| Task | Command |
|---|---|
| Print the current working directory | `pwd` |
| Display detailed file metadata | `stat /etc/hosts` |
| Identify file type by content | `file /usr/bin/passwd` |
| Display SELinux context | `ls -Z /etc/hosts` |
| Display SELinux context for a directory itself | `ls -dZ /etc` |
| Display default SELinux file-context rule for a path | `matchpathcon /var/www/html/index.html` |

## Directory Navigation

| Task | Command |
|---|---|
| Print the current working directory | `pwd` |
| Change to the root user's home directory | `cd` |
| Change to a specific directory | `cd /etc` |
| Change to the parent directory | `cd ..` |
| Change to the previous directory | `cd -` |

## Directory Management

| Task | Command |
|---|---|
| Create a directory | `mkdir newdir` |
| Create parent directories as needed | `mkdir -p parent/child/grandchild` |
| Remove an empty directory | `rmdir directory` |
| Recursively remove a directory and its contents | `rm -r directory` |
| Force recursive removal without prompts | `rm -rf directory` |

{: .warning }
> **Use `rm -rf` carefully**
>
> Recursive deletion has no undo operation. Confirm the current directory, target path, and wildcard expansion before running `rm -rf`.
>
> Prefer a review step before deletion:
>
> ```bash
> find /path/to/parent -maxdepth 1 -mindepth 1 -print
> ```

## Wildcards

| Wildcard | Description | Example |
|---|---|---|
| `*` | Matches zero or more characters. | `*.log` |
| `?` | Matches exactly one character. | `file?.txt` |
| `[auo]` | Matches one character from the specified set. | `gr[auo]p` |
| `[a-e]` | Matches one character from the specified range. | `file[a-e]` |

> **Note:** The shell expands wildcards before running most commands. Quote wildcard patterns when you want a command, such as `find`, to receive the pattern literally.

## Listing Files with `ls`

| Task | Command |
|---|---|
| List directory contents | `ls` |
| Display a long listing | `ls -l` |
| Show hidden files | `ls -a` |
| Display a long listing including hidden files | `ls -la` |
| Display human-readable sizes | `ls -lh` |
| Sort by time, newest first | `ls -lt` |
| Sort by time, oldest first | `ls -lrt` |
| Sort by size, largest first | `ls -lS` |
| List contents recursively | `ls -R` |
| List the directory entry itself | `ls -d /etc/` |
| Show SELinux context | `ls -Z` |
| Display a long listing, hidden files, and SELinux context | `ls -laZ` |

## Creating, Copying, Moving, and Removing Files

| Task | Command |
|---|---|
| Create an empty file or update its timestamp | `touch newfile` |
| Copy a file | `cp source destination` |
| Copy a directory recursively | `cp -r source_dir destination_dir` |
| Copy recursively while preserving attributes | `cp -a source destination` |
| Copy with verbose output | `cp -v source destination` |
| Copy interactively with overwrite prompts | `cp -i source destination` |
| Rename or move a file | `mv oldname newname` |
| Move a file to another directory | `mv file1 /tmp/` |
| Remove a file | `rm file1` |
| Remove a file without prompting | `rm -f file1` |

{: .tip }
> **SELinux context when using `cp` and `mv`**
>
> - A normal `cp` operation generally creates content with the destination directory's expected SELinux context.
> - `cp -a` preserves source attributes and can preserve the source SELinux context, which might not match the destination path's policy-defined context.
> - Moving a file within the same file system normally retains the source file's SELinux context.
> - Use `cp -Z source destination` or `mv -Z source destination` when you want the command to apply the destination's default SELinux context.
> - Use `restorecon -v /path/to/file` to restore the expected context for an incorrectly labeled file.
> - Use `restorecon -RFv /path/to/directory` to recursively restore expected contexts under a directory.

Example:

```bash
# Copy content into the web root with the destination default context
cp -Z /tmp/index.html /var/www/html/index.html

# Restore policy-defined labels under the web root
restorecon -RFv /var/www/html
```

## File Search with `find`

Quote wildcard patterns, such as `"*.log"`, so the shell does not expand them before `find` runs.

| Task | Command |
|---|---|
| Find files by name | `find /etc -name "*.conf"` |
| Find files by name, case-insensitive | `find /etc -iname "*.conf"` |
| Find files owned by a user | `find / -user <username>` |
| Find files owned by a group | `find / -group <groupname>` |
| Find files by UID | `find / -uid <uid>` |
| Find files by GID | `find / -gid <gid>` |
| Find regular files larger than 100 MB | `find /var -type f -size +100M` |
| Find files smaller than 10 KB | `find /path -type f -size -10k` |
| Find files modified in the last 7 days | `find /path -type f -mtime -7` |
| Find files modified more than 30 days ago | `find /path -type f -mtime +30` |
| Find files accessed today | `find /path -type f -atime 0` |
| Find regular files or directories | `find /path -type f` or `find /path -type d` |
| Find files with exact mode `0644` | `find /path -type f -perm 0644` |
| Find files with the SUID bit set | `find / -xdev -type f -perm -4000` |
| Find files with the SGID bit set | `find / -xdev -type f -perm -2000` |
| Find world-writable files | `find / -xdev -type f -perm -002` |
| Run a read-only command against matches | `find /var/log -name "*.log" -exec ls -lh {} +` |
| Request confirmation before running a command for each match | `find /path -name "*.tmp" -ok rm -- {} \;` |
| Delete matching files | `find /tmp -type f -mtime +30 -delete` |

{: .warning }
> **Destructive `find` actions**
>
> Review search results using the same criteria before using `-delete` or `-exec rm`.
>
> For example, first run:
>
> ```bash
> find /tmp -type f -mtime +30 -print
> ```
>
> Review the results, then run the equivalent command with `-delete` only when authorized.

## Hard Links and Symbolic Links

| Task | Command |
|---|---|
| Create a hard link | `ln /path/to/target /path/to/hardlink` |
| Create a symbolic link | `ln -s /path/to/target /path/to/symlink` |
| Remove a link | `rm link` |
| Inspect link target and metadata | `ls -l link` |
| Display the path stored in a symbolic link | `readlink link` |
| Resolve a symbolic link to its canonical path | `readlink -f link` |

| Feature | Hard Link: `ln` | Symbolic Link: `ln -s` |
|---|---|---|
| Points to | The same inode and underlying file data. | A file-system path. |
| Cross file systems | No. | Yes. |
| Link to directories | Normally no. | Yes. |
| If the original path is deleted | Data remains available through the hard link. | The link becomes broken or dangling. |
| Typical use | Make one file available at multiple paths without duplicating data. | Administrative links, directory links, versioned paths, and cross-file-system links. |

### Link Management Considerations

- Use absolute paths for symbolic links when practical.
- Relative symbolic-link targets are evaluated relative to the symbolic link's directory.
- Do not add a trailing slash when removing a symbolic link to a directory.
- Use `rm mylink` or `unlink mylink`; do not use `rm -rf mylink/`.
- Disk space associated with a hard-linked file is released only after the link count reaches zero and no process still has the file open.

## Archiving with `tar`

### Common Archive Operations

| Task | Command |
|---|---|
| Create an uncompressed archive of `/etc` | `tar -cvf archive.tar -C / etc` |
| Extract an uncompressed archive | `tar -xvf archive.tar` |
| Extract an archive to a directory | `tar -xvf archive.tar -C /tmp/restore` |
| List archive contents | `tar -tvf archive.tar` |
| Append a file to an uncompressed archive | `tar -rvf archive.tar newfile` |
| Update an uncompressed archive with newer files | `tar -uvf archive.tar /home` |
| Create a gzip-compressed archive | `tar -czvf archive.tar.gz -C / etc` |
| Extract a gzip-compressed archive | `tar -xzvf archive.tar.gz` |
| Create a bzip2-compressed archive | `tar -cjvf archive.tar.bz2 -C / etc` |
| Extract a bzip2-compressed archive | `tar -xjvf archive.tar.bz2` |
| Create an xz-compressed archive | `tar -cJvf archive.tar.xz -C / etc` |
| Extract an xz-compressed archive | `tar -xJvf archive.tar.xz` |
| List gzip archive contents without extracting | `tar -tzvf archive.tar.gz` |
| Create an archive that preserves SELinux contexts and extended attributes | `tar --selinux --xattrs -czvf archive.tar.gz -C / etc` |

### `tar` Options

| Option | Description |
|---|---|
| `c` | Create an archive. |
| `x` | Extract an archive. |
| `t` | List archive contents. |
| `v` | Display verbose output. |
| `f` | Specify the archive filename. |
| `z` | Use gzip compression. |
| `j` | Use bzip2 compression. |
| `J` | Use xz compression. |
| `C` | Change to a specified directory before processing paths. |
| `r` | Append files to an uncompressed archive. |
| `u` | Update an uncompressed archive with newer files. |
| `--selinux` | Preserve or restore SELinux security contexts when supported. |
| `--xattrs` | Preserve extended attributes when supported. |

{: .warning }
> **Inspect archives before extraction**
>
> List archive contents before extracting:
>
> ```bash
> tar -tvf archive.tar
> ```
>
> Extract untrusted or unfamiliar archives into an empty staging directory before restoring content into system paths.

{: .tip }
> When archiving content that requires SELinux contexts or other extended attributes, use `tar --selinux --xattrs` during archive creation and extraction as appropriate. If restored content should use the destination path's default labels instead, use `restorecon` after extraction.

## Compression Tools

| Use case | Recommended command | Notes |
|---|---|---|
| General-purpose single-file compression | `gzip file` | Compresses `file` and removes the uncompressed source by default. |
| Compress while retaining the original file | `gzip -k file` | Creates `file.gz` and retains the source file. |
| Decompress a gzip file | `gunzip file.gz` | Restores the original file. |
| Maximum compression ratio for long-term archives | `xz file` | Usually creates smaller files than gzip but is slower and more CPU-intensive. |
| Decompress an xz file | `unxz file.xz` | Restores the original file. |
| Compatibility with existing bzip2 archives | `bzip2 file` | Use when required by an established workflow or existing archive format. |
| Decompress a bzip2 file | `bunzip2 file.bz2` | Restores the original file. |

## Important Tips

- Prefer `findmnt` over `mount` when inspecting mounted file systems.
- Use `findmnt -T` to identify the file system containing a path.
- Use `findmnt -M` to verify that a directory itself is an exact mount point.
- Create a mount-point directory before mounting a device when necessary.
- Prefer UUIDs rather than `/dev/sdX` names for persistent `/etc/fstab` entries.
- Back up, validate, and test `/etc/fstab` before rebooting.
- Use `du -x` when troubleshooting capacity on a specific mounted file system.
- Use `cp -a` when you need to preserve permissions, timestamps, symbolic links, and SELinux context when possible.
- Use `restorecon` after moving or restoring content when the content should inherit the destination path's policy-defined SELinux context.
- Use `rm -rf`, `find -delete`, and `find -exec rm` only after confirming the target set.
- Inspect an archive with `tar -tvf archive.tar` before extracting it.
- Do not use a trailing slash when removing a symbolic link to a directory.
- Use `gzip` as the normal default; use `xz` when smaller archive size justifies slower compression and extraction.

## References

- [Red Hat Enterprise Linux 8 documentation](https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/8/)
- [Red Hat Enterprise Linux 9 documentation](https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/9/)
- [Red Hat Enterprise Linux 10: Managing file systems](https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/10/html/managing_file_systems/)
- [Red Hat Enterprise Linux 10: Using SELinux](https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/10/html/using_selinux/)
- [DISA STIGs and SRGs](https://public.cyber.mil/stigs/)
- `man df`
- `man du`
- `man findmnt`
- `man fstab`
- `man mount`
- `man umount`
- `man lsblk`
- `man find`
- `man cp`
- `man mv`
- `man restorecon`
- `man tar`
- `man gzip`
- `man xz`

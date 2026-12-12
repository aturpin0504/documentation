---
layout: default
title: Permissions & Ownership
parent: Quick Reference
grand_parent: RHEL
nav_order: 5
---

# File Ownership and Permissions

File ownership, standard and special permissions, access control lists (ACLs), `umask`, and filesystem attributes for RHEL.

> **Scope:** RHEL 8–10 systems using Bash.  
> **Administrative workflow:** Authorized administrators begin administrative work with `sudo -i`. Unless noted otherwise, state-changing commands run from the resulting root shell.  
> **Identity scope:** Resolve local and Active Directory (AD) identities with `getent`; use the exact returned user or group name when applying ACLs to AD identities.

## File Ownership

| Task | Command |
|---|---|
| Inspect file ownership and permissions | `ls -l <file>` |
| Inspect a directory's own ownership and permissions | `ls -ld <directory>` |
| Change user owner | `chown <user> <file>` |
| Change user owner recursively | `chown -R <user> <directory>` |
| Change user and group owner | `chown <user>:<group> <file>` |
| Change group owner only | `chown :<group> <file>` |
| Change group owner recursively | `chown -R :<group> <directory>` |
| Change user and group owner recursively | `chown -R <user>:<group> <directory>` |

> Use `user:group` for ownership changes. GNU `chown` can accept a period separator in some cases, but `:` is clearer and unambiguous.

{: .warning }
> **Use recursive ownership changes carefully.** Before `chown -R`, verify the target, nested mount points, service-account ownership requirements, and symbolic-link handling. Review first:
>
> ```bash
> find /dir -xdev -printf '%u:%g %m %p\n'
> ```

### File Creation Defaults

- New files normally use the creating user or service account as owner and the process's effective or primary group as group owner.
- In an SGID directory, new files and subdirectories inherit the parent directory's group owner.
- Standard permissions, SGID, and POSIX ACLs cannot force a different user owner. Run the process as the intended owner or change ownership after creation.

## Permission Resolution

The first applicable class determines access; ACL named-user and named-group entries can affect the result.

| Order | Check | Result |
|---|---|---|
| 1 | User owner | Apply owner permissions when the process user owns the file. |
| 2 | Named user ACL | Apply matching entry, subject to the ACL mask. |
| 3 | Group class | Combine matching owning-group or named-group ACL permissions, then apply the ACL mask. |
| 4 | Others | Apply `others` permissions if no earlier class applies. |

> **ACL mask:** Limits the owning group and named user/group ACL entries; it does not limit owner or `others` permissions.  
> **Root:** `root` can generally bypass discretionary access control (DAC), but SELinux can still restrict root-initiated processes by domain and object context.

## Basic Permissions

| Permission | Symbol | Value | Files | Directories |
|---|---:|---:|---|---|
| Read | `r` | 4 | Read content | List entry names |
| Write | `w` | 2 | Modify content | Create, rename, or delete entries when combined with execute |
| Execute | `x` | 1 | Run as program or script | Enter/traverse; access items when their permissions allow |

> **Directory access:** `r` lists names; `x` traverses the directory. Both are normally needed to list directory contents with metadata.

## `chmod`

### Numeric Modes

| Mode | Symbolic | Meaning |
|---:|---|---|
| `7` | `rwx` | Read, write, execute (`4 + 2 + 1`) |
| `6` | `rw-` | Read and write |
| `5` | `r-x` | Read and execute |
| `4` | `r--` | Read only |
| `0` | `---` | No permissions |

```bash
# Set numeric permissions on a file and directory
chmod 0755 file
chmod 0750 /dir
```

{: .warning }
> Do not indiscriminately use recursive numeric modes such as `chmod -R 0750 /dir`; that adds execute permission to regular files. Set directory and file modes separately:
>
> ```bash
> # Apply separate permissions to directories and files
> find /dir -type d -exec chmod 0750 {} +
> find /dir -type f -exec chmod 0640 {} +
> ```

### Symbolic Modes

| Token | Meaning |
|---|---|
| `u` / `g` / `o` / `a` | User owner / group owner / others / all |
| `+` / `-` / `=` | Add / remove / set exact permissions |
| `r` / `w` / `x` / `X` | Read / write / execute / conditional execute |

```bash
# Add, remove, or set symbolic permissions
chmod u+x file
chmod g+w file
chmod o-r file
chmod a+r file
chmod +x file
chmod u=rwx,g=rx,o= file

# Recursively grant read and conditional execute (X) to others
chmod -R o+rX /data
```

`X` adds execute permission only to directories and files already executable by at least one class.

## Special Permissions

| Permission | Numeric | Symbolic | Files | Directories |
|---|---:|---|---|---|
| SUID | 4 | `u+s` | Executes with file owner's effective permissions | Generally no useful effect |
| SGID | 2 | `g+s` | Executes with file group's effective permissions | New files/subdirectories inherit group owner |
| Sticky bit | 1 | `+t` | No effect | Users can delete/rename only their own files unless directory owner or privileged |

```bash
# SetUID (4xxx)
chmod 4755 file
chmod u+s file

# SetGID (2xxx)
chmod 2770 /dir
chmod g+s /dir

# Sticky bit (1xxx)
chmod 1777 /dir
chmod +t /dir
```

With `ls -l`, SUID, SGID, and sticky bits appear as `s`/`S`, `s`/`S`, and `t`/`T` in the user, group, and others execute positions. Uppercase `S` or `T` means the special bit is set but the associated execute bit is not.

{: .warning }
> Set SUID or SGID on executables only when explicitly required and approved. Confirm the intended privileged owner, ensure untrusted users cannot write the file, and verify the file system is not mounted with `nosuid`.

## Access Control Lists

ACLs provide named-user and named-group permissions without changing file ownership or owning group.

| Syntax | Meaning |
|---|---|
| `u:user:perms` / `g:group:perms` | Named user / named group entry |
| `u::perms` / `g::perms` / `o::perms` | File owner / owning group / others entry |
| `m::perms` | ACL mask for owning group and named user/group entries |
| `d:` | Default ACL entry inherited by newly created directory content |

**Access ACLs** apply to existing files or directories. **Default ACLs** apply only to directories and are inherited as access ACLs by new files and subdirectories.

| Task | Command |
|---|---|
| View ACLs and effective permissions | `getfacl <path>` |
| Grant or update named-user ACL | `setfacl -m u:<username>:<perms> <path>` |
| Grant or update named-group ACL | `setfacl -m g:<groupname>:<perms> <path>` |
| Set ACL mask | `setfacl -m m::<perms> <path>` |
| Set `others` ACL entry | `setfacl -m o::<perms> <path>` |
| Set default (inherited) group ACL on directory | `setfacl -m d:g:<groupname>:<perms> <directory>` |
| Set full default ACLs on directory | `setfacl -d -m u::<perms>,g::<perms>,o::<perms> <directory>` |
| Remove a specific ACL entry | `setfacl -x u:<username> <path>` |
| Remove default ACLs from a directory | `setfacl -k <directory>` |
| Remove all extended ACLs | `setfacl -b <path>` |

Examples:

```bash
# View ACLs and set access/default ACLs
getfacl file
setfacl -m u:username:rwx file
setfacl -m g:groupname:rx /dir
setfacl -m d:g:sales:rwx /dir
setfacl -b file
```

> `ls -l` shows `+` after normal mode bits when extended ACLs exist, for example `-rwxrwx---+`. Use `getfacl` to inspect entries and effective permissions.

### ACLs for Active Directory Identities

```bash
# Confirm AD resolution
getent passwd 'jdoe@ad.example.com'
getent group 'Linux Server Admins@ad.example.com'

# Grant AD user or group access
setfacl -m u:'jdoe@ad.example.com':rwx /data/project
setfacl -m "g:Linux Server Admins@ad.example.com:rwx" /data/project

# Grant inherited AD-group access
setfacl -m "d:g:Linux Server Admins@ad.example.com:rwx" /data/project

# Verify
getfacl /data/project
```

> Quote the complete ACL entry when an AD group includes spaces. `setfacl` changes only local RHEL file-system access; it does not change AD membership or permissions.

### Recursive ACL Changes

Use separate commands when required directory and file permissions differ:

```bash
# Apply separate ACLs to directories and files
find /data/sales -type d -exec setfacl -m g:sales:rwx {} +
find /data/sales -type f -exec setfacl -m g:sales:rw- {} +
```

{: .warning }
> Review targets before recursive ACL changes. They can affect sensitive files, nested mount points, application data, and service-managed directories.

## SGID, Default ACLs, and `umask`

| Feature | Controls | Does not control |
|---|---|---|
| SGID directory | Group ownership of new files and directories | User ownership or inherited permissions |
| Default ACL | Inherited access permissions | User or group ownership |
| `umask` | Permissions removed from new content when no default ACL applies | Ownership or existing content |

Without a default ACL, `umask` modifies requested creation permissions. With a default ACL, new content inherits that ACL, although the creating application's requested mode can restrict final access.

Ordinary files usually request mode `666`, so they do not automatically gain execute permission even when the default ACL contains `x`. Directories usually request `777` and can inherit execute permission.

> **Recommendation:** Use SGID alone for simple collaborative directories when all creators use a suitable `umask`. Add default ACLs when consistent inherited permissions are required across users or services with different `umask` values.

## `umask`

`umask` is a bit mask, not arithmetic subtraction. Files commonly start at `666`; directories commonly start at `777`.

| `umask` | Default files | Default directories |
|---:|---:|---:|
| `022` | `644` | `755` |
| `027` | `640` | `750` |
| `077` | `600` | `700` |
| `002` | `664` | `775` |

| Task | Command |
|---|---|
| View current `umask` (numeric) | `umask` |
| View current `umask` (symbolic) | `umask -S` |
| Set session `umask` | `umask <mode>` |

Examples:

```bash
umask 022
umask 027
umask 077
```

A `umask` of `027` commonly produces files with `640` and directories with `750`. When a parent directory has a default ACL, that ACL is used instead of normal `umask` processing.

| Scope | Typical Bash configuration |
|---|---|
| System-wide interactive shell | `/etc/bashrc` |
| System-wide login shell | `/etc/profile.d/umask.sh` |
| User interactive shell | `~/.bashrc` |
| User login shell | `~/.bash_profile` |

Follow the approved baseline and account policy. Typical baselines use more restrictive `umask` values for privileged accounts and use `022` or `027` for standard users according to collaboration and security requirements.

## Filesystem Attributes

Filesystem attributes are separate from POSIX ACLs and SELinux labels; support depends on file system type and mount configuration.

| Attribute | Symbol | Effect |
|---|---|---|
| Immutable | `i` | Cannot modify, delete, rename, or link the file. |
| Append-only | `a` | Existing data cannot change; data can only be appended. |
| No atime update | `A` | Disables access-time updates. |

| Task | Command |
|---|---|
| View filesystem attributes | `lsattr <file>` |
| Set / clear immutable attribute | `chattr +i <file>` / `chattr -i <file>` |
| Set / clear append-only attribute | `chattr +a <file>` / `chattr -a <file>` |
| Disable atime updates | `chattr +A <file>` |

{: .warning }
> Immutable and append-only attributes can prevent maintenance, package updates, log rotation, configuration changes, and deletion. Document the reason and remove them only through the approved administrative process.

## Common Scenarios

### Shared Local Group Directory

```bash
# Create group-owned directory with SetGID
mkdir /data/sales
chown root:sales /data/sales
chmod 2770 /data/sales

# Add when inherited group access must be consistent despite differing umask values
setfacl -d -m u::rwx,g::rwx,o::--- /data/sales

# Verify permissions and ACLs
ls -ld /data/sales
getfacl /data/sales
```

SGID causes new content to inherit group `sales`. SGID alone is sufficient when creators' `umask` preserves required group access.

### Shared Active Directory Group Directory

```bash
# Verify AD group resolution
getent group 'Linux Server Admins@ad.example.com'

# Create directory with restrictive base permissions
mkdir /data/ad-shared
chown root:root /data/ad-shared
chmod 0750 /data/ad-shared

# Grant access and default inherited ACLs to the AD group
setfacl -m "g:Linux Server Admins@ad.example.com:rwx" /data/ad-shared
setfacl -m "d:g:Linux Server Admins@ad.example.com:rwx" /data/ad-shared

# Verify ACLs
getfacl /data/ad-shared
```

### Public Shared Directory

```bash
# Create sticky-bit shared directory
mkdir /data/public
chmod 1777 /data/public
```

The sticky bit allows file creation but prevents users from deleting or renaming files owned by other users.

### Cross-Group or Per-User Access

```bash
# Grant read/execute access to another group
setfacl -m g:account:rx /data/sales
setfacl -m g:sales:rx /data/account

# Grant per-user access
setfacl -m u:username:rw- file
setfacl -m u:username:rwx /data/project

# Verify ACLs
getfacl file
getfacl /data/project
```

## Important Tips

- Use `ls -ld <directory>` to inspect the directory rather than list its contents.
- Use `getfacl` to inspect ACL entries and the ACL mask.
- Confirm AD resolution with `getent` before applying AD ACLs.
- Use SGID for common group ownership; use default ACLs for consistent inherited access across differing `umask` values.
- Use separate `find` commands for directories and files during recursive mode or ACL changes.
- Set SUID/SGID executables only when approved.
- Use `restorecon` after copying, moving, or restoring content that needs policy-defined SELinux labels.
- Review mount options before relying on SUID, SGID, ACLs, or filesystem attributes.

## References

| Topic | Reference |
|---|---|
| RHEL 8 documentation | [Red Hat Enterprise Linux 8 documentation](https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/8/) |
| RHEL 9 documentation | [Red Hat Enterprise Linux 9 documentation](https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/9/) |
| Integrating RHEL 10 with AD | [Red Hat Enterprise Linux 10: Integrating RHEL systems directly with Windows Active Directory](https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/10/html/integrating_rhel_systems_directly_with_windows_active_directory/) |
| Change file mode bits | `man chmod` |
| Change file owner and group | `man chown` |
| Get file ACLs | `man getfacl` |
| Set file ACLs | `man setfacl` |
| Access Control Lists | `man acl` |
| File mode creation mask | `man umask` |
| List file attributes | `man lsattr` |
| Change file attributes | `man chattr` |
| Search files | `man find` |
| Name Service Switch lookup | `man getent` |
| Restore SELinux contexts | `man restorecon` |

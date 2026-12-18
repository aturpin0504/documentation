---
layout: default
title: fapolicyd
parent: Quick Reference
grand_parent: RHEL
nav_order: 20
---

# fapolicyd: File Access Policy Daemon

Application allow-listing, trusted-file management, rules, and troubleshooting.

> **Scope:** RHEL 8.6–10 systems using `rules.d/`, `trust.d/`, `fagenrules`, and `fapolicyd-cli`.  
> **Administrative workflow:** Run configuration changes from the root shell after `sudo -i`.

{: .important }
> `fapolicyd` restricts unauthorized application execution for regular users; it does not block `root` from executing unauthorized applications. Test enforcement with an approved non-root account.

## Overview

`fapolicyd` is an application allow-listing daemon. The kernel sends file-open and execution fanotify events to it; it evaluates ordered rules and trust data.

It supports:

- RPM database trust for RPM-managed software.
- Local trust files for approved non-RPM content.
- Allow/deny rules for processes, users, paths, directories, hashes, and file types.
- Integrity checks by path, size, SHA-256 hash, or IMA.

| Component | Purpose |
|---|---|
| `fapolicyd` | Evaluates fanotify events. |
| `fapolicyd-cli` | Trust, rule, configuration, and diagnostic utility. |
| `fagenrules` | Compiles `/etc/fapolicyd/rules.d/` into `compiled.rules`. |
| `rpm-plugin-fapolicyd` | Synchronizes RPM changes with the trust database. |

## Trust Model

| Software or rule | Result |
|---|---|
| RPM-managed software installed by `dnf` or `rpm` | Trusted through RPM database. |
| Custom scripts, binaries, and application files | Untrusted by default. |
| Files in `fapolicyd.trust` or `trust.d/` | Locally trusted. |
| Rule without `trust=` | Allowed or denied by the rule regardless of trust state. |

Use trust files for stable custom content and narrow rules for frequently changing or intentionally untrusted content. Run `fapolicyd-cli --update` after modifying local trust files.

## Configuration Locations and Rule Order

| Location | Purpose |
|---|---|
| `/etc/fapolicyd/fapolicyd.conf` | Daemon settings, including integrity and permissive mode. |
| `/etc/fapolicyd/fapolicyd.trust` | Local trusted-file entries. |
| `/etc/fapolicyd/trust.d/` | Named additional trust files. |
| `/etc/fapolicyd/rules.d/` | Source allow/deny rules. |
| `/etc/fapolicyd/compiled.rules` | Generated active rules; do not edit directly. |

`fagenrules` processes `rules.d/` files in numeric filename order. `fapolicyd` evaluates compiled rules top-to-bottom using **first-match-wins**, so a specific allow rule must appear before the broader deny rule it overrides. Use `fapolicyd-cli --list` to display active rules and `nl -ba /etc/fapolicyd/compiled.rules` to inspect compiled rule order.

Typical rule files vary by RHEL version and local policy; inspect the actual host.

| Typical order | Category |
|---:|---|
| `10` | Language rules |
| `20` | Dracut rules |
| `21` | Authorized updater rules |
| `30` | Pattern rules |
| `40` | ELF rules |
| `41` | Shared-object rules |
| `42` | Trusted ELF rules |
| `70` | Trusted language rules |
| `72` | Shell rules |
| `90` | Deny-execute rules |
| `95` | Allow-open rules |

**ELF** is the native Linux executable/shared-library format. ELF rules apply to compiled programs, not interpreted Bash or Python source files.

## Rule Syntax

Rules follow the syntax `decision permission subject : object`:

| Component | Meaning |
|---|---|
| Decision | Allow or deny, optionally with logging. |
| Permission | Requested file action. |
| Subject | Requesting process or user. |
| Object | Target file or directory. |

```text
allow perm=execute exe=/usr/bin/bash trust=1 : path=/opt/myapp/bin/task.sh trust=0
```

This permits trusted Bash to execute the specified untrusted script.

### Decisions and Permissions

| Field | Values | Meaning |
|---|---|---|
| Decision | `allow`, `allow_audit`, `allow_syslog`, `allow_log` | Permit, optionally logging. |
| Decision | `deny`, `deny_audit`, `deny_syslog`, `deny_log` | Block, optionally logging. |
| Permission | `perm=open` | File-open request, including interpreter-opened libraries and scripts. |
| Permission | `perm=execute` | Execution request. |
| Permission | `perm=any` | Open or execute request. |

### Rule Attributes

| Side | Attribute | Purpose |
|---|---|---|
| Subject | `all` | Any requesting process. |
| Subject | `exe=` / `comm=` | Executable path / process name. |
| Subject | `uid=` / `gid=` / `auid=` | Effective user/group ID / original login identity. |
| Subject | `trust=` | Requesting executable trust state. |
| Subject | `pattern=` | Execution pattern, such as `pattern=ld_so`. |
| Object | `all` | Any target. |
| Object | `path=` | Exact target path. |
| Object | `dir=` | Files below a directory; use trailing slash. |
| Object | `ftype=` | fapolicyd MIME type. |
| Object | `sha256hash=` | Specific SHA-256 file hash. |
| Object | `trust=` | Target-file trust state. |

## Rules, Trust, and Hashes

```text
# Match path only; no trust requirement
allow perm=execute all : path=/opt/example/app

# Require trusted target
allow perm=execute all : path=/opt/example/app trust=1

# Allow any trusted target
allow perm=execute all : all trust=1

# Trusted interpreter runs an untrusted script
allow perm=execute exe=/usr/bin/bash trust=1 : path=/opt/myapp/bin/task.sh trust=0

# Permit one known file version
allow perm=execute all : sha256hash=<approved-sha256-hash>
```

> `path=` and `dir=` identify locations; they do not establish trust. Add `trust=1` when policy requires trust validation.

## Create and Apply Rules

Use numeric names that place local allow rules before applicable deny rules, such as `/etc/fapolicyd/rules.d/71-myapp.rules`:

```text
allow perm=execute exe=/usr/bin/bash trust=1 : path=/opt/myapp/bin/task.sh trust=0
```

```bash
# Determine MIME type before using ftype=
fapolicyd-cli --ftype /opt/myapp/bin/task.sh

# Check, compile, reload, and validate
fagenrules --check
fagenrules --load
fapolicyd-cli --reload-rules
fapolicyd-cli --check-config
fapolicyd-cli --list
```

## Manage Trusted Files

Use named trust files for each application or stable directory tree.

```bash
# Add a file or all current files under a directory
fapolicyd-cli --file add /opt/myapp/bin/tool --trust-file myapp
fapolicyd-cli --file add /opt/myapp/ --trust-file myapp
fapolicyd-cli --update

# Refresh after approved changes
fapolicyd-cli --file update /opt/myapp/bin/tool
fapolicyd-cli --file update
fapolicyd-cli --update

# Remove trust
fapolicyd-cli --file delete /opt/myapp/bin/tool --trust-file myapp
fapolicyd-cli --update

# Verify
fapolicyd-cli --check-trustdb
fapolicyd-cli --dump-db
```

Trust records include file path, size, and SHA-256 hash.

{: .note }
> Adding a directory records only files present at that time. New or changed files require trust-record updates.
>
> Do not broadly trust frequently changing directories; use narrow rules when trust data would quickly become stale.

| Requirement | Preferred method |
|---|---|
| Stable custom file | Named trust-file entry. |
| Stable application tree | Named trust-file directory entry. |
| Frequently changing files | Narrow `dir=` or `path=` rule. |
| One approved version | `sha256hash=` rule. |
| Untrusted script run by trusted interpreter | `exe=`, subject `trust=1`, and object `path=` or `dir=`. |
| Require target trust | Object `trust=1`. |

## Trust Database Sizing and Recovery

`db_max_size` controls the maximum size of the LMDB trust database. On fapolicyd versions that support it, `db_max_size = auto` calculates an appropriate database map size when the daemon starts or rebuilds its database. This helps accommodate changes to the installed package set without maintaining a fixed manual database-size value.

Before using `auto`, confirm that the installed version supports it:

```bash
man fapolicyd.conf
```

### Rebuild a Full or Damaged Trust Database

Use this procedure when fapolicyd fails because the trust database is full or damaged. Do not remove `/var/lib/fapolicyd/`; remove only the LMDB database files. fapolicyd recreates its database when it starts.

```bash
# Preserve the current configuration before changing it
cp -a /etc/fapolicyd/fapolicyd.conf \
  /etc/fapolicyd/fapolicyd.conf.bak.$(date +%Y%m%d%H%M%S)

# Stop the service before removing its database files
systemctl stop fapolicyd

# Configure automatic trust-database sizing
sed -i 's/^[[:space:]]*db_max_size.*/db_max_size = auto/' \
  /etc/fapolicyd/fapolicyd.conf

# Validate the configuration before starting the daemon
fapolicyd-cli --check-config

# Remove only the old LMDB database files
rm -f /var/lib/fapolicyd/data.mdb
rm -f /var/lib/fapolicyd/lock.mdb

# If repeated failures caused systemd start-rate limiting, clear that state
systemctl reset-failed fapolicyd

# Start fapolicyd; it rebuilds the trust database
systemctl start fapolicyd

# Verify service and trust-database health
systemctl status fapolicyd
fapolicyd-cli --check-trustdb
```

{: .warning }
> Rebuilding the trust database can briefly affect application execution enforcement while `fapolicyd` is stopped or initializing. Perform the procedure during an approved maintenance window and verify application behavior with an approved non-root account.

## Integrity Checking

```bash
grep -E '^[[:space:]]*integrity[[:space:]]*=' \
  /etc/fapolicyd/fapolicyd.conf
```

| Value | Behavior |
|---|---|
| `none` | Path-based trust; default behavior. |
| `size` | Compare current file size with trust record. |
| `sha256` | Compare current SHA-256 hash with trust record. |
| `ima` | Validate against IMA data; requires configured IMA support. |

```bash
vi /etc/fapolicyd/fapolicyd.conf
```

```ini
integrity = sha256
```

```bash
# Restart fapolicyd and verify status
systemctl restart fapolicyd
systemctl status fapolicyd
```

{: .warning }
> `sha256` offers stronger validation than `size` or `none`, but requires current trust records. Test before broad deployment.

## Permissive Mode

Use only during rule development or troubleshooting.

```bash
vi /etc/fapolicyd/fapolicyd.conf
```

```ini
permissive = 1
```

```bash
systemctl restart fapolicyd
```

Return to enforcement:

```ini
permissive = 0
```

```bash
systemctl restart fapolicyd
```

{: .warning }
> Do not leave `fapolicyd` permissive after testing.

## Troubleshoot Denials

```bash
ausearch -ts recent -m fanotify -i
```

A denial can include:

```text
rule=<number> dec=deny_audit perm=<open-or-execute> \
auid=<uid> exe=<requesting-executable> \
path=<target-path> ftype=<file-type> trust=<0-or-1>
```

| Field | Use |
|---|---|
| `rule=` | Matching compiled-rule number. |
| `perm=` | Required `open` or `execute` permission. |
| `exe=` / `path=` | Requesting executable / denied target. |
| `ftype=` / `trust=` | Target MIME type / subject or object trust state. |

Troubleshooting sequence:

1. Identify the denied target and matching rule.
2. Review `fapolicyd-cli --list`.
3. Check type: `fapolicyd-cli --ftype <path>`.
4. Determine whether a trust entry or narrow rule is appropriate.
5. Place an allow rule before the matching deny rule.
6. Run `fagenrules --load` and `fapolicyd-cli --reload-rules`.
7. Retest with an approved non-root account.

### Temporary Real-Time Debugging

```bash
# Stop the service and run fapolicyd in foreground debug-deny permissive mode
systemctl stop fapolicyd
fapolicyd --debug-deny --permissive
```

Reproduce the issue, review output, then stop the foreground process with `Ctrl-c`.

```bash
# Restore normal service operation
systemctl start fapolicyd
systemctl status fapolicyd
```

{: .warning }
> Manual foreground execution disables normal service management for the session. Use only from a console or approved maintenance session and restore the service immediately afterward.

## Quick Reference

| Task | Command |
|---|---|
| Service status | `systemctl status fapolicyd` |
| List active rules | `fapolicyd-cli --list` |
| View numbered compiled rules | `nl -ba /etc/fapolicyd/compiled.rules` |
| Check/compile rules | `fagenrules --check`; `fagenrules --load` |
| Reload rules | `fapolicyd-cli --reload-rules` |
| Check file type | `fapolicyd-cli --ftype /path/to/file` |
| Add trusted file/directory | `fapolicyd-cli --file add /path --trust-file <name>` |
| Refresh trust records | `fapolicyd-cli --file update [/path]` |
| Load trust changes | `fapolicyd-cli --update` |
| Check trust database/configuration | `fapolicyd-cli --check-trustdb`; `fapolicyd-cli --check-config` |
| Search recent denials | `ausearch -ts recent -m fanotify -i` |
| Rebuild trust database | Stop `fapolicyd`; remove only `data.mdb` and `lock.mdb`; start `fapolicyd`; run `fapolicyd-cli --check-trustdb` |

## References

| Topic | Reference |
|---|---|
| Restricting execution with `fapolicyd` (RHEL 10) | [Red Hat Enterprise Linux 10: Restricting application execution with fapolicyd](https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/10/html/automating_system_administration_by_using_rhel_system_roles/restricting-the-execution-of-applications-by-using-the-fapolicyd-rhel-system-role) |
| Blocking and allowing applications (RHEL 9) | [Red Hat Enterprise Linux 9: Blocking and allowing applications with fapolicyd](https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/9/html/security_hardening/assembly_blocking-and-allowing-applications-using-fapolicyd_security-hardening) |
| File access policy daemon | `man fapolicyd` |
| Daemon configuration | `man fapolicyd.conf` |
| Policy management CLI | `man fapolicyd-cli` |
| Rule syntax | `man fapolicyd.rules` |
| Trust file syntax | `man fapolicyd.trust` |
| Rule compiler | `man fagenrules` |

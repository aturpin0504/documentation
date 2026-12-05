---
layout: default
title: fapolicyd
parent: Quick Reference
grand_parent: RHEL
nav_order: 20
---

# fapolicyd: File Access Policy Daemon

Application allow-listing, trusted-file management, rule creation, and troubleshooting.

> **Scope:** RHEL 8.6–10 systems using the `rules.d/`, `trust.d/`, `fagenrules`, and `fapolicyd-cli` workflow.
>
> **Administrative workflow:** Run configuration changes from the root shell after `sudo -i`.

{: .important }
> `fapolicyd` restricts unauthorized application execution for regular users. It does not block `root` from executing unauthorized applications.
>
> Test enforcement behavior with an approved non-root account.

## Overview

`fapolicyd` is an application allow-listing daemon. When a process opens or executes a file, the kernel sends a fanotify event to `fapolicyd`. The daemon evaluates the request against ordered rules and trust data.

`fapolicyd` can use:

- RPM database trust for RPM-managed software.
- Local trust files for approved non-RPM software.
- Allow or deny rules for specific processes, files, directories, hashes, and file types.
- Integrity checking by path, size, SHA-256 hash, or IMA.

## Components

| Component | Purpose |
|---|---|
| `fapolicyd` | Service that evaluates fanotify events. |
| `fapolicyd-cli` | Trust, rule, configuration, and diagnostic utility. |
| `fagenrules` | Compiles `/etc/fapolicyd/rules.d/` into `compiled.rules`. |
| `rpm-plugin-fapolicyd` | Synchronizes RPM package changes with the trust database. |

## Trust Model

| Software Type | Trust Status |
|---|---|
| RPM-managed software installed through `dnf` or `rpm` | Trusted through the RPM database. |
| Custom scripts, binaries, and application files | Untrusted by default. |
| Files added to `fapolicyd.trust` or `trust.d/` | Locally trusted. |
| Files matched by a rule without `trust=` | Allowed or denied according to the rule, regardless of trust state. |

Use trust files for stable custom files. Use narrow rules for frequently changing or intentionally untrusted files.

```bash
# Load local trust-file changes
fapolicyd-cli --update
```

## Configuration Locations

| Location | Purpose |
|---|---|
| `/etc/fapolicyd/fapolicyd.conf` | Daemon configuration, including integrity and permissive modes. |
| `/etc/fapolicyd/fapolicyd.trust` | Local trusted-file entries. |
| `/etc/fapolicyd/trust.d/` | Additional named trust files. |
| `/etc/fapolicyd/rules.d/` | Source allow/deny rule files. |
| `/etc/fapolicyd/compiled.rules` | Generated active ruleset; do not edit directly. |

## Rule Processing and Order

`fagenrules` merges rule files from `/etc/fapolicyd/rules.d/` in numeric filename order. `fapolicyd` evaluates the compiled rules from top to bottom using **first-match-wins**.

> **Rule-order principle:** A specific allow rule must appear before the broader deny rule it is intended to override.

View active rules:

```bash
fapolicyd-cli --list
nl -ba /etc/fapolicyd/compiled.rules
```

### Typical RHEL Rule Ordering

Installed rule files can vary by RHEL version and local policy. Review the actual host configuration rather than assuming every file exists.

| Typical Order | Rule Category | Purpose |
|---:|---|---|
| `10` | Language rules | Interpreters and language-based applications. |
| `20` | Dracut rules | Initramfs and Dracut activity. |
| `21` | Updater rules | Authorized software-update activity. |
| `30` | Pattern rules | Recognized execution patterns. |
| `40` | ELF rules | Native compiled Linux executables. |
| `41` | Shared-object rules | Shared libraries, commonly `.so` files. |
| `42` | Trusted ELF rules | Trusted native executables. |
| `70` | Trusted language rules | Trusted scripts and language runtimes. |
| `72` | Shell rules | Shell execution and shell scripts. |
| `90` | Deny-execute rules | General execution denials. |
| `95` | Allow-open rules | Allowed file-open activity. |

### ELF Rules

**ELF** means Executable and Linkable Format, the binary format used by native Linux executables and shared libraries.

ELF rules apply to compiled programs, such as C or C++ binaries. They do not describe interpreted scripts such as Bash or Python source files.

## Rule Syntax

Rules use this format:

```text
decision permission subject : object
```

| Component | Meaning |
|---|---|
| Decision | Allow or deny result, optionally with logging. |
| Permission | File action being evaluated. |
| Subject | Requesting process or user. |
| Object | Target file or directory. |

Example:

```text
allow perm=execute exe=/usr/bin/bash trust=1 : path=/opt/myapp/bin/task.sh trust=0
```

This allows trusted `/usr/bin/bash` to execute the specified untrusted script.

### Decisions and Permissions

| Field | Values | Meaning |
|---|---|---|
| Decision | `allow`, `allow_audit`, `allow_syslog`, `allow_log` | Permit the request, optionally logging it. |
| Decision | `deny`, `deny_audit`, `deny_syslog`, `deny_log` | Block the request, optionally logging it. |
| Permission | `perm=open` | File-open request, including libraries and scripts opened by interpreters. |
| Permission | `perm=execute` | Execute request. |
| Permission | `perm=any` | Open or execute request. |

### Common Rule Attributes

| Side | Attribute | Purpose | Example |
|---|---|---|---|
| Subject | `all` | Match any requesting process. | `all` |
| Subject | `exe=` | Match executable path. | `exe=/usr/bin/bash` |
| Subject | `comm=` | Match process name. | `comm=bash` |
| Subject | `uid=` / `gid=` | Match effective user or group ID. | `uid=48` |
| Subject | `auid=` | Match original login identity. | `auid=1000` |
| Subject | `trust=` | Match trust state of requesting executable. | `trust=1` |
| Subject | `pattern=` | Match execution pattern. | `pattern=ld_so` |
| Object | `all` | Match any target. | `all` |
| Object | `path=` | Match one exact path. | `path=/opt/myapp/bin/tool` |
| Object | `dir=` | Match files below a directory. Use a trailing slash. | `dir=/opt/myapp/scripts/` |
| Object | `ftype=` | Match the fapolicyd MIME type. | `ftype=text/x-shellscript` |
| Object | `sha256hash=` | Match one SHA-256 file hash. | `sha256hash=<hash>` |
| Object | `trust=` | Match target-file trust state. | `trust=0` |

## Rules, Trust, and Hashes

A rule can match a file path without checking whether the file is trusted:

```text
allow perm=execute all : path=/opt/example/app
```

Require the target file to be trusted:

```text
allow perm=execute all : path=/opt/example/app trust=1
```

Allow execution of any trusted target:

```text
allow perm=execute all : all trust=1
```

Allow a specific trusted interpreter to run an untrusted script:

```text
allow perm=execute exe=/usr/bin/bash trust=1 : path=/opt/myapp/bin/task.sh trust=0
```

Allow one known file version by SHA-256 hash:

```text
allow perm=execute all : sha256hash=<approved-sha256-hash>
```

> **Note:** `path=` and `dir=` identify file locations; they do not establish trust. Add `trust=1` when policy requires trust validation.

## Create and Apply Rules

Create local rules with numeric prefixes that place them before the deny rule they must override.

```bash
vi /etc/fapolicyd/rules.d/71-myapp.rules
```

Example script rule:

```text
allow perm=execute exe=/usr/bin/bash trust=1 : path=/opt/myapp/bin/task.sh trust=0
```

Check the file type before using `ftype=`:

```bash
fapolicyd-cli --ftype /opt/myapp/bin/task.sh
```

Compile and apply changes:

```bash
# Check whether source rules differ from compiled.rules
fagenrules --check

# Compile source files into compiled.rules
fagenrules --load

# Reload the active compiled rules
fapolicyd-cli --reload-rules

# Validate configuration and review active rules
fapolicyd-cli --check-config
fapolicyd-cli --list
```

## Manage Trusted Files

Use a named trust file for each application or directory tree.

```bash
# Add one stable file to /etc/fapolicyd/trust.d/myapp
fapolicyd-cli --file add /opt/myapp/bin/tool --trust-file myapp

# Add all current files beneath a stable directory
fapolicyd-cli --file add /opt/myapp/ --trust-file myapp

# Load trust-file changes
fapolicyd-cli --update
```

A trust entry includes the file path, file size, and SHA-256 hash.

After an approved update, refresh trust records:

```bash
# Refresh one file
fapolicyd-cli --file update /opt/myapp/bin/tool

# Refresh all locally trusted files
fapolicyd-cli --file update

# Load updated trust records
fapolicyd-cli --update
```

Remove a trust entry:

```bash
fapolicyd-cli --file delete /opt/myapp/bin/tool --trust-file myapp
fapolicyd-cli --update
```

Verify trust data:

```bash
fapolicyd-cli --check-trustdb
fapolicyd-cli --dump-db
```

{: .note }
> Adding a directory records files present when the command runs. New or modified files require a trust-file update.
>
> Do not broadly trust frequently changing directories. Use a narrow rule when trust data would become stale quickly.

## Choose Trust or Rules

| Requirement | Preferred Method |
|---|---|
| Stable custom binary or script | Add the file to a named trust file. |
| Stable application directory | Add the directory to a named trust file. |
| Frequently changing files | Add a narrow `dir=` or `path=` rule. |
| One approved file version | Use `sha256hash=`. |
| Untrusted script called by a trusted interpreter | Use `exe=`, subject `trust=1`, and object `path=` or `dir=`. |
| Require target trust | Use object `trust=1`. |

## Integrity Checking

The `integrity` option controls how trusted files are validated.

```bash
grep -E '^[[:space:]]*integrity[[:space:]]*=' \
  /etc/fapolicyd/fapolicyd.conf
```

| Value | Behavior |
|---|---|
| `none` | Trust based on file path; default behavior. |
| `size` | Compare current size to the trust record. |
| `sha256` | Compare current SHA-256 hash to the trust record. |
| `ima` | Validate against IMA data; requires separately configured IMA support. |

Configure SHA-256 integrity checking:

```bash
vi /etc/fapolicyd/fapolicyd.conf
```

```ini
integrity = sha256
```

Apply the change:

```bash
systemctl restart fapolicyd
systemctl status fapolicyd
```

{: .warning }
> `sha256` provides stronger validation than `size` or `none`, but requires current trust records. Test before broad deployment.

## Permissive Mode

Use permissive mode only while developing or troubleshooting rules.

```bash
vi /etc/fapolicyd/fapolicyd.conf
```

```ini
permissive = 1
```

Apply the change:

```bash
systemctl restart fapolicyd
```

Return to enforcement after testing:

```ini
permissive = 0
```

```bash
systemctl restart fapolicyd
```

{: .warning }
> Do not leave `fapolicyd` in permissive mode after testing.

## Troubleshoot Denials

Search recent fapolicyd audit events:

```bash
ausearch -ts recent -m fanotify -i
```

A denial can include:

```text
rule=<number> dec=deny_audit perm=<open-or-execute> \
auid=<uid> exe=<requesting-executable> \
path=<target-path> ftype=<file-type> trust=<0-or-1>
```

Use the denial to identify:

| Field | Use |
|---|---|
| `rule=` | Matching compiled rule number. |
| `perm=` | Required permission: `open` or `execute`. |
| `exe=` | Requesting executable. |
| `path=` | Target file. |
| `ftype=` | Target MIME type. |
| `trust=` | Trust state of subject or object. |

Troubleshooting sequence:

1. Identify the matching rule and denied target.
2. Review `fapolicyd-cli --list`.
3. Check the file type with `fapolicyd-cli --ftype <path>`.
4. Determine whether the file should be trusted or allowed by a narrow rule.
5. Place the allow rule before the matching deny rule.
6. Run `fagenrules --load` and `fapolicyd-cli --reload-rules`.
7. Retest with an approved non-root account.

### Temporary Real-Time Debugging

For a short troubleshooting session:

```bash
systemctl stop fapolicyd
fapolicyd --debug-deny --permissive
```

Reproduce the issue, review output, then stop the foreground process with `Ctrl-c`.

Restore normal service management:

```bash
systemctl start fapolicyd
systemctl status fapolicyd
```

{: .warning }
> Running `fapolicyd` manually disables normal service management for that troubleshooting session. Perform this only from a console or approved maintenance session, and restore the service immediately after testing.

## Quick Reference

| Task | Command |
|---|---|
| Check service status | `systemctl status fapolicyd` |
| List active rules in order | `fapolicyd-cli --list` |
| View compiled rules | `nl -ba /etc/fapolicyd/compiled.rules` |
| Check rule changes | `fagenrules --check` |
| Compile rules | `fagenrules --load` |
| Reload rules | `fapolicyd-cli --reload-rules` |
| Check file type | `fapolicyd-cli --ftype /path/to/file` |
| Add trusted file or directory | `fapolicyd-cli --file add /path --trust-file <name>` |
| Refresh trust records | `fapolicyd-cli --file update [/path]` |
| Load trust updates | `fapolicyd-cli --update` |
| Check trust database | `fapolicyd-cli --check-trustdb` |
| Check daemon configuration | `fapolicyd-cli --check-config` |
| Search recent denials | `ausearch -ts recent -m fanotify -i` |

## References

- [Red Hat Enterprise Linux 10: Restricting application execution with fapolicyd](https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/10/html/automating_system_administration_by_using_rhel_system_roles/restricting-the-execution-of-applications-by-using-the-fapolicyd-rhel-system-role)
- [Red Hat Enterprise Linux 9: Blocking and allowing applications with fapolicyd](https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/9/html/security_hardening/assembly_blocking-and-allowing-applications-using-fapolicyd_security-hardening)
- `man fapolicyd`
- `man fapolicyd.conf`
- `man fapolicyd-cli`
- `man fapolicyd.rules`
- `man fapolicyd.trust`
- `man fagenrules`

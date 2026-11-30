---
layout: default
title: fapolicyd
parent: Quick Reference
grand_parent: RHEL
nav_order: 19
---

# fapolicyd: File Access Policy Daemon (Admin Guide)

## Overview

`fapolicyd` is a RHEL application allow-listing daemon that controls program execution and file access.

When a process opens or executes a file, the kernel sends a `fanotify` event to `fapolicyd`. The daemon evaluates the request against its compiled ruleset using process and file attributes, including trust status derived from the RPM database and local trust files.

{: .note }
> This guide covers the `rules.d/`, `trust.d/`, `fagenrules`, and `fapolicyd-cli` workflow for RHEL 8.6 through RHEL 10.

## Components and Trust

The `fapolicyd` framework includes:

- The `fapolicyd` service
- Command-line utilities, including `fapolicyd-cli` and `fagenrules`
- The `fapolicyd` RPM plugin

The framework uses the concept of **trust**:

- **RPM-managed software** installed with `dnf` or `rpm` is trusted automatically through the RPM database. The `rpm-plugin-fapolicyd` plugin synchronizes package changes with `fapolicyd`.
- **Non-RPM software**, including custom scripts, third-party binaries, and in-house tools, is untrusted by default.

Non-RPM software can be managed in either of the following ways:

- Add stable files to `/etc/fapolicyd/fapolicyd.trust` or a file in `/etc/fapolicyd/trust.d/`.
- Create a narrowly scoped access-control rule for files that should remain untrusted or change frequently.

After modifying local trust files, update the active trust database:

```bash
fapolicyd-cli --update
```

## Configuration Files and Directories

The `fapolicyd` service configuration is located in `/etc/fapolicyd/`.

- `/etc/fapolicyd/fapolicyd.trust`  
  Contains locally trusted files.

- `/etc/fapolicyd/trust.d/`  
  Contains additional trust files. Use this directory to organize trusted-file entries across multiple files.

- `/etc/fapolicyd/rules.d/`  
  Contains source files with allow and deny access rules. Numeric prefixes in file names determine rule order.

- `/etc/fapolicyd/compiled.rules`  
  Contains the active compiled ruleset. The `fagenrules` script merges files from `rules.d/` into this file. Do not normally edit this file directly; modify the appropriate file in `rules.d/` and regenerate the compiled ruleset.

- `/etc/fapolicyd/fapolicyd.conf`  
  Contains daemon configuration options, including integrity-checking and performance settings.

## How Rules Work: First Match Wins

{: .important }
> Rule files in `/etc/fapolicyd/rules.d/` are merged in numerical filename order. `fapolicyd` evaluates the resulting rules from top to bottom using **first-match-wins**. As soon as one rule matches a request, evaluation stops.

Because of first-match-wins, a specific allow rule must appear before the broader deny rule it is intended to override.

The following table shows common rule categories and ordering used by RHEL-provided policies. Installed rule files can vary by RHEL release and local policy.

| Typical Order | Rule Category | Purpose |
|---:|---|---|
| 10 | Language rules | Rules for interpreted or language-based applications and scripts. |
| 20 | Dracut-related rules | Rules related to Dracut and initramfs generation. |
| 21 | Updater rules | Rules that support authorized software-update processes. |
| 30 | Patterns | Rules for recognized file or execution patterns. |
| 40 | ELF rules | Rules governing native Linux executable files. |
| 41 | Shared-object rules | Rules for shared libraries, typically files with the `.so` extension. |
| 42 | Trusted ELF rules | Rules that allow trusted ELF binaries. |
| 70 | Trusted language rules | Rules for trusted interpreters, scripts, or language runtimes. |
| 72 | Shell rules | Rules governing shell execution and shell scripts. |
| 90 | Deny-execute rules | General rules that deny execution when no earlier rule matches. |
| 95 | Allow-open rules | Rules that allow file-open requests under specified conditions. |

Verify the actual rules and their evaluation order on the host:

```bash
fapolicyd-cli --list
```

### ELF Rules

**ELF** stands for **Executable and Linkable Format**, the standard binary format used by most Linux executables and shared libraries.

In `fapolicyd`, ELF rules identify and control compiled native binaries, such as programs written in C or C++, rather than interpreted files such as Bash or Python scripts.

## Defining and Managing Rules

`fapolicyd` evaluates file-access requests against the compiled ruleset. Rules can allow, deny, or audit access based on attributes of the requesting process and the target file.

Rules use the following format:

```text
decision permission subject : object
```

- **Subject** — The process or user making the request; appears to the left of `:`.
- **Object** — The file being opened or executed; appears to the right of `:`.

### Decisions and Permissions

| Field | Values | Meaning |
|---|---|---|
| **Decision** | `allow`, `allow_audit`, `allow_syslog`, `allow_log` | Permit the request, optionally recording it through audit, syslog, or the configured log destination. |
|  | `deny`, `deny_audit`, `deny_syslog`, `deny_log` | Block the request, optionally recording it through audit, syslog, or the configured log destination. |
| **Permission** | `perm=open` | Matches file-open requests, including libraries and scripts opened by an interpreter. |
|  | `perm=execute` | Matches attempts to execute a file. |
|  | `perm=any` | Matches both open and execute requests. |

### Rule Attributes

| Side | Attribute | Meaning | Example |
|---|---|---|---|
| Subject | `all` | Matches any requesting process or user. | `all` |
| Subject | `exe=` | Full path of the executable making the request. | `exe=/usr/bin/bash` |
| Subject | `comm=` | Short command name of the requesting process. | `comm=bash` |
| Subject | `uid=` / `gid=` | Effective user ID or group ID of the process. | `uid=48` |
| Subject | `auid=` | Audit user ID associated with the login session. | `auid=1000` |
| Subject | `trust=` | Whether the requesting executable is trusted. | `trust=1` |
| Subject | `pattern=` | Execution pattern, such as `normal`, `static`, `ld_preload`, or `ld_so`. | `pattern=ld_so` |
| Object | `all` | Matches any target file. | `all` |
| Object | `path=` | Matches one exact target path. | `path=/opt/myapp/bin/tool` |
| Object | `dir=` | Matches files under a target directory. Use a trailing `/` for a directory-prefix match. | `dir=/opt/myapp/scripts/` |
| Object | `ftype=` | Matches the MIME type recognized by `fapolicyd`. | `ftype=text/x-shellscript` |
| Object | `sha256hash=` | Matches one exact SHA-256 hash. | `sha256hash=<64-character-hash>` |
| Object | `trust=` | Whether the target file is trusted. | `trust=0` |

### Rules, Trust, and Integrity Checking

Rules make the access decision. Trust is an attribute that a rule can use when determining whether it matches.

Trust sources include:

- RPM-managed files in the RPM database
- `/etc/fapolicyd/fapolicyd.trust`
- Files in `/etc/fapolicyd/trust.d/`

A rule that does not include `trust=1` or `trust=0` can match without using the target file's trust status.

This rule allows execution based only on the target path:

```text
allow perm=execute all : path=/opt/example/app
```

This rule requires the target file to be at the specified path and trusted:

```text
allow perm=execute all : path=/opt/example/app trust=1
```

This rule allows execution only when the target file is trusted:

```text
allow perm=execute all : all trust=1
```

The subject and object can each have their own trust condition:

```text
allow perm=execute exe=/usr/bin/bash trust=1 : path=/opt/myapp/bin/task.sh trust=0
```

This rule means:

- The requesting process must be `/usr/bin/bash`.
- The `/usr/bin/bash` executable must be trusted.
- The target must be `/opt/myapp/bin/task.sh`.
- The target script may be untrusted.

A rule can also match a specific file version directly by hash:

```text
allow perm=execute all : sha256hash=<approved-sha256-hash>
```

A `sha256hash=` rule is a direct rule-level hash comparison. It does not require the file to be in the trust database unless the rule also includes `trust=1`.

> A `path=` or `dir=` match identifies a file location; it does not establish trust. Use `trust=1` when the policy requires the requesting executable or target file to be trusted.

### Checking File Types

Before writing an `ftype=` rule, check the MIME type that `fapolicyd` assigns to the file:

```bash
fapolicyd-cli --ftype /opt/myapp/bin/task.sh
```

Use the reported value in the rule. The type reported by `fapolicyd` can differ from the output of the `file` command.

### Checking and Applying Rules

List the active compiled rules in evaluation order:

```bash
fapolicyd-cli --list
```

View the active compiled rules file:

```bash
cat /etc/fapolicyd/compiled.rules
```

Display compiled rules with line numbers:

```bash
nl -ba /etc/fapolicyd/compiled.rules
```

Check whether source rules differ from the active compiled ruleset:

```bash
fagenrules --check
```

After modifying a file in `/etc/fapolicyd/rules.d/`, compile and reload the rules:

```bash
fagenrules --load
fapolicyd-cli --reload-rules
```

## Managing Trusted Files

Use local trust files for non-RPM software that is expected to remain stable, such as a custom binary, script, or application release.

Each trust record includes:

- Full path
- File size
- SHA-256 hash

Add a file or directory to a named trust file:

```bash
# Creates or updates /etc/fapolicyd/trust.d/myapp
fapolicyd-cli --file add /opt/myapp/bin/tool --trust-file myapp
fapolicyd-cli --file add /opt/myapp/ --trust-file myapp

# Load trust-file changes into the active trust database
fapolicyd-cli --update
```

When a trusted file changes, refresh its trust record after an approved update:

```bash
fapolicyd-cli --file update /opt/myapp/bin/tool
fapolicyd-cli --update
```

To refresh all locally trusted files:

```bash
fapolicyd-cli --file update
fapolicyd-cli --update
```

{: .note }
> Adding a directory trusts the files present when the command runs. New or modified files require a trust-file update. For directories containing frequent or uncontrolled changes, use a narrowly scoped access rule instead of repeatedly refreshing trust records.

Remove a file from a named trust file:

```bash
fapolicyd-cli --file delete /opt/myapp/bin/tool --trust-file myapp
fapolicyd-cli --update
```

Check for missing or changed trusted files:

```bash
fapolicyd-cli --check-trustdb
```

## Choosing Between Trust and Rules

| Requirement | Preferred Method |
|---|---|
| Trust a stable custom binary or script | Add it to `fapolicyd.trust` or a file in `trust.d/`. |
| Trust all currently deployed files in a stable application directory | Add the directory to a named trust file. |
| Allow a frequently changing application directory | Use a narrowly scoped `dir=` rule. |
| Allow only one known file version | Use a `sha256hash=` rule. |
| Allow an untrusted script only when called by a specific trusted interpreter | Use `exe=`, subject `trust=1`, and object `path=` or `dir=`. |
| Require that a target file be trusted | Use object `trust=1`. |

## Testing and Troubleshooting

### Test Changes in Permissive Mode

Use permissive mode when developing or validating rules. In permissive mode, `fapolicyd` permits requests that would otherwise be denied.

Logging depends on the matching rule's logging decision, such as `deny_audit` or `deny_syslog`, and on the system audit configuration.

```ini
# /etc/fapolicyd/fapolicyd.conf
permissive = 1
```

Restart the service after changing this setting:

```bash
systemctl restart fapolicyd
```

After validating the policy, return to enforcing mode:

```ini
permissive = 0
```

```bash
systemctl restart fapolicyd
```

### Identify Denied Requests

Search recent fanotify events recorded by the audit subsystem:

```bash
ausearch -ts recent -m fanotify -i
```

A denial may resemble:

```text
rule=11 dec=deny_audit perm=open auid=48 pid=10245 exe=/usr/sbin/php-fpm : path=/var/www/html/password/index.php ftype=text/x-php trust=0
```

Use the event details to build a targeted rule:

- `rule=11` — The matching rule number. Compare it to `fapolicyd-cli --list`.
- `perm=` — Use the reported permission, such as `open` or `execute`.
- `exe=` — Identifies the requesting executable.
- `path=` — Identifies the target file.
- `ftype=` — Provides the MIME type for a targeted rule.
- `trust=` — Indicates whether the subject or object was trusted.

If an allow rule should override a deny, ensure its compiled rule number is lower than the denying rule.

### Debug Denials in Real Time

For a short troubleshooting session, run `fapolicyd` in debug mode after stopping the service:

```bash
systemctl stop fapolicyd
fapolicyd --debug-deny --permissive
```

Reproduce the issue and review the denial output. Stop the foreground debug process with `Ctrl+C`, then restore the service:

```bash
systemctl start fapolicyd
```

{: .warning }
> Running `fapolicyd` manually stops normal service management for the troubleshooting session. Perform this from a console or approved maintenance session, and restore `fapolicyd.service` immediately after testing.

Do not leave the service stopped or leave the host in permissive mode after troubleshooting.

### Integrity Checking

The `integrity` setting in `/etc/fapolicyd/fapolicyd.conf` controls how `fapolicyd` validates files when evaluating trust status.

Check the current integrity setting:

```bash
grep -E '^[[:space:]]*integrity[[:space:]]*=' /etc/fapolicyd/fapolicyd.conf
```

To display only the configured value:

```bash
grep -E '^[[:space:]]*integrity[[:space:]]*=' /etc/fapolicyd/fapolicyd.conf | awk -F= '{gsub(/[[:space:]]/, "", $2); print $2}'
```

| Value | Behavior |
|---|---|
| `none` | Checks trust by path only; this is the default. |
| `size` | Compares the current file size to the trust record. |
| `sha256` | Compares the current SHA-256 hash to the trust record. |
| `ima` | Uses the kernel Integrity Measurement Architecture (IMA) subsystem. Requires IMA configuration and extended-attribute (xattr) support on filesystems containing executable files. |

For stronger validation of trusted files, configure:

```ini
# /etc/fapolicyd/fapolicyd.conf
integrity = sha256
```

Then restart `fapolicyd`:

```bash
systemctl restart fapolicyd
```

Verify the active setting after restarting:

```bash
grep -E '^[[:space:]]*integrity[[:space:]]*=' /etc/fapolicyd/fapolicyd.conf
```

## Quick Reference

| Task | Command |
|---|---|
| Check service status | `systemctl status fapolicyd` |
| List active rules in order | `fapolicyd-cli --list` |
| Check rule changes before compiling | `fagenrules --check` |
| Compile source rules | `fagenrules --load` |
| Reload compiled rules | `fapolicyd-cli --reload-rules` |
| Check a file's `fapolicyd` MIME type | `fapolicyd-cli --ftype /path/to/file` |
| Add a file or directory to a trust file | `fapolicyd-cli --file add /path --trust-file <name>` |
| Refresh changed trust entries | `fapolicyd-cli --file update [/path]` |
| Load trust-file changes | `fapolicyd-cli --update` |
| Check trust database mismatches | `fapolicyd-cli --check-trustdb` |
| Check daemon configuration | `fapolicyd-cli --check-config` |
| Find recent audit events | `ausearch -ts recent -m fanotify -i` |
| Run a temporary denial debugger | `fapolicyd --debug-deny --permissive` |
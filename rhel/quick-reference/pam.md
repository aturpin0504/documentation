---
layout: default
title: PAM
parent: Quick Reference
grand_parent: RHEL
nav_order: 26
---

# Pluggable Authentication Modules (PAM)

How RHEL authenticates users, enforces account policies, and sets up sessions using `/etc/pam.d/` and `authselect`.

> **Scope:** RHEL 8–10 systems.  
> **Administrative workflow:** Run configuration changes from the root shell after `sudo -i`.

{: .warning }
> PAM controls every login, `su`, and `sudo` check on the system. Always keep an active root session open when testing PAM changes, and do **not** edit `/etc/pam.d/system-auth` or `/etc/pam.d/password-auth` directly—use [`authselect`]({{ '/rhel/quick-reference/authselect/' | relative_url }}) so system updates do not overwrite your changes.

## Overview

Without PAM, every program that authenticates users (`sshd`, `sudo`, `su`, `login`, graphical logins) would have to implement its own code for local passwords, Active Directory, smart cards, lockouts, and home-directory creation.

Instead, PAM sits in the middle as a shared framework:

1. An application (for example, `sshd`) asks PAM to handle a request using the policy file matching its service name: `/etc/pam.d/sshd`.
2. PAM reads that file **top to bottom**, running each listed module (`.so` file in `/lib64/security/`).
3. Each module returns success or failure, and PAM's **control flags** decide whether to continue, stop immediately, or return an overall pass/fail to the application.

## The Four Module Types

Every rule in `/etc/pam.d/<service>` starts with one of four **types** (phases of authentication):

| Type | Question It Answers | Examples |
|---|---|---|
| `auth` | **Who are you?** Verifies identity (password, SSH key, smart card) and checks/records failed attempts. | `pam_faillock.so`, `pam_unix.so`, `pam_sss.so` |
| `account` | **Are you allowed right now?** Checks whether the account is valid, unlocked, non-expired, and permitted on this host. | `pam_nologin.so`, `pam_access.so`, `pam_sss.so` |
| `password` | **Can you change your password?** Enforces complexity, history, and updates the password store. | `pam_pwquality.so`, `pam_pwhistory.so`, `pam_unix.so` |
| `session` | **What needs to be set up or torn down?** Runs before the shell starts and after logout. | `pam_oddjob_mkhomedir.so`, `pam_limits.so`, `pam_systemd.so` |

A single module can appear under multiple types. For example, `pam_faillock.so` appears in both `auth` (to count failures) and `account` (to enforce the lockout), and `pam_unix.so` appears in `auth`, `account`, `password`, and `session`.

## Rule Syntax and Control Flags

Each line in `/etc/pam.d/<service>` follows this format:

```text
<type>  <control>  <module-path>  [module-arguments]
```

For example:

```text
auth    required   pam_faillock.so preauth silent
auth    sufficient pam_unix.so try_first_pass
auth    required   pam_deny.so
```

A leading `-` before the type (such as `-auth`) tells PAM to silently ignore the line if the module `.so` file is not installed on the system.

### Control Flags

| Control | Behavior |
|---|---|
| `required` | Must succeed for the stack to pass. If it fails, PAM **continues** evaluating the remaining rules in that type before failing at the end (so attackers cannot tell which check failed). |
| `requisite` | Must succeed, and **stops immediately** on failure without running later modules of that type. |
| `sufficient` | If it succeeds **and no earlier `required` module failed**, PAM immediately returns success for that type. If it fails, PAM simply moves on to the next line. |
| `optional` | Success or failure is ignored unless it is the only module in that type. Used for helper tasks like `pam_oddjob_mkhomedir.so`. |
| `include` | Inserts another file's rules (such as `system-auth`) inline into the **same** stack. A `sufficient` match inside the included file returns from the calling stack too. |
| `substack` | Runs another file's rules in an **isolated sub-stack**. A `sufficient` match inside the substack exits only the substack and resumes the calling file. |

### Why Rule Order Matters

Because PAM evaluates top to bottom, order changes behavior:

- `pam_faillock.so preauth` must run **before** `pam_unix.so` / `pam_sss.so` so a locked account is rejected before checking the password.
- `pam_unix.so` / `pam_sss.so` is typically `sufficient`: if the password is valid (and `preauth` passed), PAM skips the rest of the `auth` stack.
- `pam_faillock.so authfail` sits **after** `sufficient` password checks, so it only runs when authentication failed and increments the failure tally.
- `pam_deny.so` is often the final `required` rule in `auth`: if no `sufficient` module succeeded above it, PAM reaches `pam_deny.so` and denies access.

## `system-auth` vs. `password-auth`

Most service files in `/etc/pam.d/` are short because they `include` or `substack` one of two shared profiles managed by `authselect`:

| Shared File | Used By | Examples |
|---|---|---|
| `/etc/pam.d/system-auth` | Local console and local privilege escalation | `login`, `su`, `sudo`, `passwd` |
| `/etc/pam.d/password-auth` | Network and remote authentication services | `sshd`, `cockpit` |

Each file in `/etc/pam.d/` can also have its own service-specific rules before or after including `system-auth` or `password-auth`.

## Common PAM Modules on RHEL

| Module | Purpose |
|---|---|
| `pam_unix.so` | Authenticates and manages local accounts (`/etc/passwd`, `/etc/shadow`). |
| `pam_sss.so` | Authenticates and checks accounts against SSSD (Active Directory, Red Hat IdM, LDAP). |
| `pam_faillock.so` | Locks accounts after repeated failed login attempts (configured in `/etc/security/faillock.conf`). |
| `pam_pwquality.so` | Enforces password complexity rules (configured in `/etc/security/pwquality.conf`). |
| `pam_pwhistory.so` | Prevents password reuse (configured in `/etc/security/pwhistory.conf`). |
| `pam_oddjob_mkhomedir.so` | Creates missing home directories from `/etc/skel/` on first login via `oddjobd`. |
| `pam_succeed_if.so` | Evaluates conditions such as `uid >= 1000` or group membership before allowing/skipping rules. |
| `pam_wheel.so` | Restricts `su` access to members of the `wheel` group. |
| `pam_limits.so` | Applies resource limits (open files, processes) from `/etc/security/limits.conf` and `limits.d/`. |
| `pam_nologin.so` | Blocks non-root logins when `/etc/nologin` exists. |
| `pam_deny.so` / `pam_permit.so` | Explicitly denies or permits access (commonly used as a fallback or placeholder). |

## Key Locations

| Location | Purpose |
|---|---|
| `/etc/pam.d/` | Per-service PAM policy files (`sshd`, `sudo`, `su`, `system-auth`, `password-auth`). |
| `/etc/pam.d/other` | Fallback policy for any service without its own file in `/etc/pam.d/` (defaults to `pam_deny.so`). |
| `/etc/security/` | Module configuration files (`faillock.conf`, `pwquality.conf`, `pwhistory.conf`, `limits.conf`, `access.conf`). |
| `/lib64/security/` | Compiled PAM module `.so` files. |
| `/etc/authselect/` | Active `authselect` state and custom profiles under `/etc/authselect/custom/`. |
| `/var/log/secure` | Authentication, `sudo`, `sshd`, and PAM error/lockout logs. |

## Inspect and Troubleshoot PAM

```bash
# List service policies in /etc/pam.d/
ls -l /etc/pam.d/

# View how a specific service is configured
cat /etc/pam.d/sshd
cat /etc/pam.d/sudo

# Check which authselect profile and features control system-auth / password-auth
authselect current
authselect check

# Inspect faillock status for a user (and reset if locked)
faillock --user <username>
faillock --user <username> --reset

# Watch authentication and PAM messages in real time
tail -f /var/log/secure

# Read a module's options and behavior
man pam_faillock
man pam.conf
```

## Related Pages

- [`authselect` Profile Management]({{ '/rhel/quick-reference/authselect/' | relative_url }}) — Manage `system-auth`, `password-auth`, and custom PAM profiles safely.
- [Users and Groups]({{ '/rhel/quick-reference/users-and-groups/' | relative_url }}) — Local accounts, `faillock`, `/etc/skel/`, and password aging.
- [SSH & SFTP]({{ '/rhel/quick-reference/ssh/' | relative_url }}) — How `sshd` interacts with PAM and authentication methods.

---
layout: default
title: authselect
parent: Quick Reference
grand_parent: RHEL
nav_order: 24
---

# `authselect` Profile Management

Manage PAM (`/etc/pam.d/`) and NSS (`/etc/nsswitch.conf`) configurations using `authselect` profiles, features, custom profiles, and backups.

> **Scope:** RHEL 8–10 systems using Bash.  
> **Workflow:** Run state-changing commands from the root shell after `sudo -i`; do not prepend routine commands with `sudo`.

## Overview

`authselect` generates and maintains `/etc/pam.d/` and `/etc/nsswitch.conf` from read-only vendor profiles (such as `sssd` and `minimal`) or administrator-managed custom profiles under `/etc/authselect/custom/`.

{: .warning }
> Do not edit `/etc/pam.d/system-auth`, `/etc/pam.d/password-auth`, or `/etc/nsswitch.conf` directly—`authselect` overwrites manual edits on updates or feature changes. Use a custom profile when direct PAM template edits are required.

## Inspect and Manage Profiles

| Task | Command |
|---|---|
| List available profiles | `authselect list` |
| Show active profile and features | `authselect current` |
| Show raw active profile/features (script-friendly) | `authselect current -r` |
| Show a profile's description and templates | `authselect show <profile>` |
| List available features for a profile | `authselect list-features <profile>` |
| Select a profile and features | `authselect select <profile> [feature...] --force` |
| Enable or disable a feature on the active profile | `authselect enable-feature <feature>`; `authselect disable-feature <feature>` |
| Verify active PAM/NSS integrity | `authselect check` |

### Common STIG and AD Features

| Feature | Purpose |
|---|---|
| `with-mkhomedir` | Creates local home directories on first login (requires `oddjob-mkhomedir`). |
| `without-nullok` | Removes `nullok` from `pam_unix.so` to block blank passwords. |
| `with-faillock` | Enables `pam_faillock.so` failed-login account lockout. |
| `with-smartcard` | Enables smart-card/CAC/PIV authentication (add `with-smartcard-required` / `with-smartcard-lock-on-removal` if enforced). |
| `with-gssapi` | Enables `pam_sss_gss.so` (used on RHEL 10.3+ for S4U2Self remote `sudo`). |

## Custom Profiles (`custom/custom-sssd`)

Create a custom profile when STIG or local requirements call for direct edits to `system-auth` or `password-auth`:

| Task | Command |
|---|---|
| Create a custom profile based on `sssd` | `authselect create-profile custom-sssd --base-on sssd` |
| Preview rendered `system-auth` / `password-auth` | `authselect test custom/custom-sssd [feature...] --system-auth` |
| Select the custom profile with backup | `authselect select custom/custom-sssd [feature...] -b --force` |
| Apply template edits to active profile with backup | `authselect apply-changes -b` |

Example workflow:

```bash
# Create custom-sssd under /etc/authselect/custom/custom-sssd/
# (Do not pass --symlink-pam when editing PAM templates)
authselect create-profile custom-sssd --base-on sssd

# Edit templates if required (e.g., /etc/authselect/custom/custom-sssd/system-auth)
# Then preview, select with features, and verify
authselect test custom/custom-sssd with-mkhomedir without-nullok with-faillock with-smartcard --system-auth
authselect select custom/custom-sssd with-mkhomedir without-nullok with-faillock with-smartcard -b --force
authselect check
```

After subsequent edits to files in `/etc/authselect/custom/custom-sssd/`, run `authselect apply-changes -b` to regenerate `/etc/pam.d/` and `/etc/nsswitch.conf` while saving a backup.

## Backups and Rollback

| Task | Command |
|---|---|
| List saved `authselect` backups | `authselect backup-list` |
| Restore a saved backup | `authselect backup-restore <backup-name>` |

## References

| Topic | Reference |
|---|---|
| Configuring authentication and authorization (RHEL 10) | [Red Hat Enterprise Linux 10: Configuring authentication and authorization](https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/10/html/configuring_authentication_and_authorization_in_rhel/) |
| `authselect` command | `man authselect` |
| `authselect` profile format | `man authselect-profiles` |

---
layout: default
title: Active Directory Integration
parent: RHEL
nav_order: 2
permalink: /rhel/active-directory/
---

# Join RHEL to Active Directory

> **Scope:** RHEL 8–10 systems using Bash, SSSD, `realmd`, and POSIX ID mapping.  
> **Administrative workflow:** Authorized administrators are normally in `wheel` and begin administrative work with `sudo -i`. Unless noted otherwise, state-changing commands run from the resulting root shell. Do not prepend routine commands with `sudo` after entering that shell.  
> **Repository source:** Managed hosts obtain packages and metadata from enabled approved internal repositories, normally through Satellite. Do not assume direct internet access.

This procedure directly joins a RHEL host to an Active Directory (AD) domain by using `realmd` and the System Security Services Daemon (SSSD).

{: .warning }
> **POSIX ID mapping:** This procedure uses SSSD's default algorithmic POSIX ID mapping. Do not use `realm join --automatic-id-mapping=no` and do not set `ldap_id_mapping = false` on hosts governed by this standard. Those settings use POSIX attributes stored in AD instead.

## Before You Begin

Confirm the following before changing the host:

- The hostname is approved, stable, and unique in AD.
- The host uses AD Domain Name System (DNS) servers or can resolve the required AD DNS records.
- Host and domain-controller time are synchronized. Kerberos authentication depends on accurate time.
- Required network paths and ports are approved and available.
- The AD join account has delegated permission to create or manage the computer object in the target organizational unit (OU).
- An approved AD group exists for normal interactive logon access.
- If administrative access is required, an approved AD administrator group exists.
- No local account uses the same login name as an AD user expected to access the host.

Direct SSSD integration supports a single AD forest by default. Use fully qualified names such as `<ad-user>@<ad-domain>` unless organizational configuration specifies otherwise.

### Required Network Services

Coordinate the exact firewall requirements with the AD and network teams.

| Service | Port | Protocol | Purpose |
|---|---:|---|---|
| DNS | 53 | TCP and UDP | AD domain and service discovery |
| Kerberos | 88 | TCP and UDP | Authentication |
| Kerberos password service | 464 | TCP and UDP | Password operations |
| LDAP | 389 | TCP and UDP | Directory queries |
| LDAP Global Catalog | 3268 | TCP | AD provider queries |
| SMB | 445 | TCP and UDP | AD Group Policy Object access |
| LDAPS | 636 | TCP | Optional encrypted LDAP |
| LDAPS Global Catalog | 3269 | TCP | Optional encrypted global catalog |
| NTP or Chrony | 123 or 323 | UDP | Time synchronization, as applicable |

## Join the Domain

Replace the placeholders with values approved for the host.

```bash
# Enter the root login shell
sudo -i

# Install required packages from approved repositories
dnf install -y samba-common-tools realmd oddjob oddjob-mkhomedir sssd adcli krb5-workstation

# Confirm AD discovery through DNS
realm discover --server-software=active-directory <ad-domain>

# Join the AD domain; the command prompts for the join account password
realm join --user='<ad-join-user>@<ad-domain>' <ad-domain>
```

If the AD team requires the computer account in a specific OU, use the exact distinguished name they provide:

```bash
realm join \
  --user='<ad-join-user>@<ad-domain>' \
  --computer-ou='OU=Linux,OU=Servers,DC=ad,DC=example,DC=com' \
  <ad-domain>
```

> **Security:** Do not place passwords on the command line, in scripts, or in shell history. `realm join` prompts for the join account password.

## Restrict AD Logons

Do not leave domain-wide interactive logon access enabled unless that is the approved access policy. Permit an approved AD group immediately after the join.

```bash
# Permit interactive logon for members of the approved AD group
realm permit --groups '<ad-login-group>@<ad-domain>'

# Review the configured realm and login policy
realm list
```

Use the user and group name format returned by `getent` in your environment.

## Verify the Join

```bash
# Confirm the configured realm
realm list

# Confirm SSSD is running
systemctl is-active sssd

# Confirm the SSSD authentication profile
authselect current

# Resolve an approved AD test user
getent passwd '<ad-test-user>@<ad-domain>'
id '<ad-test-user>@<ad-domain>'

# Resolve the approved AD logon group
getent group '<ad-login-group>@<ad-domain>'
```

Perform an interactive logon test from a separate approved session. Confirm that the test user can authenticate, receives the expected UID and GID, and receives a home directory as required by local policy.

## POSIX ID Mapping

With POSIX ID mapping, SSSD algorithmically maps AD security identifiers (SIDs) to Linux user IDs (UIDs) and group IDs (GIDs). AD attributes such as `uidNumber`, `gidNumber`, `unixHomeDirectory`, and `loginShell` are not used by this configuration.

Use the same SSSD ID-mapping approach on all RHEL systems that share files or otherwise depend on consistent Linux ownership values.

Verify the mapped identity with:

```bash
id '<ad-test-user>@<ad-domain>'
getent passwd '<ad-test-user>@<ad-domain>'
```

> **Note:** If `/etc/sssd/sssd.conf` does not contain `ldap_id_mapping`, SSSD uses its default behavior: POSIX ID mapping is enabled.

## Optional: Grant AD Administrators Sudo Access

Interactive logon authorization and sudo authorization are separate controls. Grant sudo access only to an approved AD administrator group.

First, verify that the group resolves:

```bash
getent group '<ad-admin-group>@<ad-domain>'
```

Create the sudoers drop-in:

```bash
visudo -f /etc/sudoers.d/ad_linux_admins
```

Add the following rule, using the exact group name returned by `getent`:

```sudoers
"%<ad-admin-group>@<ad-domain>" ALL=(ALL) ALL
```

Set ownership and permissions, then validate the policy:

```bash
chown root:root /etc/sudoers.d/ad_linux_admins
chmod 0440 /etc/sudoers.d/ad_linux_admins
visudo -c -f /etc/sudoers.d/ad_linux_admins
```

Verify the effective sudo privileges for an approved test account:

```bash
sudo -l -U '<ad-test-user>@<ad-domain>'
```

> **Warning:** Do not use `NOPASSWD` unless explicitly required by approved organizational policy.

## Troubleshooting

| Check | Command |
|---|---|
| Re-run AD discovery | <code>realm discover --server-software=active-directory &lt;ad-domain&gt;</code> |
| Review configured realm settings | `realm list` |
| Review SSSD service status | `systemctl status sssd --no-pager` |
| Review realmd logs from the current boot | `journalctl -b -u realmd --no-pager` |
| Review SSSD logs from the current boot | `journalctl -b -u sssd --no-pager` |
| Check domain status | <code>sssctl domain-status &lt;ad-domain&gt;</code> |
| Verify time synchronization | `timedatectl status` |
| Verify an AD user resolves | <code>id '&lt;ad-user&gt;@&lt;ad-domain&gt;'</code> |
| Review AD connection details | <code>adcli info &lt;ad-domain&gt;</code> |

> **Troubleshooting order:** Verify DNS resolution and time synchronization first, then run `realm discover`, verify the join with `realm list`, and finally test user and group resolution with `getent` or `id`.
>
> **Caution:** Do not delete SSSD cache files as a routine troubleshooting step. Clearing the cache removes cached identity information and can affect offline authentication.

## Remove Domain Membership

Use an approved deprovisioning process before removing a host from AD. Confirm whether the AD computer object must be retained, disabled, moved, or deleted.

```bash
realm leave --user='<ad-join-user>@<ad-domain>' <ad-domain>

# Confirm the domain is no longer configured
realm list
```

## References

- [Red Hat Enterprise Linux 8: Connecting RHEL systems directly to AD using SSSD](https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/8/html/integrating_rhel_systems_directly_with_windows_active_directory/connecting-rhel-systems-directly-to-ad-using-sssd_integrating-rhel-systems-directly-with-active-directory)
- [Red Hat Enterprise Linux 9: Connecting RHEL systems directly to AD using SSSD](https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/9/html/integrating_rhel_systems_directly_with_windows_active_directory/connecting-rhel-systems-directly-to-ad-using-sssd_integrating-rhel-systems-directly-with-active-directory)
- [Red Hat Enterprise Linux 10: Connecting RHEL systems directly to AD using SSSD](https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/10/html/integrating_rhel_systems_directly_with_windows_active_directory/connecting-rhel-systems-directly-to-ad-using-sssd)
- `man realm`
- `man sssd-ad`
- `man sssd.conf`
- `man adcli`
- `man sudoers`
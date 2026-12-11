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

## Supported Windows Platforms

Red Hat documents the following Windows Server platforms for direct Active Directory integration using SSSD and `realmd`:

| RHEL release | Supported Windows Server platforms |
|---|---|
| RHEL 8 | Windows Server 2022 (RHEL 8.7 or later), Windows Server 2019, Windows Server 2016, and Windows Server 2012 R2 |
| RHEL 9 | Windows Server 2022 (RHEL 9.1 or later), Windows Server 2019, Windows Server 2016, and Windows Server 2012 R2 |
| RHEL 10 | Windows Server 2022, Windows Server 2019, and Windows Server 2016 |

Supported Active Directory functional levels:

| Functional level | Supported range |
|---|---|
| Forest functional level | Windows Server 2008 through Windows Server 2016 |
| Domain functional level | Windows Server 2008 through Windows Server 2016 |

> **Note:** Windows Server 2019 and Windows Server 2022 use Windows Server 2016 as their highest Active Directory functional level.
>
> **Warning:** Do not document Windows Server 2012 R2 as supported for new RHEL 10 integrations. It is not included in the current RHEL 10 tested-platform list. Validate current vendor support and organizational standards before deploying against a newer Windows Server release or functional level.

## Prerequisites

Complete and verify each prerequisite section in this document before joining the RHEL host to Active Directory.

1. Confirm host-specific readiness.
2. Install required RHEL packages and validation tools.
3. Configure and validate AD DNS resolution.
4. Configure and validate time synchronization.
5. Confirm required network paths and ports are approved and available.
6. Confirm the AD join account has the required delegated permissions for the target organizational unit (OU).

The domain-join procedure assumes that all prerequisite configuration and validation steps below have completed successfully.

### Host-Specific Readiness

Confirm the following before changing the host:

- The hostname is approved, stable, and unique in AD.
- An approved AD domain name, join account, and target OU, if used, are identified.
- Required packages are available from enabled approved internal repositories.
- An approved AD group exists for interactive logon access.
- If administrative access is required, an approved AD administrator group exists.
- An approved AD test user is available for post-join verification.
- No local account uses the same short login name as an AD user expected to access the host.
- Physical servers requiring local console access have an approved CAC/PIV authentication design and supported smart-card reader.

Direct SSSD integration supports a single AD forest by default. Use fully qualified names such as `<ad-user>@<ad-domain>` unless organizational configuration specifies otherwise.

### Install Required Tools

Enter a root login shell, then install the packages required for DNS validation, time synchronization, AD discovery, domain enrollment, SSSD integration, and SSSD diagnostics:

```bash
sudo -i

dnf install -y bind-utils chrony samba-common-tools realmd oddjob oddjob-mkhomedir sssd sssd-tools adcli krb5-workstation
```

Physical servers that require CAC/PIV authentication at the local console also require smart-card middleware:

```bash
dnf install -y opensc pcsc-lite pcsc-lite-ccid
```

> **Note:** `sssd-tools` provides the `sssctl` diagnostic utility.
>
> **Note:** Managed hosts normally receive synchronized repositories automatically through Satellite. Where Content Views are used, confirm that the applicable Content View includes the required packages before installation.
>
> **Physical servers:** Install `opensc`, `pcsc-lite`, and `pcsc-lite-ccid` only on physical servers that require CAC/PIV authentication and use supported smart-card readers.
>
> **Remote administration:** Routine SSH administration does not require smart-card middleware on the target server solely because the administrator uses a CAC/PIV card on their client workstation.
>
> **Warning:** Installing smart-card packages does not by itself enable CAC/PIV authentication. Smart-card authentication requires separate SSSD, PAM, `authselect`, certificate, and reader-validation configuration.

### Configure AD DNS

Use Microsoft DNS for the AD domain. Configure the RHEL host with its assigned static Internet Protocol version 4 (IPv4) address, prefix length, default gateway, and approved Microsoft DNS servers before joining the domain.

Do not proceed with the domain join until the static network configuration is active and both forward and reverse DNS lookups resolve correctly.

#### Configure the Static Network Profile

Identify the active NetworkManager connection profile:

```bash
nmcli connection show --active
```

Configure the assigned static IPv4 address, default gateway, Microsoft DNS servers, and AD DNS search domain:

```bash
nmcli connection modify '<connection-name>' \
  ipv4.method manual \
  ipv4.addresses '<ipv4-address>/<prefix-length>' \
  ipv4.gateway '<ipv4-gateway>' \
  ipv4.dns '<dns-server-1> <dns-server-2>' \
  ipv4.dns-search '<ad-domain>'

nmcli connection up '<connection-name>'
```

{: .warning }
> Applying a modified network connection can interrupt an active SSH session.
>
> - **Virtual machines:** Perform IP-address, gateway, or DNS changes from the VM console.
> - **Physical servers:** Perform network changes from the physical console or an approved out-of-band management connection.
>
> Do not apply network-connection changes through the SSH session expected to remain connected.

Verify the active IPv4 configuration:

```bash
ip -4 address show
ip route show default
cat /etc/resolv.conf
```

Confirm that the following assigned values are correct:

|
 Value 
|
 Example 
|
|
---
|
---
|
|
 Static IPv4 address 
|
`10.20.30.40`
|
|
 Prefix length 
|
`24`
|
|
 Default gateway 
|
`10.20.30.1`
|
|
 Primary Microsoft DNS server 
|
`10.20.10.10`
|
|
 Secondary Microsoft DNS server 
|
`10.20.10.11`
|
|
 AD DNS search domain 
|
`ad.example.com`
|

> **Note:** Configure persistent network settings through NetworkManager or other approved host-configuration tooling. Do not manually maintain `/etc/resolv.conf`; it can be regenerated by NetworkManager or other configuration services.

#### Create Forward and Reverse Records

An authorized Microsoft DNS administrator must create or verify the following records in the appropriate DNS zones:

- A forward `A` record for `<rhel-hostname>.<ad-domain>` in the applicable forward lookup zone.
- A reverse `PTR` record for `<ipv4-address>` in the applicable reverse lookup zone.
- If IPv6 is used, an `AAAA` record and corresponding IPv6 reverse `PTR` record.

The forward and reverse records must resolve to the same fully qualified domain name (FQDN).

Example values:

|
 Value 
|
 Example 
|
|
---
|
---
|
|
 RHEL hostname 
|
`rhel01`
|
|
 AD domain 
|
`ad.example.com`
|
|
 RHEL FQDN 
|
`rhel01.ad.example.com`
|
|
 IPv4 address 
|
`10.20.30.40`
|
|
 Forward lookup zone 
|
`ad.example.com`
|
|
 Reverse lookup zone 
|
`30.20.10.in-addr.arpa`
|

Use Microsoft DNS Manager or the DNS Server PowerShell module.

Create the `A` record and associated `PTR` record when the matching reverse lookup zone exists on the selected DNS server:

```powershell
Add-DnsServerResourceRecordA `
  -ComputerName '<dns-server>' `
  -ZoneName '<ad-domain>' `
  -Name '<rhel-hostname>' `
  -IPv4Address '<ipv4-address>' `
  -CreatePtr
```

Alternatively, create the `PTR` record separately when required by the local DNS zone design:

```powershell
Add-DnsServerResourceRecordPtr `
  -ComputerName '<dns-server>' `
  -ZoneName '<reverse-zone>' `
  -Name '<reverse-record-name>' `
  -PtrDomainName '<rhel-hostname>.<ad-domain>.'
```

> **Note:** Do not run both methods for the same address. Use `-CreatePtr` when the DNS server hosts the correct reverse lookup zone; otherwise, create the `PTR` record explicitly in the approved reverse zone.
>
> **Security:** Do not use `-AllowUpdateAny` unless explicitly required by approved DNS policy. If SSSD dynamic DNS updates will be enabled later, coordinate DNS record ownership and update permissions with the Microsoft DNS administrator.

#### Verify RHEL DNS Resolution

Query the designated Microsoft DNS server directly:

```bash
# Verify the forward A record
dig @<dns-server> <rhel-hostname>.<ad-domain> A +short

# Verify the reverse PTR record
dig @<dns-server> -x <ipv4-address> +short

# Verify AD LDAP service discovery
dig @<dns-server> _ldap._tcp.<ad-domain> SRV +short
```

Then verify that the RHEL host's configured resolver returns the expected forward and reverse results:

```bash
# Verify forward lookup through the host resolver
getent ahostsv4 <rhel-hostname>.<ad-domain>

# Verify reverse lookup through the host resolver
getent hosts <ipv4-address>
```

Expected results:

- The forward lookup returns `<ipv4-address>`.
- The reverse lookup returns `<rhel-hostname>.<ad-domain>`.
- The LDAP Service Record (SRV) lookup returns one or more AD domain controllers.

> **Troubleshooting:** If direct queries to the designated Microsoft DNS server succeed but the `getent` queries fail, correct the RHEL NetworkManager profile or Name Service Switch configuration before continuing. Do not use public DNS servers for AD domain discovery.

### Configure Time Synchronization

Use an approved internal Network Time Protocol (NTP) source. Accurate time synchronization is required for Kerberos authentication.

Review the current time and Chrony service status:

```bash
timedatectl status
systemctl status chronyd --no-pager
```

If local Chrony configuration is authorized, update `/etc/chrony.conf` to use approved time sources. Preserve organization-required directives and replace only unapproved `server` or `pool` entries.

Example configuration:

```text
server <approved-time-source-1> iburst
server <approved-time-source-2> iburst
```

Restart and enable Chrony after updating the configuration:

```bash
systemctl enable chronyd
systemctl restart chronyd
```

Verify synchronization:

```bash
chronyc tracking
chronyc sources -v
```

Expected results:

- `chronyc tracking` reports a normal synchronization state.
- `chronyc sources -v` shows an approved selected source, identified by `^*`.

> **Troubleshooting:** If Chrony has no reachable source, verify DNS resolution, User Datagram Protocol (UDP) port 123 connectivity, and the approved time-source configuration before continuing.

### Confirm Network Access

Coordinate the exact firewall and routing requirements with the AD and network teams. Confirm that the RHEL host can reach the required AD DNS servers, domain controllers, global catalog servers, and approved time sources.

| Service | Port | Protocol | Purpose |
|---|---:|---|---|
| DNS | 53 | TCP and UDP | AD domain and service discovery |
| Kerberos | 88 | TCP and UDP | Authentication |
| Kerberos password service | 464 | TCP and UDP | Password operations |
| LDAP | 389 | TCP and UDP | Directory queries |
| LDAP Global Catalog | 3268 | TCP | AD provider queries |
| SMB | 445 | TCP and UDP | AD Group Policy Object access, if used |
| LDAPS | 636 | TCP | Optional encrypted LDAP |
| LDAPS Global Catalog | 3269 | TCP | Optional encrypted global catalog |
| NTP | 123 | UDP | Time synchronization |
| Chrony command port | 323 | UDP | Optional remote Chrony monitoring or management |

The DNS and Chrony verification commands in the preceding sections confirm the required DNS and time-source paths. Validate the remaining required network paths through approved network testing procedures before joining the host.

> **Note:** Access requirements primarily involve connectivity from the RHEL host to AD infrastructure. Do not open inbound services on the RHEL host solely to support an AD domain join.

### Confirm AD Join Account and OU Delegation

Use a dedicated, approved AD join account or delegated AD join group. Scope delegation to the target computer container or organizational unit (OU); do not use Domain Admin credentials for routine RHEL domain joins.

Do not rely on the default ability for ordinary users to add workstations to the domain unless explicitly authorized by organizational policy.

Confirm the following with the AD administration team:

- The target container or OU exists and its distinguished name is known.
- The AD join account or delegated group is authorized only for the approved target container or OU.
- The account can create new computer objects in the target container or OU.
- If computer accounts are pre-staged, the join account is authorized to reuse and manage the applicable computer object.
- The join account password is available to the authorized administrator but is not stored in scripts, command history, or configuration files.

Example target OU distinguished name:

```text
OU=Linux,OU=Servers,DC=ad,DC=example,DC=com
```

#### Existing or Pre-Staged Computer Objects

If a Computer object with the intended RHEL hostname already exists in Active Directory, treat the join as a computer-account reuse operation rather than a new-object creation.

Before joining, determine whether the existing object is:

- A pre-staged Computer object intentionally created for this RHEL host.
- A stale object from a previous join, rebuild, or retired system.
- An object assigned to another active system.
- An unrecognized object requiring AD administrator review.

Do not reuse, reset, delete, or overwrite an existing Computer object until its ownership and lifecycle status are confirmed.

When reusing an existing Computer object, the AD join account requires permissions on that object to update the computer password and required attributes. Creation permission on the parent organizational unit (OU) alone is not sufficient.

The join process can update the following existing Computer-object attributes as needed:

- Computer account password
- `dNSHostName`
- `servicePrincipalName`
- `userAccountControl`
- `sAMAccountName`, when the hostname changes

Confirm the following before reusing an existing Computer object:

- The object is in the approved target container or OU.
- The object name and `dNSHostName` match the intended RHEL host.
- The previous host, if any, is retired, rebuilt, or otherwise confirmed not to use the Computer object.
- No conflicting service principal names (SPNs) exist on another active Computer object.
- The AD join account is the object owner or has approved delegated permissions to reuse and modify the object.
- Any AD computer-account reuse policy permits the approved join account to reuse the object.
- The DNS forward and reverse records match the assigned static IP address and intended fully qualified domain name (FQDN).

> **Warning:** Reusing an existing Computer object can reset its machine password and invalidate the previous system's Kerberos keytab. Do not reuse an object assigned to another active host.

> **Recovery:** If a RHEL host was previously joined and its machine-account trust is no longer valid, use the approved keytab or machine-account recovery procedure. Do not delete and recreate the AD Computer object as a routine troubleshooting step.

#### Required Delegation Scope

Apply the following permissions only to the approved target container or OU and its descendant **Computer** objects.

| Scope | Delegation requirement |
|---|---|
| Target container or OU | Create Computer objects |
| Target container or OU | Delete Computer objects only when explicitly required for an approved lifecycle or deprovisioning workflow |
| Descendant Computer objects | Reset password |
| Descendant Computer objects | Read and write Account Restrictions |
| Descendant Computer objects | Validated write to DNS host name |
| Descendant Computer objects | Validated write to service principal name |
| Descendant Computer objects | Read and write DNS host name attributes |

#### Additional Linux Computer-Object Permissions

For Linux domain joins, grant the following read and write permissions on descendant Computer objects when required by the approved RHEL join procedure:

- `dNSHostName`
- `msDS-AdditionalSamAccountName`
- `msDS-SupportedEncryptionTypes`
- `operatingSystem`
- `operatingSystemVersion`
- `operatingSystemServicePack`
- `servicePrincipalName`
- `userAccountControl`
- `userPrincipalName`

> **Note:** The Active Directory Users and Computers interface can display different friendly names for these attributes. Use the LDAP display names above when validating the delegated permissions.
>
> **Warning:** Do not grant Full Control, GenericAll, unrestricted Write All Properties, or deletion rights merely to simplify a domain join. Delegate only the approved permissions on the intended container or OU.

#### Delegate Permissions in Active Directory Users and Computers

An authorized AD administrator can delegate the required permissions by using Active Directory Users and Computers (`dsa.msc`).

1. Open **Active Directory Users and Computers** with an account authorized to delegate permissions.
2. Select **View** > **Advanced Features**.
3. Expand the domain and locate the approved target computer container or organizational unit (OU).
4. Right-click the target container or OU and select **Delegate Control**.
5. Add the approved AD join account or delegated AD join group.
6. Select **Create a custom task to delegate**.
7. Select **Only the following objects in the folder**, select **Computer objects**, and select **Create selected objects in this folder**.
8. Complete the Delegation of Control Wizard.
9. Right-click the target container or OU, select **Properties**, open the **Security** tab, and select **Advanced**.
10. Select **Add**, specify the approved AD join account or delegated AD join group, and set **Applies to** to **Descendant Computer objects**.
11. Under **Permissions**, select **General** and **Property-specific**, then grant the following **Allow** permissions.

**Standard Computer-object permissions:**

- Reset password
- Read Account Restrictions
- Write Account Restrictions
- Validated write to DNS host name
- Validated write to service principal name

**Linux-specific DNS host name permissions:**

- Read DNS host name attributes
- Write DNS host name attributes

**Linux-specific Computer-object attribute permissions:**

- Read and write `dNSHostName`
- Read and write `msDS-AdditionalSamAccountName`
- Read and write `msDS-SupportedEncryptionTypes`
- Read and write `operatingSystem`
- Read and write `operatingSystemVersion`
- Read and write `operatingSystemServicePack`
- Read and write `servicePrincipalName`
- Read and write `userAccountControl`
- Read and write `userPrincipalName`

12. Save the access control entry and confirm that it applies to descendant Computer objects.

> **Warning:** Do not select **Delete selected objects in this folder** unless deletion rights are explicitly required for an approved lifecycle or deprovisioning workflow.
>
> **Warning:** Do not grant Full Control, GenericAll, or unrestricted Write All Properties to simplify a RHEL domain join. Grant only the required permissions on the approved target container or OU.
>
> **Note:** Some Active Directory interfaces display friendly attribute names rather than LDAP display names. Use the LDAP display names in this procedure when validating the delegated access control entry.

#### Verify the Delegation

From an approved AD administration workstation, verify that the target OU and join account resolve:

```powershell
Import-Module ActiveDirectory

Get-ADOrganizationalUnit -Identity '<target-ou-distinguished-name>'
Get-ADUser -Identity '<ad-join-user>'
```

Review the access control entries on the target container or OU:

```powershell
(Get-Acl -Path 'AD:<target-ou-distinguished-name>').Access |
  Format-Table IdentityReference, ActiveDirectoryRights, ObjectType, InheritanceType, InheritedObjectType, AccessControlType -AutoSize
```

Confirm that the required allow permissions apply to the approved join identity or delegated group and inherit to descendant Computer objects.

> **Validation:** Access control entry review does not replace an approved functional test. Validate the delegated join account by joining an approved test RHEL system or by reusing an approved pre-staged Computer object in a non-production workflow.

> **Security:** Delegate only the permissions required for the approved target OU. Use separate identities for domain joining, system administration, and AD object deprovisioning when organizational policy requires separation of duties.

## Join the Domain

Replace the placeholders with values approved for the host.

Discover the AD domain:

```bash
realm discover --server-software=active-directory <ad-domain>
```

Review the discovery output. Confirm that it identifies:

- `server-software: active-directory`
- `client-software: sssd`
- The expected AD domain and Kerberos realm
- `configured: no` before the initial join

Join the AD domain. The command prompts for the join account password:

```bash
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

Use the user and group name format returned by `getent` in the local environment.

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
| Review configured realm settings | `realm list` |
| Re-run AD discovery | <code>realm discover --server-software=active-directory &lt;ad-domain&gt;</code> |
| Review SSSD service status | `systemctl status sssd --no-pager` |
| Review realmd logs from the current boot | `journalctl -b -u realmd --no-pager` |
| Review SSSD logs from the current boot | `journalctl -b -u sssd --no-pager` |
| Verify time synchronization | `timedatectl status` |
| Review Chrony synchronization | `chronyc tracking` |
| Review Chrony time sources | `chronyc sources -v` |
| Verify an AD user resolves | <code>id '&lt;ad-user&gt;@&lt;ad-domain&gt;'</code> |
| Review AD connection details | <code>adcli info &lt;ad-domain&gt;</code> |

> **Troubleshooting order:** Verify DNS resolution and time synchronization first, validate required network access, run `realm discover`, verify the join with `realm list`, and finally test user and group resolution with `getent` or `id`.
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
- [Red Hat Enterprise Linux 10: Configuring time synchronization](https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/10/html/configuring_time_synchronization/index)
- [Microsoft: Manage DNS resource records using DNS Server](https://learn.microsoft.com/en-us/windows-server/networking/dns/manage-resource-records)
- [Microsoft: Add-DnsServerResourceRecordA](https://learn.microsoft.com/en-us/powershell/module/dnsserver/add-dnsserverresourcerecorda)
- [Microsoft: Active Directory domain join permissions](https://learn.microsoft.com/en-us/windows-server/identity/ad-ds/manage/active-directory-domain-join-permissions)
- [Microsoft: Delegation of Control in AD DS](https://learn.microsoft.com/en-us/windows-server/identity/ad-ds/manage/delegation-control-wizard)
- `man realm`
- `man sssd-ad`
- `man sssd.conf`
- `man adcli`
- `man chrony.conf`
- `man chronyc`
- `man sudoers`
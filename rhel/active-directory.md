---
layout: default
title: Active Directory Integration
parent: RHEL
nav_order: 2
has_children: true
permalink: /rhel/active-directory/
---

# Join RHEL to Active Directory

Use this runbook to join RHEL 8–10 hosts directly to Active Directory (AD) using `realmd`, SSSD, and algorithmic POSIX ID mapping, then configure, secure, validate, and troubleshoot the integration.

> **Scope:** RHEL 8–10 systems using Bash, SSSD, `realmd`, and POSIX ID mapping.  
> **Workflow:** Run state-changing commands from the root shell after `sudo -i`, and create and run scripts from `/root`; do not prepend routine commands with `sudo`.  
> **Content source:** Install packages only from approved internal repositories (Satellite). Do not assume direct internet access.

## Overview

This section explains the direct AD-integration model, the role of each supporting component, and how SSSD provides consistent Linux identities without AD-stored POSIX attributes.

| Component | Role |
|---|---|
| **Active Directory** | Central identity provider for user accounts, groups, computer objects, and Kerberos authentication. |
| **`realmd`** | Discovers AD domains and generates initial SSSD, Kerberos, and `authselect` configuration. |
| **`adcli`** | Creates or updates the AD computer object and manages `/etc/krb5.keytab`. |
| **SSSD (`sssd`)** | Resolves AD identities, authenticates via LDAP/Kerberos, maps SIDs to POSIX IDs, and caches credentials for offline use. |
| **Kerberos (`krb5`)** | Issues and verifies host and user authentication tickets against AD domain controllers. |
| **NSS** | Routes user and group lookups (`/etc/nsswitch.conf`) to SSSD alongside local files. |
| **PAM** | Enforces login, account, and session checks (`/etc/pam.d/`, managed by `authselect`). |
| **`oddjob-mkhomedir`** | Creates local home directories automatically on first AD login. |

{: .warning }
> **POSIX ID mapping:** Keep SSSD's default algorithmic mapping. Do not use `realm join --automatic-id-mapping=no` or `ldap_id_mapping = false`, and keep the same mapping model across all hosts sharing files.

## Compatibility

Use this matrix to confirm that the RHEL release, AD domain-controller operating system, and AD functional level are supported before beginning the join.

| RHEL Release | Supported AD DS Domain-Controller OS |
|---|---|
| RHEL 8 | Windows Server 2022 (8.7+), 2019, 2016, 2012 R2 |
| RHEL 9 | Windows Server 2022 (9.1+), 2019, 2016, 2012 R2 |
| RHEL 10 | Windows Server 2022, 2019, 2016 |

Supported AD functional levels are Windows Server 2008 through 2016 (Windows Server 2019 and 2022 use the 2016 functional level).

{: .warning }
> Windows Server 2012 R2 is not supported on RHEL 10. Confirm DC OS versions, functional levels, and STIG requirements before joining.

## Prerequisites

Complete the account, package, cryptographic, hostname, DNS, network, port, and time-synchronization requirements in this section before attempting to join the host to AD.

### AD Join Account and OU Delegation

Create or identify a dedicated AD join account, then use **Active Directory Users and Computers** (`dsa.msc`) to delegate only the permissions required to create and maintain RHEL computer objects in the target OU or container:

1. Select **View** > **Advanced Features**.
2. Right-click the target OU (or container) and select **Delegate Control**, then click **Next**.
3. Click **Add**, browse for and select the AD join service account, and click **Next**.
4. Select **Create a custom task to delegate** and click **Next**.
5. Select **Only the following objects in the folder**, check **Computer objects**, check **Create selected objects in this folder**, and click **Next**.
6. Under **Show these permissions**, check both **General** and **Property-specific**, then select the following **Computer** object permissions:
   - **Standard:**
     - Reset password
     - Read and write Account Restrictions
     - Validated write to DNS host name
     - Validated write to service principal name
   - **Linux-specific:**
     - Read and write DNS host name attributes
     - Read `dNSHostName`
     - Write `dNSHostName`
     - Read `msDS-AdditionalSamAccountName`
     - Write `msDS-AdditionalSamAccountName`
     - Read `msDS-SupportedEncryptionTypes`
     - Write `msDS-SupportedEncryptionTypes`
     - Read `operatingSystem` (Operating System)
     - Write `operatingSystem` (Operating System)
     - Read `operatingSystemVersion` (Operating System Version)
     - Write `operatingSystemVersion` (Operating System Version)
     - Read `operatingSystemServicePack`
     - Write `operatingSystemServicePack`
     - Read `servicePrincipalName`
     - Write `servicePrincipalName`
     - Read `userAccountControl`
     - Write `userAccountControl`
     - Read `userPrincipalName`
     - Write `userPrincipalName`
7. Click **Next**, review the delegation summary, and click **Finish**.

{: .warning }
> Do not grant **Full Control**, **GenericAll**, or **Delete selected objects in this folder** unless explicitly required by an approved deprovisioning workflow.

#### Verify OU Delegation

Use this PowerShell verification script to identify whether the join account, including permissions inherited through AD groups, has matching Allow permissions for the target OU. Treat the results as a delegation check rather than a complete Windows effective-access calculation; review applicable Deny ACEs and inheritance separately.

{: .note }
> Run this script on a domain controller in the domain where you plan to join the RHEL server (`$TargetDomainDC` defaults to `$env:COMPUTERNAME`). Specify `$JoinAccount` as `<AD-JOIN-ACCOUNT>@<DOMAIN-FQDN>` if the join account is in a different domain than the target OU.

```powershell
Import-Module ActiveDirectory

# ==============================================================================
# CONFIGURATION: Customize these two parameters for your target environment
# ==============================================================================
$TargetOU    = 'CN=Computers,DC=subdomain,DC=domain,DC=local'
$JoinAccount = 'SVC-AD-Join@domain.local'

$TargetDomainDC = $env:COMPUTERNAME  # Resolves automatically to the local DC hosting the script

# --- 1. RESOLVE USER & GROUP SIDs ---
# Extracts the username, gets their SID, and retrieves SIDs for all groups they belong to.
$joinUser, $joinServer = $JoinAccount -split '@'
if (-not $joinServer) { $joinServer = $TargetDomainDC }

$account = Get-ADUser -Identity $joinUser -Server $joinServer -Properties SID
$userSid = $account.SID.Value

$userEntry = [ADSI]"LDAP://$joinServer/$($account.DistinguishedName)"
$userEntry.RefreshCache(@("tokenGroups"))
$tokenGroupSIDs = @($userEntry.Properties["tokenGroups"] | ForEach-Object { 
    (New-Object System.Security.Principal.SecurityIdentifier($_, 0)).Value 
})
$allEffectiveSIDs = @($userSid) + $tokenGroupSIDs + @('S-1-5-11')

# --- 2. RESOLVE SCHEMA GUIDS (BULK LDAP QUERIES) ---
# Performs high-efficiency bulk queries to map Active Directory display names to their Schema GUIDs.
$rootDse = Get-ADRootDSE -Server $TargetDomainDC
$configurationNamingContext = $rootDse.configurationNamingContext

$computerGuid = [Guid](Get-ADObject -Server $TargetDomainDC -SearchBase $rootDse.schemaNamingContext -LDAPFilter "(lDAPDisplayName=computer)" -Properties schemaIDGUID).schemaIDGUID

$extendedRightNames = 'User-Force-Change-Password', 'User-Account-Restrictions', 'DNS-Host-Name-Attributes', 'Validated-DNS-Host-Name', 'Validated-SPN'
$filterParts = ($extendedRightNames | ForEach-Object { "(name=$_)" }) -join ""
$extendedRightsFilter = "(|$filterParts)"
$extendedRightsMap = @{}
Get-ADObject -Server $TargetDomainDC -SearchBase "CN=Extended-Rights,$configurationNamingContext" -LDAPFilter $extendedRightsFilter -Properties rightsGuid | ForEach-Object {
    $extendedRightsMap[$_.Name] = [Guid]$_.rightsGuid
}

$attributes = @("dNSHostName", "msDS-AdditionalSamAccountName", "msDS-SupportedEncryptionTypes", "operatingSystem", "operatingSystemVersion", "operatingSystemServicePack", "servicePrincipalName", "userAccountControl", "userPrincipalName")
$attrFilterParts = ($attributes | ForEach-Object { "(lDAPDisplayName=$_)" }) -join ""
$attributeFilter = "(|$attrFilterParts)"
$attributeGuidMap = @{}
Get-ADObject -Server $TargetDomainDC -SearchBase $rootDse.schemaNamingContext -LDAPFilter $attributeFilter -Properties schemaIDGUID, lDAPDisplayName | ForEach-Object {
    if ($_.lDAPDisplayName) {
        $attributeGuidMap[$_.lDAPDisplayName] = [Guid]$_.schemaIDGUID
    }
}

# --- 3. BUILD CHECKLIST OF REQUIRED PERMISSIONS ---
# Establishes an array containing the exact permissions, rights, and GUIDs we want to verify.
$checks = @(
    @{ Name = "Create Computer objects";          Right = "CreateChild";   ObjectType = $computerGuid;                                       Inheritance = "All|None";        InheritedType = [Guid]::Empty }
    @{ Name = "Reset password";                   Right = "ExtendedRight"; ObjectType = $extendedRightsMap['User-Force-Change-Password'];    Inheritance = "Descendents|All"; InheritedType = $computerGuid }
    @{ Name = "Read Account Restrictions";        Right = "ReadProperty";  ObjectType = $extendedRightsMap['User-Account-Restrictions'];    Inheritance = "Descendents|All"; InheritedType = $computerGuid }
    @{ Name = "Write Account Restrictions";       Right = "WriteProperty"; ObjectType = $extendedRightsMap['User-Account-Restrictions'];    Inheritance = "Descendents|All"; InheritedType = $computerGuid }
    @{ Name = "Read DNS host name attributes";    Right = "ReadProperty";  ObjectType = $extendedRightsMap['DNS-Host-Name-Attributes'];      Inheritance = "Descendents|All"; InheritedType = $computerGuid }
    @{ Name = "Write DNS host name attributes";   Right = "WriteProperty"; ObjectType = $extendedRightsMap['DNS-Host-Name-Attributes'];      Inheritance = "Descendents|All"; InheritedType = $computerGuid }
    @{ Name = "Validated write to DNS host name"; Right = "Self";          ObjectType = $extendedRightsMap['Validated-DNS-Host-Name'];       Inheritance = "Descendents|All"; InheritedType = $computerGuid }
    @{ Name = "Validated write to SPN";           Right = "Self";          ObjectType = $extendedRightsMap['Validated-SPN'];                 Inheritance = "Descendents|All"; InheritedType = $computerGuid }
)

foreach ($attr in $attributes) {
    $guid = $attributeGuidMap[$attr]
    $checks += @{ Name = "Read $attr";  Right = "ReadProperty";  ObjectType = $guid; Inheritance = "Descendents|All"; InheritedType = $computerGuid }
    $checks += @{ Name = "Write $attr"; Right = "WriteProperty"; ObjectType = $guid; Inheritance = "Descendents|All"; InheritedType = $computerGuid }
}

# --- 4. RETRIEVE Target OU'S DACL ---
# Grabs the Access Control List (ACL) from the target OU and filters for relevant "Allow" rules.
$ouEntry = [ADSI]"LDAP://$TargetDomainDC/$TargetOU"
$acl = $ouEntry.psbase.ObjectSecurity.GetAccessRules($true, $true, [System.Security.Principal.SecurityIdentifier]) |
    Where-Object {
        $_.AccessControlType -eq "Allow" -and
        ($allEffectiveSIDs -contains $_.IdentityReference.Value)
    }

# --- 5. EVALUATE COMPLIANCE & TRANSLATE SIDs ---
# Maps SIDs to friendly names, checks the ACL against our checklist, and displays the result table.
$uniqueSIDs = $acl.IdentityReference.Value | Select-Object -Unique
$sidTranslationMap = @{}

$targetFriendlyMatch = try {
    ((New-Object System.Security.Principal.SecurityIdentifier($userSid)).Translate([System.Security.Principal.NTAccount])).Value
} catch {
    $JoinAccount
}

foreach ($sidStr in $uniqueSIDs) {
    try {
        $sidObj = New-Object System.Security.Principal.SecurityIdentifier($sidStr)
        $friendlyName = ($sidObj.Translate([System.Security.Principal.NTAccount])).Value
        $sidTranslationMap[$sidStr] = $friendlyName
    } catch {
        $sidTranslationMap[$sidStr] = $sidStr
    }
}

$results = foreach ($check in $checks) {
    $reqRight = [System.DirectoryServices.ActiveDirectoryRights]$check.Right
    $matched = $acl | Where-Object {
        ($_.ActiveDirectoryRights -band $reqRight) -eq $reqRight -and
        ($_.ObjectType -eq $check.ObjectType -or $_.ObjectType -eq [Guid]::Empty) -and
        ($_.InheritanceType.ToString() -match $check.Inheritance) -and
        ($check.InheritedType -eq [Guid]::Empty -or $_.InheritedObjectType -eq $check.InheritedType -or $_.InheritedObjectType -eq [Guid]::Empty)
    }

    $friendlyGrantedVia = if ($matched) {
        $matchedSIDs = $matched.IdentityReference.Value | Select-Object -Unique
        $sources = $matchedSIDs | ForEach-Object {
            $resolvedName = $sidTranslationMap[$_]
            if ($resolvedName -ieq $targetFriendlyMatch) {
                "Direct Assignment"
            } else {
                $resolvedName
            }
        }
        ($sources | Select-Object -Unique) -join ', '
    } else {
        "N/A"
    }

    [PSCustomObject]@{
        Permission = $check.Name
        Status     = if ($matched) { "OK" } else { "MISSING" }
        GrantedVia = $friendlyGrantedVia
    }
}

# Display compliance results
$results | Format-Table -AutoSize
```

### Target Domain and Required Packages

Set and retain the target AD domain value, then install the RHEL packages required for AD discovery, Kerberos authentication, SSSD identity services, home-directory creation, DNS testing, time synchronization, and smart-card support where applicable.

#### 1. Set `AD_DOMAIN`

Store the target lowercase AD DNS domain in a root-only environment file so later scripts can use a consistent domain value without repeated prompts.

Run the following from `/root` (after `sudo -i`), replacing `<ad-domain>` with your lowercase AD domain FQDN (for example, `addomain.test`):

```bash
printf 'export AD_DOMAIN=%q\n' "<ad-domain>" > /root/.ad-env
chmod 0600 /root/.ad-env
source /root/.ad-env
```

#### 2. Install Required Packages

Install the supported AD-integration and validation packages from approved internal repositories, then enable the `oddjobd` service required for automatic home-directory creation.

Create `/root/install-ad-packages.sh`:

1. Open the file with `vi /root/install-ad-packages.sh`.
2. Press `i` to enter insert mode and paste the script below.
3. Press `Esc` to exit insert mode, then type `:wq` and press `Enter` to save and exit.
4. Make the script executable and run it:

```bash
chmod +x /root/install-ad-packages.sh
/root/install-ad-packages.sh
```

```bash
#!/usr/bin/env bash
set -euo pipefail

echo "=== Installing Required Packages ==="
dnf install -y \
    bind-utils nmap-ncat chrony \
    samba-common-tools realmd oddjob oddjob-mkhomedir \
    sssd sssd-tools adcli krb5-workstation \
    opensc pcsc-lite pcsc-lite-ccid
systemctl enable --now oddjobd
echo "[OK] Required packages installed and oddjobd enabled/started."
```

### FIPS and Crypto Policy

On RHEL 9 and RHEL 10 systems operating in FIPS mode, verify that the active crypto policy permits the Kerberos encryption types required for AD integration. Because FIPS blocks the SHA-1 HMAC-based AES Kerberos encryption types used by Active Directory, append the `AD-SUPPORT` sub-policy to the active `FIPS` policy before joining the domain.

#### Verify FIPS and `AD-SUPPORT`

Run this check to determine whether FIPS mode is enabled and whether the active crypto policy includes the required `AD-SUPPORT` sub-policy.

Create `/root/verify-fips-ad-support.sh`:

1. Open the file with `vi /root/verify-fips-ad-support.sh`.
2. Press `i` to enter insert mode and paste the script below.
3. Press `Esc` to exit insert mode, then type `:wq` and press `Enter` to save and exit.
4. Make the script executable and run it:

```bash
chmod +x /root/verify-fips-ad-support.sh
/root/verify-fips-ad-support.sh
```

```bash
#!/usr/bin/env bash
set -euo pipefail

fips=$(cat /proc/sys/crypto/fips_enabled 2>/dev/null || echo 0)
policy=$(update-crypto-policies --show)

if [[ "$fips" == "1" ]]; then
    if [[ "$policy" == *"AD-SUPPORT"* ]]; then
        echo "[OK] FIPS is enabled with AD-SUPPORT ($policy)."
    else
        echo "[FAIL] FIPS is enabled without AD-SUPPORT ($policy)."
        echo "Run 'update-crypto-policies --set ${policy}:AD-SUPPORT' and reboot."
        exit 1
    fi
else
    echo "[INFO] FIPS mode is not enabled ($policy)."
fi
```

#### Reference Commands

Use these commands to inspect the current crypto policy, add `AD-SUPPORT` while preserving approved sub-policies, and apply the required reboot.

| Task | Command |
|---|---|
| Verify FIPS mode is enabled (`1`) | `cat /proc/sys/crypto/fips_enabled` |
| Show active crypto policy and sub-policies | `update-crypto-policies --show` |
| Set `FIPS:AD-SUPPORT` (standard hosts) | `update-crypto-policies --set FIPS:AD-SUPPORT` |
| Set `FIPS:AD-SUPPORT:NO-ENFORCE-EMS` (mail relays) | `update-crypto-policies --set FIPS:AD-SUPPORT:NO-ENFORCE-EMS` |
| Apply changes across all services | `reboot` |

{: .warning }
> Preserve any existing required FIPS sub-policies (such as `NO-ENFORCE-EMS` on mail relays) when adding `:AD-SUPPORT`, and record approval with your security/STIG authority if required. A reboot is required after changing the crypto policy.

### Hostname Configuration and Verification

Set and validate a lowercase static FQDN that matches the target AD DNS domain so Kerberos principals, AD service principal names (SPNs), DNS records, and SSSD use a consistent host identity. Kerberos service principals (`host/<fqdn>@REALM`) and `/etc/krb5.keytab` entries are case-sensitive; mixed-case or mismatched hostnames can cause keytab, SPN, and authentication failures.

#### Set and Verify Hostname

Use this script to validate the current static hostname and, when necessary, set it to a lowercase FQDN based on the selected AD domain.

Create `/root/configure-hostname.sh`:

1. Open the file with `vi /root/configure-hostname.sh`.
2. Press `i` to enter insert mode and paste the script below.
3. Press `Esc` to exit insert mode, then type `:wq` and press `Enter` to save and exit.
4. Make the script executable and run it:

```bash
chmod +x /root/configure-hostname.sh
/root/configure-hostname.sh
```

```bash
#!/usr/bin/env bash
set -euo pipefail

[[ -z "${AD_DOMAIN:-}" && -f /root/.ad-env ]] && source /root/.ad-env
if [[ -z "${AD_DOMAIN:-}" ]]; then
    read -rp "Enter target AD domain FQDN (e.g., ad.example.com): " AD_DOMAIN
fi
ad_domain="${AD_DOMAIN// /}"
ad_domain="${ad_domain,,}"

if [[ -z "$ad_domain" ]]; then
    echo "[FAIL] No AD domain entered."
    exit 1
fi

current_host=$(hostnamectl --static)

if [[ -n "$current_host" && "$current_host" == "${current_host,,}" && "$current_host" == *."$ad_domain" ]]; then
    echo "[OK] Static hostname '$current_host' is lowercase and matches '$ad_domain'."
    exit 0
fi

echo "[WARN] Current static hostname '$current_host' is missing, not lowercase, or does not match '$ad_domain'."
read -rp "Enter short hostname to set as <hostname>.${ad_domain} (or press Ctrl+C to cancel): " short_host
short_host="${short_host%%.*}"
short_host="${short_host// /}"
short_host="${short_host,,}"

if [[ -z "$short_host" ]]; then
    echo "[FAIL] No hostname entered."
    exit 1
fi

target_fqdn="${short_host}.${ad_domain}"
hostnamectl set-hostname "$target_fqdn"
echo "[OK] Static hostname set to '$(hostnamectl --static)'."
```

#### Reference Commands

Use these commands to view the current static hostname or set a compliant FQDN manually.

| Task | Command |
|---|---|
| Show static hostname | `hostnamectl --static` |
| Set static FQDN | `hostnamectl set-hostname <hostname>.<ad-domain>` |

### IP and NetworkManager Configuration

Configure the active NetworkManager profile to use internal AD-integrated DNS servers and the appropriate AD DNS search domain; do not edit `/etc/resolv.conf` directly.

| Task | Command |
|---|---|
| Configure DNS servers and search domain | `nmcli connection modify "<connection-name>" ipv4.dns "<dns-1> <dns-2>" ipv4.dns-search "<ad-domain>"` |
| Reactivate connection profile | `nmcli connection up "<connection-name>"` |

{: .warning }
> Modifying an active NetworkManager profile with `nmcli connection up` can interrupt SSH sessions. Perform network changes from the VM or physical console.

### DNS Configuration and Verification

Before joining the host to the domain, confirm that Microsoft DNS provides matching forward (`A`/`AAAA`) and reverse (`PTR`) records for the RHEL host’s correctly formatted FQDN.

{: .note }
> - Use **lowercase** for the RHEL hostname (`hostnamectl`), Microsoft DNS `A`/`AAAA` and `PTR` records, and AD DNS search domain so they resolve to the exact same FQDN.
> - `dig` is provided by `bind-utils` (`dnf install -y bind-utils`), which is not included in a RHEL Minimal Install. `getent` is available by default on all RHEL 8–10 systems.

| Task | Command |
|---|---|
| Verify forward DNS (`A` / `AAAA`) | `dig +short <hostname>.<ad-domain> A`; `dig +short <hostname>.<ad-domain> AAAA` |
| Verify reverse DNS (`PTR`, IPv4 or IPv6) | `dig +short -x <ip-address>` |
| Verify host resolver (NSS / `/etc/hosts` / `resolv.conf`) | `getent ahosts <hostname>.<ad-domain>`; `getent hosts <ip-address>` |

Examples:

```bash
# Verify forward and reverse DNS records
dig +short rhel01.addomain.test A
dig +short -x 10.20.30.40

# Confirm host NSS resolver matches DNS (catches /etc/hosts or nsswitch.conf issues)
getent ahosts rhel01.addomain.test
getent hosts 10.20.30.40
```

### Domain Controller SRV and Port Verification

Before joining the domain, confirm that AD SRV records resolve and that required outbound network and firewall paths from the RHEL host to each discovered domain controller are open. AD integration does not require inbound ports to be opened on the RHEL host.

#### Verify SRV Records and DC Ports

Use this script to discover domain controllers through AD SRV records and test the DNS, Kerberos, LDAP, NTP, and Global Catalog ports required for AD integration.

Create `/root/verify-ad-ports.sh`:

1. Open the file with `vi /root/verify-ad-ports.sh`.
2. Press `i` to enter insert mode and paste the script below.
3. Press `Esc` to exit insert mode, then type `:wq` and press `Enter` to save and exit.
4. Make the script executable and run it:

```bash
chmod +x /root/verify-ad-ports.sh
/root/verify-ad-ports.sh
```

```bash
#!/usr/bin/env bash
set -euo pipefail

[[ -z "${AD_DOMAIN:-}" && -f /root/.ad-env ]] && source /root/.ad-env
if [[ -z "${AD_DOMAIN:-}" ]]; then
    read -rp "Enter target AD domain FQDN (e.g., addomain.test): " AD_DOMAIN
fi
AD_DOMAIN="${AD_DOMAIN// /}"
AD_DOMAIN="${AD_DOMAIN,,}"

if [[ -z "$AD_DOMAIN" ]]; then
    echo "[FAIL] No AD domain entered."
    exit 1
fi

HAS_NC=$(command -v nc || true)

echo ""
echo "=== Verifying AD SRV Records ==="
ALL_DCS=()
for srv in "_ldap._tcp.${AD_DOMAIN}" "_kerberos._tcp.${AD_DOMAIN}" "_kerberos._udp.${AD_DOMAIN}"; do
    result=$(dig +short SRV "$srv")
    if [[ -n "$result" ]]; then
        echo "[OK] $srv"
        echo "$result" | sed 's/^/  /'
        while IFS= read -r dc; do
            [[ -n "$dc" ]] && ALL_DCS+=("$dc")
        done < <(echo "$result" | awk '{gsub(/\.$/, "", $4); print $4}')
    else
        echo "[FAIL] $srv (no records returned)"
    fi
done

mapfile -t DCS < <(printf '%s\n' "${ALL_DCS[@]}" | sort -u)
if [[ ${#DCS[@]} -eq 0 ]]; then
    echo "[FAIL] No domain controllers returned from SRV records for ${AD_DOMAIN}."
    exit 1
fi

FAILED=0

check_tcp() {
    local host=$1 port=$2 label=$3 status
    if [[ -n "$HAS_NC" ]]; then
        if nc -zw 3 "$host" "$port" &>/dev/null; then
            status="OPEN"
        else
            status="BLOCKED/TIMED OUT"
            FAILED=1
        fi
    else
        if timeout 3 bash -c ">/dev/tcp/${host}/${port}" 2>/dev/null; then
            status="OPEN"
        else
            status="BLOCKED/TIMED OUT"
            FAILED=1
        fi
    fi
    printf "  %-28s TCP/%-5s %s\n" "$label" "$port" "$status"
}

check_udp() {
    local host=$1 port=$2 label=$3 status
    if [[ -n "$HAS_NC" ]]; then
        if nc -zuw 3 "$host" "$port" &>/dev/null; then
            status="OPEN (no ICMP reject)"
        else
            status="BLOCKED/TIMED OUT"
            FAILED=1
        fi
        printf "  %-28s UDP/%-5s %s\n" "$label" "$port" "$status"
    else
        printf "  %-28s UDP/%-5s %s\n" "$label" "$port" "SKIPPED (nc not installed)"
    fi
}

for dc in "${DCS[@]}"; do
    echo ""
    echo "=== Port Report: ${dc} ==="
    check_tcp "$dc" 53   "DNS"
    check_udp "$dc" 53   "DNS"
    check_tcp "$dc" 88   "Kerberos"
    check_udp "$dc" 88   "Kerberos"
    check_udp "$dc" 123  "NTP"
    check_tcp "$dc" 389  "LDAP"
    check_udp "$dc" 389  "LDAP"
    check_tcp "$dc" 464  "Kerberos kpasswd"
    check_udp "$dc" 464  "Kerberos kpasswd"
    check_tcp "$dc" 636  "LDAPS"
    check_tcp "$dc" 3268 "AD Global Catalog"
    check_tcp "$dc" 3269 "AD Global Catalog SSL"
done

echo ""
if [[ "$FAILED" -ne 0 ]]; then
    echo "[WARN] One or more ports were blocked or timed out. Review the report above."
    exit 1
fi
echo "[OK] All tested ports are reachable on all discovered domain controllers."
```

#### Required Outbound Ports

Ensure firewalls and network controls permit these outbound connections from the RHEL host to the domain controllers identified through AD DNS.

| Source Port | Destination Port | Protocol | Service |
|---|---:|---|---|
| `1024:65535` | `53` | TCP and UDP | DNS |
| `1024:65535` | `88` | TCP and UDP | Kerberos |
| `1024:65535` | `123` | UDP | NTP |
| `1024:65535` | `389` | TCP and UDP | LDAP |
| `1024:65535` | `464` | TCP and UDP | Kerberos change/set password (`kpasswd`) |
| `1024:65535` | `636` | TCP | LDAPS |
| `1024:65535` | `3268` | TCP | LDAP Global Catalog (used by `id_provider = ad`) |
| `1024:65535` | `3269` | TCP | LDAP Global Catalog SSL |

{: .note }
> UDP has no connection handshake, so `nc -zu` only confirms that no ICMP Port Unreachable error was returned.

### Time Synchronization

Configure and verify accurate time synchronization before joining AD because Kerberos authentication depends on clocks remaining within the allowed time skew.

#### Configure Chrony for AD Domain Controllers

Use this script to configure `chronyd` with domain controllers discovered through AD DNS, preserve a timestamped backup of the prior configuration, and verify synchronization status.

Create `/root/configure-chrony.sh`:

1. Open the file with `vi /root/configure-chrony.sh`.
2. Press `i` to enter insert mode and paste the script below.
3. Press `Esc` to exit insert mode, then type `:wq` and press `Enter` to save and exit.
4. Make the script executable and run it:

```bash
chmod +x /root/configure-chrony.sh
/root/configure-chrony.sh
```

```bash
#!/usr/bin/env bash
set -euo pipefail

[[ -z "${AD_DOMAIN:-}" && -f /root/.ad-env ]] && source /root/.ad-env
if [[ -z "${AD_DOMAIN:-}" ]]; then
    read -rp "Enter target AD domain FQDN (e.g., addomain.test): " AD_DOMAIN
fi
AD_DOMAIN="${AD_DOMAIN// /}"
AD_DOMAIN="${AD_DOMAIN,,}"

if [[ -z "$AD_DOMAIN" ]]; then
    echo "[FAIL] No AD domain entered."
    exit 1
fi

mapfile -t DCS < <(dig +short SRV "_ldap._tcp.${AD_DOMAIN}" | awk '{gsub(/\.$/, "", $4); print $4}' | sort -u)
if [[ ${#DCS[@]} -eq 0 ]]; then
    echo "[FAIL] No domain controllers found via _ldap._tcp.${AD_DOMAIN}."
    exit 1
fi

echo "=== Configuring Chrony Time Synchronization ==="
cp -a /etc/chrony.conf "/etc/chrony.conf.bak.$(date +%Y%m%d-%H%M%S)"
sed -i '/^[[:space:]]*server[[:space:]]/d' /etc/chrony.conf

for dc in "${DCS[@]}"; do
    echo "server ${dc} iburst maxpoll 16" >> /etc/chrony.conf
done

chown root:root /etc/chrony.conf
chmod 0644 /etc/chrony.conf
restorecon -v /etc/chrony.conf &>/dev/null || true
systemctl enable --now chronyd
systemctl restart chronyd

echo ""
chronyc tracking
echo ""
chronyc sources -v
```

{: .note }
> Confirm `chronyc sources -v` shows an active selected source (`^*`) before joining the domain.

## Discover and Join the Domain

After all prerequisites pass, have the approved join service account (`<user>` or `<user>@<JOIN-REALM>`) and, when applicable, the target OU distinguished name ready to discover the AD domain, join the host, and verify the resulting local membership configuration.

{: .note }
> When specifying a domain on `--user` (for example, `svc-domain-join@DOMAIN.LOCAL`), the realm portion must be **all uppercase** because Kerberos realms are case-sensitive.

{: .warning }
> **Existing Computer objects:** Never join over an object belonging to another active host (doing so resets its machine password and breaks its trust). Re-joining or rebuilding the same host in the same OU works with the existing AD computer object in place, provided the join account has the delegated permissions above; if moving to a different OU, move or delete the object in AD first.

| Task | Command |
|---|---|
| Discover the AD domain | `realm discover --server-software=active-directory <REALM>` |
| Join the AD domain (default `Computers` container) | `realm join --user='<join-user>@<JOIN-REALM>' <REALM>` |
| Join the AD domain into a specific OU | `realm join --user='<join-user>@<JOIN-REALM>' --computer-ou='<TARGET-OU-DN>' <REALM>` |
| Verify domain membership | `realm list` |

#### Automated Domain Join Script

Use this interactive script to normalize the AD domain and Kerberos realm values, discover the target domain, join the host while prompting for the join-account password, and display the resulting `realm` configuration.

Create `/root/ad-join.sh`:

1. Open the file with `vi /root/ad-join.sh`.
2. Press `i` to enter insert mode and paste the script below.
3. Press `Esc` to exit insert mode, then type `:wq` and press `Enter` to save and exit.
4. Make the script executable and run it:

```bash
chmod +x /root/ad-join.sh
/root/ad-join.sh
```

```bash
#!/usr/bin/env bash
set -euo pipefail

[[ -z "${AD_DOMAIN:-}" && -f /root/.ad-env ]] && source /root/.ad-env
if [[ -z "${AD_DOMAIN:-}" ]]; then
    read -rp "Enter AD domain to join (e.g. addomain.test): " AD_DOMAIN
fi
AD_DOMAIN="${AD_DOMAIN// /}"
AD_DOMAIN="${AD_DOMAIN,,}"

if [[ -z "$AD_DOMAIN" ]]; then
    echo "Error: No AD domain entered. Exiting."
    exit 1
fi
REALM="${AD_DOMAIN^^}"

read -rp "Enter join account (<user> or <user>@<domain-fqdn>): " JOIN_ACCOUNT
JOIN_ACCOUNT="${JOIN_ACCOUNT// /}"
if [[ -z "$JOIN_ACCOUNT" ]]; then
    echo "Error: No join account entered. Exiting."
    exit 1
fi

if [[ "$JOIN_ACCOUNT" == *@* ]]; then
    JOIN_USER="${JOIN_ACCOUNT%%@*}"
    JOIN_REALM="${JOIN_ACCOUNT#*@}"
    JOIN_PRINCIPAL="${JOIN_USER}@${JOIN_REALM^^}"
else
    JOIN_PRINCIPAL="${JOIN_ACCOUNT}@${REALM}"
fi

read -rp "Enter target OU DN without quotes (leave blank for default Computers container): " TARGET_OU
TARGET_OU="${TARGET_OU#[\"\']}"
TARGET_OU="${TARGET_OU%[\"\']}"

echo "=== Discovering Domain: ${REALM} ==="
realm discover --server-software=active-directory "$REALM"

echo "=== Joining Domain: ${REALM} ==="
if [[ -n "$TARGET_OU" ]]; then
    realm join --user="$JOIN_PRINCIPAL" --computer-ou="$TARGET_OU" "$REALM"
else
    realm join --user="$JOIN_PRINCIPAL" "$REALM"
fi

echo "=== Domain Membership ==="
realm list
```

{: .warning }
> Do not place passwords on the command line, in scripts, or in shell history. `realm join` prompts interactively for the join account password.

## STIG `authselect` Configuration

After joining the domain, `realmd` selects the default `sssd` profile. In STIG-aligned environments, create and select a custom `authselect` profile (`custom/custom-sssd`) so required PAM security features are enabled and template edits persist across profile updates and system changes.

### Custom `authselect` Profile and Features

Create and select a custom SSSD-based profile that enables automatic home-directory creation, disables blank-password authentication, applies failed-login lockout controls, and supports local smart-card authentication when required.

| Feature | Purpose |
|---|---|
| `with-mkhomedir` | Creates local home directories automatically on first AD login. |
| `without-nullok` | Removes `nullok` from `pam_unix.so` to block blank-password logins. |
| `with-faillock` | Enables `pam_faillock.so` failed-login account lockout. |
| `with-smartcard` | Enables local smart-card/CAC/PIV authentication (add `with-smartcard-required` / `with-smartcard-lock-on-removal` where enforced). |

{: .note }
> `with-smartcard` is only required when inserting a smart card locally at the host console. It is **not** required for SSH logins, even when authenticating over SSH with a smart card.

Create and select `custom/custom-sssd`:

```bash
# Inspect current profile and features
authselect current

# Create custom profile based on sssd (do not use --symlink-pam if editing PAM templates)
authselect create-profile custom-sssd --base-on sssd

# Select custom profile with STIG features (omit with-smartcard if only logging in over SSH)
authselect select custom/custom-sssd with-mkhomedir without-nullok with-faillock with-smartcard --force

# Verify authselect integrity
authselect check
```

{: .note }
> Make any direct STIG edits to `system-auth` or `password-auth` inside `/etc/authselect/custom/custom-sssd/` and run `authselect apply-changes -b` rather than editing `/etc/pam.d/` directly.

## Smart-Card Authentication

Complete this section only when CAC/PIV or other smart-card authentication is required for local-console or SSH access to the RHEL host. If smart-card authentication is not required, skip to [SSSD Configuration (`/etc/sssd/sssd.conf`) and `realm permit`](#sssd-configuration-etcsssdsssdconf-and-realm-permit).

### DoD CA Bundle and CRL Verification

Configure SSSD to trust the approved certificate authority bundle and enforce the certificate-revocation verification method appropriate for the host’s network connectivity. Apply the required file ownership, permissions, and `sssd` restart steps later in [SSSD Configuration (`/etc/sssd/sssd.conf`) and `realm permit`](#sssd-configuration-etcsssdsssdconf-and-realm-permit), based on whether SSSD runs as `sssd` or `root`.

#### 1. DoD CA Certificate Bundle (`sssd_auth_ca_db.pem`)

Retrieve the approved PEM-encoded DoD CA `.p7b` bundle from the internal Satellite custom repository, extract its certificates, and store the resulting SSSD smart-card trust bundle at `/etc/sssd/pki/sssd_auth_ca_db.pem`. If the custom repository is unprotected, download the bundle and extract the PEM certificates as follows:

```bash
# Prepare /etc/sssd/pki
mkdir -p /etc/sssd/pki
chmod 0755 /etc/sssd/pki

# Download the PEM-encoded PKCS#7 (.p7b) bundle from the unprotected Satellite custom repo
curl -fsSL --cacert /etc/rhsm/ca/katello-server-ca.pem \
  "https://<satellite-fqdn>/pulp/content/<org>/Library/custom/DoD_Custom_Files/CA-Bundles/<filename>.p7b" \
  -o /tmp/dod-ca.p7b

# Extract PEM certificates from the .p7b bundle
openssl pkcs7 -in /tmp/dod-ca.p7b -print_certs -out /etc/sssd/pki/sssd_auth_ca_db.pem
rm -f /tmp/dod-ca.p7b

# List all CA certificates (subjects and issuers) in the extracted bundle
openssl crl2pkcs7 -nocrl -certfile /etc/sssd/pki/sssd_auth_ca_db.pem | openssl pkcs7 -print_certs -noout

# List only the CA certificate subjects
openssl crl2pkcs7 -nocrl -certfile /etc/sssd/pki/sssd_auth_ca_db.pem | openssl pkcs7 -print_certs -noout | grep '^subject='
```

{: .note }
> If `/etc/rhsm/ca/katello-server-ca.pem` is not present on the host, replace `--cacert ...` with `-fksSL` (only where approved). If the Satellite custom repository is **Protected**, also pass `--cert /etc/pki/entitlement/<id>.pem --key /etc/pki/entitlement/<id>-key.pem`.

#### 2. CRL Verification (`/etc/sssd/conf.d/certificate_verification.conf`)

Configure `/etc/sssd/conf.d/certificate_verification.conf` for CRL and OCSP checking required by both local and SSH smart-card authentication, selecting the most restrictive verification option supported by the host’s approved network connectivity:

- **`ocsp_dgst=sha512`**: Use when OCSP and CRL checks are reachable.
- **`no_ocsp`**: Use when CRL is available, but OCSP is not reachable.
- **`no_verification`**: Use only on disconnected or approved hosts.

```ini
[sssd]
certificate_verification = ocsp_dgst=sha512
# certificate_verification = no_ocsp
# certificate_verification = no_verification
```

To verify revocation-service availability, test an actual CRL download and confirm that the OCSP endpoint returns an HTTP response. A direct HTTP check of an OCSP URL confirms only basic network reachability; it does not prove that the responder can process an OCSP status request. Validate functional OCSP behavior through SSSD after publishing a user certificate to AD.

```bash
# Test actual CRL retrieval. Downloads the CRL body and fails on HTTP errors.
curl --fail --silent --show-error --location \
  --connect-timeout 5 --max-time 30 \
  --output /dev/null \
  '<crl-url>' && echo "[OK] CRL downloaded"

# Test basic OCSP HTTP endpoint reachability only.
# A non-000 HTTP code confirms an HTTP response, but does not validate OCSP processing.
ocsp_status=$(
  curl --silent --show-error --location \
    --connect-timeout 5 --max-time 30 \
    --output /dev/null --write-out '%{http_code}' \
    '<ocsp-url>'
) || {
  echo "[FAIL] Could not connect to the OCSP endpoint."
  exit 1
}

echo "[INFO] OCSP endpoint returned HTTP ${ocsp_status}."
```

### Authentication (Local vs. SSH)

Choose the configuration path that matches the system’s access model: local-console smart-card authentication, smart-card-backed SSH administration, or both.

| Access Model | Required Configuration |
|---|---|
| **All smart-card hosts (Local & SSH)** | Complete **DoD CA Bundle and CRL Verification** above (`/etc/sssd/pki/sssd_auth_ca_db.pem` and `/etc/sssd/conf.d/certificate_verification.conf`). |
| **Local console only** | Add the SSSD `certmap` rule in `/etc/sssd/sssd.conf`. |
| **Managed over SSH** | Publish user certificate to AD, enable SSSD `ssh` service + OpenSSH `AuthorizedKeysCommand`, and configure remote `sudo` over SSH. |

#### Path A: Local Console Only

For administrators who authenticate with a smart card directly at the physical or VM console, configure certificate-to-AD-user mapping by adding a `certmap` rule to `/etc/sssd/sssd.conf`. Apply the required file permissions and restart `sssd` in the next section.

```ini
[certmap/<ad-domain>/san_upn_mapping]
matchrule = <SAN:ntPrincipalName>.*
maprule = (userPrincipalName={subject_nt_principal})
domains = <ad-domain>
priority = 10
```

This rule matches smart-card certificates whose Subject Alternative Name (SAN) contains an NT Principal Name (`<SAN:ntPrincipalName>.*`), maps that principal to the user's `userPrincipalName` attribute in AD, and scopes the rule to `<ad-domain>` at priority `10`.

#### Path B: Managed Over SSH

Configure SSSD and OpenSSH to retrieve authorized keys derived from AD-published user certificates and support smart-card-based remote administration.

##### 1. Publish User Certificate to AD

Publish each authorized user’s smart-card authentication certificate to the corresponding AD account so SSSD can retrieve and validate it for SSH key generation.

1. Insert the smart card containing the authentication certificate.
2. Open **ActivClient** and double-click the authentication certificate to view its properties.
3. Select the **Details** tab and click **Copy to File**.
4. Export as **DER encoded binary X.509 (`.CER`)**.
5. Copy the `.cer` file to a network share accessible from a domain controller.
6. Log into the domain controller and open **Active Directory Users and Computers** (`dsa.msc`).
7. Locate the user account, open the **Published Certificates** tab, and click **Add from File**.
8. Select the exported `.cer` file, click **Apply**, and click **OK**.
9. Wait approximately 15 minutes for AD replication.

##### 2. SSSD `ssh` Service and OpenSSH `AuthorizedKeysCommand`

Enable SSSD’s SSH responder and configure OpenSSH to request authorized keys through SSSD rather than maintaining separate local public-key files.

1. In `/etc/sssd/sssd.conf`, add `ssh` to `services` under `[sssd]`:

   ```ini
   [sssd]
   services = nss, pam, ssh
   ```

2. Configure OpenSSH to look up published certificates from SSSD (in `/etc/ssh/sshd_config` or a `/etc/ssh/sshd_config.d/` drop-in):

   ```ini
   AuthorizedKeysCommand /usr/bin/sss_ssh_authorizedkeys %u
   AuthorizedKeysCommandUser nobody
   ```

   ```bash
   sshd -t
   systemctl restart sshd
   ```

##### 3. Remote `sudo` Authentication Over SSH

Privilege escalation with `sudo` requires both **authentication** (verifying who the user is) and **authorization** (evaluating whether the user or group is permitted to run the requested command). Configure the supported RHEL-version-specific method that allows an authorized smart-card SSH user to authenticate `sudo` without falling back to an unmanaged local password workflow.

| RHEL Release | Mechanism | Notes |
|---|---|---|
| **RHEL 8 and RHEL 9** | `pam_ssh_agent_auth` | Uses forwarded SSH agent socket (`SSH_AUTH_SOCK`). |
| **RHEL 10.3+** | OpenSSH `GSSAPIAllowS4U2Self` + `pam_sss_gss` | `pam_ssh_agent_auth` was removed in RHEL 10; requires `openssh-server-9.9p1-26.el10` / `.el10_3`+ (RHEL 10.2 is not supported). |

**RHEL 8 and RHEL 9 (`pam_ssh_agent_auth`):**

> **Compatibility note:** Confirm that `pam_ssh_agent_auth` is available, supported, approved, and compatible with the target RHEL release. Do not assume it is available on RHEL 10.

1. Install `pam_ssh_agent_auth` if not already installed: `dnf install -y pam_ssh_agent_auth`.
2. Create a sudoers drop-in to preserve `SSH_AUTH_SOCK` (`visudo -f /etc/sudoers.d/ssh_agent_sock`):

   ```sudoers
   Defaults env_keep += "SSH_AUTH_SOCK"
   ```

   ```bash
   chown root:root /etc/sudoers.d/ssh_agent_sock
   chmod 0440 /etc/sudoers.d/ssh_agent_sock
   restorecon -v /etc/sudoers.d/ssh_agent_sock
   visudo -cf /etc/sudoers.d/ssh_agent_sock
   ```

3. Add `pam_ssh_agent_auth.so` as the **first** line of `/etc/pam.d/sudo`:

   ```text
   #%PAM-1.0
   auth       sufficient   pam_ssh_agent_auth.so authorized_keys_command=/usr/bin/sss_ssh_authorizedkeys
   auth       include      system-auth
   account    include      system-auth
   password   include      system-auth
   session    include      system-auth
   ```

By default, `sudo` removes many environment variables. `SSH_AUTH_SOCK` identifies the forwarded SSH agent socket; if it is stripped, `pam_ssh_agent_auth` cannot communicate with the client-side agent and hardware token:

```text
Administrator runs: sudo -i
             |
             v
PAM evaluates /etc/pam.d/sudo
             |
             +--> pam_ssh_agent_auth.so
             |    - Uses SSH_AUTH_SOCK
             |    - Requests a signature from the forwarded SSH agent
             |    - Uses the configured AuthorizedKeysCommand
             |    - Validates the signature against an authorized key
             |
             +--> Fallback: system-auth
                  - Used when the agent path does not authenticate
                  - May prompt for a password, subject to PAM policy
             |
             v
sudoers authorization evaluation
             |
             +--> Matches local sudoers rules or directory-backed sudo rules
             +--> Allows or denies the requested command
```

**RHEL 10.3+ (`GSSAPIAllowS4U2Self` / `pam_sss_gss`):**

Per [Red Hat KB 7148104](https://access.redhat.com/kb/7148104), OpenSSH in RHEL 10.3+ supports S4U2Self protocol transition so `pam_sss_gss` can authenticate `sudo` without `pam_ssh_agent_auth`:

1. Verify `openssh-server` is `9.9p1-26.el10` or `.el10_3`+ (`rpm -q openssh-server` or `dnf list --installed openssh-server`).
2. Add `pam_gssapi_services` under `[pam]` in `/etc/sssd/sssd.conf`:

   ```ini
   [pam]
   pam_gssapi_services = sudo, sudo-i
   ```

3. Enable `with-gssapi` in `authselect` and inspect the resulting PAM configuration:

   ```bash
   authselect enable-feature with-gssapi
   authselect apply-changes
   authselect current
   ```

4. Create `/etc/ssh/sshd_config.d/99-s4u2self.conf` (`GSSAPIAllowS4U2Self yes` can be set globally above any `Match` blocks, or scoped to `Match Group` / `Match User` for least privilege):

   ```ini
   GSSAPIDelegateCredentials no
   Match Group <approved-administrator-group>@<ad-domain>
       GSSAPIAllowS4U2Self yes
   ```

   ```bash
   chown root:root /etc/ssh/sshd_config.d/99-s4u2self.conf
   chmod 0600 /etc/ssh/sshd_config.d/99-s4u2self.conf
   restorecon -v /etc/ssh/sshd_config.d/99-s4u2self.conf
   sshd -t
   systemctl restart sssd sshd
   ```

5. Ensure the AD group or user has a standard sudoers rule requiring authentication (avoid `NOPASSWD` unless specifically approved):

   ```text
   "%<approved-administrator-group>@<ad-domain>" ALL=(ALL) ALL
   ```

   Validate with `visudo -cf /etc/sudoers.d/ad_admins`.

6. Verify from a fresh SSH session using your smart card: run `klist` (confirm a `host/<rhel-host-fqdn>@<AD.REALM>` service ticket is cached) and test `sudo -i`.

If S4U2Self `sudo` authentication fails, verify:
- The installed OpenSSH version supports `GSSAPIAllowS4U2Self`.
- The host has an appropriate Kerberos service principal and `/etc/krb5.keytab`.
- The user is a member of the matched AD administrator group.
- SSSD is healthy and can resolve users and groups.
- The PAM configuration includes the intended GSSAPI support (`authselect current`).
- The sudoers policy permits the requested command.

## SSSD Configuration (`/etc/sssd/sssd.conf`) and `realm permit`

Restrict interactive AD logons to approved users or groups, apply the required SSSD settings, and set file permissions appropriate to the selected SSSD service-account model.

### 1. Restrict AD Logons (`realm permit`)

By default, `realmd` sets `access_provider = ad`, which permits all domain users to log on. Use `realm permit` to switch to `access_provider = simple`, create an explicit allow list of approved AD users or groups, and verify the resulting interactive-login policy:

| Task | Command |
|---|---|
| Deny all AD logons | `realm deny --all` |
| Permit one or more AD groups (appends to list) | `realm permit -g '<ad-group-1>@<ad-domain>' '<ad-group-2>@<ad-domain>'` |
| Permit one or more AD users in the joined domain (appends to list) | `realm permit '<ad-user-1>' '<ad-user-2>'` |
| Remove an AD group or user from the list | `realm permit --withdraw -g '<ad-group>@<ad-domain>'`; `realm permit --withdraw '<ad-user>'` |
| Verify active login policy | `realm list` |

For users or groups in a **trusted/separate AD domain**, verify resolution with `getent` and add them manually (comma-separated) under `[domain/<ad-domain>]` in `/etc/sssd/sssd.conf`:

```ini
[domain/<ad-domain>]
access_provider = simple
simple_allow_groups = Linux Server Admins@addomain.test, Cross Domain Admins@otherdomain.test
```

{: .note }
> Separate multiple entries with a **space** on the `realm permit` command line (for example, `realm permit -g 'Group One@addomain.test' 'Group Two@addomain.test'`), and with a **comma** when editing `simple_allow_users` or `simple_allow_groups` directly in `/etc/sssd/sssd.conf`.

### 2. Standard `/etc/sssd/sssd.conf` Reference

After running `realm permit` and applying the applicable `[pam]`, `[sssd]`, and smart-card settings, use this reference to review the expected domain, identity-mapping, access-control, credential-cache, home-directory, and optional smart-card configuration in `/etc/sssd/sssd.conf`:

```ini
[pam]
pam_cert_auth = True
offline_credentials_expiration = 1

[sssd]
domains = domain.local
config_file_version = 2
# Keep if running SSSD as the sssd user (Option A); remove if running as root (Option B)
user = sssd
# Add 'ssh' only if using Path B (Managed Over SSH)
services = nss, pam, ssh

[domain/domain.local]
ad_domain = domain.local
krb5_realm = DOMAIN.LOCAL
realmd_tags = manages-system joined-with-adcli
cache_credentials = True
id_provider = ad
krb5_store_password_if_offline = True
default_shell = /bin/bash
ldap_id_mapping = True
use_fully_qualified_names = True
fallback_homedir = /home/%u@%d
# Defaults to 'ad' until 'realm permit' or 'realm deny --all' is run
access_provider = simple
# Populated by 'realm permit' (or added manually for trusted domains)
# simple_allow_groups = Linux Server Admins@domain.local
# simple_allow_users = jdoe@domain.local

# Path A (Local Console Only) appends the [certmap/domain.local/san_upn_mapping] section below
```

### 3. Configure `[sssd]` Service User and Permissions

Select whether SSSD runs as the least-privilege `sssd` account or as `root`, then apply ownership and permissions that allow the chosen service context to read the keytab and smart-card trust files securely.

- `sssd` starts as `root` and reads `/etc/sssd/sssd.conf` and `/etc/sssd/conf.d/*.conf` before dropping privileges.
- When `user = sssd` is set in `[sssd]` (the RHEL 9/10 default), `sssd` drops to the `sssd` user **before** reading `/etc/sssd/pki/sssd_auth_ca_db.pem` and `/etc/krb5.keytab`.
- Because `realmd`/`adcli` creates `/etc/krb5.keytab` owned by `root:root` (`0600`), running as `sssd` causes keytab read errors unless group ownership and permissions grant `sssd` read access.
- Run `systemctl status sssd` to inspect the UID and GID of each `sssd` subprocess, then choose **Option A** (`sssd` user) or **Option B** (`root`) below, add the STIG `[pam]` settings, and apply the matching permissions:

#### Option A: Run SSSD as `sssd` (Default / Least Privilege)

Use this recommended option to run SSSD with reduced privileges while granting the `sssd` group only the read access it needs for the Kerberos keytab and smart-card trust bundle.

Keep `user = sssd` in `[sssd]` in `/etc/sssd/sssd.conf`:

```ini
[sssd]
domains = <ad-domain>
config_file_version = 2
services = nss, pam
user = sssd
```

Grant the `sssd` group read access to `/etc/krb5.keytab` and `/etc/sssd/pki/sssd_auth_ca_db.pem` (omit `/etc/sssd/conf.d/*.conf` and `/etc/sssd/pki/sssd_auth_ca_db.pem` if smart cards are not used):

```bash
chown root:root /etc/sssd/sssd.conf /etc/sssd/conf.d/*.conf
chown root:sssd /etc/krb5.keytab /etc/sssd/pki/sssd_auth_ca_db.pem
chmod 0600 /etc/sssd/sssd.conf /etc/sssd/conf.d/*.conf
chmod 0640 /etc/krb5.keytab
chmod 0644 /etc/sssd/pki/sssd_auth_ca_db.pem
restorecon -v /etc/sssd/sssd.conf /etc/sssd/conf.d/*.conf /etc/krb5.keytab /etc/sssd/pki/sssd_auth_ca_db.pem
systemctl restart sssd
```

#### Option B: Run SSSD as `root`

Use this option only when the environment requires SSSD to retain root-level file access; maintain restrictive root ownership and permissions for all SSSD configuration and keytab files.

Remove `user = sssd` from `[sssd]` in `/etc/sssd/sssd.conf`:

```ini
[sssd]
domains = <ad-domain>
config_file_version = 2
services = nss, pam
```

Keep all SSSD and keytab files owned by `root:root` (omit `/etc/sssd/conf.d/*.conf` and `/etc/sssd/pki/sssd_auth_ca_db.pem` if smart cards are not used):

```bash
chown root:root /etc/sssd/sssd.conf /etc/sssd/conf.d/*.conf /etc/krb5.keytab /etc/sssd/pki/sssd_auth_ca_db.pem
chmod 0600 /etc/sssd/sssd.conf /etc/sssd/conf.d/*.conf /etc/krb5.keytab
chmod 0644 /etc/sssd/pki/sssd_auth_ca_db.pem
restorecon -v /etc/sssd/sssd.conf /etc/sssd/conf.d/*.conf /etc/krb5.keytab /etc/sssd/pki/sssd_auth_ca_db.pem
systemctl restart sssd
```

{: .note }
> `offline_credentials_expiration = 1` limits cached offline credential validity to 1 day.

### 4. Verify SSH Smart-Card Key Lookup (Path B)

If you configured **Path B (Managed Over SSH)**, restart `sssd` and test key retrieval as the `nobody` user to confirm that SSSD can retrieve an SSH public key for the AD user and that the certificate, CA trust, revocation checking, and OpenSSH access path function correctly:

```bash
runuser -u nobody /usr/bin/sss_ssh_authorizedkeys <ad-user>@<ad-domain>
```

Receiving an `ssh-rsa` public key confirms all of the following:
- The user's published certificate is present in AD and converts to an SSH public key.
- `nobody` (`AuthorizedKeysCommandUser`) can query SSSD's `ssh` service (`services = nss, pam, ssh`).
- `/etc/sssd/pki/sssd_auth_ca_db.pem` has the required permissions and trusts the user's certificate (valid CA chain and not expired).
- CRL/OCSP verification (`/etc/sssd/conf.d/certificate_verification.conf`) succeeded and its URLs are reachable.

{: .note }
> If everything else is configured and this command returns no output or fails, adjust `certificate_verification` in `/etc/sssd/conf.d/certificate_verification.conf` (`ocsp_dgst=sha512`, `no_ocsp`, or `no_verification` where approved) and restart `sssd` until the command succeeds.

## AD Sudo Access

Grant sudo access to approved AD administrator groups or users through a `/etc/sudoers.d/` drop-in whose filename uses `camelCase` or underscores, not periods (`.`) or a trailing tilde (`~`). Group rules must begin with `%`, and user and group principals should be quoted using the exact identity format returned by `getent`; then validate the sudoers syntax, SELinux context, and effective access.

```bash
visudo -f /etc/sudoers.d/ad_admins
```

```sudoers
# AD group (preferred)
"%Linux Server Admins@addomain.test" ALL=(ALL) ALL

# AD user
"jdoe@addomain.test" ALL=(ALL) ALL
```

Set ownership, permissions, SELinux context, and validate:

```bash
chown root:root /etc/sudoers.d/ad_admins
chmod 0440 /etc/sudoers.d/ad_admins
restorecon -v /etc/sudoers.d/ad_admins
visudo -c
sudo -l -U 'jdoe@addomain.test'
```

{: .warning }
> Do not use `NOPASSWD` unless explicitly required by approved organizational policy.

## Troubleshooting

Use these checks to diagnose common AD integration failures involving domain trust, Kerberos, keytabs, SSSD, identity resolution, DNS, time synchronization, and smart-card certificate retrieval.

### Kerberos, Keytab, and Join Status

Use these commands to verify domain membership, machine-account trust, host and user Kerberos tickets, keytab contents, and machine-password renewal status. AD computer objects normally grant `SELF` permission to change their own password and perform validated writes to `dNSHostName` and `servicePrincipalName`, allowing SSSD through `adcli` to renew `/etc/krb5.keytab` automatically.

| Check | Command |
|---|---|
| Review configured realm and login policy | `realm list` |
| Verify machine-account trust with AD | `adcli testjoin` |
| List currently cached Kerberos tickets | `klist` |
| Inspect keytab principals, timestamps, and encryption types | `klist -kte` |
| Test host keytab against AD (`HOSTNAME$` or default `host/<fqdn>`) | `h=$(hostname -s); kinit -k "${h^^}\$"`; `kinit -k`; `klist`; `kdestroy` |
| Obtain and verify a Kerberos ticket for an AD user (uppercase realm) | `kinit <ad-user>@<REALM>`; `klist`; `kdestroy` |
| Compare AD KVNO against local keytab KVNO (`klist -kte`) | `kinit -k && kvno "host/$(hostname -f)" && kdestroy` |
| Verify `sssd` user keytab read and AD auth access (Option A) | `runuser -u sssd -- klist -kte`; `runuser -u sssd -- adcli testjoin` |
| Test or force machine-account password/keytab renewal (run as `root`) | `adcli update --verbose --show-details --computer-password-lifetime=0` |
| Leave the AD domain (local unjoin) | `realm leave --verbose` |

{: .note }
> - If SSSD runs as `root` (**Option B**), run `klist -kte` and `adcli testjoin` directly without `sudo -u sssd`. Run `adcli update` as `root` because `/etc/krb5.keytab` (`0640 root:sssd`) is read-only to the `sssd` user.
> - `adcli update --computer-password-lifetime=0` forces immediate machine-password rotation only while existing trust is still valid (use **Rejoin the Domain** if trust is broken). If SSSD runs as `sssd` (**Option A**), verify `/etc/krb5.keytab` permissions (`root:sssd`, `0640`) afterward in case `adcli` resets them to `0600 root:root`.
> - `realm leave` cleans up the local host configuration and leaves the AD computer object in place. To also delete the AD computer object during deprovisioning, run `realm leave --remove --user='<join-user>@<JOIN-REALM>' <REALM>` using an account with delete permissions on the target OU.

### SSSD, Identity Resolution, and Logs

Use these commands to confirm SSSD domain health, user and group resolution, access decisions, smart-card key retrieval, cache behavior, service logs, and time synchronization.

| Check | Command |
|---|---|
| Check SSSD domain status and active DC | `sssctl domain-status <ad-domain>` |
| Trace user lookup, PAM, and access checks | `sssctl user-checks '<ad-user>@<ad-domain>'` |
| Verify AD user and group resolution | `id '<ad-user>@<ad-domain>'`; `getent group '<ad-group>@<ad-domain>'` |
| Test SSH smart-card certificate lookup and CRL/OCSP validation (Path B) | `runuser -u nobody /usr/bin/sss_ssh_authorizedkeys <ad-user>@<ad-domain>` |
| Verify CRL/OCSP HTTP endpoint reachability | `curl -fsIL <crl-url> -o /dev/null`; `curl -sI <ocsp-url>` |
| Expire SSSD cache to force AD refresh (safe alternative to deleting cache) | `sss_cache -E` |
| Review SSSD service status and current-boot logs | `systemctl status sssd`; `journalctl -u sssd -b --no-pager -n 100`; `journalctl -u realmd -b --no-pager -n 100` |
| Verify NTP synchronization | `chronyc sources -v`; `chronyc tracking` |

{: .warning }
> Do not delete SSSD cache files (`/var/lib/sss/db/*`) as routine troubleshooting; clearing the cache removes cached offline credentials and identity mappings. Use `sss_cache -E` instead to force an AD refresh.

### Rejoin the Domain (Broken Trust / Expired Keytab)

Use this recovery procedure when the host’s AD trust or keytab can no longer be repaired through normal machine-account password renewal, such as when an SSSD misconfiguration prevents `sssd` or `adcli` from renewing the machine password. Without successful renewal, the host can lose trust with Active Directory after the default 30-day machine-account password rotation window.

1. Back up `/etc/sssd/sssd.conf` (since `realm leave` and `realm join` reset it), stop SSSD, leave the domain, and clear SSSD caches and Kerberos tickets:

   ```bash
   cp -a /etc/sssd/sssd.conf /root/sssd.conf.bak
   systemctl stop sssd
   realm leave --verbose
   rm -f /var/lib/sss/db/* /var/lib/sss/mc/*
   kdestroy -A
   ```

2. Re-join the domain (add `--computer-ou='<TARGET-OU-DN>'` if joining a specific OU; keep `<JOIN-REALM>` uppercase):

   ```bash
   realm join --verbose --user='<join-user>@<JOIN-REALM>' <ad-domain>
   ```

3. Re-apply your `/etc/sssd/sssd.conf` customizations (`[pam]`, `services`, `realm permit` / `simple_allow_*`, and `[certmap/...]` if used—referencing `/root/sssd.conf.bak`), then verify and restore ownership, permissions, and SELinux contexts on `/etc/krb5.keytab` and modified SSSD files:

   - **If SSSD runs as `sssd` (Option A):**

     ```bash
     chown root:root /etc/sssd/sssd.conf /etc/sssd/conf.d/*.conf
     chown root:sssd /etc/krb5.keytab /etc/sssd/pki/sssd_auth_ca_db.pem
     chmod 0600 /etc/sssd/sssd.conf /etc/sssd/conf.d/*.conf
     chmod 0640 /etc/krb5.keytab
     chmod 0644 /etc/sssd/pki/sssd_auth_ca_db.pem
     restorecon -v /etc/sssd/sssd.conf /etc/sssd/conf.d/*.conf /etc/krb5.keytab /etc/sssd/pki/sssd_auth_ca_db.pem
     ```

   - **If SSSD runs as `root` (Option B):**

     ```bash
     chown root:root /etc/sssd/sssd.conf /etc/sssd/conf.d/*.conf /etc/krb5.keytab /etc/sssd/pki/sssd_auth_ca_db.pem
     chmod 0600 /etc/sssd/sssd.conf /etc/sssd/conf.d/*.conf /etc/krb5.keytab
     chmod 0644 /etc/sssd/pki/sssd_auth_ca_db.pem
     restorecon -v /etc/sssd/sssd.conf /etc/sssd/conf.d/*.conf /etc/krb5.keytab /etc/sssd/pki/sssd_auth_ca_db.pem
     ```

4. Start SSSD and verify machine-account trust:

   ```bash
   systemctl start sssd
   adcli testjoin
   ```

{: .note }
> As noted in [SSSD Configuration (`/etc/sssd/sssd.conf`) and `realm permit`](https://aturpin0504.github.io/documentation/rhel/active-directory/#sssd-configuration-etcsssdsssdconf-and-realm-permit), omit `/etc/sssd/conf.d/*.conf` and `/etc/sssd/pki/sssd_auth_ca_db.pem` from the permission commands above if smart-card authentication is not used.

## Smart-Card SSH Authentication and Keytab Renewal

This section explains how remote smart-card SSH authentication works on hosts configured for **Path B: Managed Over SSH**, including the protocol design, the role of OpenSSH, SSSD, Active Directory (AD), the host Kerberos keytab, SSH agent forwarding, and third-party suite considerations.

{: .note }
> This section describes smart-card-backed SSH public-key authentication. It does not replace the separate `certmap`, PAM, and `authselect` configuration required for physical-console smart-card authentication.

### Architecture and Protocol Comparison

In an architecture that uses Active Directory's `userCertificate` attribute as the source of certificate-backed SSH authorized keys, publishing each user's **public certificate** to Active Directory is required for that design to work.

This is **not the only possible SSH authorization design**. An environment could instead use local `authorized_keys` files, LDAP `sshPublicKey` attributes, OpenSSH certificates, or another approved identity service. Key architectural facts for this design:

- Standard OpenSSH authenticates public keys using SSH public-key algorithms and does not natively perform RFC 6187 X.509 certificate authentication over the SSH protocol.
- OpenSSH supports its own OpenSSH certificate format, which is distinct from X.509 certificates used by most smart cards and enterprise PKIs.
- A smart-card-capable SSH client uses the token's private key to sign an SSH authentication challenge while the private key remains on the hardware token.
- The RHEL server receives an SSH public key and retrieves authorized public keys from SSSD via `AuthorizedKeysCommand /usr/bin/sss_ssh_authorizedkeys %u`.
- Certificate-chain and revocation validation behavior depends on the installed SSSD version and configured `certificate_verification` policy; validate those controls in the target environment rather than assuming they occur identically on every authentication attempt.

| Architecture parameter | SSSD authorized-key architecture | Direct X.509-over-SSH architecture |
|---|---|---|
| **Wire payload** | An SSH public key is offered to `sshd`. | The full X.509 certificate is sent to the SSH server. |
| **Native OpenSSH support** | Supported through standard SSH public-key authentication and `AuthorizedKeysCommand`. | Not generally supported by stock upstream OpenSSH through RFC 6187. |
| **Certificate identity handling** | SSSD retrieves a certificate from AD and derives an SSH key when configured for that workflow. | The SSH daemon would need to parse and validate the incoming X.509 certificate. |
| **AD certificate storage** | Required when `userCertificate` is the approved key source. | May not be required if the SSH server obtains identity and authorization directly from the incoming certificate. |
| **Trust and revocation processing** | Depends on SSSD certificate-verification configuration, trust anchors, CRL/OCSP reachability, and cache behavior. | Would be implemented by the X.509-capable SSH daemon. |
| **Client compatibility** | Compatible with SSH clients that support smart-card or PKCS#11-backed SSH public-key authentication. | Requires a client and SSH daemon that both support the selected X.509-over-SSH implementation. |

{: .note }
> The correct design depends on the organization's approved identity architecture. Do not introduce a patched or third-party SSH daemon without applicable security, configuration-management, and authorization review.

### Authentication Components

| Component | Role in the Authentication Flow |
|---|---|
| **Smart card** | Stores the user’s private key and public X.509 certificate. The private key remains on the physical card. |
| **Smart-card reader and middleware** | Allow the SSH client or SSH agent on the user’s workstation to request signatures from the smart card. |
| **SSH client / SecureCRT** | Initiates the SSH connection, offers available public keys, and sends smart-card signature requests to the local client agent. |
| **OpenSSH server (`sshd`)** | Requests authorized keys for the user, verifies the authentication signature, and establishes the SSH session. |
| **`sss_ssh_authorizedkeys`** | OpenSSH helper that requests the user’s authorized SSH keys from SSSD. |
| **SSSD SSH responder** | Retrieves user identity and certificate data from AD, validates the certificate according to SSSD policy, and derives an OpenSSH public key from a valid X.509 certificate. |
| **Active Directory** | Stores user identities, group membership, published public certificates, and the computer account used by the RHEL host. |
| **`/etc/krb5.keytab`** | Stores host Kerberos keys that allow the joined RHEL host to authenticate to AD as its computer account. |
| **`/etc/sssd/pki/sssd_auth_ca_db.pem`** | Stores the approved CA certificates used by SSSD to validate the smart-card certificate trust chain. |

### Certificate Source and Authorized-Key Derivation

The **Publish User Certificate to AD** procedure places the user’s public smart-card X.509 certificate on the user’s AD account. With the SSSD AD provider, `ldap_user_certificate` normally defaults to `userCertificate;binary`, so a standard AD deployment does not normally require a separate certificate-attribute setting in `/etc/sssd/sssd.conf`.

When OpenSSH needs to authenticate an AD user, it runs the configured `AuthorizedKeysCommand`:

```text
/usr/bin/sss_ssh_authorizedkeys <ad-user>@<ad-domain>
```

The helper queries SSSD’s SSH responder. SSSD retrieves the user’s AD identity and published certificate data, applies the configured certificate-validation policy, and derives an OpenSSH-format public key from a valid certificate. The resulting key may begin with `ssh-rsa`, `ecdsa-sha2-*`, or another OpenSSH key type supported by the certificate and SSH configuration.

{: .note }
> The certificate stored in AD is public information. It allows SSSD to derive an authorized OpenSSH public key, but it does not allow authentication by itself. Successful authentication still requires the matching private key on the user’s physical smart card.

### End-to-End SSH Authentication Flow

```text
+-------------------------+             +-------------------------+             +-------------------------+
| Administrator Client    |             | RHEL Server             |             | Active Directory        |
| SSH Client + Middleware |             | OpenSSH + SSSD          |             | LDAP / Kerberos         |
+-------------------------+             +-------------------------+             +-------------------------+
             |                                       |                                       |
             | [1] Read Smart Card or PIV Token      |                                       |
             |     Client accesses token key pair    |                                       |
             |                                       |                                       |
             | [2] SSH public-key authentication     |                                       |
             |     User: "<user-name>"               |                                       |
             |     Key: "<ssh-public-key>"           |                                       |
             |-------------------------------------->|                                       |
             |                                       |                                       |
             |                                       | [3] Query authorized keys            |
             |                                       |     AuthorizedKeysCommand:           |
             |                                       |     sss_ssh_authorizedkeys %u        |
             |                                       |-------------------------------------->|
             |                                       |                                       |
             |                                       |                                       | [4] Retrieve user object
             |                                       |                                       |     Read userCertificate
             |                                       |                                       |
             |                                       | [5] Return public certificate data   |
             |                                       |<--------------------------------------|
             |                                       |                                       |
             |                                       | [6] SSSD certificate processing      |
             |                                       |     - Apply configured trust policy  |
             |                                       |     - Apply configured revocation    |
             |                                       |       policy and cache behavior      |
             |                                       |     - Derive authorized SSH key      |
             |                                       |                                       |
             | [7] SSH challenge                     |                                       |
             |<--------------------------------------|                                       |
             |                                       |                                       |
             | [8] Token PIN authorization           |                                       |
             |     Token signs challenge with        |                                       |
             |     non-exportable private key        |                                       |
             |                                       |                                       |
             | [9] Return signature                  |                                       |
             |-------------------------------------->|                                       |
             |                                       |                                       |
             |                                       | [10] Validate signature              |
             |                                       |      against authorized public key   |
             |                                       |                                       |
             | [11] Authentication success           |                                       |
             |<--------------------------------------|                                       |
             |                                       |                                       |
```

1. **User starts the connection.**  
   The user connects to the RHEL host with SecureCRT or another SSH client configured to use the locally connected smart card or SSH agent.

2. **OpenSSH requests authorized keys.**  
   The RHEL host’s SSH daemon (`sshd`) invokes `sss_ssh_authorizedkeys` as the configured unprivileged account, normally `nobody`.

3. **SSSD retrieves AD information.**  
   The helper contacts the SSSD SSH responder. SSSD uses the RHEL host’s AD trust and host Kerberos keytab to retrieve the user’s identity data and published public certificate from AD.

4. **SSSD validates the certificate.**  
   SSSD evaluates the certificate against the configured CA trust bundle and certificate-verification policy. Depending on the configured policy, this can include certificate validity dates and CRL and/or OCSP revocation checking.

5. **SSSD derives an OpenSSH public key.**  
   If the certificate meets the configured validation requirements, SSSD derives an OpenSSH-format public key from the certificate and returns it to `sshd`.

6. **The SSH client offers a matching key.**  
   The SSH client offers its available public identities. If the offered public key matches the authorized key returned by SSSD, `sshd` requests an authentication signature.

7. **The smart card signs the request.**  
   The SSH client or local SSH agent sends the signature request to the locally connected smart card. The smart card uses its private key to create the signature without exporting the private key.

8. **OpenSSH verifies the signature.**  
   The RHEL host verifies the signature using the authorized public key returned by SSSD. If the signature is valid, OpenSSH completes the login subject to SSSD access rules, `realm permit` policy, PAM controls, and other applicable host controls.

{: .note }
> The RHEL host never receives the smart-card private key or PIN. The PIN is entered only into the client-side smart-card workflow, according to the card, middleware, SSH client, and organizational policy.

### Smart-Card PIN Behavior

The user may be prompted for the smart-card PIN when SecureCRT, the local SSH agent, or smart-card middleware first needs to use the private key. After the initial PIN entry, the local client-side agent or middleware can retain authorization to use the smart card for later signature requests during the active session.

This behavior explains why a user can commonly authenticate to the first RHEL host, perform an approved SSH hop, or run the configured smart-card-backed `sudo` workflow without being prompted for the PIN again.

A new prompt can occur when any of the following happens:

- The SSH client, SSH agent, or smart-card middleware restarts.
- The smart card is removed, reset, or reinserted.
- The workstation locks or the smart-card authorization cache expires.
- The smart card, middleware, or organizational policy requires additional PIN entry.
- The user initiates a new session without a previously authorized local agent.

### SSH Agent Forwarding for Approved Multi-Hop Access

SSH agent forwarding allows a user connected to **Server A** to use the smart card that remains physically connected to the user’s workstation when authenticating to **Server B**.

1. The user establishes an SSH session from the workstation to Server A with agent forwarding enabled.
2. The SSH client exposes a temporary forwarded agent socket on Server A through the `SSH_AUTH_SOCK` environment variable.
3. The user starts an SSH connection from Server A to Server B.
4. Server B performs its own SSSD authorized-key lookup and requests a signature for the user’s matching public key.
5. The SSH client running on Server A sends that signature request through the forwarded agent socket to the user’s local SSH agent and smart card.
6. The smart card produces the signature, and Server B verifies it before granting access.

{: .warning }
> Enable SSH agent forwarding only to approved, trusted hosts. A process that can access a forwarded agent socket may be able to request signatures from the user’s SSH agent while the forwarded session remains active. Follow organizational policy for jump hosts, agent forwarding, session management, and privileged administration.

### Smart-Card-Backed sudo Authentication

On RHEL 8 and RHEL 9, `pam_ssh_agent_auth` can use the forwarded SSH agent socket to authenticate an authorized user for `sudo`. The sudoers `env_keep` setting preserves `SSH_AUTH_SOCK`, and the PAM module uses `sss_ssh_authorizedkeys` to retrieve the user’s authorized public key through SSSD.

On supported RHEL 10.3+ configurations, the documented GSSAPI/S4U2Self and `pam_sss_gss` workflow replaces `pam_ssh_agent_auth`.

{: .note }
> The SSH authentication flow establishes the user’s identity. Sudo authorization remains separate and is controlled by the applicable `/etc/sudoers.d/` rules, PAM configuration, SSSD policy, and organizational privileged-access requirements.

### Automatic Host Keytab Renewal

SSSD maintains the AD computer-account password and `/etc/krb5.keytab` through its AD-provider background renewal process. SSSD invokes `adcli` to evaluate whether the machine-account password is old enough to require rotation.

With the default configuration:

- SSSD periodically checks whether renewal is required.
- The normal machine-account password/keytab renewal threshold is 30 days.
- When the threshold is reached, SSSD uses `adcli` to update the AD computer-account password and the local `/etc/krb5.keytab`.
- Routine `adcli` log entries can represent an eligibility or trust check and do not necessarily indicate that the keytab was changed.

The `ad_maximum_machine_account_password_age` setting controls the machine-account password age threshold:

```ini
[domain/<ad-domain>]
# Default behavior is normally 30 days when unset.
# ad_maximum_machine_account_password_age = 30
```

The `ad_maximum_machine_account_password_age` setting is a local SSSD control that determines when the RHEL host automatically rotates its AD machine-account password and updates `/etc/krb5.keytab`. When unset, SSSD normally uses the default 30-day renewal threshold.

Setting `ad_maximum_machine_account_password_age = 0` disables SSSD automatic host-keytab renewal. It does not immediately invalidate the existing keytab or cause AD to expire the computer account; however, the host will retain the same machine-account password until an administrator or another approved process changes it. Do not disable automatic renewal unless required and approved by organizational policy.

### Verify Keytab Maintenance and Smart-Card Key Retrieval

Run the following commands from the root shell.

```bash
# Display any locally configured machine-account renewal settings.
grep -RnsE '^[[:space:]]*(ad_maximum_machine_account_password_age|ad_machine_account_password_renewal_opts)[[:space:]]*=' \
  /etc/sssd/sssd.conf /etc/sssd/conf.d 2>/dev/null

# Verify current machine-account trust without forcing password rotation.
adcli testjoin

# Review keytab principals, key version numbers, and encryption types.
klist -kte /etc/krb5.keytab

# Show the keytab modification time.
stat -c '%y %n' /etc/krb5.keytab

# Verify that OpenSSH can retrieve the AD user's derived public key through SSSD.
runuser -u nobody -- /usr/bin/sss_ssh_authorizedkeys <ad-user>@<ad-domain>

# Review current-boot SSSD and adcli messages relevant to host keytab maintenance.
journalctl -u sssd -b --no-pager | grep -Ei 'adcli|machine account|password renewal|keytab'
journalctl -t adcli -b --no-pager
```

{: .note }
> A successful `adcli testjoin` confirms the current machine-account trust. A changed `/etc/krb5.keytab` modification time or KVNO indicates that the keytab was rewritten. Do not run `adcli update --computer-password-lifetime=0` as a routine validation step because it forces machine-account password rotation while trust is still valid.

### Security and Audit Considerations

- **Certificate publishing:** Publish only the user’s public certificate to Active Directory. Never store or transmit smart-card private keys outside the approved hardware token, ensure the certificate template and issuance process include the intended user identity and enhanced key usages, and define an approved process for renewal, replacement, revocation, and user offboarding.
- **Private-key and PIN protection:** The smart-card private key remains on the physical card and is not copied to AD, the RHEL host, the SSH agent socket, or SSSD. The smart-card PIN is processed by the client-side smart-card workflow and is not sent to the RHEL host.
- **Certificate verification and revocation:** Validate trusted root and intermediate CA certificates, expiration validation, revocation policy, CRL/OCSP network reachability, SSSD caching and offline behavior, certificate mapping/identity-match requirements, and the effect of unavailable revocation infrastructure. Revocation is not instantaneous; effective timing depends on the configured validation and caching policy.
- **Smart card and PIV client/console scope:** Remote SSH smart-card authentication requires approved client middleware, token drivers, and PKCS#11 support on the client workstation. Physical RHEL server consoles require separate `certmap`, display-manager, and PAM integration—do not assume remote SSH smart-card authentication automatically enables physical-console smart-card logon.
- **Separate authorization and sudo controls:** Possession of a valid smart card does not independently grant SSH access or sudo privileges. Separate authentication from authorization in design reviews, restrict privileged access through approved AD groups and least-privilege `/etc/sudoers.d/` rules (`visudo -cf`), require authentication unless an approved exception exists, and forward authentication and privilege-elevation events through approved audit and syslog pipelines.

### Native RHEL and Third-Party Identity-Suite Considerations

Some enterprise identity suites provide their own SSH daemon, privilege-elevation utility, directory policy model, session recording, or smart-card authentication workflow.

| Capability | Native RHEL, OpenSSH, SSSD, and sudo | Third-party identity or privilege suite |
|---|---|---|
| **SSH server** | Vendor-provided OpenSSH service. | May use an agent, wrapper, or custom SSH service. |
| **Key authorization** | Local authorized keys, SSSD, LDAP, AD attributes, or OpenSSH certificates, depending on configuration. | Often uses proprietary directory integration or policy services. |
| **Privilege elevation** | Standard `sudo`, local sudoers, LDAP sudoers, or another approved policy source. | May use a proprietary privilege-elevation utility and centrally stored policy. |
| **Smart-card integration** | Depends on OpenSSH, SSSD, PAM, Kerberos, PKCS#11 middleware, and local policy configuration. | May provide integrated smart-card, Kerberos, or certificate-mapping capabilities. |
| **Auditing** | Uses standard Linux audit, syslog, session logging, and approved enterprise log forwarding. | May add centralized command or session recording features. |
| **Lifecycle management** | Managed through RHEL updates, configuration management, and applicable security baselines. | Requires lifecycle management of third-party agents, policies, and any approved exceptions. |

{: .note }
> Use of a third-party suite is an architectural and acquisition decision. Compare supportability, security controls, operating cost, configuration-management burden, logging requirements, and compliance requirements before adoption.

### Smart-Card SSH Validation Checklist

Before production deployment, validate the following in a non-production environment:

- [ ] Smart card or PIV token signs SSH authentication challenges successfully.
- [ ] OpenSSH invokes `sss_ssh_authorizedkeys` as intended.
- [ ] SSSD resolves the user and appropriate directory groups.
- [ ] SSSD retrieves and processes the intended certificate or SSH key.
- [ ] Certificate trust, expiration, and revocation behavior match the approved policy.
- [ ] Directory group membership correctly controls SSH and sudo authorization.
- [ ] `sudo` authentication works through the approved PAM mechanism.
- [ ] S4U2Self behavior is supported by the installed RHEL and OpenSSH versions, if used.
- [ ] Network loss or certificate-renewal events do not cause unintended lockouts.
- [ ] Audit and centralized logging capture authentication and privilege-elevation events.
- [ ] Physical-console smart-card requirements are validated separately for physical RHEL servers.

---

## Post-Join PKI and Certificate Integrations

Once a RHEL host is joined to Active Directory with a valid `/etc/krb5.keytab` and healthy SSSD service, you can layer on these optional PKI and certificate workflows:

- **[Active Directory Trust Store Synchronization]({{ '/rhel/active-directory-trust-store-sync/' | relative_url }})** — Automatically queries the AD Configuration partition over Kerberos/GSSAPI LDAP, deduplicates approved enterprise CA certificates, writes `/etc/pki/ca-trust/source/anchors/active-directory-cas.pem`, and rebuilds the RHEL system trust store (`update-ca-trust extract`) on a weekly `systemd` timer. *(Note: this manages the system-wide CA trust store, which is distinct from the DoD `.p7b` bundle at `/etc/sssd/pki/sssd_auth_ca_db.pem` used by SSSD smart-card authentication.)*
- **[RHEL 10 AD CS 802.1X Certificate Enrollment]({{ '/rhel/adcs-8021x-certificate-enrollment/' | relative_url }})** — Configures Windows AD CS CEP/CES, `cepces`, and `certmonger` to automatically enroll and renew machine certificates using `/etc/krb5.keytab`, then binds the enrolled certificate to NetworkManager for 802.1X EAP-TLS authentication (using `/etc/pki/ca-trust/extracted/pem/tls-ca-bundle.pem` populated by the trust store).

---

## Cleanup of One-Time Setup Files

After domain membership, SSSD, smart-card authentication, and sudo access have been verified, remove one-time setup scripts and temporary files created during this runbook. Retain only files needed for recurring validation, approved recovery procedures, or local operational requirements.

{: .warning }
> Do not remove active configuration files, Kerberos keytabs, SSSD caches, the custom `authselect` profile, sudoers drop-ins, SSH configuration, or the SSSD CA trust bundle as part of routine cleanup.

### Files Created by This Runbook

| File | Purpose | Cleanup Recommendation |
|---|---|---|
| `/root/.ad-env` | Stores the target AD domain for use by the scripts. | Remove after setup if no retained script needs it; retained scripts prompt for the domain when it is absent. |
| `/root/install-ad-packages.sh` | Installs required packages and enables `oddjobd`. | Remove after successful package installation. |
| `/root/verify-fips-ad-support.sh` | Verifies FIPS mode and the `AD-SUPPORT` crypto-policy sub-policy. | Remove after validation, or retain as an approved periodic compliance check. |
| `/root/configure-hostname.sh` | Validates or sets the static FQDN. | Remove after hostname configuration is complete. |
| `/root/verify-ad-ports.sh` | Discovers AD domain controllers and tests required outbound connectivity. | **Optional retention:** Keep for recurring DNS, firewall, and domain-controller connectivity troubleshooting. |
| `/root/configure-chrony.sh` | Configures Chrony to use discovered domain controllers. | Remove after time synchronization is configured and verified. |
| `/root/ad-join.sh` | Discovers and joins the AD domain. | Remove after successful domain membership verification. |
| `/root/sssd.conf.bak` | Backup created during the broken-trust rejoin procedure. | Remove only after the host is stable and the active SSSD configuration has been verified. |
| `/tmp/dod-ca.p7b` | Temporary downloaded CA bundle. | The certificate-bundle procedure removes this file automatically; verify that no copy remains. |
| `/etc/chrony.conf.bak.<timestamp>` | Timestamped backup created before Chrony configuration changes. | Retain at least one known-good backup or archive it according to local configuration-management policy. |

### Review Files Before Cleanup

Run the following from the root shell to review the files that may be removed:

```bash
for file in \
    /root/.ad-env \
    /root/install-ad-packages.sh \
    /root/verify-fips-ad-support.sh \
    /root/configure-hostname.sh \
    /root/verify-ad-ports.sh \
    /root/configure-chrony.sh \
    /root/ad-join.sh \
    /root/sssd.conf.bak \
    /tmp/dod-ca.p7b
do
    [[ -e "$file" ]] && ls -lZ "$file"
done

find /etc -maxdepth 1 -type f -name 'chrony.conf.bak.*' -printf '%TY-%Tm-%Td %TT %p\n' | sort
```

### Retain the AD Port-Verification Script (Optional)

Retain `/root/verify-ad-ports.sh` when administrators need a repeatable method to verify AD SRV records and required outbound DNS, Kerberos, LDAP, NTP, LDAPS, and Global Catalog connectivity.

Restrict the retained script to root:

```bash
chown root:root /root/verify-ad-ports.sh
chmod 0700 /root/verify-ad-ports.sh
restorecon -v /root/verify-ad-ports.sh
```

The retained script can run without `/root/.ad-env`; it prompts for the AD domain if `AD_DOMAIN` is not already set.

### Remove One-Time Setup Files

The following command removes the one-time setup scripts and temporary certificate bundle while retaining `/root/verify-ad-ports.sh` and `/etc/chrony.conf.bak.<timestamp>` files:

```bash
rm -f -- \
    /root/install-ad-packages.sh \
    /root/verify-fips-ad-support.sh \
    /root/configure-hostname.sh \
    /root/configure-chrony.sh \
    /root/ad-join.sh \
    /tmp/dod-ca.p7b
```

Remove the saved AD domain environment file only if it is no longer needed by retained scripts:

```bash
rm -f -- /root/.ad-env
```

Remove the rejoin backup only after confirming that the active `/etc/sssd/sssd.conf` is correct, SSSD is healthy, and domain authentication is working:

```bash
rm -f -- /root/sssd.conf.bak
```

Review Chrony backups before removing any of them. Remove only a specifically identified obsolete backup:

```bash
rm -i -- /etc/chrony.conf.bak.<timestamp>
```

### Files to Retain

Keep the following files and directories in place because they are active configuration, authentication, or security-control components:

- `/etc/krb5.keytab`
- `/etc/sssd/sssd.conf`
- `/etc/sssd/conf.d/`
- `/etc/sssd/pki/sssd_auth_ca_db.pem`
- `/etc/authselect/custom/custom-sssd/`
- `/etc/sudoers.d/ad_admins`
- `/etc/sudoers.d/ssh_agent_sock` when using RHEL 8 or RHEL 9 remote smart-card `sudo`
- `/etc/ssh/sshd_config` and applicable `/etc/ssh/sshd_config.d/` drop-ins
- `/etc/chrony.conf`
- `/var/lib/sss/`

{: .warning }
> Do not delete `/var/lib/sss/db/*` or `/var/lib/sss/mc/*` as routine cleanup. Those files contain SSSD identity mappings and cached credentials. Use `sss_cache -E` when an AD identity refresh is required.

## References

| Topic | Reference |
|---|---|
| RHEL 10: Connecting directly to AD using SSSD | [Connecting RHEL systems directly to AD using SSSD](https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/10/html/integrating_rhel_systems_directly_with_windows_active_directory/connecting-rhel-systems-directly-to-ad-using-sssd) |
| RHEL 9: Connecting directly to AD using SSSD | [Connecting RHEL systems directly to AD using SSSD](https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/9/html/integrating_rhel_systems_directly_with_windows_active_directory/connecting-rhel-systems-directly-to-ad-using-sssd_integrating-rhel-systems-directly-with-active-directory) |
| RHEL 8: Connecting directly to AD using SSSD | [Connecting RHEL systems directly to AD using SSSD](https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/8/html/integrating_rhel_systems_directly_with_windows_active_directory/connecting-rhel-systems-directly-to-ad-using-sssd_integrating-rhel-systems-directly-with-active-directory) |
| RHEL 10.3+: Remote `sudo` without `pam_ssh_agent_auth` | [Red Hat KB 7148104](https://access.redhat.com/kb/7148104) |
| `realmd` & `adcli` | `man realm`; `man adcli` |
| SSSD configuration, AD provider, & `sssctl` | `man sssd.conf`; `man sssd-ad`; `man sssctl` |
| `authselect` & sudoers | `man authselect`; `man sudoers`; `man visudo` |
| SSSD automatic machine-account password and host-keytab renewal | [Managing direct connections to AD](https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/10/html/integrating_rhel_systems_directly_with_windows_active_directory/managing-direct-connections-to-ad) |
| Smart-card authentication and remote sudo through an SSH agent | [Managing Smart Card Authentication in RHEL](https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/9/html/managing_smart_card_authentication) |
| SSSD SSH authorized-key helper | `man sss_ssh_authorizedkeys`; `man sssd.conf`; `man sssd-ad` |

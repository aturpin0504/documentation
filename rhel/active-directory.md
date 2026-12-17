---
layout: default
title: Active Directory Integration
parent: RHEL
nav_order: 2
permalink: /rhel/active-directory/
---

# Join RHEL to Active Directory

Join RHEL 8–10 systems directly to Active Directory (AD) using `realmd`, SSSD, and POSIX ID mapping in a STIG-aligned environment.

> **Scope:** RHEL 8–10 systems using Bash, SSSD, `realmd`, and POSIX ID mapping.  
> **Workflow:** Run state-changing commands from the root shell after `sudo -i`; do not prepend routine commands with `sudo`.  
> **Content source:** Install packages only from approved internal repositories (Satellite). Do not assume direct internet access.

## Overview

Direct AD integration joins a RHEL host to an AD domain without Red Hat IdM or AD-stored POSIX attributes (`uidNumber`, `gidNumber`, `unixHomeDirectory`, `loginShell`). SSSD algorithmically maps AD SIDs to Linux UIDs and GIDs for consistent ownership across joined hosts.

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

| RHEL Release | Supported AD DS Domain-Controller OS |
|---|---|
| RHEL 8 | Windows Server 2022 (8.7+), 2019, 2016, 2012 R2 |
| RHEL 9 | Windows Server 2022 (9.1+), 2019, 2016, 2012 R2 |
| RHEL 10 | Windows Server 2022, 2019, 2016 |

Supported AD functional levels are Windows Server 2008 through 2016 (Windows Server 2019 and 2022 use the 2016 functional level).

{: .warning }
> Windows Server 2012 R2 is not supported on RHEL 10. Confirm DC OS versions, functional levels, and STIG requirements before joining.

## Prerequisites

### AD Join Account and OU Delegation

Identify the target Active Directory organizational unit (OU) or container where RHEL computer objects will reside (for example, the built-in `Computers` container or a dedicated Linux OU) and use a dedicated AD service account for domain joins.

Delegate least-privilege permissions for that service account over the target OU in **Active Directory Users and Computers** (`dsa.msc`):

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

Run the following PowerShell script with the `ActiveDirectory` module to verify delegated permissions without relying on hardcoded GUIDs. Specify `$JoinAccount` as `<AD-JOIN-ACCOUNT>@<DOMAIN-FQDN>` when the account is in a different domain than the target OU:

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

### FIPS and Crypto Policy

In STIG-aligned environments running in FIPS mode, RHEL 9 and RHEL 10 block Kerberos AES encryption types that use SHA-1 HMAC, which Active Directory relies on. Append the `AD-SUPPORT` sub-policy to the active `FIPS` policy before joining the domain.

| Task | Command |
|---|---|
| Verify FIPS mode is enabled (`1`) | `cat /proc/sys/crypto/fips_enabled` |
| Show active crypto policy and sub-policies | `update-crypto-policies --show` |
| Set `FIPS:AD-SUPPORT` (standard hosts) | `update-crypto-policies --set FIPS:AD-SUPPORT` |
| Set `FIPS:AD-SUPPORT:NO-ENFORCE-EMS` (mail relays) | `update-crypto-policies --set FIPS:AD-SUPPORT:NO-ENFORCE-EMS` |
| Apply changes across all services | `reboot` |

{: .warning }
> Preserve any existing required FIPS sub-policies (such as `NO-ENFORCE-EMS` on mail relays) when adding `:AD-SUPPORT`, and record approval with your security/STIG authority if required. A reboot is required after changing the crypto policy.

### DNS Configuration and Verification

Configure the RHEL host to use your internal Microsoft DNS servers and AD DNS search domain via NetworkManager (do not edit `/etc/resolv.conf` directly). Before joining, ensure Microsoft DNS has matching **forward (`A` / `AAAA`)** and **reverse (`PTR`)** records for the RHEL host's FQDN.

{: .note }
> Use **lowercase** for the RHEL hostname (`hostnamectl`), Microsoft DNS `A`/`AAAA` and `PTR` records, and AD DNS search domain so they resolve to the exact same FQDN.

| Task | Command |
|---|---|
| Set static FQDN | `hostnamectl set-hostname <hostname>.<ad-domain>` |
| Configure DNS servers and search domain | `nmcli connection modify "<connection-name>" ipv4.dns "<dns-1> <dns-2>" ipv4.dns-search "<ad-domain>"` |
| Reactivate connection profile | `nmcli connection up "<connection-name>"` |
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

{: .warning }
> Modifying an active NetworkManager profile with `nmcli connection up` can interrupt SSH sessions. Perform network changes from the VM or physical console.

### Required Packages, Ports, and Time Synchronization

Confirm outbound network and firewall paths from the RHEL host to your Active Directory domain controllers. No inbound ports need to be opened on the RHEL host for AD integration.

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

#### Automated Pre-Join Preparation and Verification Script

This script prompts for the AD domain name and performs the following:

1. Installs required AD/SSSD/DNS/time packages (and attempts to install `nmap-ncat` for `nc`, falling back to `/dev/tcp` if unavailable).
2. Verifies `_ldap._tcp`, `_kerberos._tcp`, and `_kerberos._udp` SRV records.
3. Tests required TCP and UDP ports against each discovered domain controller.
4. Backs up `/etc/chrony.conf`, removes existing `server` lines, adds `server <dc> iburst maxpoll 16` for each discovered DC (STIG-compliant), enforces `root:root` / `0644` / SELinux context, restarts `chronyd`, and displays `chronyc tracking` and `chronyc sources -v`.

To create and run the script from `/root` (after `sudo -i`):

1. Run `vi /root/ad-prechecks.sh` and press `i` to enter Insert mode.
2. Copy and paste the script contents below, then press `Esc` and enter `:wq` to save and quit.
3. Make the script executable and run it: `chmod +x /root/ad-prechecks.sh && /root/ad-prechecks.sh`.

```bash
#!/usr/bin/env bash
read -rp "Enter AD domain (e.g. addomain.test): " AD_DOMAIN
AD_DOMAIN="${AD_DOMAIN// /}"
AD_DOMAIN="${AD_DOMAIN,,}"

if [[ -z "$AD_DOMAIN" ]]; then
    echo "Error: No AD domain entered. Exiting."
    exit 1
fi

echo "=== Installing Required Packages ==="
dnf install -y bind-utils chrony samba-common-tools realmd oddjob oddjob-mkhomedir sssd sssd-tools adcli krb5-workstation || \
    echo "Warning: One or more required packages failed to install."

if ! command -v nc &>/dev/null; then
    echo "'nc' not found; attempting to install nmap-ncat..."
    dnf install -y nmap-ncat &>/dev/null || echo "Note: Could not install nmap-ncat; falling back to /dev/tcp for TCP checks and skipping UDP."
fi

HAS_NC=$(command -v nc || true)

echo ""
echo "=== Verifying AD SRV Records ==="
for srv in "_ldap._tcp.${AD_DOMAIN}" "_kerberos._tcp.${AD_DOMAIN}" "_kerberos._udp.${AD_DOMAIN}"; do
    result=$(dig +short SRV "$srv")
    if [[ -n "$result" ]]; then
        echo "[OK] $srv"
        echo "$result" | sed 's/^/  /'
    else
        echo "[FAIL] $srv (no records returned)"
    fi
done

mapfile -t DCS < <(dig +short SRV "_ldap._tcp.${AD_DOMAIN}" | awk '{gsub(/\.$/, "", $4); print $4}' | sort -u)
if [[ ${#DCS[@]} -eq 0 ]]; then
    echo "No domain controllers found via _ldap._tcp.${AD_DOMAIN}. Exiting."
    exit 1
fi

check_tcp() {
    local host=$1 port=$2 label=$3
    if [[ -n "$HAS_NC" ]]; then
        nc -zvw 3 "$host" "$port" &>/dev/null && status="OK" || status="FAIL"
    else
        timeout 3 bash -c ">/dev/tcp/${host}/${port}" 2>/dev/null && status="OK" || status="FAIL"
    fi
    printf "  %-30s TCP/%-5s %s\n" "$label" "$port" "$status"
}

check_udp() {
    local host=$1 port=$2 label=$3
    if [[ -n "$HAS_NC" ]]; then
        nc -zuvw 3 "$host" "$port" &>/dev/null && status="OPEN/NO-ICMP-REJECT" || status="FAIL"
        printf "  %-30s UDP/%-5s %s\n" "$label" "$port" "$status"
    fi
}

for dc in "${DCS[@]}"; do
    echo ""
    echo "=== Testing Domain Controller: ${dc} ==="
    check_tcp "$dc" 53   "DNS"
    check_udp "$dc" 53   "DNS"
    check_tcp "$dc" 389  "LDAP"
    check_udp "$dc" 389  "LDAP"
    check_tcp "$dc" 636  "LDAPS"
    check_tcp "$dc" 88   "Kerberos"
    check_udp "$dc" 88   "Kerberos"
    check_tcp "$dc" 464  "Kerberos kpasswd"
    check_udp "$dc" 464  "Kerberos kpasswd"
    check_tcp "$dc" 3268 "AD Global Catalog"
    check_tcp "$dc" 3269 "AD Global Catalog SSL"
    check_udp "$dc" 123  "NTP"
done

echo ""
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
> UDP has no connection handshake, so `nc -zuv` only confirms that no ICMP Port Unreachable error was returned. Confirm `chronyc sources -v` shows an active selected source (`^*`) before joining the domain.

## Discover and Join the Domain

Before joining, confirm that FIPS includes `AD-SUPPORT`, the static hostname is lowercase and matches the target AD domain, and you have the join service account (`<user>` or `<user>@<domain-fqdn>`) plus the target OU distinguished name if not using the default `Computers` container.

{: .warning }
> **Existing Computer objects:** If an AD Computer object with the same name already exists, confirm its status before joining. Never reuse or delete an object belonging to another active host—reusing it resets the machine password and breaks that host's trust. If the object is stale from a retired/rebuilt system (or sits in a different OU than `--computer-ou`), remove or move it in AD first; if pre-staged in the target OU, confirm the join account has write/reset permissions on it.

| Task | Command |
|---|---|
| Discover the AD domain | `realm discover --server-software=active-directory <REALM>` |
| Join the AD domain (default `Computers` container) | `realm join --user='<join-user>@<JOIN-REALM>' <REALM>` |
| Join the AD domain into a specific OU | `realm join --user='<join-user>@<JOIN-REALM>' --computer-ou='<TARGET-OU-DN>' <REALM>` |
| Verify domain membership | `realm list` |

#### Automated Domain Join Script

This script validates required input, confirms FIPS includes `AD-SUPPORT`, verifies the static hostname is lowercase and matches the target domain, runs `realm discover`, and executes `realm join` (prompting interactively for the join account password).

To create and run the script from `/root` (after `sudo -i`):

1. Run `vi /root/ad-join.sh` and press `i` to enter Insert mode.
2. Copy and paste the script contents below, then press `Esc` and enter `:wq` to save and quit.
3. Make the script executable and run it: `chmod +x /root/ad-join.sh && /root/ad-join.sh`.

```bash
#!/usr/bin/env bash
read -rp "Enter AD domain to join (e.g. addomain.test): " AD_DOMAIN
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

read -rp "Enter target OU DN (leave blank for default Computers container): " TARGET_OU

echo "=== Checking FIPS and Crypto Policy ==="
if [[ "$(cat /proc/sys/crypto/fips_enabled 2>/dev/null)" == "1" ]]; then
    CRYPTO_POLICY=$(update-crypto-policies --show)
    if [[ "$CRYPTO_POLICY" != *"AD-SUPPORT"* ]]; then
        echo "Error: FIPS is enabled ($CRYPTO_POLICY) without AD-SUPPORT."
        echo "Run 'update-crypto-policies --set FIPS:AD-SUPPORT' (or include NO-ENFORCE-EMS on mail relays) and reboot first."
        exit 1
    fi
    echo "[OK] Crypto policy: $CRYPTO_POLICY"
else
    echo "[INFO] FIPS mode is not enabled."
fi

echo "=== Checking Hostname ==="
CURRENT_HOST=$(hostnamectl --static)
if [[ -z "$CURRENT_HOST" || "$CURRENT_HOST" != "${CURRENT_HOST,,}" ]]; then
    echo "Error: Static hostname '$CURRENT_HOST' must be non-empty and all lowercase."
    echo "Run 'hostnamectl set-hostname <hostname>.${AD_DOMAIN}' and retry."
    exit 1
fi

if [[ "$CURRENT_HOST" != *."${AD_DOMAIN}" ]]; then
    echo "Error: Static hostname '$CURRENT_HOST' does not match target domain '${AD_DOMAIN}'."
    echo "Run 'hostnamectl set-hostname <hostname>.${AD_DOMAIN}' and retry."
    exit 1
fi
echo "[OK] Hostname: $CURRENT_HOST"

echo "=== Discovering Domain: ${REALM} ==="
realm discover --server-software=active-directory "$REALM" || {
    echo "Error: Failed to discover ${REALM}."
    exit 1
}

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

## Verify the Join and Machine-Account Keytab

AD computer objects normally grant `SELF` permission to change their own password and perform validated writes to `dNSHostName` and `servicePrincipalName`, allowing SSSD (via `adcli`) to renew `/etc/krb5.keytab` automatically. Confirm the join, keytab, and identity resolution after joining:

| Task | Command |
|---|---|
| Verify domain membership and SSSD state | `realm list`; `systemctl status sssd` |
| Verify machine-account trust and join status | `adcli testjoin` |
| Inspect keytab principals and encryption types | `klist -ket /etc/krb5.keytab` |
| Test Kerberos authentication using host keytab | `kinit -k <HOSTNAME>\$@<REALM>`; `kdestroy` |
| Verify AD user and group resolution | `id '<ad-user>@<ad-domain>'`; `getent group '<ad-group>@<ad-domain>'` |

Examples:

```bash
# Verify machine-account trust and keytab entries
adcli testjoin
klist -ket /etc/krb5.keytab

# Obtain and verify a host Kerberos ticket, then clear the temporary cache
kinit -k RHEL01\$@ADDOMAIN.TEST
klist
kdestroy
```

## STIG `authselect` and SSSD Configuration

After joining the domain, `realmd` selects the default `sssd` profile. In a STIG environment, switch to a custom `authselect` profile (`custom/custom-sssd`) so PAM template edits persist, enable required security features, and configure SSSD's `[pam]` section.

### Custom `authselect` Profile and Features

| Feature | Purpose |
|---|---|
| `with-mkhomedir` | Creates local home directories automatically on first AD login. |
| `without-nullok` | Removes `nullok` from `pam_unix.so` to block blank-password logins. |
| `with-faillock` | Enables `pam_faillock.so` failed-login account lockout. |
| `with-smartcard` | Enables smart-card/CAC/PIV authentication (add `with-smartcard-required` / `with-smartcard-lock-on-removal` where enforced). |

Create and select `custom/custom-sssd`:

```bash
# Inspect current profile and features
authselect current

# Create custom profile based on sssd (do not use --symlink-pam if editing PAM templates)
authselect create-profile custom-sssd --base-on sssd

# Select custom profile with STIG features
authselect select custom/custom-sssd with-mkhomedir without-nullok with-faillock with-smartcard --force

# Verify authselect integrity
authselect check
```

### SSSD `[pam]` Settings

`authselect` does not modify `/etc/sssd/sssd.conf`. Add the STIG-required `[pam]` settings to `/etc/sssd/sssd.conf` (or a `/etc/sssd/conf.d/` drop-in) and restart `sssd`:

```ini
[pam]
pam_cert_auth = True
offline_credentials_expiration = 1
```

```bash
systemctl restart sssd
```

{: .note }
> `offline_credentials_expiration = 1` limits cached offline credential validity to 1 day. Make any direct STIG edits to `system-auth` or `password-auth` inside `/etc/authselect/custom/custom-sssd/` and run `authselect apply-changes -b` rather than editing `/etc/pam.d/` directly.

## Restrict AD Logons

By default, `realmd` sets `access_provider = ad`, which permits all domain users to log on. Use `realm permit` to switch `access_provider` to `simple` and restrict interactive logon to approved AD groups or users.

| Task | Command |
|---|---|
| Deny all AD logons | `realm deny --all` |
| Permit one or more AD groups (replaces current list) | `realm permit -g '<ad-group-1>' '<ad-group-2>'` |
| Permit one or more AD users (replaces current list) | `realm permit '<ad-user-1>@<ad-domain>'` |
| Verify active login policy | `realm list` |

For users or groups in a **trusted/separate AD domain**, verify resolution with `getent` and add them manually (comma-separated) under the `[domain/<ad-domain>]` section of `/etc/sssd/sssd.conf`:

```ini
[domain/<ad-domain>]
access_provider = simple
simple_allow_groups = Linux Server Admins@addomain.test, Cross Domain Admins@otherdomain.test
```

```bash
# Ensure STIG/SSSD-required permissions and SELinux context, then apply changes
chown root:root /etc/sssd/sssd.conf
chmod 0600 /etc/sssd/sssd.conf
restorecon -v /etc/sssd/sssd.conf
systemctl restart sssd
```

{: .note }
> `realm permit` overwrites previous `simple_allow_users` / `simple_allow_groups` entries rather than appending to them. Always include all intended groups or users, or edit `/etc/sssd/sssd.conf` directly.

## AD Sudo Access

Grant sudo privileges to approved AD administrator groups or users through a `/etc/sudoers.d/` drop-in. Use `camelCase` or underscores in the filename (never use periods `.` or a trailing tilde `~`). Group rules must begin with `%`, and both user and group principals should be quoted using the exact `getent` identity format:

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

## Smart-Card Authentication (Local vs. SSH)

Choose the configuration path that matches how administrators access the RHEL system:

| Access Model | Required Configuration |
|---|---|
| **All smart-card hosts (Local & SSH)** | Install the DoD CA bundle in `/etc/sssd/pki/sssd_auth_ca_db.pem` and configure CRL/OCSP verification in `/etc/sssd/conf.d/certificate_verification.conf`. |
| **Local console only** | Add the SSSD `certmap` rule in `/etc/sssd/sssd.conf`. |
| **Managed over SSH** | Publish user certificate to AD, enable SSSD `ssh` service + OpenSSH `AuthorizedKeysCommand`, and configure remote `sudo` over SSH. |

### Shared: DoD CA Bundle and CRL Verification

#### 1. DoD CA Certificate Bundle (`sssd_auth_ca_db.pem`)

SSSD validates smart-card certificates against `/etc/sssd/pki/sssd_auth_ca_db.pem`. If you host the PEM-encoded DoD CA `.p7b` bundle in an unprotected Satellite custom repository, download it, extract the PEM certificates, and set `sssd:sssd` ownership with `0600` permissions:

```bash
# Prepare /etc/sssd/pki
mkdir -p /etc/sssd/pki
chown sssd:sssd /etc/sssd/pki
chmod 0755 /etc/sssd/pki

# Download the PEM-encoded PKCS#7 (.p7b) bundle from the unprotected Satellite custom repo
curl -fsSL \
  "https://<satellite-fqdn>/pulp/content/<org>/Library/custom/DoD_Custom_Files/CA-Bundles/<filename>.p7b" \
  -o /tmp/dod-ca.p7b

# Extract PEM certificates from the .p7b bundle
openssl pkcs7 -in /tmp/dod-ca.p7b -print_certs -out /etc/sssd/pki/sssd_auth_ca_db.pem
rm -f /tmp/dod-ca.p7b

# Set ownership, permissions, and SELinux context
chown sssd:sssd /etc/sssd/pki/sssd_auth_ca_db.pem
chmod 0600 /etc/sssd/pki/sssd_auth_ca_db.pem
restorecon -RFv /etc/sssd/pki
```

{: .note }
> This assumes the custom repository is set to **Unprotected** in Satellite. If the repository is protected, pass `--cert /etc/pki/entitlement/<id>.pem --key /etc/pki/entitlement/<id>-key.pem` to `curl`.

#### 2. CRL Verification (`/etc/sssd/conf.d/certificate_verification.conf`)

Both local and SSH smart-card authentication require CRL/OCSP verification settings. Use `ocsp_dgst=sha512` when CRL/OCSP checks are reachable, or `no_verification` only on disconnected/approved hosts:

```ini
[sssd]
certificate_verification = ocsp_dgst=sha512
# certificate_verification = no_verification
```

```bash
chown root:root /etc/sssd/conf.d/certificate_verification.conf
chmod 0600 /etc/sssd/conf.d/certificate_verification.conf
restorecon -v /etc/sssd/conf.d/certificate_verification.conf
systemctl restart sssd
```

### Path A: Local Console Only

For local/console smart-card authentication without SSH, add a `certmap` rule to `/etc/sssd/sssd.conf`, verify `root:root` / `0600` / `restorecon`, and restart `sssd`:

```ini
[certmap/<ad-domain>/san_upn_mapping]
matchrule = <SAN:ntPrincipalName>.*
maprule = (userPrincipalName={subject_nt_principal})
domains = <ad-domain>
priority = 10
```

This rule matches smart-card certificates whose Subject Alternative Name (SAN) contains an NT Principal Name (`<SAN:ntPrincipalName>.*`), maps that principal to the user's `userPrincipalName` attribute in AD, and scopes the rule to `<ad-domain>` at priority `10`.

### Path B: Managed Over SSH

#### 1. Publish User Certificate to AD

1. Insert the smart card containing the authentication certificate.
2. Open **ActivClient** and double-click the authentication certificate to view its properties.
3. Select the **Details** tab and click **Copy to File**.
4. Export as **DER encoded binary X.509 (`.CER`)**.
5. Copy the `.cer` file to a network share accessible from a domain controller.
6. Log into the domain controller and open **Active Directory Users and Computers** (`dsa.msc`).
7. Locate the user account, open the **Published Certificates** tab, and click **Add from File**.
8. Select the exported `.cer` file, click **Apply**, and click **OK**.
9. Wait approximately 15 minutes for AD replication.

#### 2. SSSD `ssh` Service and OpenSSH `AuthorizedKeysCommand`

1. In `/etc/sssd/sssd.conf`, add `ssh` to `services` under `[sssd]`:

   ```ini
   [sssd]
   services = nss, pam, ssh
   ```

   ```bash
   chown root:root /etc/sssd/sssd.conf
   chmod 0600 /etc/sssd/sssd.conf
   restorecon -v /etc/sssd/sssd.conf
   ```

2. Configure OpenSSH to look up published certificates from SSSD (in `/etc/ssh/sshd_config` or a `/etc/ssh/sshd_config.d/` drop-in):

   ```ini
   AuthorizedKeysCommand /usr/bin/sss_ssh_authorizedkeys %u
   AuthorizedKeysCommandUser nobody
   ```

   ```bash
   sshd -t
   systemctl restart sssd sshd
   ```

#### 3. Remote `sudo` Authentication Over SSH

| RHEL Release | Mechanism | Notes |
|---|---|---|
| **RHEL 8 and RHEL 9** | `pam_ssh_agent_auth` | Uses forwarded SSH agent socket (`SSH_AUTH_SOCK`). |
| **RHEL 10.3+** | OpenSSH `GSSAPIAllowS4U2Self` + `pam_sss_gss` | `pam_ssh_agent_auth` was removed in RHEL 10; requires `openssh-server-9.9p1-26.el10` / `.el10_3`+ (RHEL 10.2 is not supported). |

**RHEL 8 and RHEL 9 (`pam_ssh_agent_auth`):**

1. Install `pam_ssh_agent_auth` if not already installed: `dnf install -y pam_ssh_agent_auth`.
2. Create a sudoers drop-in to preserve `SSH_AUTH_SOCK` (`visudo -f /etc/sudoers.d/ssh_agent_sock`):

   ```sudoers
   Defaults env_keep += "SSH_AUTH_SOCK"
   ```

   ```bash
   chown root:root /etc/sudoers.d/ssh_agent_sock
   chmod 0440 /etc/sudoers.d/ssh_agent_sock
   restorecon -v /etc/sudoers.d/ssh_agent_sock
   visudo -c
   ```

3. Add `pam_ssh_agent_auth.so` as the **first** line of `/etc/pam.d/sudo`:

   ```text
   auth sufficient pam_ssh_agent_auth.so authorized_keys_command=/usr/bin/sss_ssh_authorizedkeys
   ```

**RHEL 10.3+ (`GSSAPIAllowS4U2Self` / `pam_sss_gss`):**

Per [Red Hat KB 7148104](https://access.redhat.com/kb/7148104), OpenSSH in RHEL 10.3+ supports S4U2Self protocol transition so `pam_sss_gss` can authenticate `sudo` without `pam_ssh_agent_auth`:

1. Verify `openssh-server` is `9.9p1-26.el10` or `.el10_3`+ (`dnf list --installed openssh-server`).
2. Add `pam_gssapi_services` under `[pam]` in `/etc/sssd/sssd.conf`:

   ```ini
   [pam]
   pam_gssapi_services = sudo, sudo-i
   ```

3. Enable `with-gssapi` in `authselect`:

   ```bash
   authselect enable-feature with-gssapi
   ```

4. Create `/etc/ssh/sshd_config.d/99-s4u2self.conf` (`GSSAPIAllowS4U2Self yes` can be set globally above any `Match` blocks, or scoped to `Match Group` / `Match User` for least privilege):

   ```ini
   GSSAPIDelegateCredentials no
   Match User <ad-user>
       GSSAPIAllowS4U2Self yes
   ```

   ```bash
   chown root:root /etc/ssh/sshd_config.d/99-s4u2self.conf
   chmod 0600 /etc/ssh/sshd_config.d/99-s4u2self.conf
   restorecon -v /etc/ssh/sshd_config.d/99-s4u2self.conf
   sshd -t
   systemctl restart sssd sshd
   ```

5. Verify from a fresh SSH session using your smart card: run `klist` (confirm a `host/<fqdn>@<REALM>` ticket is cached) and test `sudo -i`.

## Troubleshooting

| Check | Command |
|---|---|
| Review configured realm and login policy | `realm list` |
| Verify machine-account trust with AD | `adcli testjoin` |
| Check SSSD domain status and active DC | `sssctl domain-status <ad-domain>` |
| Trace user lookup, PAM, and access checks | `sssctl user-checks '<ad-user>@<ad-domain>'` |
| Review current-boot SSSD / `realmd` logs | `journalctl -u sssd -b --no-pager -n 100`; `journalctl -u realmd -b --no-pager -n 100` |
| Verify NTP synchronization | `chronyc sources -v`; `chronyc tracking` |
| Leave the AD domain (deprovisioning) | `realm leave --user='<join-user>@<JOIN-REALM>' <REALM>` |

{: .warning }
> Do not delete SSSD cache files (`/var/lib/sss/db/*`) as routine troubleshooting; clearing the cache removes cached offline credentials and identity mappings.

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

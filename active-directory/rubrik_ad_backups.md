---
layout: default
title: Rubrik Domain Controller Backups
parent: Active Directory
nav_order: 3
---

# Rubrik Domain Controller Backup Configuration

This procedure configures a group Managed Service Account (gMSA) for Rubrik backups of Active Directory Domain Controllers.

Replace all placeholder values, such as `<gMSAName>`, `<DomainFQDN>`, and `<DCComputerAccount>`, with values approved for the target environment.

> **Scope:** Active Directory Domain Controllers in the same Active Directory domain as the gMSA, using PowerShell (`ActiveDirectory` module) and Group Policy Management.  
> **Permissions:** Requires administrative access to Active Directory, Group Policy, and the target Domain Controllers.

{: .warning }
> Follow approved backup, account-management, change-management, access-control, and recovery-testing procedures. Confirm required privileges with the applicable Rubrik documentation and local security guidance before granting permissions to the backup service account.

## Prerequisites

- Administrative access to Active Directory and the target Domain Controllers.
- The **ActiveDirectory** PowerShell module available on the administrative system and target Domain Controllers.
- A defined list of Domain Controllers to protect.
- A maintenance window, if required by local procedures.
- Rubrik infrastructure deployed and reachable from the target Domain Controllers.
- The Windows Server Backup feature installed on each protected Domain Controller.

{: .note }
> This procedure assumes all protected Domain Controllers are in the same Active Directory domain as the gMSA. For multiple domains, create and configure a separate gMSA and authorized-host group in each domain unless the approved design specifies otherwise.

## Naming Placeholders

| Placeholder | Description |
|---|---|
| `<HostGroupName>` | Security group containing computer accounts authorized to retrieve the gMSA password. |
| `<gMSAName>` | Name of the Rubrik backup gMSA. Do not include the trailing `$` when creating the account. |
| `<DomainFQDN>` | Fully qualified domain name, such as `ad.example.mil`. |
| `<DomainNetBIOSName>` | NetBIOS domain name, such as `EXAMPLE`. |
| `<DCComputerAccount>` | Domain Controller computer account name, including the trailing `$`. |

## Create the Authorized Host Group

Create a security group for the Domain Controller computer accounts that will use the gMSA.

Run the following commands from an administrative PowerShell session with the Active Directory module available.

```powershell
$HostGroupName = '<HostGroupName>'

New-ADGroup `
    -Name $HostGroupName `
    -GroupScope Global `
    -GroupCategory Security
```

Add each protected Domain Controller computer account to the group.

```powershell
Add-ADGroupMember `
    -Identity '<HostGroupName>' `
    -Members '<DCComputerAccount01>', '<DCComputerAccount02>', '<DCComputerAccount03>'
```

Example computer-account format:

```text
DC01$
DC02$
DC03$
```

Verify group membership:

```powershell
Get-ADGroupMember -Identity '<HostGroupName>'
```

## Create the Rubrik gMSA

Create the gMSA and authorize the Domain Controller host group to retrieve its managed password.

```powershell
$gMSAName = '<gMSAName>'
$DomainFQDN = '<DomainFQDN>'
$HostGroupName = '<HostGroupName>'

New-ADServiceAccount `
    -Name $gMSAName `
    -DNSHostName "$gMSAName.$DomainFQDN" `
    -PrincipalsAllowedToRetrieveManagedPassword $HostGroupName `
    -KerberosEncryptionType AES128,AES256
```

Verify that the account was created:

```powershell
Get-ADServiceAccount `
    -Identity '<gMSAName>' `
    -Properties PrincipalsAllowedToRetrieveManagedPassword
```

{: .note }
> A gMSA uses a trailing `$` when referenced as a security principal. For example, if the account name is `gMSARubrikBackup`, use `gMSARubrikBackup$` when adding it to groups or configuring a Windows service.

## Grant Required Domain Controller Rights

Add the gMSA to the required built-in groups in the target domain.

```powershell
$gMSASamAccountName = '<gMSAName>$'

Add-ADGroupMember `
    -Identity 'Backup Operators' `
    -Members $gMSASamAccountName

Add-ADGroupMember `
    -Identity 'Server Operators' `
    -Members $gMSASamAccountName
```

Verify membership:

```powershell
Get-ADGroupMember -Identity 'Backup Operators'
Get-ADGroupMember -Identity 'Server Operators'
```

{: .warning }
> Membership in privileged built-in groups can provide broad rights on Domain Controllers. Grant only the permissions required by the approved Rubrik backup design. Document the authorization and periodically review the account's group memberships.

## Install Windows Server Backup

Install the Windows Server Backup feature on each protected Domain Controller.

```powershell
Install-WindowsFeature `
    -Name Windows-Server-Backup `
    -IncludeManagementTools
```

Verify installation:

```powershell
Get-WindowsFeature -Name Windows-Server-Backup
```

## Install and Test the gMSA on Each Domain Controller

Run the following commands locally on **each Domain Controller** that will use the Rubrik backup service.

```powershell
Install-ADServiceAccount -Identity '<gMSAName>'

Test-ADServiceAccount -Identity '<gMSAName>'
```

A successful test returns:

```text
True
```

If the test fails immediately after adding the Domain Controller to the authorized host group, allow Active Directory replication to complete and retry. If required by approved troubleshooting procedures, refresh the Local System Kerberos ticket cache before retrying:

```powershell
klist -li 0x3e7 purge
```

{: .warning }
> Purging the Local System Kerberos ticket cache can affect Kerberos-dependent services. Use it only when authorized and appropriate for the maintenance activity.

To remove the gMSA from a server during rollback or decommissioning:

```powershell
Uninstall-ADServiceAccount -Identity '<gMSAName>'
```

## Grant the gMSA Log On as a Service Rights

Use a GPO scoped to the Domain Controllers Organizational Unit (OU) to grant the gMSA the **Log on as a service** user right.

{: .note }
> Prefer a dedicated, documented GPO over directly modifying the Default Domain Controllers Policy, unless local policy requires use of the default policy.

1. Open **Group Policy Management**.
2. Create or edit the approved GPO linked to the **Domain Controllers** OU.
3. Navigate to:

   ```text
   Computer Configuration
   > Policies
   > Windows Settings
   > Security Settings
   > Local Policies
   > User Rights Assignment
   ```

4. Open **Log on as a service**.
5. Select **Add User or Group**.
6. Select **Object Types** and confirm that **Service Accounts** is selected.
7. Add the gMSA using the following format:

   ```text
   <DomainNetBIOSName>\<gMSAName>$
   ```

8. Apply the policy and close the Group Policy Management Editor.

On each target Domain Controller, refresh Group Policy:

```powershell
gpupdate /target:computer /force
```

Optionally verify the applied policy:

```powershell
gpresult /r /scope computer
```

## Configure the Rubrik Backup Service

On each protected Domain Controller:

1. Open the **Services** management console.
2. Locate the Rubrik backup service identified by the approved Rubrik deployment procedure.
3. Open the service properties and select the **Log On** tab.
4. Configure the service to run as the gMSA:

   ```text
   <DomainNetBIOSName>\<gMSAName>$
   ```

5. Leave the password fields blank. A gMSA manages its password automatically.
6. Apply the change.
7. Restart the service.
8. Confirm that the service starts successfully under the gMSA.

{: .note }
> Use the account format required by the Rubrik product version and approved deployment guidance. The standard Windows service format for a gMSA is `DOMAIN\gMSAName$`.

## Configure Rubrik Credentials and Data Sources

In the Rubrik interface:

1. Navigate to the Rubrik access-credential configuration area.
2. Create or update the Active Directory backup credential using the approved gMSA.
3. Configure SMB security settings if required by the Rubrik version and backup design.
4. Add the target Domain Controllers as protected data sources.
5. If Rubrik creates an Active Directory computer object, validate its name, Service Principal Names (SPNs), permissions, and intended use before making changes.

{: .warning }
> Do not rename or modify a Rubrik-created Active Directory computer object without confirming the impact through approved Rubrik documentation or support. Renaming can affect authentication, SPNs, or service connectivity.

## Validate Backup Operations

Complete the following validation steps after configuration:

1. Confirm `Test-ADServiceAccount` returns `True` on each protected Domain Controller.
2. Confirm the Rubrik backup service is running under the gMSA.
3. Confirm Rubrik can discover and protect each configured Domain Controller.
4. Run an initial backup according to the approved schedule.
5. Review Rubrik job status and event logs for errors.
6. Perform a documented recovery test in an approved test or isolated environment.
7. Record the gMSA name, authorized-host group, GPO, backup policy, and recovery-test results in the system documentation.

## Rollback

If the configuration must be removed:

1. Remove the gMSA from the Rubrik backup service configuration.
2. Remove the gMSA from **Log on as a service** rights assignments.
3. Remove the gMSA from privileged groups after confirming no backup service uses it.
4. Uninstall the gMSA from each Domain Controller:

   ```powershell
   Uninstall-ADServiceAccount -Identity '<gMSAName>'
   ```

5. Remove Domain Controller computer accounts from the authorized host group.
6. Delete the gMSA and host group only after confirming they are no longer in use.

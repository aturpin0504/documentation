---
layout: default
title: Checking CRL Expiration
parent: Active Directory
nav_order: 2
---

# Checking Certificate Revocation List (CRL) Expiration

Check Active Directory-published Certificate Revocation Lists (CRLs), including root and intermediate CA CRLs where they are published in Active Directory.

> **Scope:** Run from a Windows system with access to Active Directory and the `X509Enrollment` COM interface.  
> **Permissions:** The executing account requires read access to the Configuration partition and Public Key Services containers.

## Overview

This PowerShell script:

1. Connects to the Active Directory RootDSE.
2. Locates Certificate Revocation List distribution-point objects under the CDP container.
3. Reads each `certificateRevocationList` attribute.
4. Decodes each binary CRL.
5. Reports the issuing CA folder, Active Directory container name, CRL effective date, and next-update expiration date.
6. Sorts results by CA folder and expiration date.

The most important value is **Next Update (Exp)**. A CRL should be republished and available to clients before that date and time.

{: .warning }
> A CRL with a past **Next Update (Exp)** date can prevent certificate validation or cause certificate-chain validation failures, depending on client configuration, cached CRLs, and revocation-check policy.

## PowerShell Script

```powershell
# Connect to Active Directory RootDSE and target the CDP container
$rootDse = [ADSI]"LDAP://RootDSE"

$searcher = [ADSISearcher]"(objectClass=cRLDistributionPoint)"
$searcher.SearchRoot = [ADSI]"LDAP://CN=CDP,CN=Public Key Services,CN=Services,$($rootDse.configurationNamingContext)"

# Query all CRL distribution point objects
$results = $searcher.FindAll()

if (-not $results.Count) {
    Write-Warning "No CRL containers found in Active Directory."
    return
}

# Decode each binary CRL and collect effective/expiration dates
$report = foreach ($result in $results) {
    $entry      = $result.GetDirectoryEntry()
    $serverName = ([ADSI]$entry.Parent).cn

    foreach ($rawCrl in $entry.certificateRevocationList) {
        try {
            $crl = New-Object -ComObject X509Enrollment.CX509CertificateRevocationList
            $crl.InitializeDecode([Convert]::ToBase64String($rawCrl), 1)

            [PSCustomObject]@{
                'Server Folder'     = $serverName
                'AD Container Name' = $entry.cn
                'Effective Date'    = $crl.ThisUpdate
                'Next Update (Exp)' = $crl.NextUpdate
            }
        }
        catch {
            [PSCustomObject]@{
                'Server Folder'     = $serverName
                'AD Container Name' = $entry.cn
                'Effective Date'    = 'Unable to decode binary'
                'Next Update (Exp)' = 'Unable to decode binary'
            }
        }
    }
}

# Sort and display the CRL expiration report
$report |
    Sort-Object 'Server Folder', 'Next Update (Exp)' |
    Format-Table -AutoSize
```

## Output Fields

| Field | Meaning |
|---|---|
| `Server Folder` | Parent CDP folder, typically associated with the publishing CA server or CA configuration. |
| `AD Container Name` | Active Directory CRL Distribution Point object name. |
| `Effective Date` | CRL `ThisUpdate` value; the date and time the CRL became effective. |
| `Next Update (Exp)` | CRL `NextUpdate` value; the date and time by which clients expect a newer CRL. |

Example output:

```text
Server Folder             AD Container Name                  Effective Date            Next Update (Exp)
-------------             -----------------                  --------------            -----------------
CA01                      Contoso Root CA                    12/1/2026 12:00:00 AM     1/1/2027 12:00:00 AM
CA02                      Contoso Issuing CA                 12/6/2026 12:00:00 AM     12/13/2026 12:00:00 AM
```

## Review Procedure

1. Run the script from an authorized administrative workstation or server.
2. Confirm that expected root and intermediate/issuing CA CRLs appear in the output.
3. Review **Next Update (Exp)** for expired or soon-to-expire CRLs.
4. Investigate any `Unable to decode binary` result.
5. If a CRL is expired or missing, validate CA publication, Active Directory replication, CRL Distribution Point configuration, and the CA certificate-services state.
6. Record findings and corrective actions according to local PKI maintenance procedures.

## Troubleshooting

| Finding | Possible Issue | Initial Checks |
|---|---|---|
| `No CRL containers found in Active Directory.` | CDP container is unavailable, empty, inaccessible, or the query ran in the wrong domain/forest context. | Verify domain connectivity, permissions, and the Configuration naming context. |
| Expected CA CRL is absent | CRL was not published to Active Directory, replication is incomplete, or the CA uses another distribution point. | Review CA CRL publication configuration and Active Directory replication. |
| `Unable to decode binary` | The attribute value is missing, malformed, unsupported, or unavailable to the COM decoder. | Review the CDP object and test the CRL from the CA or published distribution point. |
| `Next Update (Exp)` is in the past | CRL publication failed or the CA did not publish a new CRL before expiration. | Check CA services, CRL publication schedules, CDP locations, and replication. |
| Expiration is unexpectedly near | Publication interval may be short, or the next CRL publication has not occurred. | Confirm expected CRL validity and overlap periods under the approved PKI policy. |

## Important Tips

- Run the script before the earliest expected CRL expiration date, not only after a failure occurs.
- Review both root and issuing/intermediate CA CRLs applicable to the environment.
- A CRL in Active Directory does not by itself confirm that HTTP, LDAP, file-share, or other client-facing CRL Distribution Point locations are also current.
- Treat CRL expiration, CA publication settings, and revocation availability as PKI operational concerns requiring approved maintenance and change-control procedures.
- Preserve script output with the associated maintenance record when required.

## References

| Topic | Command |
|---|---|
| Active Directory module overview | `Get-Help about_ActiveDirectory` |
| Active Directory Service Interfaces (ADSI) | `Get-Help about_ADSI` |
| Comparison operators | `Get-Help about_Comparison_Operators` |
| Sorting objects | `Get-Help Sort-Object` |
| Formatting table output | `Get-Help Format-Table` |
| Certificate Services utility | `certutil -?` |

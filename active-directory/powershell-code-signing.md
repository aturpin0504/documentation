---
layout: default
title: PowerShell Code Signing
parent: Active Directory
nav_order: 7
---

# PowerShell Code Signing SOP

End-to-end procedure for requesting an Active Directory code-signing certificate, importing it to an administrative workstation, signing PowerShell scripts, and deploying the public certificate via Group Policy.

> **Scope:** Windows management servers and administrative workstations using AD Certificate Services (`certmgr.msc`), PowerShell (`Set-AuthenticodeSignature`), and Group Policy (`gpmc.msc`).  
> **Permissions:** Requires enrollment rights for the organization's Code Signing certificate template and GPO edit rights for **Trusted Publishers** deployment.

## Phase 1: Requesting the Certificate

Perform these steps on a server your elevated admin account can access (such as your MECM or management server).

| Step | Context | Action to be Taken |
|---|---|---|
| **1** | Authentication | Log into a server using your smart card/token with your elevated admin account. |
| **2** | Cert Manager | Open Run (`Win + R`) and type `certmgr.msc` to access the Current User store. |
| **3** | Navigation | Expand **Personal > Certificates**. |
| **4** | Request | Right-click **Certificates** and select **All Tasks > Request New Certificate**. |
| **5** | Wizard | Click **Next** on the Welcome screen. |
| **6** | Policy | Select **Active Directory Enrollment Policy** and click **Next**. |
| **7** | Template | Check the box for your organization's **Code Signing** template and click **Enroll**. |

## Phase 2: Exporting the Certificate

| Step | Context | Action to be Taken |
|---|---|---|
| **1** | Cert Manager | Under **Personal > Certificates**, right-click your new code signing certificate. |
| **2** | Export Wizard | Select **All Tasks > Export...** |
| **3** | Private Key | Select **Yes, export the private key**. |
| **4** | Format | Choose **Personal Information Exchange - PKCS #12 (.PFX)**. |
| **5** | Security | Set a strong password and save the `.pfx` file. |

## Phase 3: Importing to Your Admin Workstation

| Step | Context | Action to be Taken |
|---|---|---|
| **1** | Cert Manager | Open `certmgr.msc` on your daily workstation and navigate to **Personal > Certificates**. |
| **2** | Import Wizard | Right-click and select **All Tasks > Import...** |
| **3** | Completion | Select the `.pfx` file, enter your password, and finish. |

{: .note }
> **Why move to the Admin Workstation?**
> 1. **Network restrictions:** Servers often lack direct internet access to reach external timestamp servers (e.g., DigiCert), whereas workstations typically have this access.
> 2. **Security:** The Current User's Personal store (`Cert:\CurrentUser\My`) is accessible only by your account, maintaining non-repudiation.

## Phase 4: Establishing Trust (Trusted Publishers)

| Step | Context | Action to be Taken |
|---|---|---|
| **1** | Export Public Key | In **Personal > Certificates**, right-click the certificate and select **All Tasks > Export...** |
| **2** | Format | Select **No, do not export the private key** and save it as a `.cer` file. |
| **3** | Import Public Key | Navigate to **Trusted Publishers > Certificates**. |
| **4** | Completion | Right-click, select **All Tasks > Import...**, and import the `.cer` file. |

## Phase 5: Signing the Script

Example script saved as `system_info_script.ps1`:

```powershell
$HostName = [System.Net.Dns]::GetHostName()
$NetworkAdapters = Get-NetIPAddress | Where-Object {
    $_.AddressState -eq "Preferred" -and 
    $_.InterfaceAlias -notmatch "Loopback|vEthernet|Virtual"
} | Select-Object IPAddress, InterfaceAlias, AddressFamily

Write-Host "=========================================" -ForegroundColor Cyan
Write-Host "             SYSTEM NETWORK INFO         " -ForegroundColor Cyan
Write-Host "=========================================" -ForegroundColor Cyan
Write-Host "Host Name: $HostName`n" -ForegroundColor Yellow
foreach ($Adapter in $NetworkAdapters) {
    [string]$Type = if ($Adapter.AddressFamily -eq 'IPv4') { "IPv4" } else { "IPv6" }
    Write-Host "  [$($Adapter.InterfaceAlias)] ($Type): $($Adapter.IPAddress)"
}
```

Run these commands in PowerShell to sign the script:

```powershell
$Cert = Get-ChildItem -Path Cert:\CurrentUser\My -CodeSigningCert | Select-Object -First 1
Set-AuthenticodeSignature -FilePath "C:\Path\To\system_info_script.ps1" -Certificate $Cert -TimestampServer "http://timestamp.digicert.com"
```

## Phase 6: Deploying via GPO

1. Open the Group Policy Management Console (`gpmc.msc`).
2. Create and link a new GPO to your target OU.
3. Edit the GPO and navigate to `Computer Configuration > Policies > Windows Settings > Security Settings > Public Key Policies > Trusted Publishers`.
4. Right-click, select **Import...**, and choose your public `.cer` file.

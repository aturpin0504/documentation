---
layout: default
title: Sign PowerShell Scripts
parent: PowerShell
nav_order: 3
permalink: /powershell/code-signing-scripts/
---

# Sign PowerShell Scripts with a Code Signing Certificate

Sign a `.ps1` script using a code signing certificate stored in the local computer's Personal certificate store (`Cert:\LocalMachine\My`) so it can run in environments enforcing `AllSigned` or `RemoteSigned` execution policies.

---

## Prerequisites

- Log in to the **same workstation or server** where the code signing certificate and its private key are installed in the **Local Computer → Personal** store (`Cert:\LocalMachine\My`).
- Open **PowerShell as Administrator** (accessing private keys in `LocalMachine\My` requires elevation unless explicit private-key read permissions were granted).
- Ensure the target `.ps1` file is saved and not marked read-only.

---

## 1. Verify the Code Signing Certificate

Confirm that the certificate is present, unexpired, has a private key, and includes the Code Signing Enhanced Key Usage (EKU):

```powershell
Get-ChildItem -Path Cert:\LocalMachine\My -CodeSigningCert |
    Select-Object Subject, Thumbprint, NotAfter, HasPrivateKey |
    Format-Table -AutoSize
```

---

## 2. Sign the PowerShell Script

Set `$ScriptPath` to the script you want to sign and run the following in an elevated PowerShell session:

```powershell
$ScriptPath = "C:\Path\To\Script.ps1"

$Cert = Get-ChildItem -Path Cert:\LocalMachine\My -CodeSigningCert |
    Where-Object {
        $_.Subject -like "*Code Signing*" -and
        $_.HasPrivateKey -and
        $_.NotAfter -gt (Get-Date)
    } |
    Sort-Object NotAfter -Descending |
    Select-Object -First 1

if ($Cert) {
    Set-AuthenticodeSignature -FilePath $ScriptPath -Certificate $Cert -HashAlgorithm SHA256
} else {
    Write-Error "No valid code signing certificate with a private key was found in Cert:\LocalMachine\My."
}
```

{: .note }
> - `Sort-Object NotAfter -Descending | Select-Object -First 1` selects the newest unexpired certificate if renewed certificates with the same subject exist in the store.
> - To target a specific certificate directly by thumbprint instead of subject name, replace the `$Cert` lookup with:
>   ```powershell
>   $Cert = Get-Item -Path "Cert:\LocalMachine\My\<THUMBPRINT>"
>   ```
> - If your environment has an approved timestamp server (TSA), add `-TimestampServer "http://<tsa-url>"` to `Set-AuthenticodeSignature` so the signature remains valid after the certificate expires.

---

## 3. Verify the Signature

Check that PowerShell recognizes the signature as `Valid`:

```powershell
Get-AuthenticodeSignature -FilePath $ScriptPath | Format-List
```

### Common `Status` Values

| Status | Meaning |
|---|---|
| `Valid` | The script is signed, unmodified, and the signing certificate chains to a trusted CA. |
| `HashMismatch` | The script was edited after signing. Re-run `Set-AuthenticodeSignature` after any change. |
| `NotTrusted` | The issuing CA or certificate is not trusted on the current machine (check **Trusted Root Certification Authorities** and **Trusted Publishers**). |
| `UnknownError` | Common causes: the script file is empty, read-only, locked, or uses an unsupported encoding (save as UTF-8 with BOM or UTF-16 in Windows PowerShell 5.1). |

---

## 4. Export the Public Certificate for GPO Deployment

To let other workstations and servers trust scripts signed with this certificate (especially under `AllSigned`), export the **public key only** (`.cer`) and deploy it to **Trusted Publishers** via Group Policy.

{: .warning }
> Export only the public `.cer` file. Never export or distribute the private key (`.pfx`) via Group Policy.

### Option A: Export with PowerShell

Run in PowerShell on the machine holding the certificate (`Export-Certificate` exports the public certificate only):

```powershell
$ExportPath = "C:\Temp\CodeSigningCert.cer"

$Cert = Get-ChildItem -Path Cert:\LocalMachine\My -CodeSigningCert |
    Where-Object {
        $_.Subject -like "*Code Signing*" -and
        $_.HasPrivateKey -and
        $_.NotAfter -gt (Get-Date)
    } |
    Sort-Object NotAfter -Descending |
    Select-Object -First 1

if ($Cert) {
    Export-Certificate -Cert $Cert -FilePath $ExportPath -Type CERT
} else {
    Write-Error "No valid code signing certificate was found in Cert:\LocalMachine\My."
}
```

### Option B: Export with `certlm.msc`

1. Press `Win + R`, run `certlm.msc`, and navigate to **Personal → Certificates**.
2. Right-click the code signing certificate and select **All Tasks → Export…**.
3. Select **No, do not export the private key** and click **Next**.
4. Select **DER encoded binary X.509 (.CER)** and click **Next**.
5. Save the `.cer` file (for example, `C:\Temp\CodeSigningCert.cer`) and click **Finish**.

### Deploy via Group Policy

1. Open **Group Policy Management** (`gpmc.msc`) and edit a GPO linked to the target computer OU.
2. Navigate to:
   **Computer Configuration → Policies → Windows Settings → Security Settings → Public Key Policies → Trusted Publishers**
3. Right-click **Trusted Publishers → Import…**, select the exported `.cer` file, and complete the wizard.
4. Confirm the issuing CA is also trusted on target hosts (**Trusted Root Certification Authorities**, plus any intermediate CA in **Intermediate Certification Authorities**).
5. On a target host, refresh policy and verify the certificate is installed:

```powershell
gpupdate /force
Get-ChildItem -Path Cert:\LocalMachine\TrustedPublisher |
    Select-Object Subject, Thumbprint, NotAfter
```

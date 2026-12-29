---
layout: default
title: DoD CA Certificate Automated Import
parent: Active Directory
nav_order: 5
---

# DoD CA Certificate Automated Import

Automate copying, extracting, and publishing DoD CA certificate PKCS#7 (`.p7b`) bundles from a staging network share into Active Directory.

> **Scope:** Windows management workstation with access to the staging network share, PowerShell, and `certutil`.  
> **Permissions:** Requires Enterprise Admin or equivalent delegated permissions to publish certificates to Active Directory `RootCA`, `SubCA`, and `NTAuthCA` containers.

{: .warning }
> The script defaults to `$WhatIfMode = $true`. Review the output first, then change `$WhatIfMode` to `$false` when ready to execute the `certutil` publishing commands.

## PowerShell Script

```powershell
# 1. --- CONFIGURATION ---
$NetworkDir      = "\\your-fileserver.domain.mil\shared-library\certificates"
$ZipFileName     = "unclass-certificates_pkcs7_DoD.zip"
$LocalWorkingDir = "C:\temp\CABundles"
$WhatIfMode      = $true
# ------------------------

# Force modern TLS
[Net.ServicePointManager]::SecurityProtocol = [Net.SecurityProtocolType]::Tls12

# 2. Prepare the local working directory
if (Test-Path $LocalWorkingDir) {
    Remove-Item -Path $LocalWorkingDir -Recurse -Force -ErrorAction SilentlyContinue
}
New-Item -Path $LocalWorkingDir -ItemType Directory | Out-Null

# 3. Find and Copy the ZIP file from the network share
Write-Host "[*] Scanning network share for: $ZipFileName inside: $NetworkDir" -ForegroundColor Cyan
$ZipFile = Get-ChildItem -Path $NetworkDir -Filter $ZipFileName | Select-Object -First 1

if (!$ZipFile) {
    Write-Host "[!] Error: '$ZipFileName' not found in the network directory: $NetworkDir" -ForegroundColor Red
    Remove-Item -Path $LocalWorkingDir -Recurse -Force -ErrorAction SilentlyContinue
    exit
}

$LocalZipPath = Join-Path $LocalWorkingDir $ZipFile.Name
Write-Host "[*] Copying $($ZipFile.Name) to local directory..." -ForegroundColor Cyan
try {
    Copy-Item -Path $ZipFile.FullName -Destination $LocalZipPath -Force -ErrorAction Stop
    Write-Host "[SUCCESS] Copy complete.`n" -ForegroundColor Green
} catch {
    Write-Host "[!] Error: Failed to copy ZIP file from network." -ForegroundColor Red
    Remove-Item -Path $LocalWorkingDir -Recurse -Force -ErrorAction SilentlyContinue
    exit
}

# 4. Unblock and Unzip the local file
Write-Host "[*] Unblocking ZIP file..." -ForegroundColor Cyan
Unblock-File -Path $LocalZipPath
$ExtractFolder = Join-Path $LocalWorkingDir "Extracted"
New-Item -Path $ExtractFolder -ItemType Directory | Out-Null
Write-Host "[*] Extracting ZIP archive to: $ExtractFolder..." -ForegroundColor Cyan
try {
    Expand-Archive -Path $LocalZipPath -DestinationPath $ExtractFolder -Force -ErrorAction Stop
    Write-Host "[SUCCESS] Extraction complete.`n" -ForegroundColor Green
} catch {
    Write-Host "[!] Error: Failed to extract ZIP archive." -ForegroundColor Red
    Remove-Item -Path $LocalWorkingDir -Recurse -Force -ErrorAction SilentlyContinue
    exit
}

# 5. Create a clean, temporary folder to hold individual decoded .cer files
$TempFolder = Join-Path $LocalWorkingDir "CertProcessing"
New-Item -Path $TempFolder -ItemType Directory | Out-Null

# 6. Recursively find and unblock all .p7b files
Write-Host "[*] Scanning recursively for .p7b files inside: $ExtractFolder" -ForegroundColor Cyan
$P7BFiles = Get-ChildItem -Path $ExtractFolder -Filter "*.p7b" -Recurse
if ($P7BFiles.Count -eq 0) {
    Write-Host "[!] Error: No .p7b files found." -ForegroundColor Red
    Remove-Item -Path $LocalWorkingDir -Recurse -Force -ErrorAction SilentlyContinue
    exit
}
Write-Host "[SUCCESS] Found $($P7BFiles.Count) .p7b bundle files to process.`n" -ForegroundColor Green
$P7BFiles | ForEach-Object { Unblock-File -Path $_.FullName }

# 7. Process each .p7b bundle
foreach ($P7BFile in $P7BFiles) {
    Write-Host "--- Reading Bundle: $($P7BFile.Name) ---" -ForegroundColor White
    try {
        $CertCollection = New-Object System.Security.Cryptography.X509Certificates.X509Certificate2Collection
        $CertCollection.Import($P7BFile.FullName)
    } catch {
        Write-Host "    [!] Failed to read bundle. It may be corrupt." -ForegroundColor Red
        continue
    }
    
    Write-Host "    Found $($CertCollection.Count) certificates inside this bundle."
    foreach ($Cert in $CertCollection) {
        $CertFileName = "$($Cert.GetNameInfo('SimpleName', $false))_$(Get-Random).cer"
        $CertFilePath = Join-Path $TempFolder $CertFileName
        [System.IO.File]::WriteAllBytes($CertFilePath, $Cert.Export([System.Security.Cryptography.X509ContentType]::Cert))
        
        if ($Cert.Subject -eq $Cert.Issuer) {
            Write-Host "    -> '$($Cert.GetNameInfo('SimpleName', $false))' is a ROOT CA." -ForegroundColor Green
            if (!$WhatIfMode) { certutil -f -dspublish "$CertFilePath" RootCA | Out-Null }
        } else {
            Write-Host "    -> '$($Cert.GetNameInfo('SimpleName', $false))' is an INTERMEDIATE CA." -ForegroundColor Yellow
            if (!$WhatIfMode) { certutil -f -dspublish "$CertFilePath" SubCA | Out-Null }
            if ($Cert.GetNameInfo('SimpleName', $false) -match "ID|ECA") {
                Write-Host "       [Auth-CA Detected] Publishing to AD 'NTAuthCertificates'..."
                if (!$WhatIfMode) { certutil -f -dspublish "$CertFilePath" NTAuthCA | Out-Null }
            }
        }
    }
    Write-Host ""
}

# 8. Cleanup working directories
Write-Host "[*] Cleaning up temporary processing files..." -ForegroundColor Cyan
Remove-Item -Path $LocalWorkingDir -Recurse -Force -ErrorAction SilentlyContinue
Write-Host "`n[*] Process Complete. All certificates have been cleanly processed and imported." -ForegroundColor Green
```

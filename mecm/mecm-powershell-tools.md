---
layout: default
title: MECM PowerShell Tools
parent: MECM
nav_order: 3
---

# MECM PowerShell Automation Scripts

This page houses administrative PowerShell scripts for auditing drivers inside boot images and filtering driver packages directly from your software library.

> **Scope:** Windows administrative workstation with PowerShell or PowerShell ISE and the MECM PowerShell module.

{: .warning }
> **Security & Execution Policy Bypass:**  
> If code-signing constraints block unsigned script execution in your environment, open PowerShell ISE directly from the MECM console. This initializes the connection module automatically. Copy and paste the scripts below into a **new, unsaved tab** in the ISE to run them without triggering execution policy blocks.

## Boot Image Driver Auditor

Extracts a list of all custom drivers integrated into a specific MECM Boot Image (by its Package ID) and exports the catalog metadata directly to a CSV.

```powershell
$PackageId = Read-Host 'Enter the boot image Package ID'
$ExportDirectory = 'C:\Temp\BootImageDrivers'

$ErrorActionPreference = 'Stop'

try {
    $BootImage = Get-CMBootImage -Id $PackageId

    if (-not $BootImage) {
        throw "No boot image was found with Package ID '$PackageId'."
    }

    if (-not (Test-Path -LiteralPath $ExportDirectory)) {
        New-Item -Path $ExportDirectory -ItemType Directory -Force | Out-Null
    }

    $ExportPath = Join-Path `
        -Path $ExportDirectory `
        -ChildPath "BootImageDrivers_$($BootImage.PackageID).csv"

    $Results = @(
        foreach ($ReferencedDriver in @($BootImage.ReferencedDrivers)) {
            if ($null -eq $ReferencedDriver.ID) {
                Write-Warning 'A referenced driver did not contain a driver ID and was skipped.'
                continue
            }

            $DriverDetails = Get-CMDriver -Id $ReferencedDriver.ID

            [PSCustomObject][ordered]@{
                'Boot Image Name'       = $BootImage.Name
                'Boot Image Package ID' = $BootImage.PackageID
                'Driver Name'           = $DriverDetails.LocalizedDisplayName
                'Driver Class'          = $DriverDetails.DriverClass
                'INF File'              = $DriverDetails.DriverINFFile
                'Driver Version'        = $DriverDetails.DriverVersion
                'Driver Date'           = $DriverDetails.DriverDate
                'Driver Source Path'    = $DriverDetails.ContentSourcePath
            }
        }
    )

    if ($Results.Count -gt 0) {
        $Results |
            Sort-Object 'Driver Class', 'Driver Name' |
            Export-Csv -Path $ExportPath -NoTypeInformation -Encoding UTF8

        Write-Host "Exported $($Results.Count) driver record(s) to:" -ForegroundColor Green
        Write-Host $ExportPath
    }
    else {
        Write-Warning "The boot image '$($BootImage.Name)' has no referenced drivers."
    }
}
catch {
    Write-Error "Boot image driver export failed: $($_.Exception.Message)"
}
```

## WinPE Driver Filter (OEM & Intel THC)

This script recursively scans a raw driver import source path (such as an OEM driver extraction folder), ignores non-critical runtime hardware devices, and isolates only the drivers critical to bringing up online storage, networking, and touch inputs inside a bare-metal WinPE environment.

```powershell
# ==============================================================================
# Refined OEM & Intel THC WinPE Driver Inspector & CSV Exporter
# ==============================================================================

# --- CONFIGURATION (UNC Path to MECM Driver Source) ---
$SourcePath = "\\your-server-name\SoftwareLibrary\Drivers\OEM_Model\Win11\23H2"
$OutputFile = ".\Clean_WinPE_Drivers.csv"
# ------------------------------------------------------

if (-not (Test-Path -Path $SourcePath)) {
    Write-Warning "Source path not reachable: $SourcePath"
    exit
}

Write-Host "`n🔍 Exporting essential WinPE drivers from: $SourcePath" -ForegroundColor Cyan
Write-Host "--------------------------------------------------------------------------------"

# Keywords that indicate a driver is NOT needed in WinPE
$ExcludeKeywords = @("fwupdate", "firmware", "pen", "ble", "sar", "telemetry", "smf", "thermal", "oempanel", "eeprom", "powertracker")
$InfFiles = Get-ChildItem -Path $SourcePath -Filter "*.inf" -Recurse -ErrorAction SilentlyContinue
$MatchedDrivers = [System.Collections.Generic.List[PSObject]]::new()

foreach ($File in $InfFiles) {
    # Check filename against exclusion keywords
    $FileNameLower = $File.Name.ToLower()
    $SkipFile = $false
    foreach ($kw in $ExcludeKeywords) {
        if ($FileNameLower -like "*$kw*") {
            $SkipFile = $true
            break
        }
    }
    if ($SkipFile) { continue }

    $RawText = (Get-Content -Path $File.FullName -ErrorAction SilentlyContinue) -join "`n"

    # Extract Class
    $Class = "Unknown"
    if ($RawText -match "(?im)^\s*Class\s*=\s*([^\r\n]+)") {
        $Class = $Matches[1].Trim()
    }

    # Skip non-driver classes
    if ($Class -match "(?i)^(Extension|Firmware|SoftwareComponent|SurfaceSystemManagement)$") {
        continue
    }

    # Verify kernel driver service exists (.sys)
    $HasSysService = $RawText -match "(?im)^\s*ServiceBinary\s*=.*\.sys"

    # Check for target identification OR Intel Touch Host Controller (THC)
    $IsTargetDriver = (
        # Native Surface/OEM drivers
        ($RawText -match "(?im)ManufacturerName\s*=\s*`"'"Surface`"'") -or
        ($RawText -match "(?im)^\s*Provider\s*=\s*`"'"Microsoft\s+Surface`"'") -or
        ($RawText -match "(?im)ProviderName\s*=\s*Microsoft-Surface-") -or
        ($RawText -match "(?im)(\\SAM\\|\\Surface|MSHW\d{4})") -or
        # Intel Touch Host Controller exception
        ($File.Name -ieq "IntelTHCBase.inf") -or
        ($File.Directory.Name -ieq "intelthcbase")
    )

    if ($IsTargetDriver -and $HasSysService) {
        $DriverVer = "Unknown"
        $DriverDate = "Unknown"
        if ($RawText -match "(?im)^\s*DriverVer\s*=\s*([^,]+),\s*([^\r\n]+)") {
            $DriverDate = $Matches[1].Trim()
            $DriverVer  = $Matches[2].Trim()
        }

        $MatchedDrivers.Add([PSCustomObject]@{
            "DriverFolder"      = $File.Directory.Name
            "PrimaryINF"        = $File.Name
            "DeviceClass"       = $Class
            "DriverVersion"     = $DriverVer
            "DriverDate"        = $DriverDate
            "MECMSourceUNCPath" = $File.DirectoryName
        })
    }
}

if ($MatchedDrivers.Count -gt 0) {
    # Export to CSV
    $MatchedDrivers | Export-Csv -Path $OutputFile -NoTypeInformation -Force
    
    Write-Host "✅ Filtered and exported ($($MatchedDrivers.Count)) drivers." -ForegroundColor Green
    Write-Host "💾 Saved file to: $(Resolve-Path $OutputFile)" -ForegroundColor Green
    Write-Host ""
    
    # Print the clean screen preview
    $MatchedDrivers | Format-Table -Property PrimaryINF, DeviceClass, DriverVersion, MECMSourceUNCPath -AutoSize
} else {
    Write-Warning "❌ No matching drivers found to export."
}
```

---
layout: default
title: Extracting OEM Drivers
parent: MECM
nav_order: 1
---

# Universal OEM Driver Extraction Reference

This document provides generalized PowerShell snippets to extract driver installers from major hardware vendors (HP, Dynabook, Dell, and Microsoft Surface) without installing them.

To use these scripts, define your paths in the variables at the top of each block.

> **Scope:** Windows administrative workstation with PowerShell and vendor driver packages (HP, Dynabook, Dell, and Microsoft Surface).

## HP (Batch Extraction)

Extracts all HP `.exe` driver packages in a source folder into individual folders named after each installer.

```powershell
# Define source and destination paths
$SourceDir      = "C:\Drivers\Source"
$DestinationDir = "C:\Drivers\Extracted"

# Process and extract each HP executable
Get-ChildItem -Filter *.exe -Path $SourceDir | ForEach-Object {
    $TargetFolder = Join-Path -Path $DestinationDir -ChildPath $_.BaseName
    & $_.FullName /s /f $TargetFolder
}
```

## Dynabook (Single File Extraction)

Extracts a specific Dynabook driver installer package to a target directory using native silent extraction switches.

```powershell
# Define source installer and target extraction directory
$InstallerPath = "C:\Path\To\DynabookInstaller.exe"
$ExtractPath   = "C:\Drivers\Extracted\DynabookDriver"

# Create the destination directory if it does not exist
if (-not (Test-Path -Path $ExtractPath)) {
    New-Item -ItemType Directory -Path $ExtractPath -Force | Out-Null
}

# Extract the driver archive using native Dynabook switches
Start-Process -FilePath $InstallerPath -ArgumentList "-x", "-auto", "-d`"$ExtractPath`"" -Wait -NoNewWindow
```

## Dell (CAB Package Extraction)

Extracts Dell Enterprise Driver CAB (Cabinet) packages directly into a specified target directory.

```powershell
# Define source CAB file and target extraction directory
$CabPath        = "C:\Drivers\Source\DellDriverPack.cab"
$DestinationDir = "C:\Drivers\Extracted\DellModel"

# Create destination folder and extract CAB contents
New-Item -ItemType Directory -Path $DestinationDir -Force | Out-Null
expand $CabPath -F:* $DestinationDir
```

## Microsoft Surface (MSI Extraction)

Extracts Surface driver and firmware .msi distribution packages into an administrative installation layout.

```powershell
# Define source MSI file and target extraction directory
$MsiPath        = "C:\Drivers\Source\SurfaceDriverPack.msi"
$DestinationDir = "C:\Drivers\Extracted\SurfaceModel"

# Create destination folder
New-Item -ItemType Directory -Path $DestinationDir -Force | Out-Null

# Run administrative installation/extraction via msiexec
Start-Process -FilePath "msiexec.exe" -ArgumentList "/a `"$MsiPath`" targetdir=`"$DestinationDir`" /qn" -Wait
```

## Zip Packaging for Server Transfer

Compresses an extracted driver folder into a `.zip` archive for transfer to the MECM source share.

```powershell
Compress-Archive -Path "C:\Drivers\Extracted\SurfaceDriverPack" -DestinationPath "C:\Drivers\Ready\SurfaceDrivers.zip"
```
---
layout: default
title: Root CA CRL Publishing
parent: Active Directory
nav_order: 6
---

# Root CA CRL Publishing Guide

Procedure and backup copy of `Publish-CRL.bat` for publishing a Root CA Certificate Revocation List (CRL) from a central staging share to both target Certificate Authority (CA) containers in Active Directory simultaneously.

> **Scope:** Windows management workstation or CA server with `certutil` and access to the central CRL staging share.  
> **Permissions:** Requires administrative permissions to publish CRLs to the Active Directory CDP containers.

{: .note }
> This page serves as a backup of `Publish-CRL.bat` and its publishing procedure in case the active script is lost, corrupted, or needs to be redeployed on a new management server.

## Publishing Procedure

| Step | Phase | Action to be Taken |
|---|---|---|
| **1** | Download | Download the latest CRL from your organization's designated Certificate Revocation Update Portal. |
| **2** | Stage File | Save the downloaded CRL file to your central staging network share (e.g., `\\your-fileserver.domain.mil\shared-library\`). Ensure the filename matches the script (e.g., `MyRootCA.crl`); rename it in the staging directory if needed. |
| **3** | Remote Access | RDP into your primary management workstation or target CA server. |
| **4** | Execution | Navigate to your script folder (e.g., `C:\Scripts\`), right-click **Publish-CRL.bat**, and select **Run as administrator**. |
| **5** | Verify | Review the command prompt log output to ensure both `certutil` publishing commands completed successfully. |

{: .warning }
> Ensure the staged CRL filename matches `CRL_FILENAME` in `Publish-CRL.bat` before executing the script.

## `Publish-CRL.bat` Script Backup

```bat
@echo off
cls

:: --- CONFIGURATION ---
:: 1. Enter the exact AD container names of your target CA Servers below:
set CA_NAME_PRIMARY="YOUR-PRIMARY-CA-CONTAINER"
set CA_NAME_SECONDARY="YOUR-SECONDARY-CA-CONTAINER"

:: 2. Specify your central staging network path and target CRL filename:
set SOURCE_DIR=\\your-fileserver.domain.mil\shared-library
set CRL_FILENAME=MyRootCA.crl
set CRL_PATH="%SOURCE_DIR%\%CRL_FILENAME%"
:: --- END CONFIGURATION ---

echo Certificate Authority Dual CRL Publisher
echo ===================================
echo This script will publish the following file:
echo %CRL_PATH%
echo.
echo Target CAs: 
echo   1. %CA_NAME_PRIMARY%
echo   2. %CA_NAME_SECONDARY%
echo.
pause

:: Get current date in YYYYMMDD format
set YYYYMMDD=%date:~10,4%%date:~4,2%%date:~7,2%

:: Define local working directories
set LOCAL_DIR=C:\temp\CRL\CRL_%YYYYMMDD%
set LOCAL_CRL_FILE="%LOCAL_DIR%\%CRL_FILENAME%"
set LOG_FILE="%LOCAL_DIR%\crl_publish_log.txt"

echo.
echo --- Starting Process ---
echo.

:: 1. Create the local directory
echo [1] Creating local staging directory: %LOCAL_DIR%
if not exist "%LOCAL_DIR%" mkdir "%LOCAL_DIR%"
echo    Done.
echo.

:: 2. Copy the file from the network share
echo [2] Copying from network to local directory...
copy /Y %CRL_PATH% %LOCAL_CRL_FILE% > nul
if errorlevel 1 (
    echo    ERROR: File not found or network path is incorrect. Please verify the filename and path.
    goto end
)
echo    Done.
echo.

:: 3. Run certutil to publish the CRL to BOTH CAs in Active Directory
echo [3] Publishing CRL to Active Directory for %CA_NAME_PRIMARY%...
certutil -f -dspublish %LOCAL_CRL_FILE% %CA_NAME_PRIMARY% > %LOG_FILE%
echo    Done.

echo [4] Publishing CRL to Active Directory for %CA_NAME_SECONDARY%...
certutil -f -dspublish %LOCAL_CRL_FILE% %CA_NAME_SECONDARY% >> %LOG_FILE%
echo    Done. Output is being displayed below...
echo.

:: 4. Display the log file content on screen for validation
echo --- Log Output ---
type %LOG_FILE%
echo --------------------
echo.
echo --- Process Complete ---
echo.

:end
pause
```

---
layout: default
title: Update ADMX Central Store
parent: Group Policy
nav_order: 2
permalink: /group-policy/admx-central-store-update/
---

# Back Up and Update the ADMX Central Store

Back up the Active Directory Group Policy Central Store in `SYSVOL` and install updated Administrative Templates (`.admx` and English `.adml` files)—for example, the Windows 11 September 2024 Update (24H2) policy definitions.

> **Scope:** Active Directory domains using the `SYSVOL` PolicyDefinitions Central Store (`\\<domain>\SYSVOL\<domain>\Policies\PolicyDefinitions`).  
> **Permissions:** Domain Admin (or delegated write access to `SYSVOL\...\Policies\PolicyDefinitions`).

---

## Why Use `robocopy` Instead of `Copy-Item`?

Using `robocopy` for Central Store backups and updates avoids several common PowerShell `Copy-Item` pitfalls on `SYSVOL` UNC paths:

- **Long-path safety:** `robocopy` handles paths beyond the legacy 260-character `MAX_PATH` limit natively.
- **Resilience on UNC/DFSR shares:** Built-in retry options (`/R:3 /W:5`) handle transient SMB or DFSR file locks.
- **Clean filtering:** It copies only `.admx` files and the `en-US` subfolder without pulling dozens of unused language folders (`fr-FR`, `de-DE`, etc.), and skips identical files so DFSR only replicates actual changes.
- **Exit codes:** `robocopy` returns exit codes `0` through `7` for successful operations (unlike most commands where only `0` means success), so scripts should check `$LASTEXITCODE -le 7`.

---

## 1. Install the ADMX Package

Run the Microsoft Administrative Templates `.msi` or `.exe` installer on a domain controller or management host.

For example, installing the **Windows 11 Sep 2024 Update (24H2)** policy definitions extracts the templates to:

```text
C:\Program Files (x86)\Microsoft Group Policy\Windows 11 Sep 2024 Update (24H2)\PolicyDefinitions
```

Inside that directory:
- The root folder contains the `.admx` files.
- Language subfolders (such as `en-US\`) contain the matching `.adml` language resource files.

{: .note }
> **Single-host extraction only:** Do **not** install the `.msi`/`.exe` package on every domain controller. You only need to run it on **one** machine (a DC or admin workstation) to extract the files. Once copied to `\\<domain>\SYSVOL\<domain>\Policies\PolicyDefinitions`, DFSR automatically replicates the templates to all domain controllers, and `gpmc.msc` reads from the Central Store rather than local `PolicyDefinitions` folders. You can uninstall the `.msi` from that host after copying the files to `SYSVOL`.

---

## 2. Back Up and Update via PowerShell (`robocopy`)

{: .warning }
> **Preserve third-party templates:** Never run `robocopy /MIR` from a fresh Windows `PolicyDefinitions` folder into `SYSVOL`, because `/MIR` deletes any existing third-party templates (such as Microsoft Edge, Office, Google Chrome, or Adobe `.admx`/`.adml` files) already in the Central Store. Standard `robocopy` without `/MIR` or `/PURGE` adds new files and overwrites updated ones while leaving third-party templates intact.

Run the following from an elevated PowerShell session, replacing `<domain>` with your AD domain FQDN (for example, `domain.local`) and adjusting `$Source` for the installed release:

```powershell
$Domain       = "<domain>"
$Source       = "C:\Program Files (x86)\Microsoft Group Policy\Windows 11 Sep 2024 Update (24H2)\PolicyDefinitions"
$CentralStore = "\\$Domain\SYSVOL\$Domain\Policies\PolicyDefinitions"
$BackupRoot   = "C:\Backups\PolicyDefinitions-$(Get-Date -Format 'yyyyMMdd-HHmmss')"

# 1. Validate paths
if (-not (Test-Path $Source)) {
    throw "Source path not found: $Source"
}
if (-not (Test-Path $CentralStore)) {
    throw "Central Store path not found: $CentralStore"
}

# 2. Back up the current Central Store (all existing ADMX/ADML files and subfolders)
Write-Host "Backing up Central Store to $BackupRoot..." -ForegroundColor Cyan
robocopy $CentralStore $BackupRoot /E /COPY:DAT /R:3 /W:5 /NP
if ($LASTEXITCODE -gt 7) {
    throw "Backup failed with robocopy exit code $LASTEXITCODE. Aborting update."
}

# 3. Copy updated .admx files to the Central Store root (excluding language subfolders)
Write-Host "Copying .admx files..." -ForegroundColor Cyan
robocopy $Source $CentralStore *.admx /R:3 /W:5 /NP
if ($LASTEXITCODE -gt 7) {
    throw "ADMX copy failed with robocopy exit code $LASTEXITCODE."
}

# 4. Copy only English (en-US) .adml language files
Write-Host "Copying en-US .adml files..." -ForegroundColor Cyan
robocopy (Join-Path $Source "en-US") (Join-Path $CentralStore "en-US") *.adml /R:3 /W:5 /NP
if ($LASTEXITCODE -gt 7) {
    throw "en-US ADML copy failed with robocopy exit code $LASTEXITCODE."
}

Write-Host "Central Store backup and English ADMX/ADML update complete." -ForegroundColor Green
```

---

## 3. Verify Central Store and Replication

1. Open **Group Policy Management** (`gpmc.msc`).
2. Right-click a test GPO and select **Edit**.
3. Expand **Computer Configuration > Policies > Administrative Templates**.
4. Confirm the banner reads:
   ```text
   Policy definitions (ADMX files) retrieved from the central store.
   ```
5. Confirm no missing-`.adml` or namespace resource errors appear when opening **Administrative Templates**.
6. Verify `SYSVOL` replication on another domain controller by checking the timestamp of an updated `.admx` file in `\\<other-dc>\SYSVOL\<domain>\Policies\PolicyDefinitions`.

---

## 4. Rollback (If Needed)

If a template update causes errors in GPMC, restore from the timestamped backup created in Step 2:

```powershell
$BackupRoot   = "C:\Backups\PolicyDefinitions-<timestamp>"
$CentralStore = "\\<domain>\SYSVOL\<domain>\Policies\PolicyDefinitions"

robocopy $BackupRoot $CentralStore /E /COPY:DAT /R:3 /W:5 /NP
```

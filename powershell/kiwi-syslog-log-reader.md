---
layout: default
title: Kiwi Syslog NG Log Reader
parent: PowerShell
nav_order: 2
permalink: /powershell/kiwi-syslog-log-reader/
---

# Read Active Kiwi Syslog NG Logs

Paste and run this PowerShell function on a **SolarWinds Kiwi Syslog Server NG** host over RDP to confirm whether a specific source IP is actively being logged—without locking the log file while Kiwi continues writing.

> **Log path:** `C:\ProgramData\Solarwinds\KiwiSyslogService\logs\Logs`  
> **Log format:** Tab-delimited (`Timestamp`, `FacilityPriority`, `SourceIP`, `Message`)

---

## How It Works

- **`[System.IO.DirectoryInfo]`:** Enumerates the log directory and selects the most recently updated file by `LastWriteTimeUtc`.
- **`[System.IO.FileStream]` with `FileShare.ReadWrite`:** Opens the active log file in read-only, shared read/write mode so Kiwi Syslog Service can continue appending entries without sharing violations.
- **Tab-safe parsing:** Trims whitespace on column 3 (`SourceIP`) and rejoins all remaining fields from column 4 onward with ``"`t"`` so tabs inside syslog messages are preserved.
- **Bounded memory & pipeline output:** Uses a fixed-size queue to retain only the most recent `-Last` matching entries and emits `[PSCustomObject]` records that work with `Format-Table` or `Export-Csv`.

---

## PowerShell Function

Open PowerShell on the Kiwi NG server, paste the function below, and call it directly underneath:

```powershell
function Get-KiwiLogEntry {
    [CmdletBinding()]
    param(
        [string]$SourceIP,

        [ValidateRange(1, 100000)]
        [int]$Last = 50,

        [string]$LogDirectory = 'C:\ProgramData\Solarwinds\KiwiSyslogService\logs\Logs'
    )

    if (-not (Test-Path -LiteralPath $LogDirectory)) {
        throw "Log directory not found: $LogDirectory"
    }

    $dirInfo = [System.IO.DirectoryInfo]::new($LogDirectory)
    $latestFile = $dirInfo.GetFiles() |
        Sort-Object LastWriteTimeUtc -Descending |
        Select-Object -First 1

    if (-not $latestFile) {
        Write-Warning "No log files found in $LogDirectory"
        return
    }

    Write-Verbose "Reading $($latestFile.FullName) (LastWriteTimeUtc: $($latestFile.LastWriteTimeUtc))"

    $queue = [System.Collections.Generic.Queue[object]]::new($Last)
    $stream = $null
    $reader = $null

    try {
        $stream = [System.IO.FileStream]::new(
            $latestFile.FullName,
            [System.IO.FileMode]::Open,
            [System.IO.FileAccess]::Read,
            [System.IO.FileShare]::ReadWrite
        )
        $reader = [System.IO.StreamReader]::new($stream)

        while (-not $reader.EndOfStream) {
            $line = $reader.ReadLine()
            if ([string]::IsNullOrWhiteSpace($line)) { continue }

            $cols = $line -split "`t"
            if ($cols.Length -lt 4) { continue }

            $ip = $cols[2].Trim()
            if ($SourceIP -and ($ip -ne $SourceIP)) { continue }

            $entry = [PSCustomObject]@{
                Timestamp        = $cols[0]
                FacilityPriority = $cols[1]
                SourceIP         = $ip
                Message          = ($cols[3..($cols.Length - 1)] -join "`t")
                LogFile          = $latestFile.Name
            }

            if ($queue.Count -eq $Last) {
                [void]$queue.Dequeue()
            }
            $queue.Enqueue($entry)
        }
    } finally {
        if ($reader) { $reader.Dispose() }
        if ($stream) { $stream.Dispose() }
    }

    $queue.ToArray()
}
```

---

## Usage Examples

Call the function directly below the definition in the same PowerShell session:

```powershell
# Confirm if 10.20.30.40 is being logged (grab the 25 most recent entries)
Get-KiwiLogEntry -SourceIP '10.20.30.40' -Last 25 | Format-Table -AutoSize

# Export the 100 most recent entries for a source IP to CSV
Get-KiwiLogEntry -SourceIP '10.20.30.40' -Last 100 |
    Export-Csv -Path 'C:\Temp\kiwi-10.20.30.40.csv' -NoTypeInformation

# Grab the 20 most recent entries across all sources
Get-KiwiLogEntry -Last 20
```

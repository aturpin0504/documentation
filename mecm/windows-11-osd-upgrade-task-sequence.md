---
layout: default
title: Windows 11 OSD Upgrade Task Sequence
parent: MECM
nav_order: 5
---

# Windows 11 OSD Upgrade Custom Task Sequence

PowerShell Task Sequence steps to capture static adapter settings before a Windows 11 in-place upgrade, restore them during post-processing, and reset the Wired AutoConfig (`dot3svc`) migration state for 802.1X migration.

> **Scope:** Microsoft Endpoint Configuration Manager (MECM) Windows 11 In-Place Upgrade Task Sequences.

## Capture Network Settings (Network/Wired Connection Checks)

Add the **Capture Network Settings** PowerShell step in the **Network/Wired Connection Checks** section of the upgrade task sequence.

The script saves static IPv4 and IPv6 adapter details to compressed JSON in the `OSDStaticNetworkConfig` Task Sequence variable before the in-place upgrade begins.

```powershell
# Initialize Task Sequence Environment
$TSEnv = New-Object -ComObject Microsoft.SMS.TSEnvironment
$configs = @()

# Evaluate ALL adapters
foreach ($adapter in Get-NetAdapter) {
    
    $ipv4 = Get-NetIPAddress -InterfaceIndex $adapter.ifIndex -AddressFamily IPv4 -ErrorAction SilentlyContinue | Where-Object { $_.PrefixOrigin -eq "Manual" }
    $ipv6 = Get-NetIPAddress -InterfaceIndex $adapter.ifIndex -AddressFamily IPv6 -ErrorAction SilentlyContinue | Where-Object { $_.PrefixOrigin -eq "Manual" }

    if (-not $ipv4 -and -not $ipv6) { continue }

    $gw4 = Get-NetRoute -InterfaceIndex $adapter.ifIndex -DestinationPrefix "0.0.0.0/0" -ErrorAction SilentlyContinue | Select-Object -First 1
    $gw6 = Get-NetRoute -InterfaceIndex $adapter.ifIndex -DestinationPrefix "::/0" -ErrorAction SilentlyContinue | Select-Object -First 1
    $dns4 = Get-DnsClientServerAddress -InterfaceIndex $adapter.ifIndex -AddressFamily IPv4 -ErrorAction SilentlyContinue
    $dns6 = Get-DnsClientServerAddress -InterfaceIndex $adapter.ifIndex -AddressFamily IPv6 -ErrorAction SilentlyContinue

    $configs += @{
        MacAddress  = $adapter.MacAddress
        IPv4Address = $ipv4.IPAddress
        IPv4Prefix  = $ipv4.PrefixLength
        IPv4Gateway = $gw4.NextHop
        IPv4DNS     = $dns4.ServerAddresses
        IPv6Address = $ipv6.IPAddress
        IPv6Prefix  = $ipv6.PrefixLength
        IPv6Gateway = $gw6.NextHop
        IPv6DNS     = $dns6.ServerAddresses
    }
}

# Serialize to compressed JSON and store in TS Variable if configurations exist
if ($configs.Count -gt 0) {
    $jsonString = $configs | ConvertTo-Json -Depth 5 -Compress
    $TSEnv.Value("OSDStaticNetworkConfig") = $jsonString
}
```

## Restore Network Settings (Post-Processing)

Add the **Restore Network Settings** PowerShell step in the **Post-Processing** section of the upgrade task sequence.

The script reads `OSDStaticNetworkConfig` and reapplies saved static adapter configuration by matching each adapter's MAC address. Because restoring static IP settings can interrupt connectivity, validate this step during pilot testing and retain console or other approved recovery access.

```powershell
# Initialize Task Sequence Environment
$TSEnv = New-Object -ComObject Microsoft.SMS.TSEnvironment
$jsonString = $TSEnv.Value("OSDStaticNetworkConfig")

# Exit cleanly if no static configuration was captured
if ([string]::IsNullOrEmpty($jsonString)) {
    Write-Output "No static network configuration found. Exiting."
    exit 0
}

# Deserialize the JSON string back into an object array
$configs = $jsonString | ConvertFrom-Json

foreach ($config in $configs) {
    # Match the adapter by MAC Address
    $adapter = Get-NetAdapter | Where-Object { $_.MacAddress -eq $config.MacAddress } | Select-Object -First 1
    if (-not $adapter) { continue }

    # Apply IPv4
    if ($config.IPv4Address) {
        Set-NetIPInterface -InterfaceIndex $adapter.ifIndex -AddressFamily IPv4 -Dhcp Disabled -Confirm:$false -ErrorAction SilentlyContinue
        New-NetIPAddress -InterfaceIndex $adapter.ifIndex -IPAddress $config.IPv4Address -PrefixLength $config.IPv4Prefix -DefaultGateway $config.IPv4Gateway -ErrorAction SilentlyContinue
    }

    # Apply IPv6
    if ($config.IPv6Address) {
        Set-NetIPInterface -InterfaceIndex $adapter.ifIndex -AddressFamily IPv6 -Dhcp Disabled -Confirm:$false -ErrorAction SilentlyContinue
        New-NetIPAddress -InterfaceIndex $adapter.ifIndex -IPAddress $config.IPv6Address -PrefixLength $config.IPv6Prefix -DefaultGateway $config.IPv6Gateway -ErrorAction SilentlyContinue
    }

    # Rebuild and apply DNS array
    $allDNS = @()
    if ($config.IPv4DNS) { $allDNS += $config.IPv4DNS }
    if ($config.IPv6DNS) { $allDNS += $config.IPv6DNS }
    
    if ($allDNS.Count -gt 0) {
        Set-DnsClientServerAddress -InterfaceIndex $adapter.ifIndex -ServerAddresses $allDNS -ErrorAction SilentlyContinue
    }
}
```

## Run Migration Reset Script (Post-Processing)

Add a **Run PowerShell Script** step named **Run Migration Reset Script** in the **Post-Processing** section, after **Restore Network Settings**.

This step resets the Wired AutoConfig (`dot3svc`) migration state and restarts the service three times. It is used to support proper migration of 802.1X wired authentication configuration during the Windows 11 in-place upgrade.

```powershell
for ($i = 1; $i -le 3; $i++) {
    New-ItemProperty `
        -Path 'HKLM:\SOFTWARE\Microsoft\dot3svc\MigrationData' `
        -Name 'dot3svcMigrationDone' `
        -Value 0 `
        -PropertyType DWORD `
        -Force `
        -ErrorAction SilentlyContinue

    Restart-Service -Name dot3svc -ErrorAction SilentlyContinue
    Start-Sleep -Seconds 30
}
```

> **Validation:** Test this step on representative wired 802.1X systems before broad deployment. Confirm that the **Wired AutoConfig** service is present and that the intended wired 802.1X profile authenticates successfully after the upgrade.


The resulting relevant task-sequence placement is:

```text
Network/Wired Connection Checks
└── Capture Network Settings

Post-Processing
├── Restore Network Settings
└── Run Migration Reset Script
```

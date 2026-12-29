---
layout: default
title: Windows 11 OSD Upgrade Task Sequence
parent: MECM
nav_order: 5
---

# Windows 11 OSD Upgrade Custom Task Sequence

PowerShell Task Sequence steps to capture static IPv4 adapter settings before a Windows 11 in-place upgrade and restore them during post-processing.

> **Scope:** Microsoft Endpoint Configuration Manager (MECM) Windows 11 In-Place Upgrade Task Sequences.

## Capture Network Settings (Pre-Upgrade Script)

Saves static adapter details to compressed JSON inside the `OSDStaticNetworkConfig` Task Sequence variable.

```powershell
$TSEnv = New-Object -ComObject Microsoft.SMS.TSEnvironment
$configs = @()

foreach ($adapter in Get-NetAdapter) {
    $ipv4 = Get-NetIPAddress -InterfaceIndex $adapter.ifIndex -AddressFamily IPv4 -ErrorAction SilentlyContinue | Where-Object { $_.PrefixOrigin -eq "Manual" }
    if (-not $ipv4) { continue }
    $gw4 = Get-NetRoute -InterfaceIndex $adapter.ifIndex -DestinationPrefix "0.0.0.0/0" -ErrorAction SilentlyContinue | Select-Object -First 1
    $dns4 = Get-DnsClientServerAddress -InterfaceIndex $adapter.ifIndex -AddressFamily IPv4 -ErrorAction SilentlyContinue
    
    $configs += @{
        MacAddress  = $adapter.MacAddress
        IPv4Address = $ipv4.IPAddress
        IPv4Prefix  = $ipv4.PrefixLength
        IPv4Gateway = $gw4.NextHop
        IPv4DNS     = $dns4.ServerAddresses
    }
}

if ($configs.Count -gt 0) {
    $TSEnv.Value("OSDStaticNetworkConfig") = ($configs | ConvertTo-Json -Depth 5 -Compress)
}
```

## Restore Network Settings (Post-Processing Script)

Reads `OSDStaticNetworkConfig` and reapplies the saved static IPv4 configuration by matching each adapter's MAC address.

```powershell
$TSEnv = New-Object -ComObject Microsoft.SMS.TSEnvironment
$jsonString = $TSEnv.Value("OSDStaticNetworkConfig")

if ([string]::IsNullOrEmpty($jsonString)) { exit 0 }

$configs = $jsonString | ConvertFrom-Json
foreach ($config in $configs) {
    $adapter = Get-NetAdapter | Where-Object { $_.MacAddress -eq $config.MacAddress } | Select-Object -First 1
    if (-not $adapter) { continue }
    
    Set-NetIPInterface -InterfaceIndex $adapter.ifIndex -AddressFamily IPv4 -Dhcp Disabled -Confirm:$false
    New-NetIPAddress -InterfaceIndex $adapter.ifIndex -IPAddress $config.IPv4Address -PrefixLength $config.IPv4Prefix -DefaultGateway $config.IPv4Gateway
}
```

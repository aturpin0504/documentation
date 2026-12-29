---
layout: default
title: Windows 11 OSD Install Task Sequence
parent: MECM
nav_order: 4
---

# Windows 11 OSD Install Custom Task Sequence

Customizations applied to the base Windows 11 Operating System Deployment (OSD) install Task Sequence, including custom `unattend.xml` OOBE settings and gateway-based `NetworkLocation` assignment.

> **Scope:** Microsoft Endpoint Configuration Manager (MECM) Windows 11 OSD Install Task Sequences.

{: .warning }
> **Pre-imaging requirement:** Delete the computer object from both Active Directory and MECM before PXE booting to ensure standard unknown computer collection variables are prompted correctly.

## Custom Unattend XML Package (`YOUR_XML_PACKAGE_ID`)

Bypasses wireless setup screens during the OOBE phase.

```xml
<?xml version="1.0" encoding="utf-8"?>
<unattend xmlns="urn:schemas-microsoft-com:unattend">
    <settings pass="oobeSystem">
        <component name="Microsoft-Windows-Shell-Setup" processorArchitecture="amd64" publicKeyToken="31bf3856ad364e35" language="neutral" versionScope="nonSxS">
            <OOBE>
                <HideWirelessSetupInOOBE>true</HideWirelessSetupInOOBE>
                <NetworkLocation>Work</NetworkLocation>
                <ProtectYourPC>3</ProtectYourPC>
            </OOBE>
        </component>
    </settings>
</unattend>
```

## Set Network Location (PowerShell Step)

Add directly below the **Apply Operating System** step to assign the gateway-based Task Sequence variable:

```powershell
$TSEnv = New-Object -ComObject Microsoft.SMS.TSEnvironment
$gateway = (Get-WmiObject Win32_NetworkAdapterConfiguration | Where-Object {$_.IPEnabled -eq $true -and $_.DefaultIPGateway}).DefaultIPGateway | Select-Object -First 1

switch -Wildcard ($gateway) {
    "10.10.1.*"   { $TSEnv.Value("NetworkLocation") = "Location_A" }
    "10.20.1.*"   { $TSEnv.Value("NetworkLocation") = "Location_B" }
    "10.30.1.*"   { $TSEnv.Value("NetworkLocation") = "Location_C" }
    default       { $TSEnv.Value("NetworkLocation") = "Default" }
}
```

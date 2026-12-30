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

## Custom Unattend XML Package

The custom answer file bypasses wireless setup screens during the Out-of-Box Experience (OOBE) phase.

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

Create an MECM package containing the custom answer file. For this task sequence, the answer file is named:

```text
unattend.xml
```

Ensure the package content is distributed to the required distribution points before testing or deploying the task sequence.

### Configure the Apply Operating System Step

Configure the custom XML package directly in the **Apply Operating System** step:

1. Edit the task sequence and select **Apply Operating System**.
2. Select the option **Use an unattended or Sysprep answer file for a custom installation**.
3. Select the MECM package containing the custom answer file.
4. In the answer-file name field, specify:

   ```text
   unattend.xml
   ```

5. Confirm that `unattend.xml` exists at the expected location within the selected package source.
6. Save the task sequence.

> **Validation:** Test the task sequence on a representative system to confirm that MECM downloads the selected package and Windows Setup applies the specified answer file during installation. Do not include credentials, product keys, or other sensitive values in the answer file unless approved and protected through the applicable deployment process.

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

Write-Host "Network: $($TSEnv.Value('NetworkLocation'))"
```

## Domain Join Configuration

Remove the original **Apply Network Settings** step located below **Apply Windows Settings**.

In its place, add one **Apply Network Settings** step for each Active Directory domain that the task sequence must support. Place all domain-join steps after **Apply Windows Settings** and before the driver-package steps.

> **Important:** The `NetworkLocation` Task Sequence variable must be set before these steps run. Confirm the gateway-based **Set Network Location** PowerShell step completes successfully before testing domain joins.

### Domain Join Step Template

For each domain, add an **Apply Network Settings** step and configure the following values:

| Setting | Value |
|---|---|
| **Name** | `Join <domain-name> - <network-location>` |
| **Join a domain** | Select this option. |
| **Domain** | `<ad-domain>` |
| **Domain OU** | `<distinguished-name-of-target-ou>` |
| **Account** | `<domain>\<delegated-domain-join-account>` |
| **Password** | Use the approved delegated domain-join account credential. Do not document or hard-code the password outside approved MECM credential handling. |

> **Computers container:** If the computer object should be created in the default Active Directory **Computers** container, leave the **Domain OU** field blank. Do not enter `CN=Computers` unless the task-sequence design and MECM behavior have been specifically validated for that environment.

### Domain Join Conditions

On the **Options** tab of each domain-join step:

1. Select **Add Condition**.
2. Select **Task Sequence Variable**.
3. Configure the condition as follows:

   | Setting | Value |
   |---|---|
   | **Variable** | `NetworkLocation` |
   | **Condition** | `equals` |
   | **Value** | `<matching-network-location>` |

Each domain-join step must use the `NetworkLocation` value assigned by the gateway-based PowerShell step.

### Example Domain Join Steps

| Task Sequence Step Name | Domain | Domain OU | `NetworkLocation` Condition |
|---|---|---|---|
| `Join domain-a.example - Location_A` | `domain-a.example` | `OU=Workstations,OU=Managed Devices,DC=domain-a,DC=example` | `NetworkLocation equals Location_A` |
| `Join domain-b.example - Location_B` | `domain-b.example` | Leave blank when using the default **Computers** container. | `NetworkLocation equals Location_B` |
| `Join domain-c.example - Location_C` | `domain-c.example` | `OU=Windows 11,OU=Endpoints,DC=domain-c,DC=example` | `NetworkLocation equals Location_C` |

### Domain Join Validation

Before production use, validate that:

- Each gateway range sets the expected `NetworkLocation` value.
- Only one domain-join step runs for a given deployment.
- The delegated domain-join account has only the required permissions in the target domain and organizational unit.
- The specified OU distinguished name is correct.
- The task sequence joins the default **Computers** container when the Domain OU field is blank.
- The computer object appears in the intended Active Directory domain and OU after deployment.
- MECM and Active Directory computer-object cleanup requirements are followed before reimaging a device.

## Model-Specific Driver Package Deployment

After all conditional domain-join steps, add one **Apply Driver Package** step for each supported hardware model.

Each driver-package step must:

1. Select the correct MECM driver package for the model.
2. Use a descriptive step name.
3. Include a Windows Management Instrumentation (WMI) query condition that matches only the intended model.

> **Query validation:** Preferably, obtain the WMI query from an existing device of the same model. If an existing system is unavailable, refer to the manufacturer's documentation and validate the query during testing before broad deployment.

### Identify the Correct WMI Model Name

On a known-good system of the target model, run:

```powershell
Get-CimInstance -ClassName Win32_ComputerSystemProduct |
    Select-Object Vendor, Name, Version, IdentifyingNumber
```

Use the returned `Name` value to build the WMI condition for the task-sequence driver step.

For example, if the `Name` value begins with `Precision 7550`, use:

```sql
SELECT * FROM Win32_ComputerSystemProduct
WHERE Name LIKE 'Precision 7550%'
```

### Driver Package Step Template

| Setting | Value |
|---|---|
| **Step type** | Apply Driver Package |
| **Name** | `Apply Driver Package - <manufacturer> <model>` |
| **Driver package** | Select the MECM driver package created for the specific model and supported operating-system version. |
| **Options condition type** | Query WMI |
| **Namespace** | `root\cimv2` |
| **WMI query** | `SELECT * FROM Win32_ComputerSystemProduct WHERE Name LIKE '<model-name>%'` |

### Example Driver Package Steps

| Task Sequence Step Name | Driver Package | WMI Query |
|---|---|---|
| `Apply Driver Package - Dell Precision 7550` | `<Dell Precision 7550 Windows 11 driver package>` | `SELECT * FROM Win32_ComputerSystemProduct WHERE Name LIKE 'Precision 7550%'` |
| `Apply Driver Package - <manufacturer> <model>` | `<model-specific Windows 11 driver package>` | `SELECT * FROM Win32_ComputerSystemProduct WHERE Name LIKE '<model-name>%'` |

### Driver Package Validation

Before deploying a driver package broadly:

- Confirm the WMI query against an existing device of the intended model.
- Confirm that the query does not match an unintended model.
- Confirm the selected driver package supports the deployed Windows 11 release.
- Test deployment on at least one representative device for each supported model.
- Review `smsts.log` to confirm the expected domain-join and driver-package steps ran and nonmatching steps were skipped.


For clarity, the intended task-sequence order is:

```text
Apply Operating System
│   └── Custom installation answer file:
│       Package: <custom-unattend-xml-package>
│       File name: unattend.xml
├── Set Network Location (PowerShell)
├── Apply Windows Settings
├── Join domain-a.example - Location_A
├── Join domain-b.example - Location_B
├── Join domain-c.example - Location_C
├── Apply Driver Package - Model 1
├── Apply Driver Package - Model 2
└── Apply Driver Package - Model 3
```

Each domain-join and driver-package step runs only when its configured Task Sequence variable or WMI condition evaluates as true.

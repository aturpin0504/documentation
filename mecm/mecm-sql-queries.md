---
layout: default
title: MECM SQL Queries
parent: MECM
nav_order: 2
---

# MECM Custom SQL Queries

This page contains custom SQL queries for querying hardware specifications directly from the MECM SQL Database. Run these queries against your primary site database.

> **Scope:** Microsoft Endpoint Configuration Manager (MECM) primary site SQL database.

{: .note }
> To query disk type (SSD vs. HDD) accurately, ensure that your client Hardware Inventory is configured to collect the `MSFT_PhysicalDisk` class (configured under **Client Settings > Hardware Inventory > Set Classes**).

## Hard Drive (HDD/SSD) Inventories

Below are two options for extracting physical disk configurations from your fleet.

### Option 1: Standard Disk Model Query

A lightweight query utilizing `v_GS_DISK` to return basic drive models reported by the operating system.

```sql
SELECT DISTINCT
    sys.Name0 AS [Computer Name],
    disk.Model0 AS [Disk Model]
FROM 
    v_R_System sys
LEFT OUTER JOIN v_GS_DISK disk ON sys.ResourceID = disk.ResourceID
WHERE 
    sys.Obsolete0 = 0 
    AND sys.Active0 = 1
    AND sys.Name0 IS NOT NULL 
    AND sys.Name0 <> 'Unknown'
ORDER BY 
    sys.Name0;
```

### Option 2: Detailed Media Type & Capacity Query (Recommended)

This advanced query utilizes `v_GS_PHYSICAL_DISK` to determine physical media properties, parse bus types into SSD/HDD designations, and convert disk capacity to Gigabytes.

```sql
SELECT DISTINCT
    sys.Name0 AS [Computer Name],
    -- Actual Physical Drive Information
    disk.FriendlyName0 AS [Drive Name/Model],
    disk.Manufacturer0 AS [Actual Manufacturer],
    disk.SerialNumber0 AS [Serial Number],
    -- Identifies if the drive is an SSD, HDD, or Unspecified
    CASE disk.MediaType0
        WHEN 3 THEN 'HDD'
        WHEN 4 THEN 'SSD'
        WHEN 5 THEN 'SCM (Storage Class Memory)'
        ELSE 'Unspecified/Unknown'
    END AS [Drive Type],
    -- Converts bytes to Gigabytes (GB)
    CAST(ROUND(disk.Size0 / 1073741824.0, 2) AS DECIMAL(10, 2)) AS [Size (GB)]
FROM 
    v_R_System sys
LEFT OUTER JOIN v_GS_PHYSICAL_DISK disk ON sys.ResourceID = disk.ResourceID
WHERE 
    sys.Obsolete0 = 0 
    AND sys.Active0 = 1
    AND sys.Name0 IS NOT NULL 
    AND sys.Name0 <> 'Unknown'
ORDER BY 
    sys.Name0;
```

## Physical Memory (RAM) Inventory

This query extracts details for each individual physical memory module populated in the motherboard slots, reporting module size in both Megabytes and Gigabytes, alongside hardware serial information.

```sql
SELECT DISTINCT
    sys.Name0 AS [Computer Name],
    -- Raw Megabytes directly from MECM hardware inventory
    mem.Capacity0 AS [Capacity (MB)],
    -- Converted Gigabytes (rounded to 2 decimal places)
    CAST(ROUND(mem.Capacity0 / 1024.0, 2) AS DECIMAL(10, 2)) AS [Capacity (GB)],
    mem.Manufacturer0 AS [Memory Manufacturer],
    mem.PartNumber0 AS [Memory Model/Part Number],
    mem.DeviceLocator0 AS [Slot Label]
FROM 
    v_R_System sys
LEFT OUTER JOIN v_GS_PHYSICAL_MEMORY mem ON sys.ResourceID = mem.ResourceID
WHERE 
    sys.Obsolete0 = 0 
    AND sys.Active0 = 1
    AND sys.Name0 IS NOT NULL 
    AND sys.Name0 <> 'Unknown'
ORDER BY 
    sys.Name0, 
    mem.DeviceLocator0;
```

## Computer Model Inventory

Use these queries to identify computer manufacturers and models reported through MECM hardware inventory.

### Unique Computer Models

Returns one row per manufacturer and model combination.

```sql
SELECT DISTINCT
    Manufacturer0 AS [Manufacturer],
    Model0 AS [Model]
FROM dbo.v_GS_COMPUTER_SYSTEM
WHERE Manufacturer0 IS NOT NULL
  AND Model0 IS NOT NULL
ORDER BY
    Manufacturer0,
    Model0;
```

### Find Computers by Specific Model

Replace `SPECIFY_MODEL_NAME_HERE` with the exact model name returned by the **Unique Computer Models** query.

```sql
SELECT
    cs.Manufacturer0 AS [Manufacturer],
    cs.Model0 AS [Model],
    sys.Name0 AS [Computer Name],
    sys.User_Name0 AS [Last Logged-On User]
FROM dbo.v_GS_COMPUTER_SYSTEM AS cs
INNER JOIN dbo.v_R_System AS sys
    ON cs.ResourceID = sys.ResourceID
WHERE cs.Model0 = 'SPECIFY_MODEL_NAME_HERE'
  AND sys.Obsolete0 = 0
  AND sys.Active0 = 1
ORDER BY
    sys.Name0;
```

{: .note }
> `User_Name0` is MECM discovery or inventory data and may be blank or outdated. Do not treat it as an authoritative primary-user record.

## Operating System Deployment Cleanup Candidates

Identifies Operating System Images, Boot Images, Operating System Upgrade packages, and Task Sequences that do not appear to be referenced by another Task Sequence or deployed through an advertisement.

{: .warning }
> Treat results as **cleanup candidates only**. Before deleting any object, validate its dependencies, deployments, distribution status, recovery requirements, and planned OSD use in the MECM console.

```sql
SELECT
    Pkg.PackageID AS [Asset ID],
    Pkg.Name AS [Asset Name],
    Pkg.SourceDate AS [Last Modified],
    CASE Pkg.PackageType
        WHEN 257 THEN 'OS Image (.WIM)'
        WHEN 258 THEN 'Boot Image'
        WHEN 259 THEN 'OS Upgrade Package (Installer)'
    END AS [Asset Type],
    Pkg.PkgSourcePath AS [Details / Source Path]
FROM dbo.v_Package AS Pkg
WHERE Pkg.PackageType IN (257, 258, 259)
  AND NOT EXISTS (
      SELECT 1
      FROM dbo.v_TaskSequenceReferencesInfo AS Ref
      WHERE Ref.ReferencePackageID = Pkg.PackageID
  )
  AND NOT EXISTS (
      SELECT 1
      FROM dbo.v_Advertisement AS Adv
      WHERE Adv.PackageID = Pkg.PackageID
  )

UNION ALL

SELECT
    ts.PackageID AS [Asset ID],
    ts.Name AS [Asset Name],
    ts.SourceDate AS [Last Modified],
    'Task Sequence (Undeployed & Unreferenced)' AS [Asset Type],
    ISNULL(
        'Assigned Boot Image: ' + ts.BootImageID,
        'No Boot Image Assigned'
    ) AS [Details / Source Path]
FROM dbo.v_TaskSequencePackage AS ts
WHERE NOT EXISTS (
      SELECT 1
      FROM dbo.v_Advertisement AS Adv
      WHERE Adv.PackageID = ts.PackageID
  )
  AND NOT EXISTS (
      SELECT 1
      FROM dbo.v_TaskSequenceReferencesInfo AS Ref
      WHERE Ref.ReferencePackageID = ts.PackageID
  )
ORDER BY
    [Asset Type],
    [Asset Name];
```

{: .note }
> MECM package types `257`, `258`, and `259` are standard Configuration Manager values for OS Images, Boot Images, and Operating System Installer/Upgrade packages. They are not tied to a particular MECM site code.

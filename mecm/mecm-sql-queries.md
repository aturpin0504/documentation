---
layout: default
title: MECM SQL Queries
parent: MECM
nav_order: 2
---

# 📊 MECM Custom SQL Queries

This page contains custom SQL queries for querying hardware specifications directly from the MECM SQL Database. Run these queries against your primary site database.

{: .note }
> To query disk type (SSD vs. HDD) accurately, ensure that your client Hardware Inventory is configured to collect the `MSFT_PhysicalDisk` class (configured under **Client Settings > Hardware Inventory > Set Classes**).

---

## 💾 Hard Drive (HDD/SSD) Inventories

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

Option 2: Detailed Media Type & Capacity Query (Recommended)

This advanced query utilizes v_GS_PHYSICAL_DISK to determine physical media properties, parse bus types into SSD/HDD designations, and convert disk capacity to Gigabytes.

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

🧠 Physical Memory (RAM) Inventory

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

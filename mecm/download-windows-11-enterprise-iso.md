---
layout: default
title: Download Windows 11 Enterprise ISO
parent: MECM
nav_order: 6
---

# Download Windows 11 Enterprise ISO via Media Creation Tool

Download a Windows 11 Enterprise ISO directly using Microsoft's official Media Creation Tool (MCT) command-line switches.

> **Scope:** Windows workstation with internet access and Administrator Command Prompt.

## Procedure

1. Download Microsoft's official **Media Creation Tool**.
2. Open Command Prompt (`cmd`) as **Administrator**.
3. Run the following command:

```cmd
MediaCreationTool.exe /Eula Accept /Retail /MediaLangCode en-US /MediaArch x64 /MediaEdition Enterprise
```

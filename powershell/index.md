---
layout: default
title: PowerShell
has_children: true
nav_order: 7
permalink: /powershell/
---

# PowerShell Documentation

Operational PowerShell scripts, diagnostics, and administration utilities.

## Sections

- **[Destination Port Testing]({{ '/powershell/port-testing/' | relative_url }})** — Test TCP and UDP destination port connectivity from Windows hosts using `Test-NetConnection`, `TcpClient`, and `UdpClient`.
- **[Kiwi Syslog NG Log Reader]({{ '/powershell/kiwi-syslog-log-reader/' | relative_url }})** — Safely read the newest active Kiwi Syslog NG log file without locking it, filter by source IP, and export to CSV.
- **[Sign PowerShell Scripts]({{ '/powershell/code-signing-scripts/' | relative_url }})** — Sign `.ps1` scripts using a code signing certificate stored in the local computer's Personal store (`Cert:\LocalMachine\My`).

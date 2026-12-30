---
layout: default
title: Destination Port Testing
parent: PowerShell
nav_order: 1
permalink: /powershell/port-testing/
---

# Destination Port Testing

Use these PowerShell checks to test whether a destination TCP or UDP port is reachable from a Windows host.

> **RHEL / Linux:** For destination port testing on RHEL hosts with `nc`, see [Network Fundamentals]({{ '/rhel/quick-reference/network-fundamentals/' | relative_url }}).

---

## TCP Port Testing

`Test-NetConnection` tests **TCP** connectivity using a standard TCP three-way handshake. It does **not** test UDP ports.

### Standard Check (`Test-NetConnection`)

```powershell
# Interactive output (shows TcpTestSucceeded, RemoteAddress, InterfaceAlias, SourceAddress)
Test-NetConnection -ComputerName <hostname-or-ip> -Port <tcp-port>

# Boolean-only output for scripts (returns $true or $false)
Test-NetConnection -ComputerName <hostname-or-ip> -Port <tcp-port> -InformationLevel Quiet
```

Test multiple TCP ports against one host:

```powershell
$Target = "<hostname-or-ip>"
$Ports  = 80, 443, 389, 636, 3268, 3269

foreach ($Port in $Ports) {
    $ok = Test-NetConnection -ComputerName $Target -Port $Port -InformationLevel Quiet -WarningAction SilentlyContinue
    [PSCustomObject]@{
        Target = $Target
        Port   = $Port
        Open   = $ok
    }
}
```

### Fast Timeout Check (`TcpClient`)

`Test-NetConnection` uses the OS TCP retry timeout (~21 seconds on a dropped packet). When scanning several ports or hosts, use `System.Net.Sockets.TcpClient` with an explicit millisecond timeout:

```powershell
function Test-TcpPort {
    param(
        [Parameter(Mandatory)][string]$ComputerName,
        [Parameter(Mandatory)][int]$Port,
        [int]$TimeoutMs = 2000
    )

    $client = New-Object System.Net.Sockets.TcpClient
    try {
        $async = $client.BeginConnect($ComputerName, $Port, $null, $null)
        if (-not $async.AsyncWaitHandle.WaitOne($TimeoutMs, $false)) {
            return [PSCustomObject]@{ ComputerName = $ComputerName; Port = $Port; Status = "TimedOut" }
        }
        $client.EndConnect($async)
        return [PSCustomObject]@{ ComputerName = $ComputerName; Port = $Port; Status = "Open" }
    } catch {
        return [PSCustomObject]@{ ComputerName = $ComputerName; Port = $Port; Status = "ClosedOrRefused" }
    } finally {
        $client.Close()
    }
}

Test-TcpPort -ComputerName "<hostname-or-ip>" -Port 443
```

### Interpreting TCP Results

- **Open (`TcpTestSucceeded : True`):** The destination accepted the TCP handshake. This confirms network/firewall reachability and a listening socket, not application-layer health or TLS/auth validity.
- **Closed / Refused:** The host is reachable, but no process is listening on that port (TCP `RST` received).
- **Timed Out:** A firewall dropped the packet, routing failed, or the target host is down.

---

## UDP Port Testing

UDP is connectionless and has no handshake. Calling `UdpClient.Connect()` and `UdpClient.Send()` alone only transmits a datagram and returns immediately—it will appear to succeed even if the host is offline or the port is closed.

On Windows, an ICMP **Port Unreachable** response from a closed port is only surfaced when you call `Receive()` (with a timeout).

### UDP Probe with `UdpClient`

```powershell
function Test-UdpPort {
    param(
        [Parameter(Mandatory)][string]$ComputerName,
        [Parameter(Mandatory)][int]$Port,
        [int]$TimeoutMs = 2000,
        [string]$Payload = "test"
    )

    $udp = New-Object System.Net.Sockets.UdpClient
    $udp.Client.ReceiveTimeout = $TimeoutMs
    try {
        $udp.Connect($ComputerName, $Port)
        $bytes = [System.Text.Encoding]::ASCII.GetBytes($Payload)
        [void]$udp.Send($bytes, $bytes.Length)

        $remote = New-Object System.Net.IPEndPoint([System.Net.IPAddress]::Any, 0)
        $reply  = $udp.Receive([ref]$remote)
        return [PSCustomObject]@{
            ComputerName = $ComputerName
            Port         = $Port
            Status       = "Open (reply received: $($reply.Length) bytes)"
        }
    } catch [System.Net.Sockets.SocketException] {
        if ($_.Exception.SocketErrorCode -eq 'TimedOut') {
            return [PSCustomObject]@{
                ComputerName = $ComputerName
                Port         = $Port
                Status       = "OpenOrFiltered (no reply within ${TimeoutMs}ms)"
            }
        }
        return [PSCustomObject]@{
            ComputerName = $ComputerName
            Port         = $Port
            Status       = "Closed ($($_.Exception.SocketErrorCode))"
        }
    } finally {
        $udp.Close()
    }
}

Test-UdpPort -ComputerName "<hostname-or-ip>" -Port 161
```

### Interpreting UDP Results

- **Open (reply received):** Definitive proof that the port is open and the service responded.
- **OpenOrFiltered (`TimedOut`):** Either the port is open and the service ignored the generic `"test"` payload (for example, SNMP on `161/udp` drops non-SNMP packets), **or** a firewall silently dropped the packet.
- **Closed (`ConnectionReset`):** The target or an intermediate device returned ICMP *Port Unreachable*, meaning no service is listening.

### Protocol-Specific UDP Verification

When a firewall silently drops closed ports, send a valid protocol request to confirm a UDP service is actually listening:

| Service | Port | PowerShell / Windows Check |
|---|---|---|
| **DNS** | `53/udp` | `Resolve-DnsName -Name "<record>" -Server "<dns-ip>" -DnsOnly` |
| **NTP** | `123/udp` | `w32tm /stripchart /computer:<ntp-host> /samples:3 /dataonly` |
| **SNMP** | `161/udp` | Use an approved SNMP query tool (such as `snmpget` / `snmpwalk`) with the configured community string or SNMPv3 credentials. |

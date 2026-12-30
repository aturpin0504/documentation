---
layout: default
title: Network Fundamentals
parent: Quick Reference
grand_parent: RHEL
nav_order: 14
---

# Network Fundamentals

Network inspection, NetworkManager configuration, routing, hostname, and DNS basics.

> **Scope:** RHEL 8–10 systems.  
> **Administrative workflow:** Run configuration changes from the root shell after `sudo -i`.  
> **Environment:** Managed hosts use internal services and Satellite. Do not assume direct internet access.

## IP Address Types

| Type | Example |
|---|---|
| IPv4 | `192.168.10.100` |
| IPv6 | `2001:db8::10` |
| IPv6 link-local | `fe80::/10` |
| IPv6 unique local address (ULA) | `fc00::/7` |
| Private IPv4 | `10.0.0.0/8`, `172.16.0.0/12`, `192.168.0.0/16` |

## Network Validation

| Task | Command |
|---|---|
| Show all IP addresses | `ip addr show` |
| Show addresses for one interface | `ip addr show dev <interface>` |
| Show link state / link statistics | `ip link show`; `ip -s link show dev <interface>` |
| Show routing table | `ip route show` |
| Check route to a destination | `ip route get <destination-ip-or-hostname>` |
| Test ICMP reachability | `ping -c 4 <internal-ip-or-hostname>` |
| Show listening sockets with owning processes | `ss -tulpn` |
| Show all active and listening sockets | `ss -tupan` |

A socket is a network endpoint identified by protocol, address, port, and state.

| `ss` option | Description |
|---|---|
| `-t` / `-u` | TCP / UDP sockets. |
| `-l` / `-a` | Listening only / listening and active sockets. |
| `-n` | Do not resolve names or service ports. |
| `-p` | Show owning processes. |

> Use `ss -tulpn` to confirm a service is listening; use `ss -tupan` to investigate active client connections. Do not use `ifconfig`; use `ip` and `nmcli`.

## Test Destination Ports with `nc`

Use `nc` to test whether the host can establish a connection to a destination TCP port.

```bash
command -v nc

nc -z -v -w 5 <hostname-or-ip> <tcp-port>
nc -4 -z -v -w 5 <hostname> <tcp-port>
nc -6 -z -v -w 5 <hostname> <tcp-port>

# Example internal HTTPS service
nc -z -v -w 5 <internal-hostname> 443

# UDP probe
nc -u -z -v -w 5 <hostname-or-ip> <udp-port>
```

| Option | Purpose |
|---|---|
| `-z` | Zero-I/O mode; test connection without application data. |
| `-v` | Display results. |
| `-w <seconds>` | Connection timeout. |
| `-4` / `-6` | Force IPv4 / IPv6. |

> **TCP results:** Success confirms a connection was accepted at that time. `Connection refused` commonly means the destination is reachable but no service listens on that port. A timeout can indicate firewall, routing, host-reachability, or service issues. TCP success does not validate the application protocol, certificate, authentication, or application health.
>
> **UDP:** UDP has no connection handshake; an apparently successful probe does **not** reliably prove a service is listening. Use application-specific testing or approved monitoring.
>
> If `nc` is unavailable, check approved repository availability:
>
> ```bash
> dnf provides '*/nc'
> ```

## Packet Capture with `tcpdump`

`tcpdump` is not a shell built-in and may not be installed on minimal or STIG-hardened hosts. Check availability and install from approved Satellite repositories if needed:

```bash
command -v tcpdump || dnf install -y tcpdump
```

Run `tcpdump` from a root shell (`sudo -i`) and use `-nn` so addresses and ports are not DNS/service-resolved during capture.

```bash
# List available capture interfaces
tcpdump -D

# Capture 20 packets on a specific interface without name resolution
tcpdump -i <interface> -nn -c 20

# Filter by host and port (example: LDAP/LDAPS traffic)
tcpdump -i <interface> -nn host <ip-or-hostname> and port 636

# Exclude your own SSH session when capturing remotely
tcpdump -i <interface> -nn -c 50 'not port 22'

# Write a capture file for analysis (for example, in Wireshark) and read it back
tcpdump -i <interface> -nn -s 0 -w /tmp/capture.pcap host <ip-or-hostname>
tcpdump -nn -r /tmp/capture.pcap
```

| Option | Purpose |
|---|---|
| `-i <interface>` / `-i any` | Capture on a specific interface or all interfaces. |
| `-nn` | Disable hostname and port-name resolution. |
| `-c <count>` | Stop after capturing `<count>` packets. |
| `-s 0` | Capture full packets without truncation. |
| `-w <file>` / `-r <file>` | Write raw packets to a `.pcap` file / read from a `.pcap` file. |
| `-v` / `-vv` | Increase packet decode verbosity. |

{: .warning }
> Remove temporary `.pcap` files (such as `/tmp/capture.pcap`) after troubleshooting so packet captures containing sensitive metadata or payloads are not left on disk.

## NetworkManager (`nmcli`)

NetworkManager manages connection profiles. A connection-profile name is not necessarily the interface name.

| Task | Command |
|---|---|
| Check NetworkManager service status | `systemctl status NetworkManager` |
| List connection profiles | `nmcli connection show` |
| Show device status | `nmcli device status` |
| Inspect a connection profile | `nmcli connection show "<connection-name>"` |
| Inspect a network device | `nmcli device show <interface>` |
| Reapply supported profile changes | `nmcli device reapply <interface>` |

## Configure Static IPv4

Use the profile name returned by `nmcli connection show`.

```bash
# Set static IPv4 parameters and reactivate the connection
nmcli connection modify "<connection-name>" \
  ipv4.method manual \
  ipv4.addresses <ip-address>/<prefix> \
  ipv4.gateway <gateway> \
  ipv4.dns "<dns-server-1> <dns-server-2>" \
  ipv4.dns-search "<dns-search-domain>"

nmcli connection up "<connection-name>"
```

Example:

```bash
# Example static IPv4 configuration
nmcli connection modify "Internal-LAN" \
  ipv4.method manual \
  ipv4.addresses 10.0.0.50/24 \
  ipv4.gateway 10.0.0.1 \
  ipv4.dns "10.0.0.10 10.0.0.11" \
  ipv4.dns-search "example.internal"

nmcli connection up "Internal-LAN"
```

Add or remove DNS servers without replacing the current list:

```bash
# Add or remove a DNS server entry
nmcli connection modify "<connection-name>" +ipv4.dns <dns-server>
nmcli connection modify "<connection-name>" -ipv4.dns <dns-server>
```

{: .warning }
> Activating a profile after an IP, gateway, VLAN, or DNS change can interrupt SSH. Use out-of-band console access for remote-host network changes.

## DNS and Hostname

```bash
hostnamectl set-hostname <host>.<domain>
hostnamectl status

nmcli -f IP4.DNS,IP4.DOMAIN,IP6.DNS,IP6.DOMAIN device show <interface>
cat /etc/resolv.conf

vi /etc/hosts
getent hosts <hostname>

# If bind-utils is installed
host <hostname>
```

`/etc/hosts` format:

```text
IP_ADDRESS FQDN ALIAS
10.0.0.10 server1.example.internal server1
```

{: .important }
> glibc supports a maximum of three `nameserver` entries in `/etc/resolv.conf`; additional entries can be ignored.

{: .warning }
> Do not edit `/etc/resolv.conf` directly when NetworkManager manages DNS. Set DNS servers and search domains through `nmcli connection modify`.

## Network Configuration Files

| Location | Purpose |
|---|---|
| `/etc/NetworkManager/system-connections/` | NetworkManager keyfiles. |
| `/etc/hostname` | Persistent hostname. |
| `/etc/hosts` | Static hostname-to-IP mappings. |
| `/etc/resolv.conf` | Resolver configuration, typically NetworkManager-managed. |
| `/etc/nsswitch.conf` | Name-service lookup order. |
| `/etc/sysconfig/network-scripts/` | Legacy `ifcfg` profiles on some RHEL 8 systems; unsupported by NetworkManager on RHEL 10. |

## Troubleshooting

| Check | Command |
|---|---|
| Interface addresses and link state | `ip addr show dev <interface>`; `ip link show dev <interface>` |
| Device and active profile status | `nmcli device status`; `nmcli connection show --active` |
| Routing table and path to destination | `ip route show`; `ip route get <destination-ip>` |
| Interface DNS settings | `nmcli -f IP4.DNS,IP4.DOMAIN device show <interface>` |
| Hostname resolution | `getent hosts <hostname>` |
| Listening sockets | `ss -tulpn` |
| Recent NetworkManager logs | `journalctl -u NetworkManager -b --no-pager -n 100` |

## Important Tips

- Use meaningful NetworkManager profile names and CIDR notation, such as `/24`.
- Test internal gateway, DNS, Satellite, and application connectivity; do not assume internet access.
- Use `ip route get <destination>` to identify the selected route and source address.
- Use `getent hosts` to test the configured NSS name-resolution path.
- Keep DNS compatible with Active Directory requirements on realm-joined systems.
- Use console access for remote IP, route, VLAN, or gateway changes.
- Install optional tools, including `bind-utils`, only from approved Satellite repositories.

## References

| Topic | Reference |
|---|---|
| Configuring and managing networking | [Red Hat Enterprise Linux 10: Configuring and managing networking](https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/10/html/configuring_and_managing_networking/) |
| Configuring an Ethernet connection | [Red Hat Enterprise Linux 10: Configuring an Ethernet connection](https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/10/html/configuring_and_managing_networking/configuring-an-ethernet-connection) |
| IP routing and link configuration | `man ip` |
| Socket statistics | `man ss` |
| Packet capture | `man tcpdump` |
| NetworkManager CLI | `man nmcli` |
| Hostname configuration | `man hostnamectl` |
| Resolver configuration | `man resolv.conf` |
| Name Service Switch | `man nsswitch.conf` |
| Static host table | `man hosts` |
| DNS lookup utility | `man host` |

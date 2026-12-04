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
>
> **Administrative workflow:** Run configuration changes from the root shell after `sudo -i`.
>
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

```bash
# Show IP addresses
ip addr show
ip addr show dev <interface>

# Show link state and statistics
ip link show
ip -s link show dev <interface>

# Show routing table
ip route show

# Show the route selected for a destination
ip route get <destination-ip-or-hostname>

# Test connectivity to an approved internal gateway, DNS server, or application
ping -c 4 <internal-ip-or-hostname>

# Show listening TCP and UDP sockets with owning processes
ss -tulpn

# Show active and listening TCP and UDP sockets
ss -tupan
```

## Test Destination Ports with `nc`

Use `nc` to test whether this host can establish a connection to a specific destination TCP port.

```bash
# Confirm that nc is installed
command -v nc

# Test one destination TCP port
nc -z -v -w 5 <hostname-or-ip> <tcp-port>

# Force IPv4 or IPv6
nc -4 -z -v -w 5 <hostname> <tcp-port>
nc -6 -z -v -w 5 <hostname> <tcp-port>
```

Example:

```bash
# Test connectivity to an internal web service
nc -z -v -w 5 <internal-hostname> 443
```

| Option | Purpose |
|---|---|
| `-z` | Zero-I/O mode; test the connection without sending application data. |
| `-v` | Display connection results. |
| `-w <seconds>` | Set the connection timeout. |
| `-4` | Force IPv4. |
| `-6` | Force IPv6. |

> **Result interpretation:**
>
> - A successful result confirms that a TCP connection was accepted from this host at that time.
> - `Connection refused` commonly indicates that the destination is reachable but no service is listening on that TCP port.
> - A timeout can indicate a firewall block, routing issue, unreachable host, or an unresponsive service.
> - A successful TCP connection does not confirm that the application protocol, certificate, authentication, or application health is valid.

### UDP Port Checks

`nc` can send a UDP probe, but UDP has no connection handshake. A successful UDP result does **not** reliably prove that a service is listening.

```bash
nc -u -z -v -w 5 <hostname-or-ip> <udp-port>
```

Use application-specific testing or an approved monitoring method when validating UDP services.

> **Note:** If `nc` is unavailable, verify whether the approved package is available through Satellite:
>
> ```bash
> dnf provides '*/nc'
> ```

A socket is a network communication endpoint identified by protocol, address, port, and state.

| `ss` Option | Description |
|---|---|
| `-t` | Show TCP sockets. |
| `-u` | Show UDP sockets. |
| `-l` | Show listening sockets only. |
| `-a` | Show listening and active sockets. |
| `-n` | Do not resolve names or service ports. |
| `-p` | Show owning process information. |

> **Note:** Use `ss -tulpn` to confirm a service is listening. Use `ss -tupan` when investigating active client connections.
>
> Do not use `ifconfig`; use `ip` and `nmcli`.

## NetworkManager (`nmcli`)

NetworkManager manages connection profiles. A **connection profile name** is not always the same as the network interface name.

```bash
# Check NetworkManager status
systemctl status NetworkManager

# List connection profiles
nmcli connection show

# List device status
nmcli device status

# Show settings for a connection profile
nmcli connection show "<connection-name>"

# Show runtime settings for an interface
nmcli device show <interface>

# Reapply supported profile changes to an active device
nmcli device reapply <interface>
```

## Configure Static IPv4 Addressing

Use the connection profile name from `nmcli connection show`.

```bash
# Configure address, gateway, DNS servers, and DNS search domain
nmcli connection modify "<connection-name>" \
  ipv4.method manual \
  ipv4.addresses <ip-address>/<prefix> \
  ipv4.gateway <gateway> \
  ipv4.dns "<dns-server-1> <dns-server-2>" \
  ipv4.dns-search "<dns-search-domain>"

# Activate the updated profile
nmcli connection up "<connection-name>"
```

Examples:

```bash
nmcli connection modify "Internal-LAN" \
  ipv4.method manual \
  ipv4.addresses 10.0.0.50/24 \
  ipv4.gateway 10.0.0.1 \
  ipv4.dns "10.0.0.10 10.0.0.11" \
  ipv4.dns-search "example.internal"

nmcli connection up "Internal-LAN"
```

Add or remove a DNS server without replacing the existing list:

```bash
nmcli connection modify "<connection-name>" +ipv4.dns <dns-server>
nmcli connection modify "<connection-name>" -ipv4.dns <dns-server>
```

{: .warning }
> Activating a profile after an IP, gateway, VLAN, or DNS change can interrupt the current SSH session. Use out-of-band console access when changing remote-host networking.

## DNS and Hostname

```bash
# Set and display the hostname
hostnamectl set-hostname <host>.<domain>
hostnamectl status

# Show configured DNS servers and search domains
nmcli -f IP4.DNS,IP4.DOMAIN,IP6.DNS,IP6.DOMAIN device show <interface>

# View resolver configuration
cat /etc/resolv.conf

# Edit static host mappings
vi /etc/hosts

# Test name resolution through NSS
getent hosts <hostname>

# Query DNS directly, if bind-utils is installed
host <hostname>
```

`/etc/hosts` format:

```text
IP_ADDRESS FQDN ALIAS
10.0.0.10 server1.example.internal server1
```

{: .important }
> glibc supports a maximum of three `nameserver` entries in `/etc/resolv.conf`. Additional entries can be ignored.

{: .warning }
> Do not edit `/etc/resolv.conf` directly when NetworkManager manages DNS. Use `nmcli connection modify` to set DNS servers and search domains.

## Network Configuration Files

| Location | Purpose |
|---|---|
| `/etc/NetworkManager/system-connections/` | NetworkManager keyfiles. |
| `/etc/hostname` | Persistent system hostname. |
| `/etc/hosts` | Static hostname-to-IP mappings. |
| `/etc/resolv.conf` | Resolver configuration, typically managed by NetworkManager. |
| `/etc/nsswitch.conf` | Name-service lookup order. |
| `/etc/sysconfig/network-scripts/` | Legacy `ifcfg` profiles on some RHEL 8 systems; not supported by NetworkManager on RHEL 10. |

## Troubleshooting Sequence

```bash
# Check interface and address state
ip addr show dev <interface>
ip link show dev <interface>

# Check active NetworkManager profile
nmcli device status
nmcli connection show --active

# Check routes and selected path
ip route show
ip route get <destination-ip>

# Check DNS configuration and name resolution
nmcli -f IP4.DNS,IP4.DOMAIN device show <interface>
getent hosts <hostname>

# Check listening ports
ss -tulpn

# Review NetworkManager logs
journalctl -u NetworkManager -b --no-pager -n 100
```

## Important Tips

- Use meaningful NetworkManager connection-profile names.
- Use CIDR notation, such as `/24`, for IPv4 and IPv6 addresses.
- Test internal gateway, DNS, Satellite, and application connectivity; do not assume public internet access.
- Use `ip route get <destination>` to identify the selected route and source address.
- Use `getent hosts` to test the configured NSS name-resolution path.
- Keep DNS configuration compatible with Active Directory requirements on realm-joined systems.
- Use console access for remote IP, route, VLAN, or gateway changes.
- Install optional tools such as `bind-utils` only from approved Satellite repositories.

## References

- [Red Hat Enterprise Linux 10: Configuring and managing networking](https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/10/html/configuring_and_managing_networking/)
- [Red Hat Enterprise Linux 10: Configuring an Ethernet connection](https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/10/html/configuring_and_managing_networking/configuring-an-ethernet-connection)
- `man ip`
- `man ss`
- `man nmcli`
- `man hostnamectl`
- `man resolv.conf`
- `man nsswitch.conf`
- `man hosts`
- `man host`

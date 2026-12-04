---
layout: default
title: firewalld
parent: Quick Reference
grand_parent: RHEL
nav_order: 16
---

# firewalld Management

Manage host firewall zones, services, ports, sources, and custom service definitions.

> **Scope:** RHEL 8–10 systems.
>
> **Administrative workflow:** Run firewall changes from the root shell after `sudo -i`.

## firewalld and systemd Services

A **systemd service** is a running process, such as `httpd` or `sshd`.

A **firewalld service** is a named firewall rule template that defines ports, protocols, and optional modules for an application.

| Location | Purpose |
|---|---|
| `/usr/lib/firewalld/services/` | RPM-provided service definitions; do not edit directly. |
| `/etc/firewalld/services/` | Locally created or overridden service definitions. |

Example:

```bash
# Install and start Apache
dnf install -y httpd
systemctl enable --now httpd

# Allow HTTP permanently
firewall-cmd --permanent --add-service=http
firewall-cmd --reload
```

## Runtime and Permanent Configuration

| Configuration | Behavior |
|---|---|
| Runtime | Active immediately; lost after `firewall-cmd --reload` or firewalld restart. |
| Permanent | Saved configuration; applied to runtime with `firewall-cmd --reload`. |

> **Recommendation:** Use `--permanent`, then run `firewall-cmd --reload`.

## Zones

Zones apply firewall rules to incoming traffic based on source networks, network interfaces, or the default zone.

For ordinary host-input traffic, zone selection generally follows this order:

1. **Source IP address or network** assigned to a zone.
2. **Network interface** assigned to a zone.
3. **Default zone** for traffic that does not match a source or interface assignment.

> **Note:** Firewalld policies and zone targets can add behavior beyond this basic model. Avoid overlapping source- and interface-based zone assignments unless they are deliberate and tested.

```bash
# List zones and show the default zone
firewall-cmd --get-zones
firewall-cmd --get-default-zone

# Show active zones, interfaces, and sources
firewall-cmd --get-active-zones

# Inspect zone configuration
firewall-cmd --list-all
firewall-cmd --zone=<zone> --list-all
firewall-cmd --list-all-zones

# Set the default zone
firewall-cmd --set-default-zone=<zone>
```

> **Default-zone impact:** Setting the default zone changes the zone used by connections and interfaces that currently use the default zone. New unassigned NetworkManager connections also use the new default zone.
>
> Interfaces with an explicit NetworkManager `connection.zone` assignment are not changed.
>
> **Caution:** Before changing the default zone to `drop`, `block`, or another restrictive zone, confirm SSH and other required access is allowed in that zone or explicitly assign the management connection to an approved zone.

### Determine Zone Assignment

Check whether the active NetworkManager connection profile uses an explicit firewall zone or the system default zone.

```bash
# Identify the active connection profile and interface
nmcli connection show --active

# Check the connection profile's explicit zone setting
nmcli -f connection.id,connection.interface-name,connection.zone \
  connection show "<connection-name>"

# Check the interface's active firewalld zone
firewall-cmd --get-zone-of-interface=<interface>

# Check the default zone
firewall-cmd --get-default-zone
```

| `connection.zone` Value | Meaning |
|---|---|
| Zone name, such as `public`, `internal`, or `drop` | The connection profile is explicitly assigned to that zone. |
| Empty or `--` | The profile has no explicit zone and uses the current default zone. |

> **Note:** Explicitly assigning `connection.zone` is optional for a simple single-interface server. It is useful when firewall behavior must remain unchanged if the system default zone changes.

## Services and Ports

Prefer a predefined firewalld service when one exists.

```bash
# List available services
firewall-cmd --get-services

# Show enabled services in the default zone
firewall-cmd --list-services

# Show ports and protocols defined by a service
firewall-cmd --info-service=http

# Add or remove a service in a specific zone
firewall-cmd --permanent --zone=<zone> --add-service=<service>
firewall-cmd --permanent --zone=<zone> --remove-service=<service>

# Add or remove an individual port
firewall-cmd --permanent --zone=<zone> --add-port=8080/tcp
firewall-cmd --permanent --zone=<zone> --remove-port=8080/tcp

# Apply permanent changes
firewall-cmd --reload
```

Verify:

```bash
firewall-cmd --zone=<zone> --list-services
firewall-cmd --zone=<zone> --list-ports
```

## Custom Firewalld Services

Create a custom service when an application uses nonstandard ports or multiple ports that should be managed as one named rule.

```bash
# Create the permanent service definition
firewall-cmd --permanent --new-service=myapp

# Set service metadata
firewall-cmd --permanent --service=myapp \
  --set-description="Allows My Application traffic."

# Add application ports
firewall-cmd --permanent --service=myapp --add-port=8443/tcp
firewall-cmd --permanent --service=myapp --add-port=8444/tcp
firewall-cmd --permanent --service=myapp --add-port=5353/udp

# Load the service definition and enable it in a zone
firewall-cmd --reload
firewall-cmd --permanent --zone=public --add-service=myapp
firewall-cmd --reload
```

Verify:

```bash
firewall-cmd --info-service=myapp
firewall-cmd --zone=public --list-services
```

Remove a custom service:

```bash
# Remove from every zone where enabled
firewall-cmd --permanent --zone=public --remove-service=myapp

# Delete the definition
firewall-cmd --permanent --delete-service=myapp
firewall-cmd --reload
```

> **Note:** Creating a custom service does not open its ports. Add the service to the intended zone after creating it.

## Interfaces and Source Networks

Use NetworkManager to persistently assign a network interface to a firewall zone.

```bash
# Assign a NetworkManager connection profile to a zone
nmcli connection modify "<connection-name>" connection.zone <zone>
nmcli connection up "<connection-name>"

# Assign a source network to a zone
firewall-cmd --permanent --zone=internal --add-source=192.168.1.0/24

# Remove a source network from a zone
firewall-cmd --permanent --zone=internal --remove-source=192.168.1.0/24

# Apply permanent firewalld changes
firewall-cmd --reload

# Verify active zones
firewall-cmd --get-active-zones
```

{: .warning }
> Changing the active connection profile can interrupt the current SSH session. Use console access or retain a separate administrative session when changing interface-zone assignments.

## ICMP Exceptions in the `drop` Zone

The `drop` zone drops unmatched traffic, including ICMP.

Allow selected ICMP types with ICMP block inversion:

```bash
# Confirm supported ICMP type
firewall-cmd --info-icmptype=echo-request

# Enable inversion and allow ping requests
firewall-cmd --permanent --zone=drop --add-icmp-block-inversion
firewall-cmd --permanent --zone=drop --add-icmp-block=echo-request
firewall-cmd --reload
```

Verify:

```bash
firewall-cmd --zone=drop --query-icmp-block-inversion
firewall-cmd --zone=drop --list-icmp-blocks
```

To allow all ICMP for one protocol:

```bash
# IPv4 ICMP
firewall-cmd --permanent --zone=drop --add-protocol=icmp

# IPv6 ICMP
firewall-cmd --permanent --zone=drop --add-protocol=ipv6-icmp

firewall-cmd --reload
```

{: .warning }
> With ICMP block inversion enabled, `--add-icmp-block=<type>` identifies an ICMP type to allow rather than block.
>
> Do not broadly block ICMPv6 without validating IPv6 behavior. IPv6 requires ICMPv6 for functions beyond ping.

## Troubleshooting

```bash
# Check service status
systemctl status firewalld

# Show active zones and rules
firewall-cmd --get-active-zones
firewall-cmd --list-all-zones

# Check a service or port
firewall-cmd --zone=<zone> --query-service=<service>
firewall-cmd --zone=<zone> --query-port=8080/tcp

# Confirm the local service is listening
ss -ltnp '( sport = :8080 )'

# Review firewalld logs
journalctl -u firewalld -b --no-pager -n 100
```

## Important Tips

- Use `--permanent` followed by `firewall-cmd --reload` for persistent changes.
- Prefer named firewalld services over individual port rules.
- Use custom services for internally developed or multi-port applications.
- Do not modify files under `/usr/lib/firewalld/services/`.
- Verify the active zone before adding a service or port.
- Use NetworkManager connection profiles for persistent interface-zone assignment.
- Test firewall changes from a separate session before ending remote access.
- Use source-based zone assignment only when it matches the approved network-security design.

## References

- [Red Hat Enterprise Linux 10: Using and configuring firewalld](https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/10/html/configuring_firewalls_and_packet_filters/using-and-configuring-firewalld)
- `man firewall-cmd`
- `man firewalld`
- `man firewalld.zone`
- `man firewalld.service`
- `man nmcli`

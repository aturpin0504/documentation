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
> **Administrative workflow:** Run firewall changes from the root shell after `sudo -i`.

## firewalld Services and systemd Services

A **systemd service** is a running process, such as `httpd` or `sshd`. A **firewalld service** is a named firewall-rule template defining ports, protocols, and optional modules.

| Location | Purpose |
|---|---|
| `/usr/lib/firewalld/services/` | RPM-provided service definitions; do not edit. |
| `/etc/firewalld/services/` | Local service definitions and overrides. |

```bash
# Install and start the service
dnf install -y httpd
systemctl enable --now httpd

# Allow HTTP traffic permanently and reload firewalld
firewall-cmd --permanent --add-service=http
firewall-cmd --reload
```

## Runtime and Permanent Configuration

| Configuration | Behavior |
|---|---|
| Runtime | Active immediately; lost after `firewall-cmd --reload` or firewalld restart. |
| Permanent | Saved configuration; apply with `firewall-cmd --reload`. |

> **Recommendation:** Use `--permanent`, then `firewall-cmd --reload`.

## Zones

Zones apply incoming-traffic rules by source network, interface, or default zone. Ordinary host-input traffic generally uses this order:

1. Source IP address or network assigned to a zone.
2. Interface assigned to a zone.
3. Default zone when neither matches.

> Firewalld policies and zone targets can add behavior beyond this model. Avoid overlapping source and interface assignments unless deliberate and tested.

| Task | Command |
|---|---|
| List available zones | `firewall-cmd --get-zones` |
| Show default zone | `firewall-cmd --get-default-zone` |
| Show active zones | `firewall-cmd --get-active-zones` |
| Inspect default zone rules | `firewall-cmd --list-all` |
| Inspect a specific zone | `firewall-cmd --zone=<zone> --list-all` |
| Inspect all zones | `firewall-cmd --list-all-zones` |
| Change default zone | `firewall-cmd --set-default-zone=<zone>` |

> **Default-zone impact:** Changing the default zone affects connections and interfaces using that default, including new unassigned NetworkManager connections. Profiles with explicit `connection.zone` assignments are unchanged.
>
> **Caution:** Before setting a restrictive default such as `drop` or `block`, confirm SSH and other required access is allowed or explicitly assign the management connection to an approved zone.

### Determine Zone Assignment

```bash
# Active profile and interface
nmcli connection show --active

# Explicit profile zone
nmcli -f connection.id,connection.interface-name,connection.zone \
  connection show "<connection-name>"

# Active interface zone and system default
firewall-cmd --get-zone-of-interface=<interface>
firewall-cmd --get-default-zone
```

| `connection.zone` | Meaning |
|---|---|
| Zone name, such as `public`, `internal`, or `drop` | Profile explicitly uses that zone. |
| Empty or `--` | No explicit zone; uses current default zone. |

> Explicit `connection.zone` assignment is optional for simple single-interface servers but preserves firewall behavior when the default zone changes.

## Services and Ports

Prefer predefined firewalld services when available.

| Task | Command |
|---|---|
| List available predefined services | `firewall-cmd --get-services` |
| List enabled services in default zone | `firewall-cmd --list-services` |
| Inspect a service definition | `firewall-cmd --info-service=<service>` |
| Add a service permanently | `firewall-cmd --permanent --zone=<zone> --add-service=<service>` |
| Remove a service permanently | `firewall-cmd --permanent --zone=<zone> --remove-service=<service>` |
| Add a port permanently | `firewall-cmd --permanent --zone=<zone> --add-port=<port>/<protocol>` |
| Remove a port permanently | `firewall-cmd --permanent --zone=<zone> --remove-port=<port>/<protocol>` |
| Apply permanent changes | `firewall-cmd --reload` |
| Verify zone services / ports | `firewall-cmd --zone=<zone> --list-services`; `firewall-cmd --zone=<zone> --list-ports` |

Example:

```bash
firewall-cmd --info-service=http
firewall-cmd --permanent --zone=public --add-port=8080/tcp
firewall-cmd --reload
```

## Custom Firewalld Services

Use a custom service for nonstandard or multi-port applications.

```bash
# Create and describe the definition
firewall-cmd --permanent --new-service=myapp
firewall-cmd --permanent --service=myapp \
  --set-description="Allows My Application traffic."

# Add ports
firewall-cmd --permanent --service=myapp --add-port=8443/tcp
firewall-cmd --permanent --service=myapp --add-port=8444/tcp
firewall-cmd --permanent --service=myapp --add-port=5353/udp

# Load and enable in a zone
firewall-cmd --reload
firewall-cmd --permanent --zone=public --add-service=myapp
firewall-cmd --reload

# Verify
firewall-cmd --info-service=myapp
firewall-cmd --zone=public --list-services
```

Remove the service from all zones where enabled, then remove its definition:

```bash
# Remove custom service from zone, delete definition, and reload
firewall-cmd --permanent --zone=public --remove-service=myapp
firewall-cmd --permanent --delete-service=myapp
firewall-cmd --reload
```

> Creating a custom service does not open its ports. Add it to the intended zone after creation.

## Interfaces and Source Networks

Use NetworkManager for persistent interface-zone assignments.

```bash
# Assign profile to a zone
nmcli connection modify "<connection-name>" connection.zone <zone>
nmcli connection up "<connection-name>"

# Assign or remove a source network
firewall-cmd --permanent --zone=internal --add-source=192.168.1.0/24
firewall-cmd --permanent --zone=internal --remove-source=192.168.1.0/24

# Reload and verify active zones
firewall-cmd --reload
firewall-cmd --get-active-zones
```

{: .warning }
> Activating a changed connection profile can interrupt SSH. Use console access or retain another administrative session while changing interface-zone assignments.

## Zone Targets

A zone's **target** defines how `firewalld` handles incoming traffic that does not match an explicit allow rule (service, port, source, or rich rule).

| Target | Unmatched TCP/UDP | ICMP (`ping`, etc.) | Built-in zone examples |
|---|---|---|---|
| `default` | Rejected (`icmp-host-prohibited` / `icmp6-adm-prohibited`) | **Allowed** by default unless blocked | `public`, `internal`, `work`, `home`, `dmz`, `external` |
| `ACCEPT` | Accepted | **Allowed** | `trusted` |
| `%%REJECT%%` | Rejected (`icmp-host-prohibited` / `icmp6-adm-prohibited`) | **Blocked (rejected)** — `ping` fails immediately with *Host Prohibited* | `block` |
| `DROP` | Silently dropped (no reply) | **Blocked (dropped)** — `ping` times out with no reply | `drop` |

```bash
# Inspect a zone's current target
firewall-cmd --permanent --zone=<zone> --get-target

# Change a zone's target (permanent) and reload
firewall-cmd --permanent --zone=<zone> --set-target=%%REJECT%%
firewall-cmd --reload
```

{: .note }
> - **`%%REJECT%%` syntax:** The percent signs are required—`firewalld` rejects `--set-target=REJECT` with `INVALID_TARGET`. `%%REJECT%%` is a literal placeholder that expands to `icmp-host-prohibited` (IPv4) and `icmp6-adm-prohibited` (IPv6).
> - **`default` vs. `%%REJECT%%` vs. `DROP` for ICMP:** Both `default` and `%%REJECT%%` reject unmatched TCP/UDP traffic, but `default` **allows** ICMP while `%%REJECT%%` and `DROP` both **block** it (`%%REJECT%%` actively refuses it; `DROP` silently discards it). If a host requires `ping` or ICMP monitoring (such as SolarWinds) in a zone using `DROP` or `%%REJECT%%`, add an explicit ICMP exception below.

## ICMP Exceptions in `DROP` and `%%REJECT%%` Zones

Zones with a `DROP` or `%%REJECT%%` target (such as `drop`, `block`, or hardened `public` zones) block unmatched traffic, including ICMP. Use ICMP block inversion to allow selected ICMP types (replace `drop` with your active zone if different):

```bash
# Inspect ICMP type definition
firewall-cmd --info-icmptype=echo-request

# Invert ICMP blocking and allow echo-request in the target zone
firewall-cmd --permanent --zone=drop --add-icmp-block-inversion
firewall-cmd --permanent --zone=drop --add-icmp-block=echo-request
firewall-cmd --reload

# Verify ICMP inversion and block list
firewall-cmd --zone=drop --query-icmp-block-inversion
firewall-cmd --zone=drop --list-icmp-blocks
```

Allow all ICMP for a protocol:

```bash
# Allow ICMP and IPv6-ICMP protocols in the target zone
firewall-cmd --permanent --zone=drop --add-protocol=icmp
firewall-cmd --permanent --zone=drop --add-protocol=ipv6-icmp
firewall-cmd --reload
```

{: .warning }
> With ICMP block inversion enabled, `--add-icmp-block=<type>` identifies a type to **allow**, not block.
>
> Do not broadly block ICMPv6 without validating IPv6 behavior; IPv6 requires ICMPv6 for functions beyond ping.

## Troubleshooting

| Check | Command |
|---|---|
| Service status | `systemctl status firewalld` |
| Active zones | `firewall-cmd --get-active-zones` |
| Full rule inspection across zones | `firewall-cmd --list-all-zones` |
| Query a service in a zone | `firewall-cmd --zone=<zone> --query-service=<service>` |
| Query a port in a zone | `firewall-cmd --zone=<zone> --query-port=8080/tcp` |
| Inspect listening socket | `ss -ltnp '( sport = :8080 )'` |
| Recent `firewalld` logs | `journalctl -u firewalld -b --no-pager -n 100` |

## Important Tips

- Use `--permanent` followed by `firewall-cmd --reload` for persistent changes.
- Prefer named firewalld services to individual port rules.
- Use custom services for internally developed or multi-port applications.
- Do not modify `/usr/lib/firewalld/services/`.
- Confirm the active zone before adding services or ports.
- Use NetworkManager profiles for persistent interface-zone assignment.
- Test remote firewall changes from another session before ending access.
- Use source-based zone assignment only when it matches the approved network-security design.

## References

| Topic | Reference |
|---|---|
| Using and configuring `firewalld` | [Red Hat Enterprise Linux 10: Using and configuring firewalld](https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/10/html/configuring_firewalls_and_packet_filters/using-and-configuring-firewalld) |
| Firewall CLI | `man firewall-cmd` |
| Firewall daemon | `man firewalld` |
| Firewall zones | `man firewalld.zone` |
| Firewall service definitions | `man firewalld.service` |
| NetworkManager CLI | `man nmcli` |

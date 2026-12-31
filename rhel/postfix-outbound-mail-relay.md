---
layout: default
title: Postfix Outbound Mail Relay
parent: RHEL
nav_order: 11
permalink: /rhel/postfix-outbound-mail-relay/
---

# Postfix Outbound Mail Relay (DMZ + Keepalived)

Configure a hardened, outbound-only **Postfix** mail relay on RHEL 9–10 in a DMZ to forward email from internal production equipment to an upstream internet/Microsoft 365 mail relay while logging bounce-back messages locally.

> **Scope:** RHEL 9 (Postfix 3.5.9) and RHEL 10 (Postfix 3.8.5) active/backup DMZ relay pairs using Keepalived (IPv4 + IPv6 VIPs).  
> **Workflow:** Run configuration and `postmap` commands from the root shell after `sudo -i`.

---

## Architecture Overview

- **Active/Backup Pair:** Two DMZ RHEL servers share IPv4 and IPv6 virtual IPs (VIPs) managed by **Keepalived**.
- **DNS Naming:** Point forward **`A`** and **`AAAA`** records (for example, `mailrelay.example.com`) and matching reverse **`PTR`** records at the Keepalived VIPs. Avoid using a `CNAME` directly for `myhostname` or PTR targets so upstream reverse-DNS (FCrDNS) checks pass cleanly.
- **Outbound Source Binding:** `smtp_bind_address` and `smtp_bind_address6` bind outbound SMTP traffic to the Keepalived VIPs so the upstream relay always sees the approved VIP rather than an individual node's IP.
- **Outbound-Only & Bounce Logging:** Mail addressed to `localhost` or local/internal domains is captured locally (`mydestination`) rather than forwarded upstream, while `notify_classes` logs bounce and double-bounce events.

---

## 1. Configure `/etc/postfix/main.cf`

Apply the following overrides to the default `/etc/postfix/main.cf` (replace example hostnames, domains, and VIPs with your environment's values):

```ini
# Compatibility & identity
compatibility_level = 2
myhostname = mailrelay.example.com
# mydomain is derived automatically from myhostname when myhostname is an FQDN
myorigin = $mydomain

# Network listeners & IPv6 support
inet_interfaces = all
inet_protocols = all

# Outbound VIP binding (Keepalived IPv4 and IPv6 VIPs)
smtp_bind_address = 192.0.2.10
smtp_bind_address6 = 2001:db8::10
smtp_address_preference = ipv6

# Local capture (prevents forwarding mail addressed to the relay or local domain)
mydestination = regexp:/etc/postfix/mydestinations

# Allowed internal clients & destination domains
mynetworks = $config_directory/mynetworks
relay_domains = example.mil, partner.mil

# Upstream relay (brackets disable MX lookups; A/AAAA lookup still applies)
relayhost = [upstream-relay.example.com]:25

# Client, sender, and relay restrictions (evaluated in order)
# RHEL 9: hash:/etc/postfix/sender_access
# RHEL 10: lmdb:/etc/postfix/sender_access (Berkeley DB was removed in RHEL 10)
smtpd_client_restrictions = permit_mynetworks, reject
smtpd_sender_restrictions = check_sender_access hash:/etc/postfix/sender_access, reject
smtpd_relay_restrictions = reject_unauth_destination

# Bounce & error notifications
notify_classes = resource, software, bounce, 2bounce

# Message & mailbox limits (50 MB max message; unlimited mailbox required when message > default 50 MB)
message_size_limit = 52428800
mailbox_size_limit = 0

# TLS hardening & logging
smtpd_tls_protocols = !SSLv2, !SSLv3, !TLSv1, !TLSv1.1, !TLSv1.3
smtp_tls_protocols = !SSLv2, !SSLv3, !TLSv1, !TLSv1.1, !TLSv1.3
smtpd_tls_fingerprint_digest = sha256
smtp_tls_fingerprint_digest = sha256
smtpd_tls_loglevel = 1

# Skip reverse-DNS lookups on connecting internal clients
smtpd_peername_lookup = no
```

{: .important }
> **RHEL 10 (`lmdb:` vs. `hash:`):** Berkeley DB (`libdb`) was removed in RHEL 10, so `hash:` and `btree:` maps are no longer supported in Postfix 3.8.5. On RHEL 10, replace `hash:` with `lmdb:` (including `default_database_type = lmdb` and `alias_maps = lmdb:/etc/aliases`) and rebuild maps with `postmap lmdb:/etc/postfix/<file>`.

---

## 2. Create Supporting Lookup Files

### `/etc/postfix/mydestinations` (`regexp`)

Prevents mail addressed to `localhost`, the relay FQDN, or internal domains from being forwarded to the upstream relay. Postfix `regexp:` tables require `/pattern/` delimiters:

```text
/^localhost$/                    OK
/^mailrelay\.example\.com$/      OK
/(^|\.)example\.com$/            OK
```

### `/etc/postfix/mynetworks`

Lists the internal hosts and subnets permitted to relay mail (comments start with `#`):

```text
# Local loopback
127.0.0.0/8
[::1]/128

# Production equipment subnets
10.10.20.0/24
10.10.30.15/32
```

### `/etc/postfix/sender_access`

Restricts envelope `MAIL FROM` addresses to domains you own while explicitly blocking `root@<domain>` and still permitting RFC-required null senders (`<>`) and `postmaster@`:

```text
<>                    OK
postmaster@           OK
root@example.com      REJECT
example.com           OK
root@corp.example.com REJECT
corp.example.com      OK
```

Compile the lookup table after any edit:

```bash
# RHEL 9 (hash)
postmap /etc/postfix/sender_access

# RHEL 10 (lmdb)
postmap lmdb:/etc/postfix/sender_access
```

### `/etc/aliases` (Prevent Bounce Cascades)

Because local `root` mail is not monitored on an outbound-only relay while bounces are still captured in logs (`notify_classes`), discard mail delivered to `root` to prevent mailbox growth and bounce loops:

```text
root: /dev/null
```

Rebuild the aliases database immediately after editing `/etc/aliases`:

```bash
newaliases
```

{: .note }
> `newaliases` rebuilds the database configured in `alias_database` (`/etc/aliases.db` on RHEL 9, or `/etc/aliases.lmdb` on RHEL 10 when `alias_database = lmdb:/etc/aliases`).

---

## 3. Parameter Notes & Optional Settings

| Setting | Purpose / Review Notes |
|---|---|
| `relayhost = [host]` | Square brackets disable **MX** lookups so Postfix delivers directly to the specified relay host; it still performs normal **`A`/`AAAA`** DNS lookups on the hostname (or none if an IP address is used). |
| `smtpd_client_restrictions` / `smtpd_sender_restrictions` / `smtpd_relay_restrictions` | Evaluated as three independent gates (`PERMIT` in one stage moves to the next stage, never bypassing later stages): (1) client IP must be in `mynetworks`, (2) `MAIL FROM` must match `sender_access`, and (3) `RCPT TO` must match `relay_domains` or `mydestination` (`reject_unauth_destination`, singular). |
| `smtpd_tls_protocols` / `smtp_tls_protocols` | Including `!TLSv1.3` pins connections strictly to **TLS 1.2**. Keep `!TLSv1.3` only if required by an upstream relay or inspection appliance; otherwise remove `!TLSv1.3` to allow TLS 1.2 and TLS 1.3. |
| `smtpd_tls_fingerprint_digest` / `smtp_tls_fingerprint_digest` | Required on **RHEL 9** (Postfix 3.5 defaults to MD5, which FIPS blocks). Already defaults to `sha256` on **RHEL 10** (Postfix 3.8) when `compatibility_level = 3.6`. |
| `compatibility_level` | `2` preserves Postfix 3.5 defaults during upgrades. On new **RHEL 10** builds, `3.6` is the current baseline. |
| `mailbox_size_limit = 0` | Keep at `0` (unlimited) when raising `message_size_limit` (`52428800` = 50 MB), since Postfix rejects `message_size_limit` values larger than `mailbox_size_limit`. |
| `smtpd_peername_lookup = no` | Avoids connection delays when internal production devices lack reverse-DNS (`PTR`) records. |
| **FIPS crypto policy** | On FIPS-enabled RHEL 9–10 mail relays communicating with peers that do not support Extended Master Secret (EMS), `FIPS:AD-SUPPORT:NO-ENFORCE-EMS` may be required (see [Active Directory Integration]({{ '/rhel/active-directory/' | relative_url }}#fips-and-crypto-policy)). |

---

## 4. Enable Non-Local VIP Binding (`sysctl`)

Because `smtp_bind_address` and `smtp_bind_address6` reference the Keepalived VIPs, both nodes must allow binding to IPv4 and IPv6 addresses that are not currently assigned to the local interface (required for the standby `BACKUP` node):

```bash
cat << 'EOF' > /etc/sysctl.d/99-keepalived-nonlocal-bind.conf
net.ipv4.ip_nonlocal_bind = 1
net.ipv6.ip_nonlocal_bind = 1
EOF

sysctl --system
```

Verify the active kernel values:

```bash
sysctl net.ipv4.ip_nonlocal_bind net.ipv6.ip_nonlocal_bind
```

---

## 5. Configure Keepalived (Active/Backup VIP Failover)

Install Keepalived on both DMZ mail relays:

```bash
dnf install -y keepalived
```

Configure `/etc/keepalived/keepalived.conf` on the **primary (`MASTER`)** host (replace interface name, IPs, VIPs, router ID, and password with your values):

```text
global_defs {
    router_id MAILRELAY01
    enable_script_security
    script_user root
}

vrrp_script chk_postfix {
    script "/usr/bin/systemctl is-active postfix"
    interval 2
    weight -20
    fall 2
    rise 2
}

vrrp_instance VI_SMTP_V4 {
    state MASTER
    interface ens33
    virtual_router_id 51
    priority 100
    advert_int 1
    version 2

    authentication {
        auth_type PASS
        auth_pass SecurePass
    }

    unicast_src_ip 192.0.2.11
    unicast_peer {
        192.0.2.12
    }

    virtual_ipaddress {
        192.0.2.10/24
    }

    track_script {
        chk_postfix
    }

    notify_master "/usr/bin/systemctl reload postfix"
    notify_backup "/usr/bin/systemctl reload postfix"
}

vrrp_instance VI_SMTP_V6 {
    state MASTER
    interface ens33
    virtual_router_id 52
    priority 100
    advert_int 1
    version 3

    unicast_src_ip 2001:db8::11
    unicast_peer {
        2001:db8::12
    }

    virtual_ipaddress {
        2001:db8::10/64
    }

    track_script {
        chk_postfix
    }

    notify_master "/usr/bin/systemctl reload postfix"
    notify_backup "/usr/bin/systemctl reload postfix"
}
```

### Secondary (`BACKUP`) Host Differences

Mirror `/etc/keepalived/keepalived.conf` on the secondary relay with these changes:

| Field | Primary (`MASTER`) | Secondary (`BACKUP`) |
|---|---|---|
| `router_id` | `MAILRELAY01` | `MAILRELAY02` |
| `state` | `MASTER` | `BACKUP` |
| `priority` | `100` | `90` *(drops below `90` if `chk_postfix` subtracts `20` on `MASTER`)* |
| `unicast_src_ip` | Primary host IP (v4 / v6) | Secondary host IP (v4 / v6) |
| `unicast_peer` | Secondary host IP (v4 / v6) | Primary host IP (v4 / v6) |

{: .note }
> - **VRRP `version 3` and `authentication`:** VRRP v3 (RFC 5798, required for IPv6) removed simple `auth_type PASS` authentication from the protocol; Keepalived ignores an `authentication` block when `version 3` is set. Use `version 2` on IPv4 if you want `auth_type PASS`, or use `version 3` without `authentication` on both instances.
> - **Synchronized IPv4 + IPv6 failover:** Optionally add a `vrrp_sync_group VG_SMTP { group { VI_SMTP_V4 VI_SMTP_V6 } }` block so both VIPs always fail over together.

Enable and start Keepalived on both hosts:

```bash
systemctl enable --now keepalived
```

---

## 6. Configure `firewalld` (SMTP and VRRP)

Allow inbound SMTP (`25/tcp`) and VRRP (IP protocol `112`) on both relays:

```bash
firewall-cmd --permanent --add-service=smtp
firewall-cmd --permanent --add-protocol=vrrp
firewall-cmd --reload

# Verify rules
firewall-cmd --list-all
```

---

## 7. Validate, Reload, and Test TLS

### Validate Postfix and Keepalived

```bash
# Validate syntax and lookup tables
postfix check

# Review all non-default Postfix settings
postconf -n

# Enable and reload Postfix
systemctl enable --now postfix
systemctl reload postfix

# Confirm VIP assignment on the active MASTER node
ip addr show dev ens33

# Verify queue and service logs
postqueue -p
journalctl -u postfix -n 50 --no-pager
journalctl -u keepalived -n 50 --no-pager
```

### Verify Lookup Table Matches

```bash
# Test mydestinations regexp matching
postmap -q "host1.example.com" regexp:/etc/postfix/mydestinations

# Test sender_access rules (use lmdb: on RHEL 10)
postmap -q "root@example.com" hash:/etc/postfix/sender_access
postmap -q "app@example.com" hash:/etc/postfix/sender_access
```

### Verify STARTTLS over IPv4 and IPv6

Confirm TLS negotiation, protocol version, cipher suite, and certificate chain against the VIP FQDN:

```bash
# Default (prefers IPv6 if AAAA is present)
openssl s_client -connect mailrelay.example.com:25 -starttls smtp

# Explicitly test IPv4 and IPv6 VIPs
openssl s_client -4 -connect mailrelay.example.com:25 -starttls smtp
openssl s_client -6 -connect mailrelay.example.com:25 -starttls smtp
```

---
layout: default
title: RHEL SNMPv3 Configuration for SolarWinds
parent: RHEL
nav_order: 5
permalink: /rhel/snmpv3-configuration/
---

# RHEL SNMPv3 Configuration for SolarWinds

Configure Red Hat Enterprise Linux (RHEL) 8–10 hosts for FIPS-compliant **SNMPv3 (`authPriv`)** monitoring from SolarWinds using `net-snmp`, `firewalld`, and `systemd`.

> **Scope:** RHEL 8–10 systems (including FIPS-enabled and STIG-hardened hosts).  
> **Workflow:** Run host configuration commands from the root shell after `sudo -i`.  
> **Content source:** Install packages only from approved internal repositories (Satellite).

{: .note }
> **Agent vs. SNMP:** If a server is monitored with the SolarWinds Agent ([SolarWinds Agent Deployment]({{ '/rhel/solarwinds-agent-deployment/' | relative_url }})), do not also poll it with SNMP. If switching from the agent to SNMP + ICMP, remove or unmanage the old agent node in SolarWinds as required by your environment.

---

## Overview and Architecture

### Polling (Pull) vs. Traps (Push)

- **SNMP Polling (Pull — standard metric monitoring):** The RHEL server runs `snmpd` listening on **`161/udp`**. The SolarWinds Polling Engine connects *to* the RHEL host on `161/udp` at each polling interval to query CPU, memory, disk, and network interface metrics, alongside **ICMP** for up/down status.
- **SNMP Traps / Informs (Push — optional event alerts):** An SNMP trap is an unsolicited alert pushed from RHEL to SolarWinds on **`162/udp`** when an event occurs (such as a link state change or threshold alert). **Traps are not required** for standard SolarWinds SNMP + ICMP monitoring.

### What a MIB Is and Where MIBs Live

A **MIB (Management Information Base)** is the dictionary that maps numeric SNMP Object Identifiers (OIDs, such as `.1.3.6.1.2.1.25.2.3`) to human-readable names, descriptions, and data types (such as filesystem size and usage).

- **On the monitored host (RHEL `snmpd`):** `snmpd` responds to numeric OIDs directly using its compiled modules; it does **not** need MIB text files to answer SolarWinds queries. It only needs `/etc/snmp/snmpd.conf` permissions (`view` and `rouser`) allowing access to the requested OID branches.
- **On the monitoring/querying host (SolarWinds, or an admin host running `snmpwalk`):** MIB files are needed to translate raw numeric OIDs into readable names and metrics. SolarWinds maintains its own MIB database on the poller. On RHEL, MIB files installed by `net-snmp-libs` live in:
  - `/usr/share/snmp/mibs/` — Default system MIB directory.
  - `~/.snmp/mibs/` — Optional per-user directory for custom MIBs.

### SNMPv3 Security Levels (`auth` vs. `priv`)

SNMPv3 separates **identity and integrity** (`auth`) from **payload encryption** (`priv`):

| Component | Purpose | Parameters |
|---|---|---|
| **Username** | Identifies the SNMPv3 USM account. | `<snmpv3-user>` |
| **`auth` (Authentication)** | Verifies sender identity and ensures packets are not tampered with in transit (HMAC). | Protocol (`SHA-256` or `SHA`) + **Auth passphrase** (≥ 8 characters) |
| **`priv` (Privacy)** | Encrypts the SNMP packet payload so metrics and host details cannot be read on the wire. | Protocol (`AES` / AES-128) + **Priv passphrase** (≥ 8 characters) |

Always require **`authPriv`** (both authentication and encryption) in production. Avoid `authNoPriv` (unencrypted) and `noAuthNoPriv`, and disable SNMPv1/v2c community strings.

{: .warning }
> **FIPS compliance:** On FIPS-enabled RHEL 8–10 hosts, **MD5** (`auth`) and **DES** (`priv`) are blocked. Use **`SHA-256`** (or `SHA` if required by an older poller) with **`AES`** (AES-128).

---

## 1. Install Net-SNMP Packages

Install the daemon and CLI testing utilities from approved Satellite repositories:

```bash
dnf install -y net-snmp net-snmp-utils
```

---

## 2. Create the SNMPv3 `authPriv` User

Stop `snmpd` **before** creating or editing SNMPv3 users. `snmpd` rewrites `/var/lib/net-snmp/snmpd.conf` when it stops, which would overwrite changes made while the daemon is running.

```bash
systemctl stop snmpd

net-snmp-create-v3-user -ro \
  -A '<auth-passphrase>' -a SHA-256 \
  -X '<priv-passphrase>' -x AES \
  <snmpv3-user>
```

What `net-snmp-create-v3-user` does:
1. Appends a `createUser` directive to `/var/lib/net-snmp/snmpd.conf`. When `snmpd` starts, it replaces that line with hashed `usmUser` keys so plaintext passphrases do not remain on disk.
2. Appends `rouser <snmpv3-user>` to `/etc/snmp/snmpd.conf`.

---

## 3. Configure `/etc/snmp/snmpd.conf`

Back up the default configuration, then configure `snmpd` to allow **only** SNMPv3 `authPriv` access to the MIB branches SolarWinds needs (System, Interfaces, IP, Host Resources, and UCD-SNMP):

```bash
cp -a /etc/snmp/snmpd.conf /etc/snmp/snmpd.conf.bak.$(date +%Y%m%d%H%M%S)
```

Create or update `/etc/snmp/snmpd.conf`:

```ini
# Listen on UDP 161 on all interfaces (or specify udp:<mgmt-ip>:161)
agentAddress udp:161

# Optional metadata shown in SolarWinds Node Details
sysLocation    <datacenter-or-rack>
sysContact     <team-email-or-dl>

# View covering standard system, interface, CPU, memory, and disk MIBs
view   solarwindsview  included   .1.3.6.1.2.1.1        # system (MIB-II)
view   solarwindsview  included   .1.3.6.1.2.1.2        # interfaces
view   solarwindsview  included   .1.3.6.1.2.1.4        # ip
view   solarwindsview  included   .1.3.6.1.2.1.31       # ifMIB (64-bit counters)
view   solarwindsview  included   .1.3.6.1.2.1.25       # host (Host Resources MIB: CPU, memory, storage)
view   solarwindsview  included   .1.3.6.1.4.1.2021     # ucdavis (UCD-SNMP: load, memory, disk)

# Require SNMPv3 authPriv (authenticated + encrypted) for this user
rouser <snmpv3-user> priv -V solarwindsview
```

{: .warning }
> Remove or leave commented any `com2sec`, `rocommunity`, `rocommunity6`, or `rwcommunity` lines in `/etc/snmp/snmpd.conf` so SNMPv1 and SNMPv2c are disabled.

### Optional: Allow View Access to All MIBs

If you want the SNMPv3 `authPriv` user to have read-only access to **all** MIBs exposed by `snmpd` rather than only the scoped `solarwindsview` branches, replace the `view` and `rouser` lines in `/etc/snmp/snmpd.conf` using either method below (and restart `snmpd` if it is already running):

- **Method 1 — Define an explicit root view (`.1`):**
  ```ini
  view   allmibs  included   .1
  rouser <snmpv3-user> priv -V allmibs
  ```
  Using an explicit `view` makes it straightforward to add `excluded` directives for specific sensitive subtrees later.

- **Method 2 — Omit the `-V` view restriction on `rouser`:**
  ```ini
  rouser <snmpv3-user> priv
  ```
  When `-V <view>` is omitted, `snmpd` defaults to allowing read-only access to the entire OID tree (`.1`) while still enforcing `authPriv` (`priv`).

{: .note }
> Exposing `.1` grants read access to every MIB branch `snmpd` has loaded (such as process lists, installed packages, and network connection tables) and can make full `snmpwalk` queries heavier than scoped views.

Verify file ownership and permissions:

```bash
chown root:root /etc/snmp/snmpd.conf
chmod 0600 /etc/snmp/snmpd.conf
restorecon -v /etc/snmp/snmpd.conf
```

---

## 4. Configure `firewalld`

Allow inbound **`161/udp`** only from the SolarWinds Polling Engine IP address(es) rather than opening SNMP to the entire subnet:

```bash
firewall-cmd --permanent --add-rich-rule='rule family="ipv4" source address="<solarwinds-poller-ip>/32" port protocol="udp" port="161" accept'
firewall-cmd --reload
firewall-cmd --list-rich-rules
```

Repeat `--add-rich-rule` for any additional SolarWinds pollers (such as a secondary/HA poller).

---

## 5. Enable `snmpd` and Verify

Start and enable the service:

```bash
systemctl enable --now snmpd
systemctl status snmpd --no-pager
```

Confirm `snmpd` is listening on `161/udp`:

```bash
ss -ulnp | grep ':161'
```

Test SNMPv3 `authPriv` locally using `snmpwalk`:

```bash
# Test System MIB (hostname, uptime, description)
snmpwalk -v 3 -l authPriv -u <snmpv3-user> \
  -a SHA-256 -A '<auth-passphrase>' \
  -x AES -X '<priv-passphrase>' \
  localhost .1.3.6.1.2.1.1

# Test Host Resources MIB (CPU, memory, filesystems)
snmpwalk -v 3 -l authPriv -u <snmpv3-user> \
  -a SHA-256 -A '<auth-passphrase>' \
  -x AES -X '<priv-passphrase>' \
  localhost .1.3.6.1.2.1.25.2.3.1.3
```

Confirm that unencrypted (`authNoPriv`) requests are rejected when `priv` is enforced on `rouser`:

```bash
snmpwalk -v 3 -l authNoPriv -u <snmpv3-user> \
  -a SHA-256 -A '<auth-passphrase>' \
  localhost .1.3.6.1.2.1.1
# Expected: authorizationError / failure
```

---

## 6. Configure SolarWinds Node Credentials

When adding or editing the RHEL node in SolarWinds:

1. Select **SNMPv3** (alongside **ICMP** for status polling).
2. Enter the exact matching credentials:
   - **SNMPv3 Username:** `<snmpv3-user>`
   - **Authentication:** `SHA256` + `<auth-passphrase>`
   - **Privacy / Encryption:** `AES128` (or `AES`) + `<priv-passphrase>`
   - **Port:** `161`
3. Run **Test** in SolarWinds, then **List Resources** to select CPU, memory, volumes, and network interfaces.

---

## Optional: Outbound SNMPv3 Traps (`162/udp`)

If your architecture also requires RHEL to push SNMPv3 traps to the SolarWinds Trap Receiver on **`162/udp`**, add a `trapsess` directive to `/etc/snmp/snmpd.conf` and ensure outbound `162/udp` is permitted to `<solarwinds-poller-ip>`:

```ini
trapsess -v 3 -l authPriv -u <trap-user> -a SHA-256 -A '<auth-passphrase>' -x AES -X '<priv-passphrase>' <solarwinds-poller-ip>:162
```

Restart `snmpd` and send a test trap with `snmptrap` to verify receipt on the SolarWinds poller:

```bash
systemctl restart snmpd

snmptrap -v 3 -l authPriv -u <trap-user> \
  -a SHA-256 -A '<auth-passphrase>' \
  -x AES -X '<priv-passphrase>' \
  <solarwinds-poller-ip>:162 '' \
  NET-SNMP-EXAMPLES-MIB::netSnmpExampleHeartbeatNotification \
  netSnmpExampleHeartbeatRate i 123
```

---

## Troubleshooting

| Symptom | Likely Cause and Check |
|---|---|
| **SolarWinds test fails / times out** | `snmpd` not running, or `firewalld` blocking `161/udp`. Check `systemctl status snmpd`, `ss -ulnp | grep ':161'`, `firewall-cmd --list-rich-rules`, and capture traffic with `tcpdump -i <interface> -nn host <solarwinds-poller-ip> and port 161`. |
| **Authentication or privacy error** | Passphrase typo, mismatched `SHA-256`/`AES` algorithm, or FIPS blocking MD5/DES. Verify locally with `snmpwalk -v 3 -l authPriv ... localhost .1.3.6.1.2.1.1`. |
| **User disappeared after restart** | `net-snmp-create-v3-user` was run while `snmpd` was running, so `snmpd` overwrote `/var/lib/net-snmp/snmpd.conf` on shutdown. Stop `snmpd`, recreate the user, then start `snmpd`. |
| **Node is up in SolarWinds, but CPU/disk/RAM missing** | `/etc/snmp/snmpd.conf` view is too restrictive. Confirm `.1.3.6.1.2.1.25` and `.1.3.6.1.4.1.2021` are included in `solarwindsview` and `rouser <snmpv3-user> priv -V solarwindsview` is set. |
| **SELinux denials** | Standard `snmpd` runs in `snmpd_t` and allows `161/udp`. Check `ausearch -m avc -ts recent` if using non-standard ports or custom extension scripts. |

---

## References

| Topic | Reference |
|---|---|
| `snmpd` configuration and views | `man snmpd.conf`; `man snmpd` |
| SNMPv3 USM user creation | `man net-snmp-create-v3-user` |
| CLI query and trap utilities | `man snmpwalk`; `man snmpget`; `man snmptrap` |
| RHEL firewall and packet capture | [Firewall Management]({{ '/rhel/quick-reference/firewall-management/' | relative_url }}); [Network Fundamentals]({{ '/rhel/quick-reference/network-fundamentals/' | relative_url }}) |

---
layout: default
title: Active Directory Trust Store Synchronization
parent: Active Directory Integration
nav_order: 1
permalink: /rhel/active-directory-trust-store-sync/
---

# Active Directory Trust Store Synchronization for RHEL 10

> **Status:** Draft technical integration guide. Validate in a non-production environment and obtain applicable security, PKI, change-management, and operational approvals before deployment.

## 1. Overview

This guide describes a method for automatically synchronizing approved Active Directory (AD) Public Key Infrastructure (PKI) certificates to Red Hat Enterprise Linux (RHEL) 10 systems joined to AD through System Security Services Daemon (SSSD).

Rather than manually copying certificate files to each host, the script:

1. Identifies the local computer-account principal from `/etc/krb5.keytab`.
2. Uses SSSD status information to identify an available domain controller (DC).
3. Authenticates to AD LDAP with Kerberos/GSSAPI.
4. Queries the AD Configuration partition for certificate authority objects.
5. Retrieves certificate data from the `cACertificate` attribute.
6. Converts discovered certificates from Distinguished Encoding Rules (DER) format to Privacy-Enhanced Mail (PEM) format.
7. Deduplicates certificates by SHA-256 fingerprint.
8. Writes a consolidated PEM bundle to the RHEL trust-anchor directory.
9. Rebuilds the RHEL system trust store with `update-ca-trust`.

This workflow is intended for approved enterprise CA roots and intermediates. Validate whether Smart Card Logon or NTAuth certificates should be included in the system-wide trust store for the target host role.

## 2. Prerequisites

The RHEL host must:

- Run RHEL 10.
- Be joined to Active Directory through SSSD.
- Have a valid machine keytab at `/etc/krb5.keytab`.
- Resolve and reach an AD domain controller.
- Have network access to LDAP or LDAPS, as required by local policy.
- Trust the AD/Kerberos infrastructure required for the domain join.
- Have the following packages available from the approved repository or Satellite content source:

```bash
sudo -i
dnf install -y \
  krb5-workstation \
  openldap-clients \
  openssl \
  python3 \
  sssd-tools \
  ca-certificates
```

> **LDAP security:** The example uses Kerberos/GSSAPI authentication to LDAP. Confirm whether the environment requires LDAP signing, SASL integrity or privacy protection, StartTLS, or LDAPS. Adjust the LDAP URI and client options to meet local security policy.

## 3. Trust Synchronization Script

Save the following script as:

```text
/usr/local/sbin/sync-ad-ca-certs.sh
```

Set ownership and permissions:

```bash
chown root:root /usr/local/sbin/sync-ad-ca-certs.sh
chmod 0700 /usr/local/sbin/sync-ad-ca-certs.sh
```

### 3.1 Script

```bash
#!/bin/bash
# ==============================================================================
# Script:      sync-ad-ca-certs.sh
# Description: Synchronizes approved AD CA certificates to the RHEL system
#              trust store and deduplicates certificates by SHA-256 fingerprint.
# ==============================================================================
set -euo pipefail

# ------------------------------------------------------------------------------
# Configuration
# ------------------------------------------------------------------------------

# Replace these placeholders with the forest-root domain components.
AD_CONFIGURATION_BASE_DN="CN=Public Key Services,CN=Services,CN=Configuration,DC=<forest-root>,DC=<tld>"

# Consolidated PEM bundle written to the RHEL trust-anchor directory.
BUNDLE_FILE="/etc/pki/ca-trust/source/anchors/active-directory-cas.pem"

# Temporary LDAP output file.
LDIF_FILE="$(mktemp /tmp/ad-certs.XXXXXX.ldif)"

# Use an isolated Kerberos credential cache to avoid overwriting an active
# administrator credential cache.
export KRB5CCNAME="FILE:/tmp/krb5cc_ad_ca_sync_$$"

cleanup() {
    rm -f "$LDIF_FILE"
    kdestroy -q 2>/dev/null || true
}
trap cleanup EXIT

# ------------------------------------------------------------------------------
# 1. Identify the AD computer-account principal from the host keytab
# ------------------------------------------------------------------------------

PRINCIPAL="$(klist -k /etc/krb5.keytab | awk '$2 ~ /^[^/]+\\$@/ {print $2; exit}')"

if [[ -z "$PRINCIPAL" ]]; then
    echo "ERROR: No AD machine principal (*\\$@REALM) found in /etc/krb5.keytab." >&2
    exit 1
fi

# Derive the joined AD domain from the machine principal realm.
HOST_DOMAIN="$(awk -F'@' '{print tolower($2)}' <<< "$PRINCIPAL")"

# ------------------------------------------------------------------------------
# 2. Identify an active domain controller through SSSD
# ------------------------------------------------------------------------------

ACTIVE_DC="$(
    sssctl domain-status "$HOST_DOMAIN" 2>/dev/null |
    awk -F': ' '/AD Domain Controller/ {print $2; exit}'
)"

TARGET_DC="${ACTIVE_DC:-$HOST_DOMAIN}"

echo "Authenticating as $PRINCIPAL against LDAP endpoint: $TARGET_DC"

# ------------------------------------------------------------------------------
# 3. Acquire a Kerberos ticket using the host keytab
# ------------------------------------------------------------------------------

kinit -k -t /etc/krb5.keytab "$PRINCIPAL"

# ------------------------------------------------------------------------------
# 4. Query the AD Configuration partition
# ------------------------------------------------------------------------------

# -LLL removes LDIF comments and version output.
# -o ldif-wrap=no prevents line wrapping, simplifying certificate parsing.
ldapsearch -LLL -o ldif-wrap=no -Q -Y GSSAPI \
  -H "ldap://$TARGET_DC" \
  -b "$AD_CONFIGURATION_BASE_DN" \
  "(objectClass=certificationAuthority)" \
  cn cACertificate > "$LDIF_FILE"

if [[ ! -s "$LDIF_FILE" ]]; then
    echo "ERROR: LDAP query returned no data. Existing trust bundle was not changed." >&2
    exit 1
fi

# ------------------------------------------------------------------------------
# 5. Convert, deduplicate, and write certificates to the PEM bundle
# ------------------------------------------------------------------------------

python3 - "$LDIF_FILE" "$BUNDLE_FILE" << 'PYEOF'
import base64
import hashlib
import os
import re
import subprocess
import sys

ldif_file, bundle_file = sys.argv[1], sys.argv[2]
tmp_bundle = f"{bundle_file}.tmp"

with open(ldif_file, "r", encoding="utf-8", errors="replace") as source:
    content = source.read()

# LDAP entries are separated by blank lines.
entries = re.split(r"\n\s*\n", content.strip())

seen_fingerprints = set()
written_count = 0
duplicate_count = 0
invalid_count = 0

with open(tmp_bundle, "w", encoding="utf-8") as output:
    for entry in entries:
        common_name_match = re.search(r"^cn:\s*(.+)$", entry, re.MULTILINE)
        common_name = (
            common_name_match.group(1).strip()
            if common_name_match
            else "Active Directory CA"
        )

        # cACertificate is generally returned as a base64-encoded binary LDAP
        # value, represented in LDIF with a double colon.
        certificate_values = re.findall(
            r"^cACertificate::\s*([A-Za-z0-9+/=]+)\s*$",
            entry,
            re.MULTILINE,
        )

        for certificate_value in certificate_values:
            try:
                der_certificate = base64.b64decode(certificate_value, validate=True)
                fingerprint = hashlib.sha256(der_certificate).hexdigest()

                if fingerprint in seen_fingerprints:
                    duplicate_count += 1
                    continue

                conversion = subprocess.run(
                    ["openssl", "x509", "-inform", "DER", "-outform", "PEM"],
                    input=der_certificate,
                    stdout=subprocess.PIPE,
                    stderr=subprocess.PIPE,
                    check=False,
                )

                if conversion.returncode != 0:
                    invalid_count += 1
                    continue

                seen_fingerprints.add(fingerprint)
                output.write(
                    f"# {common_name} (SHA256: {fingerprint[:16]}...)\n"
                )
                output.write(conversion.stdout.decode("utf-8"))
                written_count += 1

            except (ValueError, subprocess.SubprocessError):
                invalid_count += 1

if written_count == 0:
    try:
        os.remove(tmp_bundle)
    except FileNotFoundError:
        pass
    raise RuntimeError(
        "No valid certificates were parsed; existing trust bundle was not replaced."
    )

os.chmod(tmp_bundle, 0o644)
os.replace(tmp_bundle, bundle_file)

print(f"Sync complete: {written_count} unique certificates written to {bundle_file}.")
print(f"Filtered duplicate certificates: {duplicate_count}.")
print(f"Skipped invalid certificate values: {invalid_count}.")
PYEOF

# ------------------------------------------------------------------------------
# 6. Rebuild the RHEL system trust database
# ------------------------------------------------------------------------------

update-ca-trust extract

echo "Active Directory CA trust-store synchronization completed successfully."
```

### 3.2 Configure the AD Configuration Distinguished Name

Replace the generic value below with the distinguished name for the forest-root AD domain:

```bash
AD_CONFIGURATION_BASE_DN="CN=Public Key Services,CN=Services,CN=Configuration,DC=<forest-root>,DC=<tld>"
```

For a multi-label domain, include each domain component separately. For example:

```text
DC=example,DC=internal
```

The completed value would resemble:

```text
CN=Public Key Services,CN=Services,CN=Configuration,DC=example,DC=internal
```

### 3.3 Test the Script Manually

Run the script from a root shell before automating it:

```bash
sudo -i
/usr/local/sbin/sync-ad-ca-certs.sh
```

Review the generated certificate bundle:

```bash
grep -E "^# " /etc/pki/ca-trust/source/anchors/active-directory-cas.pem
```

Review the certificate subjects and fingerprints before relying on the bundle:

```bash
awk '
    /^# / {print; next}
    /BEGIN CERTIFICATE/ {in_cert=1; cert=""}
    in_cert {cert = cert $0 "\n"}
    /END CERTIFICATE/ {
        in_cert=0
        print cert | "openssl x509 -noout -subject -issuer -fingerprint -sha256"
        close("openssl x509 -noout -subject -issuer -fingerprint -sha256")
    }
' /etc/pki/ca-trust/source/anchors/active-directory-cas.pem
```

## 4. Systemd Automation

Use a systemd service and timer to run the synchronization on a recurring schedule.

### 4.1 Create the Systemd Service

Create `/etc/systemd/system/sync-ad-certs.service`:

```ini
[Unit]
Description=Synchronize approved Active Directory CA certificates to the RHEL trust store
After=sssd.service network-online.target
Wants=network-online.target

[Service]
Type=oneshot
ExecStart=/usr/local/sbin/sync-ad-ca-certs.sh
```

Set ownership and permissions:

```bash
chown root:root /etc/systemd/system/sync-ad-certs.service
chmod 0644 /etc/systemd/system/sync-ad-certs.service
```

### 4.2 Create the Systemd Timer

Create `/etc/systemd/system/sync-ad-certs.timer`:

```ini
[Unit]
Description=Run Active Directory CA trust-store synchronization weekly

[Timer]
OnCalendar=Mon *-*-* 00:00:00
RandomizedDelaySec=15m
Persistent=true

[Install]
WantedBy=timers.target
```

The randomized delay reduces the likelihood of all managed hosts querying domain controllers simultaneously.

Set ownership and permissions:

```bash
chown root:root /etc/systemd/system/sync-ad-certs.timer
chmod 0644 /etc/systemd/system/sync-ad-certs.timer
```

### 4.3 Enable the Timer

Reload systemd configuration and enable the timer:

```bash
systemctl daemon-reload
systemctl enable --now sync-ad-certs.timer
```

## 5. Verification and Auditing

### Check the Timer Schedule

```bash
systemctl list-timers sync-ad-certs.timer
```

### Run the Service Manually

```bash
systemctl start sync-ad-certs.service
```

### Review Service Logs

```bash
journalctl -u sync-ad-certs.service -n 20 --no-pager
```

### Review Imported CA Certificates

```bash
grep -E "^# " /etc/pki/ca-trust/source/anchors/active-directory-cas.pem
```

### Verify System Trust-Store Integration

```bash
trust list --filter=ca-anchors | grep -E "label:|category:"
```

### Confirm the Generated Bundle Exists and Is Protected

```bash
ls -lZ /etc/pki/ca-trust/source/anchors/active-directory-cas.pem
```

Expected ownership and permissions:

```text
-rw-r--r--. root root
```

## 6. Troubleshooting

### No Machine Principal Found

Verify the host is AD-joined and has a machine principal in the keytab:

```bash
realm list
klist -k /etc/krb5.keytab
```

### Unable to Identify an Active Domain Controller

Review SSSD domain status:

```bash
sssctl domain-list
sssctl domain-status <ad-domain>
systemctl status sssd
```

If the script cannot identify an active DC, it falls back to the AD domain name. Confirm the domain name resolves to an appropriate DC.

### Kerberos Authentication Failure

Verify the machine principal can acquire a ticket:

```bash
kinit -k -t /etc/krb5.keytab <machine-account>@<AD.REALM>
klist
kdestroy
```

### LDAP Query Returns No Certificates

Validate:

- The configured `AD_CONFIGURATION_BASE_DN`.
- LDAP reachability to the selected DC.
- The computer account's ability to authenticate with Kerberos.
- The existence of the expected CA objects and `cACertificate` attributes.
- Whether the environment uses additional AD PKI containers or a different certificate-publication design.

### Existing Trust Bundle Is Not Replaced

The script intentionally preserves the existing PEM bundle when it cannot retrieve or parse at least one valid certificate. Review the service log:

```bash
journalctl -u sync-ad-certs.service -b --no-pager
```

## 7. Security Considerations

- Restrict write access to `/usr/local/sbin/sync-ad-ca-certs.sh` and the systemd unit files to `root`.
- Review certificates imported from Active Directory before trusting them system-wide.
- Define an approved allowlist of issuing CA subjects or SHA-256 fingerprints where required.
- Validate the impact of importing intermediate CA certificates as trust anchors.
- Validate the intended use of certificates published under AD smart-card or NTAuth containers before adding them to the general RHEL trust store.
- Use the organization's approved repository, Satellite, and change-management processes for package and script deployment.
- Review timer frequency and randomized delay against directory-service capacity and maintenance requirements.

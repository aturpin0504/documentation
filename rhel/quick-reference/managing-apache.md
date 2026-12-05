---
layout: default
title: Apache HTTP
parent: Quick Reference
grand_parent: RHEL
nav_order: 17
---

# Managing Apache HTTP Services

Apache installation, core configuration, virtual hosts, SELinux, firewalld, and TLS basics.

> **Scope:** RHEL 8–10 systems.
>
> **Administrative workflow:** Run configuration changes from the root shell after `sudo -i`.
>
> **Content source:** Install packages from approved Satellite repositories.

## Install and Manage Apache

```bash
# Install Apache and TLS support
dnf install -y httpd mod_ssl

# Enable and start Apache
systemctl enable --now httpd

# Check, reload, or restart Apache
systemctl status httpd
systemctl reload httpd
systemctl restart httpd
```

## Configuration Locations

| Location | Purpose |
|---|---|
| `/etc/httpd/conf/httpd.conf` | Main Apache configuration file. |
| `/etc/httpd/conf.d/` | Local configuration drop-ins. |
| `/etc/httpd/conf.modules.d/` | Packaged module configuration. |
| `/var/www/html/` | Default web-content directory. |
| `/var/log/httpd/` | Apache access and error logs. |

> **Recommendation:** Create locally managed settings in `/etc/httpd/conf.d/`. Do not modify package-provided configuration unless required by an approved procedure.

## Core Directives

| Directive | Purpose |
|---|---|
| `ServerRoot "/etc/httpd"` | Base directory for relative Apache configuration and runtime paths. |
| `ServerName` | Primary hostname for the server or virtual host. |
| `ServerAlias` | Additional hostnames for the virtual host. |
| `DocumentRoot` | Directory containing web content. |
| `Listen` | Address or port Apache listens on. |
| `DirectoryIndex` | Default file served for a directory request. |
| `ErrorLog` | Error-log location. |
| `CustomLog` | Access-log location and format. |
| `Redirect` | Redirects one URL path to another URL. |
| `User apache` | Unprivileged account used by Apache worker processes. Global setting; do not set inside `<VirtualHost>`. |
| `Group apache` | Primary group used by Apache worker processes. Global setting; do not set inside `<VirtualHost>`. |

> **Caution:** Apache starts with privileges needed to bind ports and open logs, then runs worker processes as the configured `User` and `Group`, typically `apache:apache` on RHEL.
>
> Do not change `User` or `Group` merely to grant Apache write access to application files. Keep static content read-only to Apache, and use narrowly scoped writable directories with the appropriate SELinux context, such as `httpd_sys_rw_content_t`.

`ServerRoot` is normally `/etc/httpd` on RHEL. Relative paths are interpreted from `ServerRoot`.

For example:

```apache
ServerRoot "/etc/httpd"
ErrorLog logs/error_log
```

The relative log path resolves under the Apache ServerRoot. Prefer absolute paths for locally managed logs, certificates, keys, and content locations.

Check the configured ServerRoot:

```bash
grep -E '^[[:space:]]*ServerRoot' /etc/httpd/conf/httpd.conf
```

## Common Configuration Blocks

| Block | Applies To | Purpose |
|---|---|---|
| `<VirtualHost>` | IP address, port, or hostname | Defines a separate website or listener. |
| `<Directory>` | File-system directory path | Controls access and options for a directory and its contents. |
| `<Files>` | Filename | Applies directives to specific filenames. |
| `<Location>` | URL path | Applies directives to a URL path rather than a file-system path. |
| `<IfModule>` | Loaded module | Applies directives only when a module is loaded. |

Examples:

```apache
# Name- and port-based virtual host
<VirtualHost *:80>
    ServerName site1.example.internal
</VirtualHost>

# File-system access control
<Directory /var/www/site1>
    Require all granted
</Directory>

# URL-path access control
<Location /admin>
    Require all denied
</Location>

# Protect a specific filename
<Files ".htaccess">
    Require all denied
</Files>

# Apply TLS settings only when mod_ssl is loaded
<IfModule ssl_module>
    SSLEngine on
</IfModule>
```

> **Note:** Use `<Directory>` for file-system paths and `<Location>` for URL paths. Do not use `<Location>` as a substitute for file-system access control.

## Directory Access Control

| Directive | Purpose |
|---|---|
| `Require all granted` | Allow access. |
| `Require all denied` | Deny access. |
| `AllowOverride None` | Disable `.htaccess` overrides. |
| `Options -Indexes` | Prevent directory listings. |
| `Options +FollowSymLinks` | Permit symbolic-link following. |
| `Options None` | Disable directory options. |

### `.htaccess` and `AllowOverride`

Use centrally managed Apache configuration by default:

```apache
AllowOverride None
```

`AllowOverride None` causes Apache to ignore `.htaccess` files. This is the preferred setting for managed RHEL servers because configuration remains in `/etc/httpd/conf.d/` and Apache does not need to search directories for `.htaccess` files.

Enable `.htaccess` only when an application or approved delegated-administration requirement needs it.

| Requirement | Setting |
|---|---|
| Standard centrally managed site | `AllowOverride None` |
| Application requires rewrite or redirect rules in `.htaccess` | `AllowOverride FileInfo` |
| Application requires only specific rewrite directives | `AllowOverride None` with `AllowOverrideList RewriteEngine RewriteRule RewriteCond` |
| Application explicitly requires broad `.htaccess` control | `AllowOverride All` |

Example limited rewrite support:

```apache
<Directory /var/www/site1>
    Require all granted
    AllowOverride FileInfo
    Options -Indexes +FollowSymLinks
</Directory>
```

Example specific-directive allowlist:

```apache
<Directory /var/www/site1>
    Require all granted
    AllowOverride None
    AllowOverrideList RewriteEngine RewriteRule RewriteCond
    Options -Indexes +FollowSymLinks
</Directory>
```

{: .warning }
> Do not use `AllowOverride All` unless the application explicitly requires broad `.htaccess` control. Enable overrides only for the required directory; do not enable them globally or under `<Directory />`.

Recommended baseline:

```apache
<Directory /var/www/site1>
    Require all granted
    AllowOverride None
    Options -Indexes +FollowSymLinks
</Directory>
```

> **Recommendation:** Use `AllowOverride None` unless the application requires `.htaccess`. Use `Options -Indexes` unless directory browsing is required.

## Create an HTTP Virtual Host

Create a local configuration file:

```bash
vi /etc/httpd/conf.d/site1.conf
```

Example:

```apache
<VirtualHost *:80>
    ServerName site1.example.internal
    ServerAlias site1
    DocumentRoot /var/www/site1

    <Directory /var/www/site1>
        Require all granted
        AllowOverride None
        Options -Indexes +FollowSymLinks
    </Directory>

    ErrorLog /var/log/httpd/site1-error.log
    CustomLog /var/log/httpd/site1-access.log combined
</VirtualHost>
```

Create web content:

```bash
mkdir -p /var/www/site1
vi /var/www/site1/index.html

chown root:root /var/www/site1 /var/www/site1/index.html
chmod 0755 /var/www/site1
chmod 0644 /var/www/site1/index.html
restorecon -RFv /var/www/site1
```

Validate and apply:

```bash
httpd -t
systemctl reload httpd
httpd -S
```

> **Note:** Apache uses the first applicable virtual host loaded as the default for unmatched requests. Use `httpd -S` to review parsing and load order.

## HTTP-to-HTTPS Redirect

Use a separate HTTP virtual host to redirect users to HTTPS:

```apache
<VirtualHost *:80>
    ServerName site1.example.internal
    ServerAlias site1

    Redirect permanent / https://site1.example.internal/
</VirtualHost>
```

| Redirect Status | Meaning |
|---|---|
| `permanent` | HTTP `301`; clients can cache the redirect. |
| `temp` | HTTP `302`; temporary redirect. |
| `seeother` | HTTP `303`; client should retrieve the target with `GET`. |
| `gone` | HTTP `410`; resource permanently removed. |

> **Note:** For multiple HTTP sites, give each port `80` virtual host its own `ServerName` and redirect target.

## SELinux for Apache

Content under `/var/www/` is normally mapped to `httpd_sys_content_t`.

For content outside `/var/www/`, define a persistent context rule:

```bash
# Read-only content
semanage fcontext -a -t httpd_sys_content_t "/srv/www/site1(/.*)?"
restorecon -RFv /srv/www/site1
```

For directories Apache must write to:

```bash
# Writable application directory
semanage fcontext -a -t httpd_sys_rw_content_t "/srv/www/site1/uploads(/.*)?"
restorecon -RFv /srv/www/site1/uploads
```

| Content Type | Ownership | Typical Mode | SELinux Type |
|---|---|---|---|
| Static content and application code | `root:root` | `0755` directories, `0644` files | `httpd_sys_content_t` |
| Writable directories, such as uploads or cache | Application-specific | Minimum required | `httpd_sys_rw_content_t` |

{: .warning }
> Limit Apache write access to only required directories. Do not make the complete `DocumentRoot` writable by Apache unless required by the application design.

## Firewall Rules

```bash
# Allow HTTP and HTTPS
firewall-cmd --permanent --add-service=http
firewall-cmd --permanent --add-service=https
firewall-cmd --reload

# Verify
firewall-cmd --list-services
```

## Configure a Nonstandard Apache Port

Apache requires both a matching `Listen` directive and an SELinux `http_port_t` label.

Example configuration:

```apache
Listen 3131

<VirtualHost *:3131>
    ServerName site1.example.internal
    DocumentRoot /var/www/site1
</VirtualHost>
```

Configure SELinux and firewalld:

```bash
# Add the port label
semanage port -a -t http_port_t -p tcp 3131

# If the port already has a different label
semanage port -m -t http_port_t -p tcp 3131

# Open the port
firewall-cmd --permanent --add-port=3131/tcp
firewall-cmd --reload

# Validate and restart Apache
httpd -t
systemctl restart httpd
```

Verify:

```bash
ss -ltnp '( sport = :3131 )'
```

## TLS and HTTPS Virtual Hosts

Use `mod_ssl` and the active RHEL system-wide cryptographic policy.

### Import Certificates from a PKCS#12 (`.pfx`) File

A `.pfx` file can contain the server private key, leaf certificate, intermediate CA certificate or certificates, and root CA certificate.

When exporting a PFX from Windows, selecting **Include all certificates in the certification path if possible** can include the complete available chain. Inspect the extracted CA certificates before configuring Apache.

For Apache HTTP Server 2.4, use:

- A private-key file for `SSLCertificateKeyFile`
- A combined certificate file for `SSLCertificateFile`
  1. Leaf certificate first
  2. Intermediate CA certificate or certificates next
  3. Root CA certificate normally excluded

{: .warning }
> Extracting with `-nodes` creates an unencrypted private key. Protect the key file with `root:root` ownership, mode `0600`, the policy-defined SELinux context, and approved storage and handling procedures.

Create a restricted temporary working directory:

```bash
umask 077
mkdir -p /tmp/<server>-pfx
```

Extract the private key, leaf certificate, and CA certificates:

```bash
# Inspect PFX contents before extraction
openssl pkcs12 -in <certificate>.pfx -info -noout

# Extract the unencrypted private key
openssl pkcs12 \
  -in <certificate>.pfx \
  -nocerts \
  -nodes \
  -out /etc/pki/tls/private/<server>.key

# Extract the leaf certificate associated with the private key
openssl pkcs12 \
  -in <certificate>.pfx \
  -clcerts \
  -nokeys \
  -out /tmp/<server>-pfx/<server>-leaf.crt

# Extract all parent CA certificates included in the PFX
# This can include intermediate CA certificates and the root CA certificate.
openssl pkcs12 \
  -in <certificate>.pfx \
  -cacerts \
  -nokeys \
  -out /tmp/<server>-pfx/<server>-ca-chain.pem
```

Inspect the leaf certificate:

```bash
openssl x509 \
  -in /tmp/<server>-pfx/<server>-leaf.crt \
  -noout \
  -subject \
  -issuer \
  -dates
```

Split the extracted CA chain into individual PEM files:

```bash
mkdir -p /tmp/<server>-pfx/ca-certs

awk '
/-----BEGIN CERTIFICATE-----/ {
    count++
    file=sprintf("/tmp/<server>-pfx/ca-certs/cert-%02d.pem", count)
}
file { print > file }
/-----END CERTIFICATE-----/ {
    close(file)
    file=""
}
' /tmp/<server>-pfx/<server>-ca-chain.pem
```

Display the subject, issuer, and fingerprint for each CA certificate:

```bash
for cert in /tmp/<server>-pfx/ca-certs/cert-*.pem; do
    echo "===== ${cert} ====="
    openssl x509 \
      -in "${cert}" \
      -noout \
      -subject \
      -issuer \
      -fingerprint \
      -sha256
done
```

Identify the root CA certificate.

A root CA is commonly self-signed, meaning its `subject` and `issuer` are identical. Confirm the identified root CA against approved PKI documentation or the known root CA fingerprint.

Move the identified root CA certificate out of the intermediate-chain directory:

```bash
mv /tmp/<server>-pfx/ca-certs/cert-<root-number>.pem \
  /tmp/<server>-pfx/<server>-root-ca.crt
```

Create an intermediate-only chain file using the remaining CA certificates. Order certificates from the CA that issued the leaf certificate upward toward the root.

Single intermediate CA example:

```bash
cat \
  /tmp/<server>-pfx/ca-certs/cert-01.pem \
  > /tmp/<server>-pfx/<server>-intermediate-chain.pem
```

Multiple intermediate CA example:

```bash
cat \
  /tmp/<server>-pfx/ca-certs/cert-01.pem \
  /tmp/<server>-pfx/ca-certs/cert-02.pem \
  > /tmp/<server>-pfx/<server>-intermediate-chain.pem
```

Verify the leaf certificate against the intermediate chain and trusted root CA:

```bash
openssl verify \
  -CAfile /tmp/<server>-pfx/<server>-root-ca.crt \
  -untrusted /tmp/<server>-pfx/<server>-intermediate-chain.pem \
  /tmp/<server>-pfx/<server>-leaf.crt
```

Expected result:

```text
/tmp/<server>-pfx/<server>-leaf.crt: OK
```

Create the Apache full-chain certificate file:

```bash
cat \
  /tmp/<server>-pfx/<server>-leaf.crt \
  /tmp/<server>-pfx/<server>-intermediate-chain.pem \
  > /etc/pki/tls/certs/<server>-fullchain.crt
```

> **Note:** Do not normally append the root CA certificate. Apache presents the leaf certificate and intermediate CA certificates; clients validate the chain using their trusted root CA certificate store.

Set ownership, permissions, and SELinux context:

```bash
chown root:root /etc/pki/tls/private/<server>.key
chmod 0600 /etc/pki/tls/private/<server>.key
restorecon -v /etc/pki/tls/private/<server>.key

chown root:root /etc/pki/tls/certs/<server>-fullchain.crt
chmod 0644 /etc/pki/tls/certs/<server>-fullchain.crt
restorecon -v /etc/pki/tls/certs/<server>-fullchain.crt
```

Reference the combined certificate file in the Apache virtual host:

```apache
SSLEngine on
SSLCertificateFile /etc/pki/tls/certs/<server>-fullchain.crt
SSLCertificateKeyFile /etc/pki/tls/private/<server>.key
```

Validate Apache and inspect the served certificate chain:

```bash
httpd -t
systemctl restart httpd

openssl s_client \
  -connect <server-name>:443 \
  -servername <server-name> \
  -showcerts
```

Remove temporary extracted certificate files according to the approved handling process after validation:

```bash
rm -rf /tmp/<server>-pfx
```

> **Note:** `SSLCACertificateFile` is not used to provide the server certificate chain. Use it only when Apache must validate client certificates for mutual TLS.

```bash
vi /etc/httpd/conf.d/site1-ssl.conf
```

Example:

```apache
<VirtualHost *:443>
    ServerName site1.example.internal
    ServerAlias site1
    DocumentRoot /var/www/site1

    <Directory /var/www/site1>
        Require all granted
        AllowOverride None
        Options -Indexes +FollowSymLinks
    </Directory>

    SSLEngine on
    SSLCipherSuite PROFILE=SYSTEM

    # Leaf certificate followed by intermediate certificates, when required
    SSLCertificateFile /etc/pki/tls/certs/site1.crt
    SSLCertificateKeyFile /etc/pki/tls/private/site1.key

    ErrorLog /var/log/httpd/site1-ssl-error.log
    CustomLog /var/log/httpd/site1-ssl-access.log combined
</VirtualHost>
```

Set private-key permissions:

```bash
chown root:root /etc/pki/tls/private/site1.key
chmod 0600 /etc/pki/tls/private/site1.key
restorecon -v /etc/pki/tls/private/site1.key
```

Validate and apply:

```bash
httpd -t
systemctl restart httpd
```

> **Note:** Certificate Subject Alternative Names must include the configured `ServerName` and required `ServerAlias` values.
>
> Use `SSLCipherSuite PROFILE=SYSTEM` to align Apache with the active RHEL cryptographic policy. Do not hard-code ciphers or TLS protocol settings without validating the applicable RHEL version, FIPS mode, and organizational baseline.

### Check FIPS and Crypto Policy

```bash
# Check whether FIPS mode is enabled
cat /proc/sys/crypto/fips_enabled

# Display the active system crypto policy
update-crypto-policies --show
```

> **FIPS note:** On RHEL 10, FIPS mode must be enabled during installation. Setting only the `FIPS` crypto policy does not make a non-FIPS installation compliant.

## Verify and Troubleshoot

```bash
# Validate Apache syntax, virtual hosts, and loaded modules
httpd -t
httpd -S
httpd -M

# Check service state and logs
systemctl status httpd
journalctl -u httpd -b --no-pager -n 100

# Check running processes and listening ports
pgrep -a httpd
ss -ltnp '( sport = :80 )'
ss -ltnp '( sport = :443 )'

# Check content ownership and SELinux context
ls -ldZ /var/www/site1
ls -lZ /var/www/site1/index.html

# Test local HTTP
curl -I http://localhost

# Inspect certificate metadata
openssl x509 \
  -in /etc/pki/tls/certs/site1.crt \
  -noout \
  -subject \
  -issuer \
  -dates

# Inspect the live TLS certificate chain
openssl s_client \
  -connect localhost:443 \
  -servername site1.example.internal \
  -showcerts
```

## Important Tips

- Use `/etc/httpd/conf.d/` for local Apache configuration.
- Use `ServerRoot` to understand relative Apache paths; prefer absolute paths for local content, logs, certificates, and keys.
- Use `<VirtualHost>` for separate websites, `<Directory>` for file-system paths, and `<Location>` for URL paths.
- Validate every Apache change with `httpd -t`.
- Use `httpd -S` to verify virtual-host configuration and load order.
- Keep static content root-owned and read-only to Apache.
- Use `httpd_sys_content_t` for read-only content and `httpd_sys_rw_content_t` only for required writable paths.
- Use `semanage fcontext` and `restorecon` for custom web-content paths.
- Use `semanage port` and firewalld for nonstandard HTTP ports.
- Test a new virtual host or TLS configuration before removing the prior working configuration.

## References

- [Red Hat Enterprise Linux 10: Configuring the Apache HTTP web server](https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/10/html/deploying_web_servers_and_reverse_proxies/setting-up-the-apache-http-web-server)
- [Red Hat Enterprise Linux 10: Configuring SELinux for nonstandard service configurations](https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/10/html/using_selinux/configuring-selinux-for-applications-and-services-with-non-standard-configurations)
- [Apache HTTP Server 2.4: Configuration Sections](https://httpd.apache.org/docs/2.4/sections.html)
- `man httpd`
- `man httpd.conf`
- `man mod_ssl`
- `man semanage-fcontext`
- `man restorecon`
- `man firewall-cmd`
- `man openssl-s_client`

---
layout: default
title: Apache HTTP
parent: Quick Reference
grand_parent: RHEL
nav_order: 17
---

# Managing Apache HTTP Services

Apache installation, configuration, virtual hosts, SELinux, firewalld, and TLS basics.

> **Scope:** RHEL 8–10 systems.  
> **Administrative workflow:** Run configuration changes from the root shell after `sudo -i`.  
> **Content source:** Install packages from approved Satellite repositories.

## Install and Manage Apache

```bash
# Install Apache and mod_ssl
dnf install -y httpd mod_ssl

# Enable, inspect, reload, or restart httpd
systemctl enable --now httpd
systemctl status httpd
systemctl reload httpd
systemctl restart httpd
```

## Configuration Locations

| Location | Purpose |
|---|---|
| `/etc/httpd/conf/httpd.conf` | Main Apache configuration. |
| `/etc/httpd/conf.d/` | Local configuration drop-ins. |
| `/etc/httpd/conf.modules.d/` | Packaged module configuration. |
| `/var/www/html/` | Default content directory. |
| `/var/log/httpd/` | Access and error logs. |

> Create local configuration in `/etc/httpd/conf.d/`. Do not change package-provided configuration unless an approved procedure requires it.

## Core Directives

| Directive | Purpose |
|---|---|
| `ServerRoot "/etc/httpd"` | Base for relative configuration and runtime paths. |
| `ServerName` / `ServerAlias` | Primary and additional virtual-host names. |
| `DocumentRoot` | Web-content directory. |
| `Listen` | Listening address or port. |
| `DirectoryIndex` | Default directory-request file. |
| `ErrorLog` / `CustomLog` | Error/access log path and format. |
| `Redirect` | Redirect one URL path to another. |
| `User apache` / `Group apache` | Global Apache worker-process account/group; do not place in `<VirtualHost>`. |

Apache starts with privileges needed to bind ports and open logs, then normally runs workers as `apache:apache`.

> Do not change `User` or `Group` merely to grant write access. Keep static content read-only and use narrowly scoped writable directories with `httpd_sys_rw_content_t`.

Relative paths resolve from `ServerRoot`, normally `/etc/httpd`:

```apache
ServerRoot "/etc/httpd"
ErrorLog logs/error_log
```

Prefer absolute paths for locally managed logs, certificates, keys, and content. Verify `ServerRoot` with `grep -E '^[[:space:]]*ServerRoot' /etc/httpd/conf/httpd.conf`.

## Configuration Blocks and Directory Access

| Block | Applies to | Purpose |
|---|---|---|
| `<VirtualHost>` | IP, port, or hostname | Separate site or listener. |
| `<Directory>` | File-system directory | Directory access and options. |
| `<Files>` | Filename | Directives for specified files. |
| `<Location>` | URL path | Directives for URL paths, not file-system paths. |
| `<IfModule>` | Loaded module | Apply settings only when module is loaded. |

```apache
# Virtual host container
<VirtualHost *:80>
    ServerName site1.example.internal
</VirtualHost>

# Filesystem directory access
<Directory /var/www/site1>
    Require all granted
</Directory>

# URL path access
<Location /admin>
    Require all denied
</Location>

# Filename access
<Files ".htaccess">
    Require all denied
</Files>

# Conditional module directives
<IfModule ssl_module>
    SSLEngine on
</IfModule>
```

> Use `<Directory>` for file-system paths and `<Location>` for URLs. Do not use `<Location>` as a substitute for file-system access control.

| Directive | Purpose |
|---|---|
| `Require all granted` / `Require all denied` | Allow / deny access. |
| `AllowOverride None` | Ignore `.htaccess` files. |
| `Options -Indexes` | Disable directory listings. |
| `Options +FollowSymLinks` | Permit symbolic-link following. |
| `Options None` | Disable directory options. |

### `.htaccess` and `AllowOverride`

Use centrally managed configuration by default (`AllowOverride None`), which keeps configuration in `/etc/httpd/conf.d/` and avoids Apache searching directories for `.htaccess` files. Enable overrides only for approved application or delegated-administration requirements.

| Requirement | Setting |
|---|---|
| Centrally managed site | `AllowOverride None` |
| Rewrite/redirect rules in `.htaccess` | `AllowOverride FileInfo` |
| Only selected rewrite directives | `AllowOverride None` with `AllowOverrideList RewriteEngine RewriteRule RewriteCond` |
| Broad application requirement | `AllowOverride All` |

```apache
# Limited .htaccess support
<Directory /var/www/site1>
    Require all granted
    AllowOverride FileInfo
    Options -Indexes +FollowSymLinks
</Directory>

# Specific directive allowlist
<Directory /var/www/site1>
    Require all granted
    AllowOverride None
    AllowOverrideList RewriteEngine RewriteRule RewriteCond
    Options -Indexes +FollowSymLinks
</Directory>

# Recommended baseline
<Directory /var/www/site1>
    Require all granted
    AllowOverride None
    Options -Indexes +FollowSymLinks
</Directory>
```

{: .warning }
> Do not use `AllowOverride All` unless explicitly required. Limit overrides to required directories; do not enable them globally or under `<Directory />`. Use `AllowOverride None` and `Options -Indexes` unless application requirements differ.

## HTTP Virtual Hosts

Create a virtual-host configuration file such as `/etc/httpd/conf.d/site1.conf`:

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

```bash
# Create document root and index page
mkdir -p /var/www/site1
vi /var/www/site1/index.html

# Set ownership, permissions, and SELinux context
chown root:root /var/www/site1 /var/www/site1/index.html
chmod 0755 /var/www/site1
chmod 0644 /var/www/site1/index.html
restorecon -RFv /var/www/site1

# Test syntax, reload httpd, and inspect virtual hosts
httpd -t
systemctl reload httpd
httpd -S
```

> Apache uses the first applicable loaded virtual host as the default for unmatched requests. Use `httpd -S` to review parsing and load order.

### HTTP-to-HTTPS Redirect

```apache
<VirtualHost *:80>
    ServerName site1.example.internal
    ServerAlias site1

    Redirect permanent / https://site1.example.internal/
</VirtualHost>
```

| Status | Meaning |
|---|---|
| `permanent` | HTTP `301`; clients can cache it. |
| `temp` | HTTP `302`; temporary redirect. |
| `seeother` | HTTP `303`; retrieve target with `GET`. |
| `gone` | HTTP `410`; resource permanently removed. |

> For multiple HTTP sites, give each port-`80` virtual host a distinct `ServerName` and redirect target.

## SELinux and Firewall

`/var/www/` content normally maps to `httpd_sys_content_t`. For other paths, create persistent file-context rules.

```bash
# Read-only content
semanage fcontext -a -t httpd_sys_content_t "/srv/www/site1(/.*)?"
restorecon -RFv /srv/www/site1

# Writable application content
semanage fcontext -a -t httpd_sys_rw_content_t "/srv/www/site1/uploads(/.*)?"
restorecon -RFv /srv/www/site1/uploads
```

| Content | Ownership | Typical mode | SELinux type |
|---|---|---|---|
| Static content/application code | `root:root` | Directories `0755`, files `0644` | `httpd_sys_content_t` |
| Required writable paths, such as uploads/cache | Application-specific | Minimum required | `httpd_sys_rw_content_t` |

{: .warning }
> Limit Apache write access to required paths. Do not make the entire `DocumentRoot` writable by Apache unless the application design requires it.

```bash
# Allow HTTP/HTTPS in firewalld and verify
firewall-cmd --permanent --add-service=http
firewall-cmd --permanent --add-service=https
firewall-cmd --reload
firewall-cmd --list-services
```

### Nonstandard HTTP Port

Apache requires both `Listen` and an SELinux `http_port_t` label.

```apache
Listen 3131

<VirtualHost *:3131>
    ServerName site1.example.internal
    DocumentRoot /var/www/site1
</VirtualHost>
```

```bash
# Label port 3131 for SELinux (use -m if already labeled)
semanage port -a -t http_port_t -p tcp 3131
semanage port -m -t http_port_t -p tcp 3131

# Open port in firewalld
firewall-cmd --permanent --add-port=3131/tcp
firewall-cmd --reload

# Validate config, restart httpd, and verify listener
httpd -t
systemctl restart httpd
ss -ltnp '( sport = :3131 )'
```

## TLS and HTTPS

Use `mod_ssl` and the active system cryptographic policy in a TLS virtual-host file such as `/etc/httpd/conf.d/site1-ssl.conf`:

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

    # Leaf certificate followed by intermediate certificates when required
    SSLCertificateFile /etc/pki/tls/certs/site1.crt
    SSLCertificateKeyFile /etc/pki/tls/private/site1.key

    ErrorLog /var/log/httpd/site1-ssl-error.log
    CustomLog /var/log/httpd/site1-ssl-access.log combined
</VirtualHost>
```

```bash
# Secure private key ownership, permissions, and SELinux context
chown root:root /etc/pki/tls/private/site1.key
chmod 0600 /etc/pki/tls/private/site1.key
restorecon -v /etc/pki/tls/private/site1.key

# Validate syntax and restart httpd
httpd -t
systemctl restart httpd
```

> Certificate Subject Alternative Names must include `ServerName` and required `ServerAlias` values.
>
> Use `SSLCipherSuite PROFILE=SYSTEM` to align with the active RHEL crypto policy. Do not hard-code ciphers or TLS protocols without validating RHEL version, FIPS mode, and baseline requirements.

### Import Certificates from PKCS#12 (`.pfx`)

A PFX can contain the private key, leaf certificate, intermediate certificates, and root CA. When exporting from Windows, **Include all certificates in the certification path if possible** can include the available chain.

For Apache HTTP Server 2.4, configure:

1. Private key: `SSLCertificateKeyFile`
2. Combined server certificate file: `SSLCertificateFile`
   - Leaf first
   - Intermediate CA certificates next
   - Root CA normally excluded

{: .warning }
> `-nodes` extracts an unencrypted private key. Protect it with `root:root`, mode `0600`, policy-defined SELinux context, and approved handling/storage procedures.

```bash
umask 077
mkdir -p /tmp/<server>-pfx

# Inspect before extraction
openssl pkcs12 -in <certificate>.pfx -info -noout

# Private key
openssl pkcs12 \
  -in <certificate>.pfx \
  -nocerts \
  -nodes \
  -out /etc/pki/tls/private/<server>.key

# Leaf certificate
openssl pkcs12 \
  -in <certificate>.pfx \
  -clcerts \
  -nokeys \
  -out /tmp/<server>-pfx/<server>-leaf.crt

# Parent CA certificates; can include intermediates and root
openssl pkcs12 \
  -in <certificate>.pfx \
  -cacerts \
  -nokeys \
  -out /tmp/<server>-pfx/<server>-ca-chain.pem

# Inspect leaf
openssl x509 \
  -in /tmp/<server>-pfx/<server>-leaf.crt \
  -noout \
  -subject \
  -issuer \
  -dates
```

Split the CA chain:

```bash
# Split CA chain bundle into individual PEM files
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

Inspect CA certificates:

```bash
# Inspect each extracted CA certificate to identify root vs. intermediates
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

Identify the root CA. It is commonly self-signed, with identical subject and issuer; confirm against approved PKI documentation or known root fingerprint.

```bash
# Separate the root CA certificate from the intermediate certificates
mv /tmp/<server>-pfx/ca-certs/cert-<root-number>.pem \
  /tmp/<server>-pfx/<server>-root-ca.crt
```

Create the intermediate-only chain, ordered from the leaf issuer toward the root:

```bash
# One intermediate
cat \
  /tmp/<server>-pfx/ca-certs/cert-01.pem \
  > /tmp/<server>-pfx/<server>-intermediate-chain.pem

# Multiple intermediates
cat \
  /tmp/<server>-pfx/ca-certs/cert-01.pem \
  /tmp/<server>-pfx/ca-certs/cert-02.pem \
  > /tmp/<server>-pfx/<server>-intermediate-chain.pem
```

Verify and create Apache full chain:

```bash
openssl verify \
  -CAfile /tmp/<server>-pfx/<server>-root-ca.crt \
  -untrusted /tmp/<server>-pfx/<server>-intermediate-chain.pem \
  /tmp/<server>-pfx/<server>-leaf.crt

# Expected:
# /tmp/<server>-pfx/<server>-leaf.crt: OK

cat \
  /tmp/<server>-pfx/<server>-leaf.crt \
  /tmp/<server>-pfx/<server>-intermediate-chain.pem \
  > /etc/pki/tls/certs/<server>-fullchain.crt
```

Do not normally append the root CA; Apache presents the leaf and intermediates while clients use their trusted root store.

```bash
# Set ownership, permissions, and SELinux labels on key and fullchain certificate
chown root:root /etc/pki/tls/private/<server>.key
chmod 0600 /etc/pki/tls/private/<server>.key
restorecon -v /etc/pki/tls/private/<server>.key

chown root:root /etc/pki/tls/certs/<server>-fullchain.crt
chmod 0644 /etc/pki/tls/certs/<server>-fullchain.crt
restorecon -v /etc/pki/tls/certs/<server>-fullchain.crt
```

```apache
SSLEngine on
SSLCertificateFile /etc/pki/tls/certs/<server>-fullchain.crt
SSLCertificateKeyFile /etc/pki/tls/private/<server>.key
```

```bash
# Validate syntax and restart httpd
httpd -t
systemctl restart httpd

# Verify the served certificate chain
openssl s_client \
  -connect <server-name>:443 \
  -servername <server-name> \
  -showcerts

# Remove temporary extraction directory
rm -rf /tmp/<server>-pfx
```

> Remove temporary extracted content under the approved handling process after validation.
>
> `SSLCACertificateFile` does **not** provide the server chain; use it only when Apache validates client certificates for mutual TLS.

### FIPS and Crypto Policy

```bash
# Check FIPS mode and active system crypto policy
cat /proc/sys/crypto/fips_enabled
update-crypto-policies --show
```

> **FIPS note:** RHEL 10 FIPS mode must be enabled during installation. Setting only the `FIPS` crypto policy does not make a non-FIPS installation compliant.

## Verify and Troubleshoot

| Check | Command |
|---|---|
| Test configuration syntax | `httpd -t` |
| List parsed virtual hosts | `httpd -S` |
| List loaded modules | `httpd -M` |
| Check `httpd` service status | `systemctl status httpd` |
| View current-boot `httpd` logs | `journalctl -u httpd -b --no-pager -n 100` |
| List `httpd` processes | `pgrep -a httpd` |
| Check port 80 / 443 listeners | `ss -ltnp '( sport = :80 )'`; `ss -ltnp '( sport = :443 )'` |
| Check content SELinux labels | `ls -ldZ /var/www/site1`; `ls -lZ /var/www/site1/index.html` |
| Test local HTTP response | `curl -I http://localhost` |

Inspect a certificate file and test the active TLS listener:

```bash
openssl x509 \
  -in /etc/pki/tls/certs/site1.crt \
  -noout \
  -subject \
  -issuer \
  -dates

openssl s_client \
  -connect localhost:443 \
  -servername site1.example.internal \
  -showcerts
```

## Important Tips

- Use `/etc/httpd/conf.d/` for locally managed configuration.
- Use `ServerRoot` to interpret relative paths; prefer absolute local paths.
- Use `<VirtualHost>` for sites, `<Directory>` for file-system paths, and `<Location>` for URL paths.
- Validate every change with `httpd -t`; use `httpd -S` to inspect virtual-host load order.
- Keep static content root-owned and read-only; use `httpd_sys_rw_content_t` only for required writable paths.
- Use `semanage fcontext` plus `restorecon` for custom content paths.
- Use `semanage port` and firewalld for nonstandard HTTP ports.
- Test virtual-host and TLS changes before removing a known-good configuration.

## References

| Topic | Reference |
|---|---|
| Configuring Apache HTTP Server | [Red Hat Enterprise Linux 10: Configuring the Apache HTTP web server](https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/10/html/deploying_web_servers_and_reverse_proxies/setting-up-the-apache-http-web-server) |
| SELinux for nonstandard services | [Red Hat Enterprise Linux 10: Configuring SELinux for nonstandard service configurations](https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/10/html/using_selinux/configuring-selinux-for-applications-and-services-with-non-standard-configurations) |
| Apache Configuration Sections | [Apache HTTP Server 2.4: Configuration Sections](https://httpd.apache.org/docs/2.4/sections.html) |
| Apache daemon & config | `man httpd`; `man httpd.conf` |
| SSL/TLS module | `man mod_ssl` |
| SELinux file contexts | `man semanage-fcontext`; `man restorecon` |
| Firewall CLI | `man firewall-cmd` |
| OpenSSL TLS client | `man openssl-s_client` |

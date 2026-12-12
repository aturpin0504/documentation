---
layout: default
title: "Package Management"
parent: Quick Reference
grand_parent: RHEL
nav_order: 7
---

# Package Management

Daily `dnf` and `rpm` use, Satellite-managed content, repository inspection, and custom RPM signing.

> **Scope:** RHEL 8–10 systems using Bash.  
> **Administrative workflow:** Authorized administrators begin administrative work with `sudo -i`. Unless noted otherwise, state-changing commands run from the resulting root shell.  
> **Content source:** Managed hosts obtain packages and metadata from approved repositories synchronized through Satellite or another approved internal source. Do not assume direct internet access.

{: .note }
> Use `dnf` consistently on RHEL 8–10. `yum` might exist as a RHEL 8/9 compatibility command but should not be used in procedures, scripts, or documentation.

Most managed hosts consume repositories synchronized daily by Satellite through the **Library** environment and Default Organization View; they do not require separately created or promoted custom Content Views for routine availability. New content becomes available after synchronization when the repository is enabled and host metadata refreshes.

> **Exception:** Some hosts use custom Content Views, Lifecycle Environments, or separately managed repositories. Follow the assigned content model for those hosts.

## Satellite-Managed Host Content

This section covers **host-side** tasks. See the **Satellite Management** reference for Satellite registration prerequisites, manifests, synchronization, Content Views, Lifecycle Environments, activation keys, Content Credentials, maintenance, backup, and upgrades.

`subscription-manager` manages host registration and repository entitlement data.

```bash
# Register, refresh, inspect, or unregister
subscription-manager register \
  --org="<organization>" \
  --activationkey="<activation-key>"

subscription-manager refresh
subscription-manager identity
subscription-manager status
subscription-manager repos --list-enabled
subscription-manager repos --list
subscription-manager unregister

# Inspect through DNF
dnf repolist
dnf repolist --all
dnf repoinfo <repo-id>
```

### Daily-Synchronized Repository Model

For Library/Default Organization View hosts:

1. Satellite synchronizes enabled repositories on the approved schedule.
2. Newly synchronized package versions and errata become available through enabled repositories.
3. Hosts retrieve metadata according to DNF expiration settings or administrator refresh.
4. Package transactions use versions currently available through Satellite.

```bash
# Refresh entitlement metadata, rebuild DNF cache, and list available updates
subscription-manager refresh
dnf clean metadata
dnf makecache
dnf repolist
dnf check-update
dnf list --upgrades
```

{: .warning }
> **Rolling-content model:** Available versions can change after daily synchronization. Before maintenance, record installed and target versions, enabled repositories, and the DNF transaction summary. Test application-impacting updates before broad deployment when practical.

```bash
# Compare installed vs. available versions and update a single package
rpm -q <package-name>
dnf list --available <package-name>
dnf repoquery --info <package-name>
dnf update <package-name>
```

> **Custom repositories:** Satellite custom products and repositories are disabled by default. Enable required custom content through the approved activation key, host configuration, or content override.
>
> **Registration changes:** Registering, unregistering, or changing repository enablement can affect patching, installation, compliance scanning, and access to required content. Confirm organization, activation key, Library or Lifecycle Environment assignment, enabled repositories, and applicable overrides first.
>
> `subscription-manager` regenerates `/etc/yum.repos.d/redhat.repo`; do not edit it manually. Manage Satellite-provided repositories through Satellite and `subscription-manager`. Use local `.repo` files only for approved custom repositories.

## Repository Inspection and Approved Custom Repositories

```bash
# Inspect configured repositories
dnf repolist
dnf repolist --all
dnf repoinfo <repo-id>
ls -l /etc/yum.repos.d/

grep -R -E '^\[|^name=|^baseurl=|^enabled=|^gpgcheck=|^gpgkey=' \
  /etc/yum.repos.d/

grep -E '^[[:space:]]*(gpgcheck|repo_gpgcheck|sslverify|installonly_limit|best|clean_requirements_on_remove)' \
  /etc/dnf/dnf.conf

# Create, remove, or refresh an approved local repository definition
vi /etc/yum.repos.d/custom.repo
rm -f /etc/yum.repos.d/<name>.repo
dnf clean all
dnf makecache
```

Use local `.repo` files only for approved custom, third-party, disconnected, or internally hosted repositories. Do not use direct external URLs unless explicitly approved and reachable through the organization's architecture.

```ini
[custom-apps]
name=Custom Applications
baseurl=https://repository.example.internal/rhel/<major-version>/x86_64/
enabled=1
gpgcheck=1
gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-custom
sslverify=1
```

| Parameter | Description |
|---|---|
| `[repo-id]` | Unique ID used in `dnf` commands. |
| `name` / `baseurl` | Human-readable description / internal repository location. |
| `enabled` | `1` enables; `0` disables. |
| `gpgcheck` / `gpgkey` | Enable RPM signature verification / public key location. |
| `sslverify` | Validate repository-server certificate. |

{: .warning }
> Do not disable `gpgcheck` or `sslverify` without explicit authorization and accepted risk. Prefer signed RPMs, trusted internal public keys, valid TLS certificates, and Satellite-managed Content Credentials.

## Package Management with `dnf`

| Task | Command |
|---|---|
| Install one or more packages | `dnf install <package>` / `dnf install <package1> <package2>` |
| Install noninteractively | `dnf install -y <package>` |
| Remove a package | `dnf remove <package>` |
| Remove unused dependencies | `dnf autoremove` |
| Check for available updates | `dnf check-update` |
| Update all or a specific package | `dnf update` / `dnf update <package>` |
| Synchronize packages with repository versions | `dnf distro-sync` |
| Clean cache / metadata / rebuild cache | `dnf clean all`; `dnf clean metadata`; `dnf makecache` |

> `dnf check-update` exits with status `100` when updates are available.

{: .warning }
> Before `dnf update`, `dnf distro-sync`, `dnf autoremove`, or `dnf remove`, review the transaction summary and confirm packages, dependencies, kernels, and services align with the approved maintenance plan.

### Search and Query

| Task | Command |
|---|---|
| Search repositories by keyword | `dnf search <keyword>`; `dnf search all <keyword>` |
| Show package details | `dnf info <package>` |
| Find which package provides a file | `dnf provides '*/<filename>'` |
| List all / installed / available / upgradable packages | `dnf list`; `dnf list --installed`; `dnf list --available`; `dnf list --upgrades` |
| Filter installed or available packages | `dnf list --installed <pattern>`; `dnf list --available <pattern>` |
| Search installed RPMs | <code>rpm -qa &#124; grep -i &lt;pattern&gt;</code> |
| Query installed package info / files / file owner | `rpm -qi <package-name>`; `rpm -ql <package-name>`; `rpm -qf <path>` |
| Query repository package files / dependencies / reverse deps | `dnf repoquery -l <package-name>`; `dnf repoquery --requires <package-name>`; `dnf repoquery --whatrequires <package-name>` |

Examples:

```bash
dnf provides /usr/sbin/semanage
rpm -qf /usr/sbin/sshd
```

### Package Groups

| Task | Command |
|---|---|
| List visible / hidden package groups | `dnf group list`; `dnf group list --hidden` |
| Inspect a package group | `dnf group info "<group-name>"` |
| Install / remove a package group | `dnf group install "<group-name>"`; `dnf group remove "<group-name>"` |

> Group availability depends on enabled and synchronized repositories. Library/Default Organization View hosts consume groups available in Library.

## Application Streams and Module Streams

### RHEL 8 and RHEL 9

Some RHEL 8/9 Application Streams use DNF modules.

| Term | Meaning |
|---|---|
| Module | Application set, such as `php` or `nodejs`. |
| Stream | Major module version, such as `php:8.2`. |
| Profile | Use-case package set, such as `common`, `minimal`, or `devel`. |

| Task | Command |
|---|---|
| List all / specific module streams | `dnf module list`; `dnf module list <module-name>` |
| Enable a module stream | `dnf module enable <module>:<stream>` |
| Install a module stream profile | `dnf module install <module>:<stream>/<profile>` |
| Reset module state and sync | `dnf module reset <module-name>`; `dnf distro-sync` |

{: .warning }
> Only one stream can be active per module. Before enabling, resetting, or switching streams, review package replacements, removals, downgrades, and upgrades.

### RHEL 10

RHEL 10 Application Streams are RPM content; modularity is deprecated and is not intended for RHEL 10 Application Streams.

| Task | Command |
|---|---|
| Search / inspect / install standard RPMs | `dnf search <package>`; `dnf info <package>`; `dnf install <package>` |
| Query repository package metadata | `dnf repoquery --info <package>` |

## PHP Version Upgrades

PHP upgrades are application changes, not routine updates. Confirm compatibility, extensions, configuration, maintenance window, rollback, and target content availability before proceeding.

| RHEL version | Version-selection method | Upgrade approach |
|---|---|---|
| RHEL 8 | Module streams | Reset current stream, enable target stream, run `dnf distro-sync`. |
| RHEL 9 | Base RPM or module stream, based on enabled content | Use `dnf module switch-to` for modular content; use standard DNF for RPM content. |
| RHEL 10 | Versioned RPM packages | Inventory extensions, deliberately remove prior set, install approved target packages/extensions. |

{: .warning }
> Before any PHP upgrade, create an application-aware backup and document current PHP version and packages, extensions, PHP and FPM configuration, web-server configuration, compatibility, rollback procedure, and required restart sequence.

### Pre-Upgrade Inspection

```bash
# Record current PHP version, packages, extensions, and INI files
php -v
dnf list --installed 'php*'
rpm -qa 'php*' | sort
php -m | sort
php --ini

# Check related service states
systemctl status php-fpm
systemctl status httpd
systemctl status nginx

# List available PHP packages
dnf list --available 'php*'
```

> PHP versions and extensions depend on the host's enabled repositories and current Satellite synchronization state.

### RHEL 8 PHP Module Streams

```bash
# Identify stream and synchronize existing content
dnf module list php
dnf module info php
dnf distro-sync

# Switch to approved stream
dnf module reset php
dnf module enable php:<target-stream>
dnf distro-sync

# Verify
php -v
dnf module list php
rpm -qa 'php*' | sort
php -m | sort
```

{: .warning }
> Switching streams replaces packages from the previous stream. Back up application data/configuration, follow application migration guidance, and reinstall or rebuild non-RPM extensions, such as PECL extensions.

### RHEL 9 PHP RPM or Module Content

```bash
# Inspect current PHP state
php -v
dnf list --installed 'php*'
dnf module list php
dnf module info php

# When target content is modular
dnf module switch-to php:<target-stream>

# Example
dnf module switch-to php:8.2

# Verify
php -v
dnf module list php
rpm -qa 'php*' | sort
php -m | sort

# When target content is non-modular
dnf search php
dnf info php
dnf install <php-package>
```

{: .warning }
> Review removals, replacements, dependencies, and extension changes before switching streams. Test the application after upgrade and restart only required services.

### RHEL 10 Versioned PHP RPMs

RHEL 10 does not use modular PHP. For example, PHP 8.3 is provided through `php`, and PHP 8.4 can be provided through versioned `php8.4*` packages when available in assigned repositories.

```bash
# Inspect installed and available content
php -v
dnf list --installed 'php*'
dnf list --available 'php*'
dnf search php8.4

# Record extensions, then deliberately remove prior PHP packages
dnf list --installed 'php*'
php -m | sort
dnf remove 'php*'

# Example approved PHP 8.4 installation
dnf install \
  php8.4-common \
  php8.4-cli \
  <required-extension-package> \
  <required-extension-package>

# Locate published FPM package when required
dnf search php8.4
dnf repoquery --whatprovides '*/php-fpm'

# Verify
php -v
php -m | sort
php --ini
rpm -qa 'php*' | sort
```

Restart and verify only applicable services:

```bash
# Apache workload
systemctl restart php-fpm
systemctl restart httpd
systemctl status php-fpm
systemctl status httpd

# nginx workload
systemctl restart php-fpm
systemctl restart nginx
systemctl status php-fpm
systemctl status nginx
```

{: .warning }
> Do not use `dnf --allowerasing` as a PHP-version-change shortcut on RHEL 10; it can remove extensions unexpectedly. Inventory extensions, remove the prior PHP set deliberately, and explicitly install the approved target packages and extensions.

### Post-Upgrade Validation

```bash
# Verify PHP version, extensions, INI configuration, and installed packages
php -v
php -m | sort
php --ini
rpm -qa 'php*' | sort

# Review service logs for errors
journalctl -u php-fpm -b --no-pager -n 100
journalctl -u httpd -b --no-pager -n 100
journalctl -u nginx -b --no-pager -n 100
```

Run the approved application functional test, health check, or smoke test before closing maintenance.

## `rpm` Commands

Use `dnf` for dependency-aware installation and updates. Use `rpm` primarily for installed-package queries, local RPM inspection, verification, and signatures.

| Task | Command |
|---|---|
| Query uninstalled RPM name / info / file list | `rpm -qp <file.rpm>`; `rpm -qpi <file.rpm>`; `rpm -qpl <file.rpm>` |
| Query installed package info / files / file owner | `rpm -qi <package-name>`; `rpm -ql <package-name>`; `rpm -qf <path>` |
| Verify installed package / all packages | `rpm -V <package-name>`; `rpm -Va` |
| Verify RPM signature | `rpm --checksig <file.rpm>` |
| Import / list RPM public keys | `rpm --import <key-file>`; `rpm -qa 'gpg-pubkey*'` |

> `rpm -V` compares installed files with the RPM database. Configuration-file changes can be expected; investigate unexpected results before remediation.

## DNF Transaction History

| Task | Command |
|---|---|
| List DNF transactions | `dnf history` |
| Inspect a transaction | `dnf history info <transaction-id>` |
| Undo / redo a transaction | `dnf history undo <transaction-id>`; `dnf history redo <transaction-id>` |

{: .warning }
> Review transaction and dependency details before `undo` or `redo`. Later package changes can prevent complete reversal.

## GPG Keys and Custom RPM Signing

RPM signing verifies package integrity and origin. The private key signs RPMs; the corresponding public key is distributed to Satellite and clients.

{: .warning }
> Use approved signing algorithms, key sizes, passphrase protection, storage, backup, recovery, and rotation. Validate FIPS, STIG, and local requirements with the appropriate security authority before generating or replacing production keys.

| Component | Purpose | Handling |
|---|---|---|
| Private key | Signs RPMs | Restrict access; keep only on approved signing host or protected backup. |
| Public key | Verifies RPMs | Upload to Satellite and distribute to clients as required. |
| Signed RPM | RPM containing signature | Sign before repository publication. |
| Fingerprint | Unique key-pair identifier | Verify through an independent authorized channel. |

### Create and Configure a Signing Key

Perform all signing work on an approved signing host. Do not store private keys on ordinary managed RHEL servers.

```bash
dnf install -y gnupg2 rpm-sign

# If interactive key creation/signing reports a pinentry error
dnf install -y pinentry

# Generate an interactive key pair
gpg --full-generate-key
```

Use approved values for key type, size, expiration/rotation, passphrase, recovery, and custody. Use a role- or infrastructure-based identity, not an individual's name.

| Prompt | Example |
|---|---|
| Real name | `<organization> RPM Repository Signing Key` |
| Email | `<shared-signing-contact@example.invalid>` |
| Comment | `<repository-or-environment>` |

```bash
# List secret keys and fingerprint
gpg --list-secret-keys --keyid-format LONG
gpg --fingerprint "<key-id-or-identity>"

# Export and inspect the public key
gpg --export --armor "<key-id-or-identity>" > RPM-GPG-KEY-custom
gpg --show-keys RPM-GPG-KEY-custom

# Import locally when the signing host must verify this key
rpm --import RPM-GPG-KEY-custom
rpm -qa 'gpg-pubkey*'
```

Configure the signing identity (`%_gpg_name <key-id-or-identity>`) in the signing user's `~/.rpmmacros`:

```bash
# Append GPG signing identity to ~/.rpmmacros and verify
echo '%_gpg_name <key-id-or-identity>' >> ~/.rpmmacros
grep '^%_gpg_name' ~/.rpmmacros
```

Use a uniquely identifying approved key ID, fingerprint, full name, or email.

### Sign and Verify RPMs

```bash
# Sign RPM packages and verify signatures
rpmsign --addsign /path/to/package-1.0-1.x86_64.rpm
rpmsign --addsign ./*.rpm
rpm --checksig /path/to/package-1.0-1.x86_64.rpm
```

{: .warning }
> Re-signing changes an RPM checksum. Sign before publication. Treat re-signed published RPMs as updated content and follow the approved repository-content change process.

### Trust and Distribute the Public Key

For standalone or internally managed repositories:

```bash
# Install public key, import into RPM database, and verify
install -m 0644 RPM-GPG-KEY-custom \
  /etc/pki/rpm-gpg/RPM-GPG-KEY-custom

rpm --import /etc/pki/rpm-gpg/RPM-GPG-KEY-custom
rpm -qa 'gpg-pubkey*'
rpm --checksig package.rpm
```

For Satellite custom repositories:

1. Create a **GPG Key** Content Credential.
2. Upload or paste the public key.
3. Associate it with the custom product or repository.
4. Include the repository in the required Content View.
5. Publish and promote the Content View under the approved lifecycle process.
6. Confirm consuming hosts receive the content and validate signatures.

> Satellite Content Credentials associate GPG keys and SSL CA certificates with custom content. Keep detailed Satellite UI and Hammer procedures in the Satellite Management reference.

### Standalone Repository Metadata

```bash
# Generate repository metadata and test query
createrepo_c /path/to/repo
dnf repoquery --repo=<repo-id>
```

Run `createrepo_c` after placing signed RPMs in a standalone internal repository.

### Private-Key Backup and Recovery

{: .warning }
> Private keys can sign packages as their identity. Export only for authorized backup, recovery, or controlled migration; store and transfer only through approved protected methods.

```bash
# Identify the key
gpg --list-secret-keys --keyid-format LONG
gpg --fingerprint "<key-id-or-identity>"

# Export key material and owner trust
gpg --armor \
  --output RPM-GPG-KEY-custom-private.asc \
  --export-secret-keys "<key-id-or-identity>"

gpg --armor \
  --output RPM-GPG-KEY-custom.asc \
  --export "<key-id-or-identity>"

gpg --export-ownertrust > ownertrust.txt

# Restrict local exports
chmod 0600 RPM-GPG-KEY-custom-private.asc
chmod 0600 ownertrust.txt
chmod 0644 RPM-GPG-KEY-custom.asc
```

Store private-key exports and recovery material in an approved protected repository or vault. Retain the public key and verified fingerprint with recovery documentation.

Import an existing key only for authorized recovery or migration:

```bash
# Import backed-up keys and owner trust
gpg --import RPM-GPG-KEY-custom-private.asc
gpg --import RPM-GPG-KEY-custom.asc
gpg --import-ownertrust ownertrust.txt

# Verify imported key and fingerprint
gpg --list-secret-keys --keyid-format LONG
gpg --fingerprint "<key-id-or-identity>"

# Test signing and signature verification
rpmsign --addsign /path/to/package-1.0-1.x86_64.rpm
rpm --checksig /path/to/package-1.0-1.x86_64.rpm
```

After authorized migration, remove temporary private-key export files according to approved media-handling and sanitization procedures.

### Retire a GPG Key

Before removal, ensure replacement RPMs are signed with the successor key, the successor public key is distributed to Satellite and clients, repository associations and Content Views are updated, and retirement is authorized and documented.

```bash
# Confirm key fingerprint before removal
gpg --list-secret-keys --keyid-format LONG
gpg --fingerprint "<key-id-or-identity>"

# Delete secret key first, then public key
gpg --delete-secret-keys "<fingerprint>"
gpg --delete-keys "<fingerprint>"

# Verify key removal
gpg --list-keys
gpg --list-secret-keys
```

Remove or disassociate the Satellite Content Credential only after affected repositories and hosts have transitioned or no longer require the retired key.

### GPG Quick Reference

| Task | Command |
|---|---|
| List secret/public keys | `gpg --list-secret-keys --keyid-format LONG`; `gpg --list-keys` |
| Display fingerprint | `gpg --fingerprint "<key-id-or-identity>"` |
| Export public/private key | `gpg --export --armor "<identity>" > RPM-GPG-KEY-custom`; `gpg --armor --export-secret-keys "<identity>" > RPM-GPG-KEY-custom-private.asc` |
| Import GPG/RPM key | `gpg --import <key-file>`; `rpm --import RPM-GPG-KEY-custom` |
| List imported RPM keys | `rpm -qa 'gpg-pubkey*'` |
| Sign/verify RPM | `rpmsign --addsign package.rpm`; `rpm --checksig package.rpm` |
| Remove default signing identity | Remove `%_gpg_name` from `~/.rpmmacros`. |

## Important Tips

- Use `dnf` for installation, removal, updates, and dependency resolution; use `rpm` for queries, ownership, verification, and signature validation.
- Use `subscription-manager` for Satellite registration and repository-entitlement inspection; never manually edit `redhat.repo`.
- Do not add external repositories directly unless explicitly approved.
- Most hosts consume daily synchronized Library content; use Content Views and Lifecycle Environments only where curated, pinned, filtered, staged, or separately promoted content is required.
- Before updates, record installed and available versions, enabled repositories, and transaction details.
- Use module workflows only for RHEL 8/9 content that actually uses modules; use normal DNF/RPM workflows for RHEL 10 streams.
- Sign RPMs before publication and keep private signing keys only on approved signing infrastructure.
- Review and validate every DNF transaction before acceptance.

## References

| Topic | Reference |
|---|---|
| RHEL 8 documentation | [Red Hat Enterprise Linux 8 documentation](https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/8/) |
| RHEL 9 documentation | [Red Hat Enterprise Linux 9 documentation](https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/9/) |
| Managing software with DNF (RHEL 10) | [Red Hat Enterprise Linux 10: Managing software with the DNF tool](https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/10/html/managing_software_with_the_dnf_tool/) |
| Packaging and distributing software | [Red Hat Enterprise Linux 10: Packaging and distributing software](https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/10/html/packaging_and_distributing_software/) |
| Satellite 6.16: Managing content | [Red Hat Satellite 6.16: Managing content](https://docs.redhat.com/en/documentation/red_hat_satellite/6.16/html/managing_content/) |
| Satellite 6.16: Activation keys | [Red Hat Satellite 6.16: Managing activation keys](https://docs.redhat.com/en/documentation/red_hat_satellite/6.16/html/managing_content/managing_activation_keys_content-management) |
| DNF package manager | `man dnf` |
| RPM package manager & signing | `man rpm`; `man rpmsign` |
| Subscription Manager | `man subscription-manager` |
| Repository metadata | `man createrepo_c` |
| GNU Privacy Guard | `man gpg` |

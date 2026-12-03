---
layout: default
title: "Package Management"
parent: Quick Reference
grand_parent: RHEL
nav_order: 7
---

# Package Management

Daily package management with `dnf` and `rpm`, Satellite-managed host content, repository inspection, and custom RPM package signing.

> **Scope:** RHEL 8–10 systems using Bash.
>
> **Administrative workflow:** Authorized administrators begin administrative work with `sudo -i`. Unless otherwise noted, commands that modify system state are intended to run from the resulting root shell.
>
> **Content source:** Managed RHEL hosts obtain packages and repository metadata from approved Satellite Content Views or other approved internal repositories. Do not assume direct internet access from managed hosts.

{: .note }
> This guide uses `dnf` as the standard package-management command across RHEL 8–10.
>
> On RHEL 8 and RHEL 9, `yum` might be available as a compatibility command. Use `dnf` in procedures, scripts, and documentation for consistent RHEL 8–10 administration.

> **Content source:** Most managed RHEL hosts consume repositories synchronized daily by Satellite through the **Library** environment and Satellite's Default Organization View. These hosts do not use separately created or promoted custom Content Views.
>
> New content becomes available to hosts after the applicable repository synchronization completes, provided the repository is enabled for the host and the host refreshes repository metadata.
>
> **Exception:** Some systems can use custom Content Views, Lifecycle Environments, or separately managed custom repositories. Follow the host's assigned content model when those exceptions apply.
>
> Do not assume direct internet access from managed hosts.

## Satellite-Managed Host Content

This section covers **host-side** package-management tasks. For Satellite server registration prerequisites, manifests, repository synchronization, Content Views, Lifecycle Environments, activation-key creation, Content Credentials, maintenance, backup, and upgrades, see the **Satellite Management** reference.

On Satellite-managed hosts, `subscription-manager` manages registration and repository entitlement data.

Most managed hosts in this environment consume the repositories synchronized daily to Satellite through the **Library** environment and Default Organization View. This provides newly synchronized content to hosts without requiring administrators to create, publish, and promote separate custom Content Views for routine package availability.

Content availability can still depend on repository enablement, activation-key settings, host configuration, and content overrides.

```bash
# Register a host to Satellite using an organization and activation key
subscription-manager register \
  --org="<organization>" \
  --activationkey="<activation-key>"

# Refresh entitlement and repository data
subscription-manager refresh

# Display the registered system identity
subscription-manager identity

# Display host registration status
subscription-manager status

# List enabled repositories
subscription-manager repos --list-enabled

# List repositories available to the host
subscription-manager repos --list

# Inspect enabled repositories through DNF
dnf repolist

# Inspect enabled and disabled repositories
dnf repolist --all

# Display information about one enabled repository
dnf repoinfo <repo-id>

# Unregister a host
subscription-manager unregister
```

### Daily-Synchronized Repository Model

For hosts using the Default Organization View in the Library environment:

1. Satellite synchronizes enabled repositories on the approved schedule.
2. Newly synchronized package versions and errata become available through the enabled repositories.
3. Hosts retrieve current metadata according to DNF metadata-expiration settings or when an administrator refreshes metadata.
4. Package installation and update transactions use the versions currently available through the enabled Satellite repositories.

```bash
# Refresh Satellite entitlement and repository information
subscription-manager refresh

# Clear cached DNF repository metadata
dnf clean metadata

# Rebuild the local repository metadata cache
dnf makecache

# List enabled repositories and available updates
dnf repolist
dnf check-update
dnf list --upgrades
```

{: .warning }
> **Rolling-content model**
>
> Because repositories synchronize daily and most hosts consume Library content directly, available package versions can change after a repository synchronization.
>
> Before a maintenance action, record the current installed version, available target version, enabled repository, and DNF transaction summary. Test application-impacting updates before broad deployment when practical.

```bash
# Record installed package version
rpm -q <package-name>

# Record available package versions and source repository
dnf list --available <package-name>
dnf repoquery --info <package-name>

# Review the proposed update transaction before confirming
dnf update <package-name>
```

{: .note }
> **Custom repositories:** Custom products and repositories are disabled by default in Satellite. Ensure the applicable custom repository is enabled through the approved activation key, host configuration, or content override before expecting a host to consume that content.

{: .warning }
> **Host registration changes**
>
> Registering, unregistering, or changing repository enablement can affect patching, software installation, compliance scanning, and host access to required content.
>
> Confirm the host's organization, activation key, Library or Lifecycle Environment assignment, enabled repositories, and applicable content overrides before changing registration state.

{: .note }
> `subscription-manager` regenerates `/etc/yum.repos.d/redhat.repo`. Do not manually edit that file.
>
> Manage Red Hat and Satellite-provided repositories through Satellite and `subscription-manager`. Use local `.repo` files only for approved custom repositories.

## Host Repository Inspection

Use these commands to determine which content the host can access without changing repository configuration.

```bash
# List enabled repositories
dnf repolist

# List enabled and disabled repositories
dnf repolist --all

# Display detailed information about a repository
dnf repoinfo <repo-id>

# Show configured repository files
ls -l /etc/yum.repos.d/

# Display repository configuration
grep -R -E '^\[|^name=|^baseurl=|^enabled=|^gpgcheck=|^gpgkey=' \
  /etc/yum.repos.d/

# Show DNF configuration
grep -E '^[[:space:]]*(gpgcheck|repo_gpgcheck|sslverify|installonly_limit|best|clean_requirements_on_remove)' \
  /etc/dnf/dnf.conf
```

## Approved Custom Repository Files

Use local `.repo` files only for approved custom, third-party, disconnected, or internally hosted repositories.

Do not use a direct external repository URL on managed hosts unless it is explicitly approved and reachable through the organization's architecture.

```bash
# Create or edit an approved custom repository file
vi /etc/yum.repos.d/custom.repo

# Remove an approved custom repository definition
rm -f /etc/yum.repos.d/<name>.repo

# Clear cached package and metadata content after repository changes
dnf clean all

# Rebuild repository metadata cache
dnf makecache
```

Example internal repository file:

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
| `[repo-id]` | Unique repository identifier used in `dnf` commands. |
| `name` | Human-readable repository description. |
| `baseurl` | Internal repository location. |
| `enabled` | `1` enables the repository; `0` disables it. |
| `gpgcheck` | `1` verifies RPM signatures. |
| `gpgkey` | Location of the public GPG key used to verify package signatures. |
| `sslverify` | `1` validates the repository server certificate. |

{: .warning }
> Do not disable `gpgcheck` or `sslverify` unless specifically authorized by organizational policy and the associated risk has been accepted.
>
> Prefer signed packages, internally trusted public keys, validated TLS certificates, and Satellite-managed Content Credentials.

## Package Management with `dnf`

```bash
# Install a single package
dnf install <package>

# Install multiple packages
dnf install <package1> <package2> <package3>

# Install without prompting for confirmation
dnf install -y <package>

# Remove a package and dependencies no longer required
dnf remove <package>

# Remove no-longer-required dependency packages
dnf autoremove

# Check for available updates without installing them
# Exit status 100 indicates updates are available
dnf check-update

# Update all installed packages
dnf update

# Update a specific package
dnf update <package>

# Synchronize installed packages to enabled-repository versions
dnf distro-sync

# Clear all cached packages and repository metadata
dnf clean all

# Clear cached repository metadata only
dnf clean metadata

# Download and rebuild the repository metadata cache
dnf makecache
```

{: .warning }
> Before using `dnf update`, `dnf distro-sync`, `dnf autoremove`, or `dnf remove`, review the transaction summary and confirm that affected packages, dependencies, kernels, and services align with the approved maintenance plan.

## Search and Query Packages

```bash
# Search package names and summaries
dnf search <keyword>

# Search package names, summaries, and descriptions
dnf search all <keyword>

# Display detailed package metadata
dnf info <package>

# Find which package provides a file or command
dnf provides '*/<filename>'
dnf provides /usr/sbin/semanage

# List all packages or a specific package
dnf list
dnf list <package>

# List installed, available, or updatable packages
dnf list --installed
dnf list --available
dnf list --upgrades

# Filter available or installed packages by pattern
dnf list --available <pattern>
dnf list --installed <pattern>

# Search locally installed RPMs
rpm -qa | grep -i <pattern>

# Display installed package information
rpm -qi <package-name>

# Identify the installed package that owns a file
rpm -qf /usr/sbin/sshd

# List files installed by a package
rpm -ql <package-name>

# Query repository metadata without installing
dnf repoquery -l <package-name>
dnf repoquery --requires <package-name>
dnf repoquery --whatrequires <package-name>
```

## Package Groups

Package groups are collections of related packages for a common function, such as development tools, web servers, or system administration tools.

```bash
# List package groups
dnf group list

# List visible and hidden package groups
dnf group list --hidden

# Display group details
dnf group info "Group Name"

# Install a package group
dnf group install "Group Name"

# Remove packages installed through a group
dnf group remove "Group Name"
```

> **Note:** Group availability depends on the repositories enabled for the host and synchronized to Satellite. Hosts using the Default Organization View consume the package groups available in the Library environment.

## Application Streams and Module Streams

### RHEL 8 and RHEL 9

RHEL 8 and RHEL 9 can provide some Application Streams through DNF modules.

| Term | Meaning |
|---|---|
| Module | An application set, such as `php` or `nodejs`. |
| Stream | A major version within a module, such as `php:8.2`. |
| Profile | A package collection for a use case, such as `common`, `minimal`, or `devel`. |

```bash
# List module streams
dnf module list
dnf module list <module-name>

# Enable a module stream
dnf module enable <module>:<stream>

# Install a module stream and profile
dnf module install <module>:<stream>/<profile>

# Reset the active module stream
dnf module reset <module-name>

# Synchronize installed packages to the active stream
dnf distro-sync
```

{: .warning }
> Only one stream can be active for a module at a time. Before enabling, resetting, or switching a module stream, review the packages that will be replaced, removed, downgraded, or upgraded.

### RHEL 10

RHEL 10 Application Streams are provided as RPM content. Modularity is deprecated, and RHEL 10 does not intend to provide Application Streams using modular packaging.

Use normal DNF package queries and installation commands:

```bash
dnf search <package>
dnf info <package>
dnf install <package>
dnf repoquery --info <package>
```

## PHP Version Upgrades

PHP version upgrades are application changes, not routine package updates. Before changing PHP versions, confirm application compatibility, extension requirements, configuration compatibility, maintenance-window requirements, rollback options, and the target PHP version available through the host's enabled Satellite repositories.

> **Scope:** The PHP upgrade method differs by RHEL major version:
>
> - **RHEL 8:** PHP versions are typically managed through module streams.
> - **RHEL 9:** PHP can be delivered as a base RPM version or as module streams, depending on the PHP version available in the assigned Content View.
> - **RHEL 10:** PHP versions are delivered as RPM packages. Do not use `dnf module` procedures for PHP upgrades.

{: .warning }
> Before upgrading PHP, create an application-aware backup and document:
>
> - Current PHP version and installed packages
> - Enabled PHP extensions
> - PHP configuration files and FPM pool configuration
> - Web-server configuration
> - Application compatibility and rollback procedure
> - Required service restart sequence

### Pre-Upgrade Inspection

Run these commands before changing PHP:

```bash
# Display the active PHP version
php -v

# List installed PHP packages and extensions
dnf list --installed 'php*'

# List installed PHP RPMs
rpm -qa 'php*' | sort

# Display loaded PHP modules
php -m | sort

# Display PHP configuration-file locations
php --ini

# Inspect PHP-FPM status, if used
systemctl status php-fpm

# Inspect the web-server status, if applicable
systemctl status httpd
systemctl status nginx

# Identify available PHP-related packages in enabled repositories
dnf list --available 'php*'
```

> **Note:** The PHP versions and extensions available to a managed host depend on the repositories enabled for that host and currently synchronized to Satellite.

### RHEL 8: Upgrade PHP Module Streams

On RHEL 8, PHP Application Streams are generally delivered through module streams.

First, identify the active and available PHP streams:

```bash
dnf module list php
dnf module info php
```

Before switching streams, synchronize the host with its currently enabled repositories:

```bash
dnf distro-sync
```

Proceed only after reviewing the transaction and confirming the system is fully synchronized.

Switch to the approved target PHP stream:

```bash
# Reset the current PHP module stream
dnf module reset php

# Enable the approved target stream
dnf module enable php:<target-stream>

# Synchronize installed packages to the target stream
dnf distro-sync
```

Verify the result:

```bash
php -v
dnf module list php
rpm -qa 'php*' | sort
php -m | sort
```

{: .warning }
> Switching a module stream replaces the PHP packages from the prior stream with packages from the new stream. Back up application data and configuration, and follow application-specific migration guidance.
>
> Reinstall or rebuild any PHP extensions installed outside normal RPM package management, such as extensions installed through `pecl`.

### RHEL 9: Upgrade PHP RPM or Module Stream Content

RHEL 9 can provide PHP as a base RPM version and can provide additional PHP versions through module streams.

Identify the currently installed PHP packages and available module streams:

```bash
php -v
dnf list --installed 'php*'
dnf module list php
dnf module info php
```

If the target PHP version is provided through a module stream, switch to the approved stream:

```bash
dnf module switch-to php:<target-stream>
```

For example:

```bash
dnf module switch-to php:8.2
```

Verify the resulting installation:

```bash
php -v
dnf module list php
rpm -qa 'php*' | sort
php -m | sort
```

If the target PHP version is provided as a non-modular RPM package, use normal DNF package-management procedures instead:

```bash
dnf search php
dnf info php
dnf install <php-package>
```

{: .warning }
> Before switching PHP module streams, review the DNF transaction for package removals, replacements, dependency changes, and extension changes. Test the application after the upgrade and restart only the required services.

### RHEL 10: Upgrade PHP Versioned RPM Packages

RHEL 10 does not use modular PHP content. PHP versions are provided as RPM packages.

For example, RHEL 10 provides PHP 8.3 through the `php` package and provides PHP 8.4 through versioned `php8.4*` packages when that content is available through the assigned repositories.

Inspect installed PHP packages and discover the available target package names:

```bash
php -v
dnf list --installed 'php*'
dnf list --available 'php*'
dnf search php8.4
```

Record installed extensions before removing the existing PHP version:

```bash
dnf list --installed 'php*'
php -m | sort
```

Remove the existing PHP packages:

```bash
dnf remove 'php*'
```

Install the approved target version and required extensions.

Example PHP 8.4 installation:

```bash
dnf install \
  php8.4-common \
  php8.4-cli \
  <required-extension-package> \
  <required-extension-package>
```

If the workload uses PHP-FPM, identify and install the appropriate FPM package published through Satellite:

```bash
dnf search php8.4
dnf repoquery --whatprovides '*/php-fpm'
```

Verify the installation:

```bash
php -v
php -m | sort
php --ini
rpm -qa 'php*' | sort
```

Restart and verify dependent services as applicable:

```bash
systemctl restart php-fpm
systemctl restart httpd

systemctl status php-fpm
systemctl status httpd
```

For nginx-based workloads:

```bash
systemctl restart php-fpm
systemctl restart nginx

systemctl status php-fpm
systemctl status nginx
```

{: .warning }
> On RHEL 10, avoid using `dnf --allowerasing` as a shortcut for PHP version changes. It can remove installed PHP extensions unexpectedly.
>
> Instead, inventory the installed extensions, remove the previous PHP package set deliberately, and install the approved target PHP packages and required extensions explicitly.

### Post-Upgrade Validation

After any PHP upgrade:

```bash
# Confirm the active PHP version
php -v

# Confirm loaded PHP modules
php -m | sort

# Confirm active configuration files
php --ini

# Confirm installed PHP RPMs
rpm -qa 'php*' | sort

# Review PHP-FPM logs, if used
journalctl -u php-fpm -b --no-pager -n 100

# Review web-server logs, as applicable
journalctl -u httpd -b --no-pager -n 100
journalctl -u nginx -b --no-pager -n 100
```

Validate the application using its approved functional test, health check, or smoke test before closing the maintenance activity.

### PHP Upgrade Summary

| RHEL Version | PHP Version-Selection Method | Upgrade Approach |
|---|---|---|
| RHEL 8 | Module streams | Reset the existing stream, enable the approved target stream, then run `dnf distro-sync`. |
| RHEL 9 | RPM package or module stream, depending on available content | Use `dnf module switch-to php:<target-stream>` for modular content; use standard DNF procedures for non-modular RPM content. |
| RHEL 10 | Versioned RPM packages | Inventory extensions, remove the previous PHP package set, then install the approved versioned PHP packages and extensions. |

## RPM Commands

Use `dnf` for dependency-aware installation and updates. Use `rpm` primarily for installed-package queries, local RPM inspection, verification, and signature validation.

```bash
# Query an uninstalled RPM file
rpm -qp package.rpm

# Display metadata for an uninstalled RPM file
rpm -qpi package.rpm

# List files in an uninstalled RPM file
rpm -qpl package.rpm

# Display installed package information
rpm -qi package-name

# List files installed by a package
rpm -ql package-name

# Identify which package owns an installed file
rpm -qf /path/to/file

# Verify an installed package
rpm -V package-name

# Verify all installed packages
rpm -Va

# Verify an RPM file signature and digest
rpm --checksig package.rpm

# Import a public GPG key into the RPM database
rpm --import RPM-GPG-KEY-custom

# List imported RPM public keys
rpm -qa 'gpg-pubkey*'
```

{: .note }
> `rpm -V` compares installed package files against the RPM database. Changes to configuration files can be expected, but unexpected verification output should be investigated before remediation.

## Transaction History

```bash
# List DNF transaction history
dnf history

# Display information about a transaction
dnf history info <transaction-id>

# Attempt to undo a transaction
dnf history undo <transaction-id>

# Repeat a transaction
dnf history redo <transaction-id>
```

{: .warning }
> Review transaction details and dependency changes before using `dnf history undo` or `dnf history redo`. Some transactions cannot be fully reversed if later package changes depend on them.

## GPG Keys and Custom RPM Package Signing

RPM signing provides package-integrity and package-origin verification. A signing workflow uses a private key to sign RPMs and distributes the corresponding public key to Satellite and client systems.

{: .warning }
> **Signing-key requirements**
>
> Use an organizationally approved signing algorithm, key size, passphrase-protection process, storage location, backup method, recovery procedure, and rotation schedule.
>
> Validate any FIPS, STIG, or local security requirements with the appropriate security authority before generating or replacing a production signing key.

### Signing-Key Roles

| Component | Purpose | Handling |
|---|---|---|
| Private key | Signs RPM packages. | Restrict access; store only on an approved signing host or approved protected backup location. |
| Public key | Verifies signed RPM packages. | Upload to Satellite and distribute to clients as required. |
| Signed RPM | RPM containing the signing-key signature. | Sign before publishing to a repository. |
| Fingerprint | Unique identifier for the public/private key pair. | Verify through an independent authorized channel before production use. |

### Prerequisites on the Signing Host

Perform signing operations only on an approved signing host. Do not create or store private signing keys on ordinary managed RHEL servers.

Install the required packages from an approved repository:

```bash
dnf install -y gnupg2 rpm-sign
```

If interactive GPG key creation or signing reports a pinentry error, install an organization-approved pinentry package:

```bash
dnf install -y pinentry
```

### Generate a GPG Signing Key

Generate a signing key pair interactively:

```bash
gpg --full-generate-key
```

Use values approved by organizational key-management policy.

| Prompt | Example Value |
|---|---|
| Key type | Organization-approved signing key type |
| Key size | Organization-approved key size |
| Expiration | Organization-approved expiration or rotation interval |
| Real name | `<organization> RPM Repository Signing Key` |
| Email | `<shared-signing-contact@example.invalid>` |
| Comment | `<repository-or-environment>` |
| Passphrase | Organization-approved protected-key process |

{: .note }
> Use a role-based or infrastructure-based identity rather than an individual's name. Ensure the signing identity, recovery process, and key custodianship remain valid when personnel change.

List available secret keys and record the selected key fingerprint:

```bash
# List secret keys using long key IDs
gpg --list-secret-keys --keyid-format LONG

# Display the full fingerprint for a selected key
gpg --fingerprint "<key-id-or-identity>"
```

### Export the Public Key

Export the public key in ASCII-armored format:

```bash
# Export the selected public key
gpg --export --armor "<key-id-or-identity>" \
  > RPM-GPG-KEY-custom

# Review the exported public key
gpg --show-keys RPM-GPG-KEY-custom
```

Import the public key into the local RPM database when the signing host must verify packages signed by that key:

```bash
rpm --import RPM-GPG-KEY-custom
rpm -qa 'gpg-pubkey*'
```

### Configure RPM Signing

Configure the signing identity in the signing user's `~/.rpmmacros` file:

```text
%_gpg_name <key-id-or-identity>
```

Example:

```bash
echo '%_gpg_name <key-id-or-identity>' >> ~/.rpmmacros
grep '^%_gpg_name' ~/.rpmmacros
```

Use a key ID, fingerprint, full name, or email address that uniquely identifies the approved signing key.

### Sign and Verify Custom RPMs

Sign RPMs before uploading or publishing them:

```bash
# Sign one RPM
rpmsign --addsign /path/to/package-1.0-1.x86_64.rpm

# Sign multiple RPMs in the current directory
rpmsign --addsign ./*.rpm

# Verify an RPM signature
rpm --checksig /path/to/package-1.0-1.x86_64.rpm
```

If the private key is passphrase-protected, enter the passphrase when prompted.

{: .warning }
> Re-signing changes an RPM's checksum. Sign packages before publishing them to Satellite or another repository.
>
> If an already-published RPM must be re-signed, treat it as updated content and follow the applicable repository-content change process.

### Distribute and Trust the Public Key

For hosts consuming a standalone or internally managed RPM repository:

```bash
# Install the public key in the standard RPM GPG-key directory
install -m 0644 RPM-GPG-KEY-custom \
  /etc/pki/rpm-gpg/RPM-GPG-KEY-custom

# Import the key into the RPM database
rpm --import /etc/pki/rpm-gpg/RPM-GPG-KEY-custom

# Verify imported RPM public keys
rpm -qa 'gpg-pubkey*'

# Verify the signature on a package
rpm --checksig package.rpm
```

For Satellite-managed custom repositories:

1. Create a Satellite **Content Credential** of type **GPG Key**.
2. Upload or paste the public signing key.
3. Associate the Content Credential with the applicable custom product or repository.
4. Include the repository in the required Content View.
5. Publish and promote the Content View according to the approved lifecycle process.
6. Confirm the consuming host can access the updated Content View and validates the package signature.

> **Note:** Satellite uses Content Credentials to associate GPG keys and SSL CA certificates with custom content. Keep detailed Satellite Web UI and Hammer CLI procedures in the Satellite Management reference.

### Create or Refresh Standalone Repository Metadata

For a standalone internal RPM repository, create or refresh repository metadata after placing signed RPMs in the repository directory:

```bash
createrepo_c /path/to/repo
```

Inspect repository metadata:

```bash
dnf repoquery --repo=<repo-id>
```

### Back Up a Private GPG Key

{: .warning }
> A private GPG key can sign packages as its associated identity. Export it only for authorized backup, recovery, or controlled migration. Store and transfer it only through an approved protected method.

```bash
# Identify the key before export
gpg --list-secret-keys --keyid-format LONG
gpg --fingerprint "<key-id-or-identity>"

# Export the private key in ASCII-armored format
gpg --armor \
  --output RPM-GPG-KEY-custom-private.asc \
  --export-secret-keys "<key-id-or-identity>"

# Export the public key
gpg --armor \
  --output RPM-GPG-KEY-custom.asc \
  --export "<key-id-or-identity>"

# Export owner trust when required for controlled migration
gpg --export-ownertrust > ownertrust.txt

# Restrict locally created export files
chmod 0600 RPM-GPG-KEY-custom-private.asc
chmod 0600 ownertrust.txt
chmod 0644 RPM-GPG-KEY-custom.asc
```

Store the private-key export and associated recovery material in an approved protected repository or vault. Retain the public key and verified fingerprint with the key-recovery documentation.

### Import an Existing Private Key

Use this procedure only for authorized key recovery or controlled migration.

```bash
# Import the private key
gpg --import RPM-GPG-KEY-custom-private.asc

# Import the public key
gpg --import RPM-GPG-KEY-custom.asc

# Import owner trust when included in the approved backup
gpg --import-ownertrust ownertrust.txt

# Verify available secret keys and fingerprint
gpg --list-secret-keys --keyid-format LONG
gpg --fingerprint "<key-id-or-identity>"

# Test package signing and verification
rpmsign --addsign /path/to/package-1.0-1.x86_64.rpm
rpm --checksig /path/to/package-1.0-1.x86_64.rpm
```

After completing an authorized migration, remove temporary private-key export files from the working directory according to the organization's approved media-handling and sanitization process.

### Retire or Remove a GPG Key

Before removing a signing key, ensure that:

1. Replacement packages have been signed with the successor key, if applicable.
2. The successor public key has been distributed to Satellite and affected clients.
3. Repository associations and Content Views have been updated.
4. The key-retirement action is authorized and documented.

```bash
# List secret keys and identify the fingerprint
gpg --list-secret-keys --keyid-format LONG
gpg --fingerprint "<key-id-or-identity>"

# Delete the secret key first
gpg --delete-secret-keys "<fingerprint>"

# Delete the corresponding public key
gpg --delete-keys "<fingerprint>"

# Verify removal from the local GPG keyring
gpg --list-keys
gpg --list-secret-keys
```

Remove or disassociate the corresponding Satellite Content Credential only after affected repositories and clients have transitioned to the replacement key or no longer require the retired key.

### GPG Key Management Quick Reference

| Task | Command |
|---|---|
| List secret signing keys | `gpg --list-secret-keys --keyid-format LONG` |
| List public keys | `gpg --list-keys` |
| Display a key fingerprint | `gpg --fingerprint "<key-id-or-identity>"` |
| Export a public key | `gpg --export --armor "<identity>" > RPM-GPG-KEY-custom` |
| Export a private key | `gpg --armor --export-secret-keys "<identity>" > RPM-GPG-KEY-custom-private.asc` |
| Import a GPG key | `gpg --import <key-file>` |
| Import a public key into RPM | `rpm --import RPM-GPG-KEY-custom` |
| List imported RPM public keys | `rpm -qa 'gpg-pubkey*'` |
| Sign an RPM | `rpmsign --addsign package.rpm` |
| Verify an RPM signature | `rpm --checksig package.rpm` |
| Remove default signing identity configuration | Remove the `%_gpg_name` line from `~/.rpmmacros` |

## Important Tips

- Use `dnf` for package installation, removal, updates, and repository-aware dependency resolution.
- Use `rpm` for installed-package queries, ownership checks, package verification, and signature validation.
- Use `subscription-manager` to inspect Satellite registration and Satellite-provided repository entitlement data.
- Do not manually edit `/etc/yum.repos.d/redhat.repo`.
- Do not add external repositories directly to managed hosts unless explicitly approved.
- Most managed hosts consume newly synchronized repository content through the Library environment and Default Organization View.
- Content Views and Lifecycle Environments are used only for systems that require curated, version-pinned, filtered, staged, or separately promoted content.
- Before updating a host, confirm the installed version, available update version, enabled repository, and proposed DNF transaction.
- Use `dnf module` procedures only for RHEL 8 and RHEL 9 content that actually uses modules.
- Use normal RPM/DNF installation procedures for RHEL 10 Application Streams.
- Sign custom RPMs before publishing them to Satellite or an internal repository.
- Keep private GPG signing keys on approved signing infrastructure, not ordinary managed hosts.
- Validate package transactions before accepting DNF changes.

## References

- [Red Hat Enterprise Linux 8 documentation](https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/8/)
- [Red Hat Enterprise Linux 9 documentation](https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/9/)
- [Red Hat Enterprise Linux 10: Managing software with the DNF tool](https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/10/html/managing_software_with_the_dnf_tool/)
- [Red Hat Enterprise Linux 10: Packaging and distributing software](https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/10/html/packaging_and_distributing_software/)
- [Red Hat Satellite 6.16: Managing content](https://docs.redhat.com/en/documentation/red_hat_satellite/6.16/html/managing_content/)
- [Red Hat Satellite 6.16: Managing activation keys](https://docs.redhat.com/en/documentation/red_hat_satellite/6.16/html/managing_content/managing_activation_keys_content-management)
- `man dnf`
- `man rpm`
- `man rpmsign`
- `man subscription-manager`
- `man createrepo_c`
- `man gpg`

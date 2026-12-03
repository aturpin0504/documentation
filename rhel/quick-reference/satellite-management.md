---
layout: default
title: "Satellite Management"
parent: Quick Reference
grand_parent: RHEL
nav_order: 8
---

# Red Hat Satellite Management

Satellite administration procedures for health checks, backups, package updates, patch updates, version upgrades, service management, manifests, and custom-content credentials.

> **Scope:** This page is written for Red Hat Satellite 6.16. Satellite 6.16 is documented for RHEL 8 and RHEL 9 base systems.
>
> **Administrative workflow:** Authorized administrators begin administrative work with `sudo -i`. Commands in this guide are intended to run from the resulting root shell.
>
> **Maintenance rule:** Use `satellite-maintain` for Satellite lifecycle operations. Do not run direct `dnf install`, `dnf update`, or `dnf upgrade` on a Satellite server unless Red Hat Support or an approved, version-specific maintenance procedure explicitly requires it.

{: .important }
> Satellite maintenance is version-specific. Before updating, upgrading, restoring, or changing repository configuration, confirm the installed Satellite version, installed RHEL version, connected or disconnected deployment architecture, and applicable Red Hat documentation.

## Before You Begin

Before updating, upgrading, restoring, or making a significant Satellite configuration change:

1. Confirm the maintenance window and organizational approval.
2. Confirm the installed and target Satellite versions are supported.
3. Confirm the Satellite base operating system version is supported.
4. Determine whether the Satellite deployment is connected or disconnected.
5. Verify required repositories for the installed Satellite version are enabled.
6. Create and validate a current backup.
7. Run the applicable `satellite-maintain` pre-check.
8. Use a persistent terminal session, such as `tmux`, for long-running operations.
9. Review current Red Hat documentation, release notes, and known issues for the installed and target versions.
10. Preserve any custom certificates, custom templates, and configuration files required by the deployment.

```bash
# Start a persistent shell session before a long-running operation
tmux new -s satellite-maintenance

# Reconnect to an existing session
tmux attach -t satellite-maintenance
```

## Health Checks and Service Management

Run health checks before and after significant maintenance.

```bash
# Run Satellite health checks
satellite-maintain health check

# List Satellite-managed services
satellite-maintain service list

# Display Satellite service status
satellite-maintain service status

# Stop Satellite services
satellite-maintain service stop

# Start Satellite services
satellite-maintain service start

# Restart Satellite services
satellite-maintain service restart
```

{: .note }
> Use service stop, start, and restart actions only as part of an approved troubleshooting, backup, recovery, or maintenance procedure.

## Satellite Version and Repository Inspection

Record the current environment before maintenance:

```bash
# Display installed Satellite packages
rpm -qa | grep -E 'satellite|foreman|katello|pulp|candlepin'

# Display the base operating system version
cat /etc/redhat-release

# Display enabled repositories
subscription-manager repos --list-enabled

# Search repositories available to the Satellite server
subscription-manager repos --list | \
  grep -E 'baseos-rpms|appstream-rpms|satellite-|satellite-maintenance'

# Display current Satellite maintenance-tool help
satellite-maintain --help
satellite-maintain update --help
satellite-maintain upgrade --help
```

{: .warning }
> Do not enable repository IDs copied from a different RHEL or Satellite version. Confirm the exact repository IDs available to the local Satellite server before changing repository configuration.
>
> Satellite Maintenance repository names differ by Satellite release, RHEL major version, architecture, and Extended Update Support status.

## Required Repository Enablement

Use this reference when the Satellite server is missing required RHEL, Satellite, or Satellite Maintenance repositories.

> **Scope:** Satellite 6.16 is supported on RHEL 8 and RHEL 9. Confirm the installed Satellite version, RHEL version, architecture, and Extended Update Support (EUS) status before enabling repositories.
>
> **Connected Satellite only:** These commands apply when the Satellite server registers directly to Red Hat CDN through `subscription-manager`. For disconnected Satellite deployments, follow the applicable disconnected-Satellite content import and repository procedures.

First, inspect the repository IDs available to the Satellite server:

```bash
subscription-manager repos --list | \
  grep -E 'rhel-[0-9]+-for-x86_64-(baseos|appstream)-rpms|satellite'
```

Enable the required RHEL, Satellite, and Satellite Maintenance repositories:

```bash
subscription-manager repos \
  --enable=rhel-<rhel_version>-for-x86_64-baseos-rpms \
  --enable=rhel-<rhel_version>-for-x86_64-appstream-rpms \
  --enable=satellite-<satellite_version>-for-rhel-<rhel_version>-x86_64-rpms \
  --enable=satellite-maintenance-<satellite_version>-for-rhel-<rhel_version>-x86_64-rpms
```

Example for a connected Satellite 6.16 server on RHEL 9 without Extended Update Support:

```bash
subscription-manager repos \
  --enable=rhel-9-for-x86_64-baseos-rpms \
  --enable=rhel-9-for-x86_64-appstream-rpms \
  --enable=satellite-6.16-for-rhel-9-x86_64-rpms \
  --enable=satellite-maintenance-6.16-for-rhel-9-x86_64-rpms
```

If the Satellite server uses Extended Update Support, use the matching EUS Satellite Maintenance repository:

```bash
subscription-manager repos --enable \
  satellite-maintenance-<satellite_version>-eus-for-rhel-<rhel_version>-x86_64-rpms
```

Example for Satellite 6.16 on RHEL 9 with Extended Update Support:

```bash
subscription-manager repos --enable \
  satellite-maintenance-6.16-eus-for-rhel-9-x86_64-rpms
```

Verify the enabled repositories:

```bash
subscription-manager repos --list-enabled
dnf repolist
```

### RHEL 8 Satellite Module Requirement

Some RHEL 8 Satellite installation, cloning, or recovery procedures require the Satellite module to be enabled:

```bash
dnf module enable satellite:el8
```

> **Important:** Enable `satellite:el8` only when the applicable Satellite installation, clone, restore, or upgrade procedure requires it. Do not use this command on RHEL 9.

{: .warning }
> Do not enable repository IDs copied from another Satellite release, RHEL major version, architecture, or EUS status.
>
> Confirm the exact repository IDs displayed by `subscription-manager repos --list` before enabling repositories. Use `satellite-maintain update check` or `satellite-maintain upgrade check` after enabling required maintenance repositories and before beginning a planned lifecycle action.

## Rebuilding or Re-Registering a Satellite Server

Use the current, version-specific Red Hat installation, clone, or restore procedure when rebuilding a Satellite server.

For a connected Satellite server, registration and repository enablement commonly require:

- The matching RHEL BaseOS repository
- The matching RHEL AppStream repository
- The matching Satellite repository
- The matching Satellite Maintenance repository
- Any applicable EUS repositories

Example repository-inspection commands:

```bash
subscription-manager identity
subscription-manager repos --list-enabled
subscription-manager repos --list | \
  grep -E 'rhel-[0-9]+-for-x86_64-(baseos|appstream)-rpms|satellite'
```

{: .warning }
> Do not use a generic repository-enablement command as a rebuild procedure. Use the exact repository IDs and installation steps documented for the Satellite release, RHEL version, architecture, and connected or disconnected deployment model.

## Subscription Manifests

A Subscription Manifest (`.zip`) carries Red Hat entitlements and CDN certificates from the Red Hat Hybrid Cloud Console into Satellite, allowing Satellite to synchronize entitled Red Hat repositories.

### Export a Manifest

1. Go to the [Red Hat Hybrid Cloud Console manifest page](https://console.redhat.com/subscriptions/manifests).
2. Locate or create the manifest allocation for the applicable Red Hat Satellite version.
3. Select the **ellipsis** (`⋮`) next to the manifest allocation.
4. Select **Export**.
5. Download the generated `.zip` file.
6. Import the manifest into Satellite.

### Import or Refresh a Manifest in Satellite

**Web UI:**

```text
Content → Subscriptions → Manage Manifest → Upload
```

**Hammer CLI:**

```bash
# Import a manifest
hammer subscription upload \
  --file ~/manifest.zip \
  --organization "<organization>"

# Refresh after adding or renewing subscriptions
hammer subscription refresh-manifest \
  --organization "<organization>"
```

{: .warning }
> Do not delete a production Satellite manifest as a routine troubleshooting step. Removing the manifest can remove entitlements from managed content hosts.

## Content Views, Lifecycle Environments, and Activation Keys

Satellite controls host content through Content Views, Lifecycle Environments, repository enablement, content overrides, and Activation Keys.

| Component | Purpose |
|---|---|
| Content View | Curated set of repository content and package versions available to hosts. |
| Lifecycle Environment | Promotion stage for Content Views, such as Library, Development, Test, or Production. |
| Activation Key | Registration configuration that can associate hosts with subscriptions, repositories, lifecycle environments, and Content Views. |
| Content Override | Enables or disables repository content for a host or activation key. |
| Content Credential | Stores a GPG key, SSL CA certificate, or other content-authentication material for repository validation. |

> **Note:** Activation Keys affect host configuration during registration. To change content access for an already registered host, review the assigned Content View, Lifecycle Environment, host settings, and applicable content overrides.

## Package Management on Satellite

Satellite locks direct package management by default. Use `satellite-maintain packages` to install or update packages on Satellite Server or Capsule Server.

```bash
# Display package-management help
satellite-maintain packages --help

# Check for available package updates
satellite-maintain packages check-update

# Install an approved package
satellite-maintain packages install <package-name>

# Update one approved package
satellite-maintain packages update <package-name>

# Update multiple approved packages
satellite-maintain packages update <package-name-1> <package-name-2>

# Update all available packages
satellite-maintain packages update
```

{: .warning }
> Running `satellite-maintain packages update` with no package names updates all available packages. Treat this as a planned maintenance action: confirm enabled repositories, review scope, confirm a current backup, and perform the work in an approved maintenance window.
>
> `satellite-maintain packages` automatically runs `satellite-installer` after package installation or update. This can restart affected Satellite services.

### Targeted Package Installation or Update Workflow

```bash
# Confirm required repositories are enabled
subscription-manager repos --list-enabled

# Run a Satellite health check
satellite-maintain health check

# Create or confirm a current offline backup
satellite-maintain backup offline /path/to/backup-directory

# Install or update an approved package
satellite-maintain packages install <package-name>
satellite-maintain packages update <package-name>

# Validate Satellite after the package action
satellite-maintain health check
satellite-maintain service status
```

{: .warning }
> Do not unlock package protection and use direct `dnf` as a normal workaround. Red Hat documents direct package installation and updates with `dnf` as unsupported on Satellite and Capsule servers because it can create configuration inconsistencies.

## Back Up Satellite

Create and validate a backup before a Satellite patch update, version upgrade, major configuration change, or other significant maintenance event.

Satellite offline backups stop services and place Satellite into maintenance mode while the backup runs.

### Offline Backup

```bash
# Display supported offline-backup options for the installed version
satellite-maintain backup offline --help

# Create an offline backup
satellite-maintain backup offline /path/to/backup-directory
```

By default, Satellite creates a `satellite-backup` directory beneath the supplied backup path. To preserve a specified directory name, use `--preserve-directory`.

```bash
satellite-maintain backup offline \
  --preserve-directory \
  /path/to/satellite-backup
```

### Incremental Backup

```bash
# Create an incremental backup based on an existing full backup
satellite-maintain backup offline \
  --incremental /path/to/full-backup \
  /path/to/backup-directory
```

{: .warning }
> Satellite backups can contain sensitive configuration and credential material, including certificates, keys, hostnames, and service configuration. Store backups in an approved protected location with appropriate access controls.
>
> Verify backup completion and perform restoration testing according to the organization's recovery process.

### Backup Considerations

- Back up to storage separate from the Satellite server whenever feasible.
- Ensure sufficient space for PostgreSQL data, Pulp content, and configuration data.
- Consider whether the backup should include Pulp content.
- For large Pulp content, follow the current Red Hat backup, clone, and restore guidance.
- Retain custom certificate source files and `/root/ssl-build` content when required by the deployment.
- Define backup retention, protection, transfer, and restoration-test procedures.

### Restore Planning

Use the restore procedure that matches the installed Satellite version, RHEL version, database configuration, backup type, and recovery architecture.

Before restoring:

1. Confirm the backup is complete and accessible.
2. Confirm the recovery host meets the applicable Satellite installation requirements.
3. Confirm Satellite and RHEL versions align with the backup and documented restore procedure.
4. Confirm the recovery method applies to the connected or disconnected architecture.
5. Review current version-specific Red Hat disaster-recovery guidance.
6. Perform recovery actions only under an approved incident-response or recovery process.

```bash
# Review locally available backup and restore command options
satellite-maintain backup --help
satellite-maintain restore --help
```

## Satellite Patch Updates

Use `satellite-maintain update` for planned Satellite patch or z-stream updates within the same Satellite release.

Example: Satellite `<version>.0` to `<version>.1`.

| Task | Primary Command |
|---|---|
| Install an approved additional package | `satellite-maintain packages install <package-name>` |
| Update one approved package | `satellite-maintain packages update <package-name>` |
| Update all available packages | `satellite-maintain packages update` |
| Run Satellite patch-update readiness checks | `satellite-maintain update check` |
| Apply a Satellite patch update | `satellite-maintain update run` |

### Patch-Update Workflow

#### 1. Confirm Repository Access and Backup

```bash
# Confirm required repositories are enabled
subscription-manager repos --list-enabled

# Run a health check
satellite-maintain health check

# Create an offline backup
satellite-maintain backup offline /path/to/backup-directory
```

#### 2. Run the Update Pre-Check

```bash
satellite-maintain update check
```

Resolve reported errors before proceeding.

> **Note:** On first use, `satellite-maintain` can prompt for Hammer administrative credentials and store the configuration in `/etc/foreman-maintain/foreman-maintain-hammer.yml`. Handle this file according to organizational credential-protection requirements.

#### 3. Run the Update

```bash
satellite-maintain update run
```

If the update workflow directs a reboot, reboot the Satellite server:

```bash
reboot
```

#### 4. Validate the Update

```bash
# Confirm Satellite health
satellite-maintain health check

# Confirm Satellite service status
satellite-maintain service status

# Review installed Satellite packages
rpm -qa | grep -E 'satellite|foreman|katello|pulp|candlepin'
```

If the interactive session disconnects, review the Satellite installer log:

```bash
tail -F /var/log/foreman-installer/satellite.log
```

{: .note }
> Satellite patch updates can also update supported underlying RHEL packages. Follow the `satellite-maintain update` output and reboot only when prompted or required by the approved maintenance procedure.

## Satellite Version Upgrades

A version upgrade moves Satellite to a new supported release, such as Satellite `<source-version>` to Satellite `<target-version>`.

{: .warning }
> A Satellite version upgrade is a planned change, not a routine patch action. Use the current Red Hat Satellite Upgrade Helper, release notes, upgrade documentation, and the approved organizational change process to generate version-specific instructions.
>
> Do not assume that an upgrade command accepts a generic target-version argument. The exact upgrade path and command syntax depend on the source and target Satellite releases.

### High-Level Upgrade Workflow

1. Identify the current and target Satellite versions.
2. Confirm the supported upgrade path.
3. Review target-version release notes, prerequisites, and known issues.
4. Confirm RHEL base operating system and database requirements.
5. Confirm whether the deployment is connected or disconnected.
6. Preserve custom certificates, certificate source files, and custom templates.
7. Create and validate an offline backup or tested clone.
8. Enable only the repositories specified for the target Satellite release.
9. Run `satellite-maintain self-upgrade` when required by the version-specific upgrade procedure.
10. Run the upgrade pre-check.
11. Run the upgrade.
12. Complete post-upgrade validation for Satellite services, content synchronization, Content Views, Capsules, templates, and integrations.

### Example Upgrade Command Pattern

The Satellite 6.15 to 6.16 upgrade procedure uses the following command pattern after completing version-specific prerequisites:

```bash
# Update the Satellite maintenance tool when required
satellite-maintain self-upgrade

# Run the version-specific upgrade pre-check
satellite-maintain upgrade check

# Run the version upgrade
satellite-maintain upgrade run
```

If the upgrade workflow directs a reboot:

```bash
reboot
```

### Post-Upgrade Validation

```bash
# Run health checks
satellite-maintain health check

# Verify service status
satellite-maintain service status

# Confirm enabled repositories
subscription-manager repos --list-enabled

# Review the Satellite installer log
tail -n 200 /var/log/foreman-installer/satellite.log
```

{: .warning }
> Before a major upgrade, review custom templates, custom certificates, DNS/DHCP integration, external database configuration, Capsule compatibility, Content View promotion requirements, and disconnected-content synchronization requirements.

## Custom Repository GPG Content Credentials

Use a Satellite Content Credential to associate a public GPG key with a custom repository or product.

### Create a GPG Content Credential

**Web UI:**

```text
Content → Content Credentials → Create Content Credential
```

Use the following values:

| Field | Value |
|---|---|
| Name | `<custom-repository-gpg-key>` |
| Type | `GPG Key` |
| Content | Paste or upload the contents of `RPM-GPG-KEY-custom`. |

Associate the Content Credential with the applicable custom product or repository, then publish and promote the updated Content View according to the local content-management process.

**Hammer CLI example:**

```bash
hammer content-credentials create \
  --content-type gpg_key \
  --name "<custom-repository-gpg-key>" \
  --organization "<organization>" \
  --path RPM-GPG-KEY-custom
```

{: .note }
> Red Hat content repositories already use the appropriate Red Hat GPG keys. Use custom Content Credentials for custom products, custom repositories, or other approved non-Red Hat content sources.

## Custom RPM Repositories Hosted by Satellite

Use this procedure to create and manage a custom RPM repository in Satellite for internally managed software, such as Trellix endpoint-security packages.

This section covers two related tasks:

1. Creating a custom Yum repository in Satellite and publishing it through a Content View.
2. Configuring the Satellite server itself to consume the approved custom repository when Satellite requires an additional package.

{: .warning }
> Do not upload RPMs to a custom repository that also synchronizes content from an upstream URL.
>
> Use one repository for synchronized upstream content and a separate repository for manually uploaded RPMs. Uploading content to a repository with an Upstream URL can result in the uploaded content being overwritten during synchronization.

### Create a Custom Product and Yum Repository

Create a custom product for the software vendor or application family.

**Satellite Web UI:**

```text
Content → Products → Create Product
```

Example product values:

| Field | Example Value |
|---|---|
| Name | `Trellix` |
| Label | Auto-generated or organization-approved label |
| GPG Key | Select the applicable custom GPG Content Credential, if used |
| Description | `Trellix endpoint-security RPM content` |

Create a custom Yum repository within the product:

```text
Content → Products → Trellix → New Repository
```

Example repository values:

| Field | Example Value |
|---|---|
| Name | `Trellix for RHEL 8 and 9` |
| Label | Auto-generated or organization-approved label |
| Type | `yum` |
| Upstream URL | Leave blank when manually uploading RPMs |
| Verify SSL | Enable when synchronizing from an HTTPS upstream source |
| GPG Key | Select the approved Trellix or organizational signing key |
| Download Policy | Follow organizational content-management policy |

> **Note:** Use separate repositories when packages differ by RHEL major version, architecture, or product release. For example, create separate repositories for RHEL 8 and RHEL 9 when Trellix provides different RPM builds or dependencies.

### Upload Custom RPM Content

Upload vendor-provided or internally signed RPMs only after validating package origin, signature, version, architecture, dependencies, and approval status.

**Satellite Web UI:**

```text
Content → Products → Trellix → Repositories → <repository> → Upload Package
```

**Hammer CLI:**

```bash
# Identify the custom repository
hammer repository list \
  --organization "<organization>" \
  --product "Trellix"

# Upload an RPM to the selected custom repository
hammer repository upload-content \
  --id <repository-id> \
  --path /path/to/<package>.rpm
```

Verify that the RPM appears in the repository:

```bash
hammer repository info \
  --id <repository-id>
```

### Add the Repository to a Content View

A custom repository is not available to hosts until it is included in a Content View that is published and promoted to the intended Lifecycle Environment.

**Satellite Web UI:**

```text
Content → Lifecycle → Content Views → <content-view> → Yum Content → Add Repository
```

Add the Trellix repository, then publish a new Content View version:

```text
Content → Lifecycle → Content Views → <content-view> → Publish New Version
```

Promote the published version to the required Lifecycle Environment:

```text
Content → Lifecycle → Content Views → <content-view> → Versions → Promote
```

{: .important }
> A package is available to a consuming host only when:
>
> 1. The repository is included in the assigned Content View.
> 2. The Content View version has been published.
> 3. The Content View version has been promoted to the host's Lifecycle Environment.
> 4. The repository is enabled through the applicable content override or host configuration.
> 5. The host can access the resulting Satellite content path.

### Configure the Satellite Server to Consume the Custom Repository

If the Satellite server itself requires a package from the custom repository, configure an approved local `.repo` file that points to the repository published by Satellite.

Do not edit `/etc/yum.repos.d/redhat.repo`.

Create a dedicated repository file:

```bash
vi /etc/yum.repos.d/trellix.repo
```

Use the repository URL generated for the applicable organization, Lifecycle Environment, Content View, product, and repository.

Example:

```ini
[trellix]
name=Trellix Custom Repository
baseurl=https://<satellite-fqdn>/pulp/content/<organization-label>/<lifecycle-environment>/<content-view>/custom/<product-label>/<repository-label>/
enabled=1
gpgcheck=1
gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-trellix
sslverify=1
```

If the Satellite content path requires a client identity certificate, use the organization-approved certificate and key configuration. Do not copy certificate paths from another host without validating that they apply to the Satellite server.

Verify that the Satellite server can see the custom repository and intended package:

```bash
dnf repolist --all
dnf repoinfo trellix
dnf list --available '<trellix-package>*'
dnf repoquery --repo=trellix '<trellix-package>*'
```

### Install Trellix on the Satellite Server

Use `satellite-maintain packages install`, not direct `dnf install`, when installing the approved Trellix package on Satellite.

```bash
# Confirm the package is available from the approved custom repository
dnf repoquery --repo=trellix '<trellix-package>*'

# Install the approved package through Satellite maintenance tooling
satellite-maintain packages install <trellix-package>

# Confirm package installation
rpm -qi <trellix-package>

# Confirm Satellite health and service status
satellite-maintain health check
satellite-maintain service status
```

{: .warning }
> `satellite-maintain packages install` runs `satellite-installer` automatically after package installation. The installer can restart affected services.
>
> Install Trellix or other third-party software on Satellite only when the package is approved, compatible with the installed Satellite and RHEL versions, and tested through the applicable change-management process.

### Update Trellix Content and Packages

When a new Trellix RPM is approved:

1. Upload the package to the appropriate custom repository.
2. Add or confirm the package in the applicable Content View.
3. Publish a new Content View version.
4. Promote the Content View version through required Lifecycle Environments.
5. Confirm the Satellite server can see the approved package version.
6. Update the Satellite server through `satellite-maintain packages update`.

```bash
# Display available updates for the package
dnf list --available '<trellix-package>*'
dnf repoquery --repo=trellix '<trellix-package>*'

# Update the approved package through Satellite maintenance tooling
satellite-maintain packages update <trellix-package>

# Verify the installed version
rpm -q <trellix-package>

# Validate Satellite
satellite-maintain health check
satellite-maintain service status
```

### Custom Repository Troubleshooting

```bash
# Confirm the local repository definition
cat /etc/yum.repos.d/trellix.repo

# List enabled and disabled repositories
dnf repolist --all

# Display detailed repository configuration
dnf repoinfo trellix

# Clear cached metadata after repository or Content View changes
dnf clean all
dnf makecache

# Confirm the package is visible
dnf list --available '<trellix-package>*'
dnf repoquery --repo=trellix '<trellix-package>*'

# Review recent Satellite installer activity after package installation
tail -n 200 /var/log/foreman-installer/satellite.log
```

> **Note:** If the package is visible in the Satellite Web UI but unavailable through DNF on the Satellite server, verify the Content View assignment, Lifecycle Environment, repository enablement, published/promoted Content View version, repository URL, GPG key, TLS certificate validation, and any required client identity configuration.

## Maintenance Quick Reference

| Task | Command |
|---|---|
| Run health checks | `satellite-maintain health check` |
| List Satellite services | `satellite-maintain service list` |
| Check service status | `satellite-maintain service status` |
| Start services | `satellite-maintain service start` |
| Stop services | `satellite-maintain service stop` |
| Restart services | `satellite-maintain service restart` |
| View offline-backup options | `satellite-maintain backup offline --help` |
| Create an offline backup | `satellite-maintain backup offline /path/to/backup-directory` |
| Create an incremental backup | `satellite-maintain backup offline --incremental <full-backup> <destination>` |
| Check available package updates | `satellite-maintain packages check-update` |
| Install an approved package | `satellite-maintain packages install <package-name>` |
| Update an approved package | `satellite-maintain packages update <package-name>` |
| Update all available packages | `satellite-maintain packages update` |
| Run patch-update pre-check | `satellite-maintain update check` |
| Run a Satellite patch update | `satellite-maintain update run` |
| Update the maintenance tool when required | `satellite-maintain self-upgrade` |
| Run version-upgrade pre-check | `satellite-maintain upgrade check` |
| Run a version upgrade | `satellite-maintain upgrade run` |
| List available maintenance backups | `authselect backup-list` |

## References

- [Red Hat Satellite 6.16: Administering Red Hat Satellite](https://docs.redhat.com/en/documentation/red_hat_satellite/6.16/html/administering_red_hat_satellite/)
- [Red Hat Satellite 6.16: Updating Red Hat Satellite](https://docs.redhat.com/en/documentation/red_hat_satellite/6.16/html/updating_red_hat_satellite/)
- [Red Hat Satellite 6.16: Upgrading connected Red Hat Satellite to 6.16](https://docs.redhat.com/en/documentation/red_hat_satellite/6.16/html/upgrading_connected_red_hat_satellite_to_6.16/)
- [Red Hat Satellite 6.16: Upgrading disconnected Red Hat Satellite to 6.16](https://docs.redhat.com/en/documentation/red_hat_satellite/6.16/html/upgrading_disconnected_red_hat_satellite_to_6.16/)
- [Red Hat Satellite 6.16: Managing content](https://docs.redhat.com/en/documentation/red_hat_satellite/6.16/html/managing_content/)
- [Red Hat Satellite 6.16: Managing packages on the base operating system](https://docs.redhat.com/en/documentation/red_hat_satellite/6.16/html/administering_red_hat_satellite/managing_packages_on_the_base_operating_system_admin)
- `satellite-maintain --help`
- `satellite-maintain health --help`
- `satellite-maintain service --help`
- `satellite-maintain backup --help`
- `satellite-maintain packages --help`
- `satellite-maintain update --help`
- `satellite-maintain upgrade --help`
- `hammer --help`
- `subscription-manager --help`

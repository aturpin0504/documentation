---
layout: default
title: "Satellite Management"
parent: Quick Reference
grand_parent: RHEL
nav_order: 8
---

# Red Hat Satellite Management

Satellite health checks, backups, updates, upgrades, services, manifests, and custom-content credentials.

> **Scope:** Satellite 6.16, documented for RHEL 8 and RHEL 9 base systems.  
> **Administrative workflow:** Authorized administrators begin with `sudo -i`; all commands run from the resulting root shell.  
> **Maintenance rule:** Use `satellite-maintain` for Satellite lifecycle actions. Do not use direct `dnf install`, `dnf update`, or `dnf upgrade` on Satellite unless Red Hat Support or an approved version-specific procedure explicitly requires it.

{: .important }
> Satellite maintenance is version-specific. Before an update, upgrade, restore, or repository change, confirm Satellite and RHEL versions, connected or disconnected architecture, and current applicable Red Hat documentation.

## Before You Begin

Before significant maintenance:

1. Confirm maintenance window and approval.
2. Confirm installed and target Satellite versions, supported base OS, and deployment architecture.
3. Verify required repositories.
4. Create and validate a current backup.
5. Run the applicable `satellite-maintain` pre-check.
6. Use `tmux` for long-running work.
7. Review current release notes, documentation, and known issues.
8. Preserve custom certificates, templates, and configuration files.

```bash
# Start or reattach to a tmux maintenance session
tmux new -s satellite-maintenance
tmux attach -t satellite-maintenance
```

## Health Checks and Services

Run checks before and after significant maintenance.

| Task | Command |
|---|---|
| Run Satellite health check | `satellite-maintain health check` |
| List Satellite services | `satellite-maintain service list` |
| Check Satellite service status | `satellite-maintain service status` |
| Stop / start / restart services | `satellite-maintain service stop`; `satellite-maintain service start`; `satellite-maintain service restart` |

> Use service stop, start, and restart only under an approved troubleshooting, recovery, backup, or maintenance procedure.

## Version and Repository Inspection

```bash
# Inspect installed Satellite packages and OS release
rpm -qa | grep -E 'satellite|foreman|katello|pulp|candlepin'
cat /etc/redhat-release

# Inspect enabled and available repositories
subscription-manager repos --list-enabled
subscription-manager repos --list | \
  grep -E 'baseos-rpms|appstream-rpms|satellite-|satellite-maintenance'

# Review satellite-maintain command options
satellite-maintain --help
satellite-maintain update --help
satellite-maintain upgrade --help
```

{: .warning }
> Do not enable repository IDs copied from another RHEL or Satellite version. Confirm IDs available to the local Satellite server first. Satellite Maintenance repository names vary by Satellite release, RHEL release, architecture, and Extended Update Support (EUS) status.

## Required Repository Enablement

Use this only when required RHEL, Satellite, or Satellite Maintenance repositories are missing.

> **Scope:** Satellite 6.16 supports RHEL 8 and RHEL 9. Confirm Satellite version, RHEL version, architecture, and EUS status.  
> **Connected Satellite only:** These commands apply to Satellite registered directly to Red Hat CDN. Use the applicable disconnected-content import and repository procedure for disconnected deployments.

```bash
# Inspect available IDs
subscription-manager repos --list | \
  grep -E 'rhel-[0-9]+-for-x86_64-(baseos|appstream)-rpms|satellite'

# Enable matching repositories
subscription-manager repos \
  --enable=rhel-<rhel_version>-for-x86_64-baseos-rpms \
  --enable=rhel-<rhel_version>-for-x86_64-appstream-rpms \
  --enable=satellite-<satellite_version>-for-rhel-<rhel_version>-x86_64-rpms \
  --enable=satellite-maintenance-<satellite_version>-for-rhel-<rhel_version>-x86_64-rpms

# Example: Satellite 6.16 on RHEL 9 without EUS
subscription-manager repos \
  --enable=rhel-9-for-x86_64-baseos-rpms \
  --enable=rhel-9-for-x86_64-appstream-rpms \
  --enable=satellite-6.16-for-rhel-9-x86_64-rpms \
  --enable=satellite-maintenance-6.16-for-rhel-9-x86_64-rpms

# Matching EUS Satellite Maintenance repository
subscription-manager repos --enable \
  satellite-maintenance-<satellite_version>-eus-for-rhel-<rhel_version>-x86_64-rpms

# Example: Satellite 6.16 on RHEL 9 with EUS
subscription-manager repos --enable \
  satellite-maintenance-6.16-eus-for-rhel-9-x86_64-rpms

subscription-manager repos --list-enabled
dnf repolist
```

Some RHEL 8 Satellite installation, cloning, or recovery procedures require:

```bash
dnf module enable satellite:el8
```

> Enable `satellite:el8` only when the applicable RHEL 8 installation, clone, restore, or upgrade procedure requires it; do not use it on RHEL 9.
>
> After repository changes, run `satellite-maintain update check` or `satellite-maintain upgrade check` before planned lifecycle actions.

## Rebuild or Re-Register a Satellite Server

Use the current version-specific Red Hat installation, clone, or restore procedure. Connected Satellite registration normally requires matching BaseOS, AppStream, Satellite, Satellite Maintenance, and applicable EUS repositories.

```bash
# Record current registration identity and repository IDs before rebuild
subscription-manager identity
subscription-manager repos --list-enabled
subscription-manager repos --list | \
  grep -E 'rhel-[0-9]+-for-x86_64-(baseos|appstream)-rpms|satellite'
```

{: .warning }
> Do not treat a generic repository-enablement command as a rebuild procedure. Use the exact repository IDs and installation process for the Satellite release, RHEL version, architecture, and connected/disconnected model.

## Subscription Manifests

A Subscription Manifest (`.zip`) carries Red Hat entitlements and CDN certificates from the Red Hat Hybrid Cloud Console into Satellite, enabling entitled repository synchronization.

### Export

1. Go to the [Red Hat Hybrid Cloud Console manifest page](https://console.redhat.com/subscriptions/manifests).
2. Locate or create the allocation for the applicable Satellite version.
3. Select the allocation ellipsis (`⋮`), then **Export**.
4. Download the generated `.zip`.
5. Import it into Satellite.

### Import or Refresh

**Web UI:** Navigate to **Content → Subscriptions → Manage Manifest → Upload**.

**Hammer:**

```bash
# Upload a new manifest or refresh an existing manifest
hammer subscription upload \
  --file ~/manifest.zip \
  --organization "<organization>"

hammer subscription refresh-manifest \
  --organization "<organization>"
```

{: .warning }
> Do not delete a production manifest as routine troubleshooting. Removing it can remove managed-host entitlements.

## Content Views, Lifecycle Environments, and Activation Keys

| Component | Purpose |
|---|---|
| Content View | Curated repository content and package versions available to hosts. |
| Lifecycle Environment | Content View promotion stage, such as Library, Development, Test, or Production. |
| Activation Key | Registration configuration for subscriptions, repositories, lifecycle environments, and Content Views. |
| Content Override | Enables or disables repository content for a host or activation key. |
| Content Credential | GPG key, SSL CA certificate, or other content-authentication material. |

> Activation Keys affect hosts at registration. For registered hosts, review assigned Content View, Lifecycle Environment, host settings, and content overrides before changing content access.

## Package Management on Satellite

Satellite locks direct package management by default. Use `satellite-maintain packages` for Satellite Server and Capsule Server packages.

| Task | Command |
|---|---|
| View package command help | `satellite-maintain packages --help` |
| Check for package updates | `satellite-maintain packages check-update` |
| Install a package | `satellite-maintain packages install <package-name>` |
| Update specific package(s) | `satellite-maintain packages update <package-name-1> [<package-name-2>]` |
| Update all available packages | `satellite-maintain packages update` |

{: .warning }
> `satellite-maintain packages update` with no package names updates all available packages. Confirm repositories, scope, current backup, and maintenance window. The command runs `satellite-installer` after installation or update and can restart services.
>
> Do not unlock package protection and use direct `dnf` as a routine workaround; this can create unsupported configuration inconsistencies.

### Targeted Package Workflow

```bash
# Verify repositories, health, and offline backup before changes
subscription-manager repos --list-enabled
satellite-maintain health check
satellite-maintain backup offline /path/to/backup-directory

# Install or update targeted packages
satellite-maintain packages install <package-name>
satellite-maintain packages update <package-name>

# Validate health and services afterward
satellite-maintain health check
satellite-maintain service status
```

## Back Up Satellite

Back up and validate before patch updates, version upgrades, major configuration changes, or other significant maintenance. Offline backups stop services and place Satellite in maintenance mode.

```bash
# Run an offline backup
satellite-maintain backup offline --help
satellite-maintain backup offline /path/to/backup-directory

# Preserve the supplied backup directory name
satellite-maintain backup offline \
  --preserve-directory \
  /path/to/satellite-backup

# Incremental backup based on an existing full backup
satellite-maintain backup offline \
  --incremental /path/to/full-backup \
  /path/to/backup-directory
```

{: .warning }
> Backups can contain sensitive configuration and credential material, including certificates, keys, hostnames, and service configuration. Store them in approved protected storage, verify completion, and test restoration under the organizational recovery process.

### Backup and Restore Considerations

- Prefer storage separate from the Satellite server.
- Ensure space for PostgreSQL, Pulp content, and configuration data.
- Determine whether Pulp content must be included.
- For large Pulp repositories, follow current backup, clone, and restore guidance.
- Retain custom certificate sources and `/root/ssl-build` content when required.
- Define retention, protection, transfer, and restoration-test procedures.

Before restoration, confirm backup completeness/accessibility, target-host prerequisites, matching Satellite and RHEL versions, applicable backup type, connected/disconnected architecture, and current disaster-recovery guidance.

```bash
# Review backup and restore options
satellite-maintain backup --help
satellite-maintain restore --help
```

## Satellite Patch Updates

Use `satellite-maintain update` for planned patch or z-stream updates within the same Satellite release, for example `<version>.0` to `<version>.1`.

| Task | Command |
|---|---|
| Install/update approved package | `satellite-maintain packages install <package-name>` / `satellite-maintain packages update <package-name>` |
| Update all available packages | `satellite-maintain packages update` |
| Patch-update pre-check | `satellite-maintain update check` |
| Apply patch update | `satellite-maintain update run` |

```bash
# Prepare
subscription-manager repos --list-enabled
satellite-maintain health check
satellite-maintain backup offline /path/to/backup-directory

# Check and update
satellite-maintain update check
satellite-maintain update run

# Reboot only when directed
reboot

# Validate
satellite-maintain health check
satellite-maintain service status
rpm -qa | grep -E 'satellite|foreman|katello|pulp|candlepin'

# If a session disconnects
tail -F /var/log/foreman-installer/satellite.log
```

> On first use, `satellite-maintain` can request Hammer administrative credentials and store them in `/etc/foreman-maintain/foreman-maintain-hammer.yml`; handle that file according to credential-protection requirements.
>
> Patch updates can update supported RHEL packages. Follow `satellite-maintain` output and reboot only when directed or required by the approved procedure.

## Satellite Version Upgrades

A version upgrade moves Satellite to a new supported release, such as `<source-version>` to `<target-version>`.

{: .warning }
> A version upgrade is a planned change, not a routine patch action. Use the current Upgrade Helper, release notes, version-specific documentation, and approved change process. Do not assume generic target-version syntax; commands and paths depend on source and target releases.

### Upgrade Workflow

1. Identify current and target versions and the supported path.
2. Review prerequisites, release notes, and known issues.
3. Confirm RHEL base OS, database, and connected/disconnected requirements.
4. Preserve custom certificates, certificate source files, and templates.
5. Create and validate an offline backup or tested clone.
6. Enable only target-release repositories.
7. Run `satellite-maintain self-upgrade` if required.
8. Run the upgrade pre-check, then the upgrade.
9. Validate services, synchronization, Content Views, Capsules, templates, and integrations.

Example 6.15-to-6.16 command pattern:

```bash
# Run pre-upgrade checks and execute the upgrade
satellite-maintain self-upgrade
satellite-maintain upgrade check
satellite-maintain upgrade run
reboot
```

Post-upgrade:

```bash
# Post-upgrade validation
satellite-maintain health check
satellite-maintain service status
subscription-manager repos --list-enabled
tail -n 200 /var/log/foreman-installer/satellite.log
```

> Before major upgrades, review custom templates/certificates, DNS/DHCP integrations, external databases, Capsule compatibility, Content View promotions, and disconnected-content synchronization.

## Custom Repository GPG Content Credentials

Use Content Credentials to associate public GPG keys with custom repositories or products.

**Web UI:** Navigate to **Content → Content Credentials → Create Content Credential**.

| Field | Value |
|---|---|
| Name | `<custom-repository-gpg-key>` |
| Type | `GPG Key` |
| Content | Paste or upload `RPM-GPG-KEY-custom`. |

Associate the credential with the product or repository, then publish and promote the updated Content View.

**Hammer:**

```bash
# Create GPG key content credential in Satellite
hammer content-credentials create \
  --content-type gpg_key \
  --name "<custom-repository-gpg-key>" \
  --organization "<organization>" \
  --path RPM-GPG-KEY-custom
```

> Red Hat repositories use appropriate Red Hat GPG keys. Use custom Content Credentials for custom products, custom repositories, or approved non-Red Hat content.

## Custom RPM Repositories Hosted by Satellite

Use custom products and Yum repositories for internally managed software, such as Trellix endpoint-security RPMs.

> Do not upload RPMs to a repository that synchronizes from an upstream URL. Use separate repositories for synchronized and manually uploaded content; synchronization can overwrite uploaded RPMs.

### Create Product and Repository

**Web UI:** Navigate to **Content → Products → Create Product**, then **Content → Products → Trellix → New Repository**.

| Product field | Example |
|---|---|
| Name | `Trellix` |
| Label | Auto-generated or organization-approved. |
| GPG Key | Applicable custom GPG Content Credential. |
| Description | `Trellix endpoint-security RPM content` |

| Repository field | Example |
|---|---|
| Name | `Trellix for RHEL 8 and 9` |
| Type | `yum` |
| Upstream URL | Blank for uploaded RPMs. |
| Verify SSL | Enable for HTTPS synchronization. |
| GPG Key | Approved Trellix or organizational signing key. |
| Download Policy | Follow organizational policy. |

> Use separate repositories when RPMs differ by RHEL major version, architecture, or product release.

### Upload and Verify RPMs

Validate origin, signature, version, architecture, dependencies, and approval before upload.

**Web UI:** Navigate to **Content → Products → Trellix → Repositories → `<repository>` → Upload Package**.

**Hammer:**

```bash
# List repositories, upload RPM, and verify repository metadata
hammer repository list \
  --organization "<organization>" \
  --product "Trellix"

hammer repository upload-content \
  --id <repository-id> \
  --path /path/to/<package>.rpm

hammer repository info --id <repository-id>
```

### Publish Through a Content View

In the **Web UI**, navigate to **Content → Lifecycle → Content Views → `<content-view>`**, then:

1. Open **Yum Content → Add Repository** and add the repository.
2. Select **Publish New Version**.
3. Open **Versions → Promote** to promote to the target Lifecycle Environment.

{: .important }
> A host consumes a package only when the repository is in its assigned Content View, a version is published and promoted to its Lifecycle Environment, the repository is enabled through appropriate host configuration or override, and the host can access the Satellite content path.

### Configure Satellite to Consume Custom Content

If Satellite requires a custom-repository package, create an approved local `.repo` file pointing to the Satellite-published repository. Do not modify `redhat.repo`.

```bash
vi /etc/yum.repos.d/trellix.repo
```

```ini
[trellix]
name=Trellix Custom Repository
baseurl=https://<satellite-fqdn>/pulp/content/<organization-label>/<lifecycle-environment>/<content-view>/custom/<product-label>/<repository-label>/
enabled=1
gpgcheck=1
gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-trellix
sslverify=1
```

If the path requires a client identity certificate, use the approved certificate/key configuration. Do not copy paths from another host without validation.

```bash
# Verify repository configuration and query available packages
dnf repolist --all
dnf repoinfo trellix
dnf list --available '<trellix-package>*'
dnf repoquery --repo=trellix '<trellix-package>*'
```

### Install or Update Custom Software on Satellite

Use `satellite-maintain packages`, not direct `dnf`.

```bash
# Install
dnf repoquery --repo=trellix '<trellix-package>*'
satellite-maintain packages install <trellix-package>
rpm -qi <trellix-package>
satellite-maintain health check
satellite-maintain service status

# Update
dnf list --available '<trellix-package>*'
dnf repoquery --repo=trellix '<trellix-package>*'
satellite-maintain packages update <trellix-package>
rpm -q <trellix-package>
satellite-maintain health check
satellite-maintain service status
```

> `satellite-maintain packages install` runs `satellite-installer` and can restart services. Install third-party software only when approved, compatible with installed Satellite/RHEL versions, and tested through change management.

For approved new content: upload RPM, add/confirm it in the Content View, publish, promote, confirm Satellite visibility, and update through `satellite-maintain packages update`.

### Custom Repository Troubleshooting

```bash
# Inspect repo file, refresh metadata, query packages, and review logs
cat /etc/yum.repos.d/trellix.repo
dnf repolist --all
dnf repoinfo trellix
dnf clean all
dnf makecache
dnf list --available '<trellix-package>*'
dnf repoquery --repo=trellix '<trellix-package>*'
tail -n 200 /var/log/foreman-installer/satellite.log
```

> If RPMs appear in the Web UI but not through DNF, verify Content View assignment, Lifecycle Environment, repository enablement, published/promoted version, repository URL, GPG key, TLS validation, and required client identity configuration.

## Maintenance Quick Reference

| Task | Command |
|---|---|
| Health check | `satellite-maintain health check` |
| List/status/start/stop/restart services | `satellite-maintain service list`; `satellite-maintain service status`; `satellite-maintain service start`; `satellite-maintain service stop`; `satellite-maintain service restart` |
| View/create offline backup | `satellite-maintain backup offline --help`; `satellite-maintain backup offline /path/to/backup-directory` |
| Create incremental backup | `satellite-maintain backup offline --incremental <full-backup> <destination>` |
| View package updates | `satellite-maintain packages check-update` |
| Install/update package(s) | `satellite-maintain packages install <package-name>`; `satellite-maintain packages update <package-name>` |
| Update all packages | `satellite-maintain packages update` |
| Patch-update check/run | `satellite-maintain update check`; `satellite-maintain update run` |
| Update maintenance tool when required | `satellite-maintain self-upgrade` |
| Version-upgrade check/run | `satellite-maintain upgrade check`; `satellite-maintain upgrade run` |
| View backup/restore options | `satellite-maintain backup --help`; `satellite-maintain restore --help` |

## References

| Topic | Reference |
|---|---|
| Administering Red Hat Satellite | [Red Hat Satellite 6.16: Administering Red Hat Satellite](https://docs.redhat.com/en/documentation/red_hat_satellite/6.16/html/administering_red_hat_satellite/) |
| Updating Red Hat Satellite | [Red Hat Satellite 6.16: Updating Red Hat Satellite](https://docs.redhat.com/en/documentation/red_hat_satellite/6.16/html/updating_red_hat_satellite/) |
| Upgrading connected Satellite | [Red Hat Satellite 6.16: Upgrading connected Red Hat Satellite to 6.16](https://docs.redhat.com/en/documentation/red_hat_satellite/6.16/html/upgrading_connected_red_hat_satellite_to_6.16/) |
| Upgrading disconnected Satellite | [Red Hat Satellite 6.16: Upgrading disconnected Red Hat Satellite to 6.16](https://docs.redhat.com/en/documentation/red_hat_satellite/6.16/html/upgrading_disconnected_red_hat_satellite_to_6.16/) |
| Managing content | [Red Hat Satellite 6.16: Managing content](https://docs.redhat.com/en/documentation/red_hat_satellite/6.16/html/managing_content/) |
| Managing base OS packages | [Red Hat Satellite 6.16: Managing packages on the base operating system](https://docs.redhat.com/en/documentation/red_hat_satellite/6.16/html/administering_red_hat_satellite/managing_packages_on_the_base_operating_system_admin) |
| `satellite-maintain` CLI | `satellite-maintain --help`; `satellite-maintain health --help`; `satellite-maintain service --help`; `satellite-maintain backup --help`; `satellite-maintain packages --help`; `satellite-maintain update --help`; `satellite-maintain upgrade --help` |
| Hammer & Subscription Manager | `hammer --help`; `subscription-manager --help` |

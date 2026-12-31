---
layout: default
title: RHEL
nav_order: 3
has_children: true
has_toc: false
---

# RHEL Documentation

Operational documentation and daily reference material for Red Hat Enterprise Linux (RHEL) administration.

## Sections

- **[Quick Reference]({{ '/rhel/quick-reference/' | relative_url }})** — Daily RHEL admin commands, shortcuts, and core system tasks.
- **[Active Directory Integration]({{ '/rhel/active-directory/' | relative_url }})** — Join RHEL 8–10 systems to Active Directory using SSSD, `realmd`, and POSIX ID mapping, including smart-card authentication, AD certificate mapping, and Kerberos-based `sudo`.
  - **[Active Directory Trust Store Synchronization]({{ '/rhel/active-directory-trust-store-sync/' | relative_url }})** — Synchronize approved Active Directory CA certificates to the RHEL 10 system trust store using SSSD, Kerberos, LDAP, and a systemd timer.
  - **[RHEL 10 AD CS 802.1X Certificate Enrollment]({{ '/rhel/adcs-8021x-certificate-enrollment/' | relative_url }})** — Configure Certmonger-based machine certificate enrollment, renewal, and NetworkManager 802.1X EAP-TLS authentication with AD CS CEP/CES.
- **[Trellix On-Demand Scans]({{ '/rhel/trellix-on-demand-scans/' | relative_url }})** — Create, run, monitor, and review Trellix Endpoint Security on-demand scans on RHEL systems.
- **[SolarWinds Agent Deployment]({{ '/rhel/solarwinds-agent-deployment/' | relative_url }})** — Deploy the SolarWinds Agent on STIG/DoD-hardened RHEL hosts.
- **[RHEL SNMPv3 Configuration for SolarWinds]({{ '/rhel/snmpv3-configuration/' | relative_url }})** — Configure FIPS-compliant SNMPv3 (`authPriv`) polling, MIB views, `firewalld` rules, and optional traps for SolarWinds.
- **[ACAS/Tenable SSH Key Setup]({{ '/rhel/acas-tenable-ssh-setup/' | relative_url }})** — Generate FIPS-compliant SSH keys and provision ACAS/Tenable scanner accounts.
- **[Satellite Remote Execution]({{ '/rhel/satellite-remote-execution/' | relative_url }})** — Configure Red Hat Satellite remote execution (`satserv`) and troubleshoot `subscription-manager` errors.
  - **[Satellite Remote Execution Scripts]({{ '/rhel/satellite-remote-execution-scripts/' | relative_url }})** — Reusable Satellite Remote Execution scripts and job templates for auditing and managing RHEL hosts (firewall reports, conditional kernel reboots, password rotation).
- **[Move Satellite Pulp Storage to NFS]({{ '/rhel/satellite-pulp-nfs-migration/' | relative_url }})** — Migrate `/var/lib/pulp` to an NFSv4 share across RHEL 8–10 using two-pass `rsync`, SELinux (`httpd_use_nfs`), and `/etc/fstab`.
- **[RHEL 10 Secure Deployment and Hardening]({{ '/rhel/rhel-10-secure-deployment-hardening/' | relative_url }})** — Build, deploy, harden, and validate RHEL 10 virtual machines using Image Builder, custom storage, FIPS, STIG-aligned controls, and post-boot remediation.
- **[Migrate Application Data to a New Disk]({{ '/rhel/migrate-data-to-new-disk/' | relative_url }})** — Move an application data directory (such as `/elasticsearch_storage`) to a new VMware disk with LVM, XFS, `rsync`, and `/etc/fstab` while preserving permissions and SELinux contexts.
- **[Postfix Outbound Mail Relay]({{ '/rhel/postfix-outbound-mail-relay/' | relative_url }})** — Configure a hardened, outbound-only Postfix DMZ mail relay pair with Keepalived IPv4/IPv6 VIPs, sender/destination restrictions, and RHEL 9/10 (`hash:` vs. `lmdb:`) compatibility.

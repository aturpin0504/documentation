---
layout: default
title: RHEL 10 Secure Deployment and Hardening
parent: RHEL
nav_order: 7
permalink: /rhel/rhel-10-secure-deployment-hardening/
---

# RHEL 10 Secure Deployment and Hardening Guide

> **Sanitized edition.** Site-specific identities, internal domains, IP addresses, repository URLs, certificate names, mail destinations, named log collectors, and organization-specific references were removed or replaced with placeholders. Validate all security controls, package availability, STIG content, and local policy requirements before use.

**Scope:** RHEL 10 deployment and post-installation hardening using Image Builder, Anaconda, VMware, a first-boot script, and a post-boot remediation script.

- **Platform:** RHEL 10, x86_64
- **Security baseline:** Apply the approved RHEL 10 security profile and FIPS configuration for the target environment.
- **Placeholders:** Replace values in angle brackets only through approved configuration management or authorized local procedures.

## 1. Red Hat Image Builder Configuration

Create a compliant installer image through the Red Hat Hybrid Cloud Console Image Builder.

### A. Base settings

1. Open [Red Hat Hybrid Cloud Console Image Builder](https://console.redhat.com/insights/image-builder).
2. Select **Create image blueprint**.
3. Configure the following values:

   - **Name:** `rhel-10-x86_64`
   - **Description:** Leave blank.
   - **Image type:** `Package mode`
   - **Release:** `Red Hat Enterprise Linux (RHEL) 10`
   - **Architecture:** `x86_64`
   - **Target environment:** `Bare metal - Installer (.iso)`
   - **Registration method:** `Register later`
   - **Repeatable build:** Disabled.
4. Under **Security**, select **Use a default OpenSCAP profile**, then select the approved RHEL 10 STIG profile. Confirm that the selected profile and its FIPS behavior are authorized for the target system.

### B. Additional packages

On **Repositories and packages**, add the following packages when required by the target role:

| Package | Purpose |
|---|---|
| `adcli` | Active Directory client library for automated realm joins. |
| `cloud-utils-growpart` | Supports partition growth after virtual-disk expansion. |
| `krb5-workstation` | Kerberos client tools. |
| `oddjob` | Job-execution service used by identity workflows. |
| `oddjob-mkhomedir` | Creates home directories for directory users at first login. |
| `open-vm-tools` | VMware guest integration tools. |
| `postfix` | System mail-transfer agent. |
| `realmd` | Domain-discovery and realm-join support. |
| `samba-common-tools` | Samba command-line integration tools. |
| `setroubleshoot-server` | SELinux AVC analysis utilities. |
| `sssd-tools` | SSSD utilities. |
| `tmux` | Persistent terminal sessions. |
| `unzip` | Archive extraction utility. |
| `zip` | Archive creation utility. |

### C. Advanced settings

Configure the following values as appropriate for the environment:

- **Time zone:** `<approved-time-zone>`
- **NTP servers:** Leave blank if populated later by approved configuration management.
- **Language:** `en_US.UTF-8`
- **Keyboard:** `us`
- **Hostname:** Leave blank if set during installation or by configuration management.
- **Kernel package:** `kernel`
- **Enabled services:** Add `oddjobd` and `vmtoolsd` (when VMware tools are installed). Press **Enter** after each service name to add and confirm it.
- **Disabled services:** Add `debug-shell`, `ctrl-alt-del.target`, and `kdump` (only if approved for the role). Press **Enter** after each service name to add and confirm it.
- **Masked services:** Add `systemd-coredump.socket` (only if approved for the role). Press **Enter** to add and confirm it.
- **Firewall:** Enable `ssh` only when remote administration is required and authorized.
- **Users:** Create a temporary local administrator only when required. Use an approved account name and SSH public key; add it to `wheel` only under local access-control policy.

### D. First-boot configuration script

Add the following **sanitized example** to Image Builder's **First boot configuration** field. Review carefully before deployment. In particular, validate interface names, partition layout, authselect profile availability, audit rules, SELinux policy requirements, and the impact of FIPS and crypto-policy changes.

```bash
#!/bin/bash
# ==============================================================================
# RHEL 10 STIG/Hardening First Boot Script
# Execution: Automated Provisioning
# ==============================================================================
set -e

echo "[INFO] Starting First Boot Hardening Script..."

# ------------------------------------------------------------------------------
# 1. Package Management
# ------------------------------------------------------------------------------
echo "[INFO] Configuring Package Management..."
sed -i 's/^clean_requirements_on_remove=.*/clean_requirements_on_remove=True/' /etc/dnf/dnf.conf
chown root:root /etc/dnf/dnf.conf
chmod 0644 /etc/dnf/dnf.conf

# ------------------------------------------------------------------------------
# 2. Firewall Enforcement
# ------------------------------------------------------------------------------
echo "[INFO] Configuring Firewall..."
firewall-cmd --permanent --add-service=ssh --zone=drop
firewall-cmd --permanent --zone=drop --change-interface=ens33
firewall-cmd --set-default-zone=drop
firewall-cmd --reload

# ------------------------------------------------------------------------------
# 3. File Permissions & Shell Hardening
# ------------------------------------------------------------------------------
echo "[INFO] Hardening File Permissions & Default Environments..."
rpm --setugids cronie crontabs
rpm --setperms cronie crontabs
sed -i 's/umask 022/umask 077/g' /etc/csh.cshrc
chown root:root /etc/csh.cshrc
chmod 0644 /etc/csh.cshrc

cat << 'EOF' > /etc/profile.d/tmout.sh
#!/bin/bash
declare -xr TMOUT=600
EOF
chown root:root /etc/profile.d/tmout.sh
chmod 0644 /etc/profile.d/tmout.sh

cat << 'EOF' > /etc/libuser.conf
[default]
crypt_style = sha512
EOF
chown root:root /etc/libuser.conf
chmod 0644 /etc/libuser.conf

# ------------------------------------------------------------------------------
# 4. Storage Partition Remounts (FSTAB STIG Security Flags)
# ------------------------------------------------------------------------------
echo "[INFO] Securing Mount Points & FSTAB..."
sed -i '\|[[:space:]]/home[[:space:]]| s|defaults|defaults,nodev,noexec,nosuid|' /etc/fstab
sed -i '\|[[:space:]]/tmp[[:space:]]| s|defaults|defaults,nodev,nosuid,noexec|' /etc/fstab
sed -i '\|[[:space:]]/var[[:space:]]| s|defaults|defaults,nodev|' /etc/fstab
sed -i '\|[[:space:]]/var/log[[:space:]]| s|defaults|defaults,nodev,nosuid,noexec|' /etc/fstab
sed -i '\|[[:space:]]/var/log/audit[[:space:]]| s|defaults|defaults,nodev,nosuid,noexec|' /etc/fstab
sed -i '\|[[:space:]]/var/tmp[[:space:]]| s|defaults|defaults,nodev,nosuid,noexec|' /etc/fstab
sed -i '\|[[:space:]]/boot/efi[[:space:]]| s|umask=0077,shortname=winnt|umask=0077,shortname=winnt,nodev,nosuid|' /etc/fstab
sed -i '\|[[:space:]]/boot[[:space:]]| s|defaults|defaults,nodev,nosuid|' /etc/fstab
echo "tmpfs /dev/shm tmpfs defaults,nodev,nosuid,noexec 0 0" >> /etc/fstab

chown root:root /etc/fstab
chmod 0644 /etc/fstab
systemctl daemon-reload

mount -o remount /boot || true
mount -o remount /boot/efi || true
mount -o remount /home || true
mount -o remount /tmp || true
mount -o remount /var || true
mount -o remount /var/log || true
mount -o remount /var/log/audit || true
mount -o remount /var/tmp || true
mount -o remount /dev/shm || true

# ------------------------------------------------------------------------------
# 5. Kernel & Boot Parameters
# ------------------------------------------------------------------------------
echo "[INFO] Applying Kernel & Sysctl Configurations..."
grubby --update-kernel=ALL --args="audit=1 audit_backlog_limit=8192 vsyscall=none page_poison=1 init_on_free=1 pti=on"

cat << 'EOF' > /etc/sysctl.d/99-ipv4_log_martians.conf
net.ipv4.conf.all.log_martians=1
net.ipv4.conf.default.log_martians=1
EOF
chown root:root /etc/sysctl.d/99-ipv4_log_martians.conf
chmod 0644 /etc/sysctl.d/99-ipv4_log_martians.conf
sysctl --system

# ------------------------------------------------------------------------------
# 6. User Environments, PAM, & SSSD
# ------------------------------------------------------------------------------
echo "[INFO] Securing Users, PAM, & SELinux Sudo..."

echo "[INFO] Configuring Cryptographic Policies to FIPS:AD-SUPPORT..."
# Apply the FIPS sub-policy with Active Directory compatibility
update-crypto-policies --set FIPS:AD-SUPPORT

usermod --shell /sbin/nologin sync
usermod --shell /sbin/nologin shutdown
usermod --shell /sbin/nologin halt

# Modify Authselect custom profile templates
sed -i '/pam_pwquality.so/s/\brequisite\b/required/' /etc/authselect/custom/hardening/system-auth
sed -i '/pam_pwquality.so/s/\brequisite\b/required/' /etc/authselect/custom/hardening/password-auth
sed -i '/^password.*pam_unix\.so/s/$/ rounds=100000/' /etc/authselect/custom/hardening/system-auth
sed -i '/^password.*pam_unix\.so/s/$/ rounds=100000/' /etc/authselect/custom/hardening/password-auth
chown root:root /etc/authselect/custom/hardening/system-auth /etc/authselect/custom/hardening/password-auth
chmod 0644 /etc/authselect/custom/hardening/system-auth /etc/authselect/custom/hardening/password-auth

# Enforce authselect profile
authselect select custom/hardening with-faillock without-nullok with-mkhomedir --force

# Inject SELinux-aware Sudo Rules
cat << 'EOF' > /etc/sudoers.d/selinux_sudo
%wheel ALL=(ALL) TYPE=sysadm_t ROLE=sysadm_r ALL
EOF
chown root:root /etc/sudoers.d/selinux_sudo
chmod 0440 /etc/sudoers.d/selinux_sudo

semanage login -a -s sysadm_u %wheel
setsebool -P ssh_sysadm_login on

# ------------------------------------------------------------------------------
# 7. Configure Rsyslog Directories
# ------------------------------------------------------------------------------
echo "[INFO] Configuring Rsyslog..."
cat << 'EOF' > /etc/rsyslog.d/encrypt.conf
cron.*  /var/log/cron
EOF
chown root:root /etc/rsyslog.d/encrypt.conf
chmod 0640 /etc/rsyslog.d/encrypt.conf

# ------------------------------------------------------------------------------
# 8. Chrony NTP Prep
# ------------------------------------------------------------------------------
echo "[INFO] Hardening NTP (Chrony)..."
sed -i -E 's/^([[:space:]]*(server|pool)[[:space:]]+)/# \1/' /etc/chrony.conf
chown root:root /etc/chrony.conf
chmod 0644 /etc/chrony.conf

# ------------------------------------------------------------------------------
# 9. AIDE Config Setup
# ------------------------------------------------------------------------------
echo "[INFO] Configuring File Integrity (AIDE)..."
sed -i 's/^ALLXTRAHASHES =.*/ALLXTRAHASHES = sha512/' /etc/aide.conf
sed -i 's/^EVERYTHING =.*/EVERYTHING = R+ALLXTRAHASHES+acl+xattrs/' /etc/aide.conf
chown root:root /etc/aide.conf
chmod 0600 /etc/aide.conf

cat << 'EOF' > /etc/cron.daily/aide
#!/bin/bash
/usr/sbin/aide --check | /bin/mail -s "$HOSTNAME - Daily aide integrity check run" root@sysname.mil
EOF
chown root:root /etc/cron.daily/aide
chmod 0700 /etc/cron.daily/aide

# ------------------------------------------------------------------------------
# 10. Auditd STIG Compliant Auditing Ruleset
# ------------------------------------------------------------------------------
echo "[INFO] Configuring Auditd Rules..."
find /etc/audit/rules.d/ -type f ! -name "audit.rules" -delete

cat << 'EOF' > /etc/audit/rules.d/audit.rules
## First rule - delete all
-D

## Increase the buffers to survive stress events.
-b 8192

## This determines how long to wait in burst of events
--backlog_wait_time 60000

-a always,exit -F arch=b32 -S execve -C uid!=euid -F euid=0 -k execpriv
-a always,exit -F arch=b64 -S execve -C uid!=euid -F euid=0 -k execpriv
-a always,exit -F arch=b32 -S execve -C gid!=egid -F egid=0 -k execpriv
-a always,exit -F arch=b64 -S execve -C gid!=egid -F egid=0 -k execpriv
-a always,exit -F arch=b32 -S setxattr,fsetxattr,lsetxattr,removexattr,fremovexattr,lremovexattr -F auid>=1000 -F auid!=unset -k perm_mod
-a always,exit -F arch=b64 -S setxattr,fsetxattr,lsetxattr,removexattr,fremovexattr,lremovexattr -F auid>=1000 -F auid!=unset -k perm_mod
-a always,exit -F arch=b32 -S setxattr,fsetxattr,lsetxattr,removexattr,fremovexattr,lremovexattr -F auid=0 -k perm_mod
-a always,exit -F arch=b64 -S setxattr,fsetxattr,lsetxattr,removexattr,fremovexattr,lremovexattr -F auid=0 -k perm_mod
-a always,exit -F path=/usr/bin/umount -F perm=x -F auid>=1000 -F auid!=unset -k privileged-mount
-a always,exit -F path=/usr/bin/chacl -F perm=x -F auid>=1000 -F auid!=unset -k perm_mod
-a always,exit -F path=/usr/bin/setfacl -F perm=x -F auid>=1000 -F auid!=unset -k perm_mod
-a always,exit -F path=/usr/bin/chcon -F perm=x -F auid>=1000 -F auid!=unset -k perm_mod
-a always,exit -F path=/usr/sbin/semanage -F perm=x -F auid>=1000 -F auid!=unset -k privileged-unix-update
-a always,exit -F path=/usr/sbin/setfiles -F perm=x -F auid>=1000 -F auid!=unset -k privileged-unix-update
-a always,exit -F path=/usr/sbin/setsebool -F perm=x -F auid>=1000 -F auid!=unset -F key=privileged
-a always,exit -F arch=b32 -S truncate,ftruncate,creat,open,openat,open_by_handle_at -F exit=-EPERM -F auid>=1000 -F auid!=unset -k perm_access
-a always,exit -F arch=b64 -S truncate,ftruncate,creat,open,openat,open_by_handle_at -F exit=-EPERM -F auid>=1000 -F auid!=unset -k perm_access
-a always,exit -F arch=b32 -S truncate,ftruncate,creat,open,openat,open_by_handle_at -F exit=-EACCES -F auid>=1000 -F auid!=unset -k perm_access
-a always,exit -F arch=b64 -S truncate,ftruncate,creat,open,openat,open_by_handle_at -F exit=-EACCES -F auid>=1000 -F auid!=unset -k perm_access
-a always,exit -F arch=b32 -S delete_module -F auid>=1000 -F auid!=unset -k module_chng
-a always,exit -F arch=b64 -S delete_module -F auid>=1000 -F auid!=unset -k module_chng
-a always,exit -F arch=b32 -S init_module,finit_module -F auid>=1000 -F auid!=unset -k module_chng
-a always,exit -F arch=b64 -S init_module,finit_module -F auid>=1000 -F auid!=unset -k module_chng
-a always,exit -F path=/usr/bin/chage -F perm=x -F auid>=1000 -F auid!=unset -k privileged-chage
-a always,exit -F path=/usr/bin/chsh -F perm=x -F auid>=1000 -F auid!=unset -k priv_cmd
-a always,exit -F path=/usr/bin/crontab -F perm=x -F auid>=1000 -F auid!=unset -k privileged-crontab
-a always,exit -F path=/usr/bin/gpasswd -F perm=x -F auid>=1000 -F auid!=unset -k privileged-gpasswd
-a always,exit -F path=/usr/bin/kmod -F perm=x -F auid>=1000 -F auid!=unset -k modules
-a always,exit -F path=/usr/bin/newgrp -F perm=x -F auid>=1000 -F auid!=unset -k priv_cmd
-a always,exit -F path=/usr/sbin/pam_timestamp_check -F perm=x -F auid>=1000 -F auid!=unset -k privileged-pam_timestamp_check
-a always,exit -F path=/usr/bin/passwd -F perm=x -F auid>=1000 -F auid!=unset -k privileged-passwd
-a always,exit -F path=/usr/sbin/postdrop -F perm=x -F auid>=1000 -F auid!=unset -k privileged-unix-update
-a always,exit -F path=/usr/sbin/postqueue -F perm=x -F auid>=1000 -F auid!=unset -k privileged-unix-update
-a always,exit -F path=/usr/bin/ssh-agent -F perm=x -F auid>=1000 -F auid!=unset -k privileged-ssh
-a always,exit -F path=/usr/libexec/openssh/ssh-keysign -F perm=x -F auid>=1000 -F auid!=unset -k privileged-ssh
-a always,exit -F path=/usr/bin/su -F perm=x -F auid>=1000 -F auid!=unset -k privileged-priv_change
-a always,exit -F path=/usr/bin/sudo -F perm=x -F auid>=1000 -F auid!=unset -k priv_cmd
-a always,exit -F path=/usr/bin/sudoedit -F perm=x -F auid>=1000 -F auid!=unset -k priv_cmd
-a always,exit -F path=/usr/sbin/unix_chkpwd -F perm=x -F auid>=1000 -F auid!=unset -k privileged-unix-update
-a always,exit -F path=/usr/sbin/unix_update -F perm=x -F auid>=1000 -F auid!=unset -k privileged-unix-update
-a always,exit -F path=/usr/sbin/userhelper -F perm=x -F auid>=1000 -F auid!=unset -k privileged-unix-update
-a always,exit -F path=/usr/sbin/usermod -F perm=x -F auid>=1000 -F auid!=unset -k privileged-usermod
-a always,exit -F arch=b32 -S mount -F auid>=1000 -F auid!=unset -k export
-a always,exit -F arch=b64 -S mount -F auid>=1000 -F auid!=unset -k export
-a always,exit -F path=/usr/sbin/init -F perm=x -F auid>=1000 -F auid!=unset -k privileged-init
-a always,exit -F path=/usr/sbin/poweroff -F perm=x -F auid>=1000 -F auid!=unset -k privileged-poweroff
-a always,exit -F path=/usr/sbin/reboot -F perm=x -F auid>=1000 -F auid!=unset -k privileged-reboot
-a always,exit -F path=/usr/sbin/shutdown -F perm=x -F auid>=1000 -F auid!=unset -k privileged-shutdown
-a always,exit -F arch=b32 -S umount -F auid>=1000 -F auid!=unset -k privileged-umount
-a always,exit -F arch=b32 -S umount2 -F auid>=1000 -F auid!=unset -k privileged-umount
-a always,exit -F arch=b64 -S umount2 -F auid>=1000 -F auid!=unset -k privileged-umount
-a always,exit -F arch=b32 -F path=/etc/sudoers -F perm=wa -F key=logins
-a always,exit -F arch=b64 -F path=/etc/sudoers -F perm=wa -F key=logins
-a always,exit -F arch=b32 -F path=/etc/sudoers.d/ -F perm=wa -F key=identity
-a always,exit -F arch=b64 -F path=/etc/sudoers.d/ -F perm=wa -F key=identity
-a always,exit -F arch=b32 -F path=/etc/group -F perm=wa -F key=identity
-a always,exit -F arch=b64 -F path=/etc/group -F perm=wa -F key=identity
-a always,exit -F arch=b32 -F path=/etc/gshadow -F perm=wa -F key=identity
-a always,exit -F arch=b64 -F path=/etc/gshadow -F perm=wa -F key=identity
-a always,exit -F arch=b32 -F path=/etc/security/opasswd -F perm=wa -F key=identity
-a always,exit -F arch=b64 -F path=/etc/security/opasswd -F perm=wa -F key=identity
-a always,exit -F arch=b32 -F path=/etc/passwd -F perm=wa -F key=identity
-a always,exit -F arch=b64 -F path=/etc/passwd -F perm=wa -F key=identity
-a always,exit -F arch=b32 -F path=/etc/shadow -F perm=wa -F key=identity
-a always,exit -F arch=b64 -F path=/etc/shadow -F perm=wa -F key=identity
-a always,exit -F arch=b32 -F path=/var/log/faillock -F perm=wa -F key=identity
-a always,exit -F arch=b64 -F path=/var/log/faillock -F perm=wa -F key=identity
-a always,exit -F arch=b32 -F path=/var/log/lastlog -F perm=wa -F key=logins
-a always,exit -F arch=b64 -F path=/var/log/lastlog -F perm=wa -F key=logins
-a always,exit -F arch=b32 -S chmod,fchmod,fchmodat,fchmodat2 -F auid>=1000 -F auid!=unset -k perm_mod
-a always,exit -F arch=b64 -S chmod,fchmod,fchmodat,fchmodat2 -F auid>=1000 -F auid!=unset -k perm_mod
-a always,exit -F arch=b32 -S chown,fchown,fchownat,lchown -F auid>=1000 -F auid!=unset -k perm_mod
-a always,exit -F arch=b64 -S chown,fchown,fchownat,lchown -F auid>=1000 -F auid!=unset -k perm_mod
-a always,exit -F arch=b32 -S rename,unlink,rmdir,renameat,renameat2,unlinkat -F auid>=1000 -F auid!=unset -k delete
-a always,exit -F arch=b64 -S rename,unlink,rmdir,renameat,renameat2,unlinkat -F auid>=1000 -F auid!=unset -k delete

# Ensure the audit.rules configuration is immutable and halts on critical failure
-e 2
-f 2
EOF

chown root:root /etc/audit/rules.d/audit.rules
chmod 0600 /etc/audit/rules.d/audit.rules
augenrules

# ------------------------------------------------------------------------------
# 11. Postfix SELinux Hardening (STIG Compliance Exceptions)
# ------------------------------------------------------------------------------
echo "[INFO] Compiling custom SELinux policy for Postfix STIG compliance..."

# Write the human-readable Type Enforcement file on-the-fly
cat << 'EOF' > /tmp/postfix_stig_fixes.te
module postfix_stig_fixes 1.0;

require {
        type postfix_postdrop_t;
        type postfix_map_t;
        type etc_aliases_t;
        class capability dac_override;
        class file { read open getattr map lock };
}

#============= postfix_postdrop_t ==============
# Allows postdrop to queue mail natively despite strict STIG umask limits
allow postfix_postdrop_t self:capability dac_override;

#============= postfix_map_t ==============
# Allows postmap STIG checks to read and lock the aliases database
allow postfix_map_t etc_aliases_t:file { read open getattr map lock };
EOF

# Compile and package the policy module
checkmodule -M -m -o /tmp/postfix_stig_fixes.mod /tmp/postfix_stig_fixes.te
semodule_package -o /tmp/postfix_stig_fixes.pp -m /tmp/postfix_stig_fixes.mod

# Load the policy into the kernel (Priority 300)
semodule -X 300 -i /tmp/postfix_stig_fixes.pp

# Clean up all temporary build files
rm -f /tmp/postfix_stig_fixes.te /tmp/postfix_stig_fixes.mod /tmp/postfix_stig_fixes.pp

echo "[INFO] Postfix SELinux STIG policy successfully integrated."

# ------------------------------------------------------------------------------
# 12. Final Verification & Power Cycle
# ------------------------------------------------------------------------------
echo "[INFO] Hardening Complete. Initiating System Reboot..."
shutdown -r +1 "First-boot setup complete: Rebooting to lock hardened audit and kernel rules."
```

> **Audit rules note:** The original site-tailored audit-rule block was omitted from this sanitized edition. Use the approved RHEL 10 audit baseline for the system role, validate it with `augenrules --check`, and account for the consequences of immutable mode before deployment.

### E. Compile the installer

Review the blueprint summary, select **Save changes and build image(s)**, download the completed installer ISO, and use an approved media name such as `rhel-10-built-image.iso`.

## 2. VMware Virtual Machine Setup

Upload the ISO to an approved datastore and provision the virtual machine using an approved secure VLAN.

| Resource | Standard server profile | Satellite server profile |
|---|---:|---:|
| vCPUs | 2 cores | 4 cores |
| Memory | 8 GB | 32 GB |
| Virtual disk | 120 GB, thin provisioned LVM | 1 TB, thin provisioned LVM |
| Network adapter | Approved secure VLAN | Approved secure VLAN |
| CD/DVD | Mount installer ISO; connect at power-on | Mount installer ISO; connect at power-on |

Size resources based on workload, retention requirements, and local capacity planning.

## 3. Anaconda Custom Storage Partitioning

Boot the VM through the VMware console and select the approved RHEL 10 installation option for FIPS mode. Do not accept an automatic storage layout if the approved baseline requires separate mount points.

| Mount point | Example capacity | Purpose and mount requirements |
|---|---:|---|
| `/boot` | 1024 MiB | Kernel files; commonly `nodev,nosuid`. |
| `/boot/efi` | 600 MiB | EFI system partition; commonly `nodev,nosuid`. |
| `/` | 15 GiB | Root logical volume. |
| `/home` | 5 GiB | User directories; commonly `nodev,nosuid,noexec`. |
| `swap` | 8 GiB | Swap allocation. |
| `/tmp` | 5 GiB | Temporary storage; commonly `nodev,nosuid,noexec`. |
| `/var/log` | 10 GiB | General OS logs; commonly `nodev,nosuid,noexec`. |
| `/var/log/audit` | 25 GiB | Audit logs; commonly `nodev,nosuid,noexec`. |
| `/var/tmp` | 5 GiB | Persistent temporary storage; commonly `nodev,nosuid,noexec`. |
| `/var` | Remaining capacity | Dynamic system data; commonly `nodev`. |

### Installation notes

- Select **Custom** storage and verify the final disk layout before accepting changes.
- Follow the approved local-account policy. Do not assume that a specific installer root-account workflow or password-hashing behavior applies without current validation.
- Configure **static** address, gateway, prefix, search domain, and DNS servers from the VM console. Network changes can terminate remote sessions.
- Use a lowercase fully qualified hostname in the approved naming convention, for example `<host-name>.<organization-domain>`.
- Confirm the network interface is connected before beginning installation.

## 4. Post-Boot Remediation Script

After the first boot and reboot, access the system using an approved temporary administrator account. For a VM, use SSH only after confirming network configuration; perform network changes from the VM console. Elevate with `sudo -i` and save the following example as `/root/remediate-stig-rhel10.sh`.

```bash
#!/bin/bash
# Description: Custom STIG Remediation for CAs, Rsyslog, Chrony NTP, GRUB, and AIDE on RHEL 10
# Exit immediately if a command exits with a non-zero status
set -e

# ------------------- FUNCTIONS SECTION -------------------
configure_root_password() {
    echo "=== Root Password Configuration ==="
    echo "Setting the root password interactively via PAM..."

    # Invoke native passwd utility
    if passwd root; then
        echo "Root password successfully configured."
        return 0
    else
        echo "ERROR: Failed to set root password." >&2
        return 1
    fi
}
# ------------------- END FUNCTIONS SECTION -------------------

# Define URLs and Paths
URL_PKCS7="https://<repository-fqdn>/<repository-content-path>/<ca-bundle-filename>.p7b"
URL_PEM="https://<repository-fqdn>/<repository-content-path>/<syslog-ca-filename>.pem"
ANCHOR_DIR="/etc/pki/ca-trust/source/anchors"
SSSD_PKI_DIR="/etc/sssd/pki"
TMP_DIR=$(mktemp -d)

# ------------------------------------------------------------------------------
# 1. Download & Deploy Certificates
# ------------------------------------------------------------------------------
curl -ksS "$URL_PKCS7" -o "$TMP_DIR/organization-ca-bundle.p7b"
curl -ksS "$URL_PEM" -o "$ANCHOR_DIR/syslog-server-ca.pem"

echo "Extracting PKCS7 to PEM format..."
openssl pkcs7 -print_certs -inform PEM \
  -in "$TMP_DIR/organization-ca-bundle.p7b" \
  -out "$ANCHOR_DIR/organization-ca-bundle.pem"

echo "Setting permissions and ownership to root:root 0644..."
chown root:root \
  "$ANCHOR_DIR/syslog-server-ca.pem" \
  "$ANCHOR_DIR/organization-ca-bundle.pem"
chmod 0644 \
  "$ANCHOR_DIR/syslog-server-ca.pem" \
  "$ANCHOR_DIR/organization-ca-bundle.pem"
  
echo "Updating system CA trust store..."
update-ca-trust extract

# ------------------------------------------------------------------------------
# 2. Root Password Configuration
# ------------------------------------------------------------------------------
echo ""
echo "=============================================================================="
echo "🔐 Root Password Configuration"
echo "=============================================================================="
configure_root_password || echo "WARNING: Root password was not changed."

# ------------------------------------------------------------------------------
# 3. Rsyslog TLS Log Forwarding Configuration
# ------------------------------------------------------------------------------
echo "Configuring secure rsyslog forwarding..."

# The TLS peer name must match the approved syslog server certificate identity.
SYSLOG_TLS_PEER_NAME="<approved-syslog-tls-peer-name>"

# Comment out default legacy direct connections to logcollector
sed -i 's/^\*\.\* @@logcollector/# *.* @@logcollector/' /etc/rsyslog.conf
chown root:root /etc/rsyslog.conf
chmod 0644 /etc/rsyslog.conf

# Deploy the secure GnuTLS forwarding configuration.
cat << EOF > /etc/rsyslog.d/00-secure-forwarding.conf
global(
    DefaultNetstreamDriver="gtls"
    DefaultNetstreamDriverCAFile="$ANCHOR_DIR/syslog-server-ca.pem"
)
action(
    type="omfwd"
    target="$SYSLOG_SERVER_FQDN"
    port="$SYSLOG_SERVER_PORT"
    protocol="tcp"
    action.resumeRetryCount="-1"
    queue.type="linkedList"
    queue.size="10000"
    StreamDriver="gtls"
    StreamDriverMode="1"
    StreamDriverAuthMode="x509/name"
    streamdriverPermittedPeers="$SYSLOG_TLS_PEER_NAME"
)
EOF

chown root:root /etc/rsyslog.d/00-secure-forwarding.conf
chmod 0640 /etc/rsyslog.d/00-secure-forwarding.conf
systemctl restart rsyslog

# ------------------------------------------------------------------------------
# 4. SSSD PKI Certificate Configuration
# ------------------------------------------------------------------------------
echo "Configuring SSSD CA certificate database..."
mkdir -p "$SSSD_PKI_DIR"
chown root:root "$SSSD_PKI_DIR"
chmod 0755 "$SSSD_PKI_DIR"

# Copy the actual file instead of symlinking to prevent SELinux p11_child link-traversal blocks
cp -p "$ANCHOR_DIR/organization-ca-bundle.pem" "$SSSD_PKI_DIR/sssd_auth_ca_db.pem"

# Explicitly ensure correct permissions and SELinux contexts on the copied file
chown root:root "$SSSD_PKI_DIR/sssd_auth_ca_db.pem"
chmod 0644 "$SSSD_PKI_DIR/sssd_auth_ca_db.pem"
restorecon -vF "$SSSD_PKI_DIR/sssd_auth_ca_db.pem"

# Clean up certificate temp space
rm -rf "$TMP_DIR"

# ------------------------------------------------------------------------------
# 5. Interactive NTP Configuration
# ------------------------------------------------------------------------------
echo ""
echo "=============================================================================="
echo "🕒 Chrony NTP Server Configuration"
echo "=============================================================================="
echo "Commenting out existing pool/server configurations in /etc/chrony.conf..."
sed -i -E 's/^([[:space:]]*(server|pool)[[:space:]]+)/# \1/' /etc/chrony.conf

while true; do
    read -p "Enter NTP Server IP/FQDN (or press ENTER to finish): " ntp_server
    if [ -z "$ntp_server" ]; then
        break
    fi
    echo "Adding: server $ntp_server iburst"
    echo "server $ntp_server iburst maxpoll 16" >> /etc/chrony.conf
done

echo "Enforcing secure ownership and permissions on /etc/chrony.conf..."
chown root:root /etc/chrony.conf
chmod 0640 /etc/chrony.conf
echo "Restarting chronyd service..."
systemctl restart chronyd

# ------------------------------------------------------------------------------
# 6. GRUB Bootloader Hardening (Unique Superuser Account Mapping)
# ------------------------------------------------------------------------------
echo ""
echo "=============================================================================="
echo "🔑 Configuring GRUB Bootloader Password & Superuser"
echo "=============================================================================="

# Replace this placeholder with an approved GRUB superuser name before execution.
GRUB_SUPERUSER="<grub-superuser>"

# Interactively prompts for the secure bootloader password hash and builds user.cfg.
echo "Generating the GRUB bootloader password..."
grub2-setpassword

GRUB_USERS_FILE="/etc/grub.d/01_users"
if [ -f "$GRUB_USERS_FILE" ]; then
    echo "Updating username from root to $GRUB_SUPERUSER in $GRUB_USERS_FILE..."

    # 1. Update the superusers definition line.
    sed -i "s/set superusers=\"root\"/set superusers=\"$GRUB_SUPERUSER\"/g" \
        "$GRUB_USERS_FILE"

    # 2. Update the PBKDF2 password mapping line to match the configured account.
    sed -i "s/password_pbkdf2 root/password_pbkdf2 $GRUB_SUPERUSER/g" \
        "$GRUB_USERS_FILE"

    # 3. Regenerate the live GRUB configuration file.
    echo "🔨 Regenerating GRUB configuration file..."
    grub2-mkconfig -o /boot/grub2/grub.cfg --update-bls-cmdline

    # 4. Enforce strict root-only read permissions on boot files.
    echo "🔒 Enforcing secure permissions on boot configurations..."
    chown root:root /boot/grub2/grub.cfg /boot/grub2/user.cfg
    chmod 600 /boot/grub2/grub.cfg /boot/grub2/user.cfg
    chown root:root "$GRUB_USERS_FILE"
    chmod 755 "$GRUB_USERS_FILE"

    # 5. Verify the configuration output.
    echo "🔍 Verifying configuration output..."
    if grep -q "set superusers=\"$GRUB_SUPERUSER\"" /boot/grub2/grub.cfg && \
       grep -q "password_pbkdf2 $GRUB_SUPERUSER" /boot/grub2/grub.cfg; then
        echo "✅ GRUB securely mapped to '$GRUB_SUPERUSER'."
    else
        echo "⚠️  Warning: Mismatched superuser configuration detected in grub.cfg!"
    fi
else
    echo "❌ Error: $GRUB_USERS_FILE not found. Skipping username configuration."
fi

# ------------------------------------------------------------------------------
# 7. Satellite & fapolicyd Configuration
# ------------------------------------------------------------------------------
echo ""
echo "=============================================================================="
echo "🛰️  Configuring Satellite Working Directory & fapolicyd Rules"
echo "=============================================================================="
WORKING_DIR="/var/satellite"
FAPOLICYD_RULE="/etc/fapolicyd/rules.d/05-satellite-rex.rules"

echo "Creating and securing $WORKING_DIR..."
if [ ! -d "$WORKING_DIR" ]; then
    mkdir -p "$WORKING_DIR"
fi
chown root:root "$WORKING_DIR"
chmod 1777 "$WORKING_DIR"

echo "Applying SELinux fcontext (tmp_t) to $WORKING_DIR..."
semanage fcontext -a -t tmp_t "${WORKING_DIR}(/.*)?" 2>/dev/null || true
restorecon -Rv "$WORKING_DIR"

echo "Configuring fapolicyd rule for execution..."
echo "allow perm=execute all : dir=/var/satellite/" > "$FAPOLICYD_RULE"

echo "Updating and restarting fapolicyd..."
fapolicyd-cli --update
systemctl restart fapolicyd
echo "✅ Satellite and fapolicyd configured successfully."

# ------------------------------------------------------------------------------
# 8. Compile and Load SELinux Policy Module for AIDE (Enables /boot/efi Access)
# ------------------------------------------------------------------------------
echo ""
echo "=============================================================================="
echo "🛡️  Configuring SELinux Policy Module for AIDE"
echo "=============================================================================="

# Compiles Type Enforcement definitions on-the-fly to prevent broken packages on minor kernel upgrades
if command -v checkmodule > /dev/null && command -v semodule_package > /dev/null; then
    echo "Creating temporary directory to compile the policy module..."
    SELINUX_TMP=$(mktemp -d)
    
    # Write the inline TE rule
    cat << 'EOF' > "$SELINUX_TMP/rhel10-aide-efi.te"
module rhel10-aide-efi 1.0;
require {
    type aide_t;
    type dosfs_t;
    class filesystem getattr;
}
#============= aide_t ==============
allow aide_t dosfs_t:filesystem getattr;
EOF

    echo "Compiling SELinux module..."
    checkmodule -M -m -o "$SELINUX_TMP/rhel10-aide-efi.mod" "$SELINUX_TMP/rhel10-aide-efi.te"
    semodule_package -o "$SELINUX_TMP/rhel10-aide-efi.pp" -m "$SELINUX_TMP/rhel10-aide-efi.mod"

    echo "Installing policy package (Priority 300)..."
    semodule -X 300 -i "$SELINUX_TMP/rhel10-aide-efi.pp"
    
    rm -rf "$SELINUX_TMP"
    echo "✅ SELinux policy loaded successfully."
else
    echo "⚠️  SELinux development tools ('checkpolicy') not found. Skipping compilation."
fi

# ------------------------------------------------------------------------------
# 9. AIDE File Integrity Database Initialization (EXECUTED LAST)
# ------------------------------------------------------------------------------
echo ""
echo "=============================================================================="
echo "🛡️  Checking AIDE Database Status"
echo "=============================================================================="
if [ -f "/var/lib/aide/aide.db.gz" ]; then
    echo "Existing AIDE database found. Running updates on new system state..."
    # '|| true' prevents set -e from crashing the script when differences are found
    /usr/sbin/aide --update || true
    mv -f /var/lib/aide/aide.db.new.gz /var/lib/aide/aide.db.gz
else
    echo "No existing AIDE database found. Initializing new system baseline..."
    /usr/sbin/aide --init || true
    mv -f /var/lib/aide/aide.db.new.gz /var/lib/aide/aide.db.gz
fi

# ------------------------------------------------------------------------------
# Final Confirmation
# ------------------------------------------------------------------------------
echo ""
echo "=============================================================================="
echo "✅ Configuration for CAs, Rsyslog, Chrony, GRUB, Satellite, and AIDE STIG completed successfully."
echo "=============================================================================="
```

Make the remediation script executable and run it using the following commands:

```bash
chmod +x /root/remediate-stig-rhel10.sh
/root/remediate-stig-rhel10.sh
```

After successful execution and required review, remove the locally staged script and any temporary material according to organizational records and configuration-management policy:

```bash
rm -f /root/remediate-stig-rhel10.sh
```

## 5. Post-Hardening Validation and Log Verification

### A. Verify secure log forwarding

Confirm that a TCP session to the approved syslog listener is established:

```bash
ss -atn | grep ':6514'
```

Example expected pattern:

```text
ESTAB 0 0 <client-ip>:<ephemeral-port> <syslog-server-ip>:6514
```

Some one-way TLS designs do not use a client certificate or private key. Treat rsyslog certificate warnings as configuration findings to validate against the approved TLS design; do not automatically dismiss them.

### B. Review AIDE results

An AIDE check immediately after deployment may report changes to active log files because installation and remediation generate logs:

```bash
aide --check
```

Example changing files can include:

```text
/var/log/audit/audit.log
/var/log/cron
/var/log/messages
```

This is expected. Running the script itself generates logging actions that write to active logs, immediately updating these files on disk. These warnings can be safely ignored.

### C. Review console and SELinux messages

The VM console may show SELinux policy-load messages similar to:

```text
SELinux: Converting <count> SID table entries...
SELinux: policy capability network_peer_controls=1
SELinux: policy capability open_perms=1
```

This details the low-level kernel compiling and applying custom Access Vector Rules (including our custom AIDE module targeting `/boot/efi`). This shows that the SELinux policy engine is running in Enforcing mode and loading rules correctly.

Verify enforcement and investigate denials rather than treating console messages alone as proof of compliance:

```bash
getenforce
ausearch -m AVC,USER_AVC -ts recent
```

---
layout: default
title: "Users & Groups"
parent: Quick Reference
grand_parent: RHEL
nav_order: 4
---

# User and Group Management

Local users, groups, password aging, lockout, Active Directory (AD) identity, and baseline-aligned configuration for RHEL.

> **Scope:** RHEL 8–10 systems using Bash.  
> **Administrative workflow:** Authorized administrators begin administrative work with `sudo -i`. Unless noted otherwise, state-changing commands run from the resulting root shell.  
> **Identity scope:** `useradd`, `usermod`, `userdel`, `groupadd`, `groupmod`, and `groupdel` manage **local** accounts and groups only. Manage AD identities in AD; RHEL resolves them through SSSD.

{: .note }
> Validate password, lockout, home-directory, mount, and other applicable requirements against the current organizational baseline and STIG before production changes.

## Local and Active Directory Identities

| Identity | Management | Verification |
|---|---|---|
| Local user | `/etc/passwd`, `/etc/shadow`, local account commands | `getent passwd <username>` |
| Local group | `/etc/group`, `/etc/gshadow`, local group commands | `getent group <groupname>` |
| AD user | Active Directory; resolved by SSSD | `getent passwd '<user>@<ad-domain>'` |
| AD group | Active Directory; resolved by SSSD | `getent group '<group>@<ad-domain>'` |

```bash
# Verify domain membership, SSSD status, and AD user/group resolution
realm list
systemctl status sssd
getent passwd 'jdoe@ad.example.com'
getent group 'Linux Server Admins@ad.example.com'
```

> **Offline operation:** AD resolution on disconnected hosts depends on SSSD cache data and configured offline-login behavior. Confirm required identities resolve with `getent` before relying on access validation.

## Managing Local Users

### Create Users and Set Defaults

```bash
# Local users
useradd -m jsmith
useradd -m -G wheel jsmith
useradd -r -s /sbin/nologin svc_app
useradd -m -G sales,ops linda

# View or change defaults for future local users
useradd -D
useradd -D -s /sbin/nologin
useradd -D -b /home
```

| `useradd` option | Description |
|---|---|
| `-m` | Create home directory. |
| `-u UID` / `-g GID` | Set UID / primary group. |
| `-G groups` | Set secondary groups. |
| `-c comment` | Set GECOS field. |
| `-s shell` / `-d dir` | Set login shell / home directory. |
| `-r` | Create system account. |

> **Caution:** `useradd -D` changes defaults for future locally created users only; it does not modify existing accounts.

### Configuration Files

| File or directory | Purpose |
|---|---|
| `/etc/passwd` | Local username, UID, primary GID, GECOS, home directory, and shell. |
| `/etc/shadow` | Local password hashes and password/account-aging fields. |
| `/etc/group` / `/etc/gshadow` | Local groups, explicit secondary members, secure group passwords, and group administrators. |
| `/etc/default/useradd` | `useradd` defaults. |
| `/etc/skel/` | Files copied into new local home directories. |
| `/etc/login.defs` | Local-account defaults, UID/GID ranges, `UMASK` or `HOME_MODE`, and password aging. |
| `/etc/security/pwquality.conf` and `.d/*.conf` | Password-complexity settings. |
| `/etc/security/pwhistory.conf` | Password-history settings when separately configured from PAM. |
| `/etc/security/faillock.conf` | Failed-login lockout and tally settings. |
| `/etc/nologin` | Blocks non-root PAM-aware logins when present. |

### Home Directories and Skeleton Files

`useradd -m` uses `HOME_MODE` or `UMASK` in `/etc/login.defs` for the home directory itself; files copied from `/etc/skel/` retain their source permissions. By default, packaged skeleton files (installed by the `bash` RPM) have mode `0644`, and any custom files created in `/etc/skel/` inherit the creating `umask` (or default ACL).

`oddjob-mkhomedir` (used for AD/SSSD logins on first logon) also copies `/etc/skel/` into new home directories, so restricting `/etc/skel/` protects both local and domain accounts.

{: .note }
> STIG baselines (such as `V-230325` / `RHEL-08-010770`, `V-257889` / `RHEL-09-232045`, and `RHEL-10-400235`) require local initialization files to have mode `0740` or less permissive. Re-verify `/etc/skel/` permissions after `bash` package updates or enforce them with configuration management.

```bash
# Inspect default home mode and /etc/skel permissions
grep -E '^(UMASK|HOME_MODE)' /etc/login.defs
find /etc/skel -maxdepth 1 -type f -printf '%m %u:%g %p\n'

# Restrict skeleton startup files
chmod 0600 /etc/skel/.bash_profile
chmod 0600 /etc/skel/.bashrc

# Verify existing user home directory and startup file permissions
stat -c '%a %U:%G %n' /home/<username>
find /home/<username> -maxdepth 1 -name '.bash*' -printf '%m %u:%g %p\n'
```

> **Caution:** Do not broadly run `chmod 0700 /home/*` or `chmod 0600 /home/*/.bash*` without reviewing each target. Such commands can affect service accounts, mounted or shared directories, and files requiring different modes.

### Modify or Delete Local Users

```bash
# Add a secondary group; -a preserves existing secondary groups
usermod -aG wheel jsmith

# Replace all secondary groups
usermod -G sales,ops linda

# Set shell; lock or unlock password
usermod -s /sbin/nologin jsmith
usermod -L jsmith
usermod -U jsmith

# Delete account; retain or remove home directory and mail spool
userdel jsmith
userdel -r jsmith
userdel -f jsmith
```

{: .important }
> `usermod -aG` appends secondary groups. `usermod -G` without `-a` replaces all current secondary-group memberships.

{: .warning }
> Before deleting an account, identify active processes, ownership, scheduled jobs, service dependencies, and data-retention requirements.
>
> ```bash
> # Check active sessions, running processes, and owned files before deleting an account
> loginctl user-status jsmith
> ps -u jsmith
> find / -xdev -uid "$(id -u jsmith)" -ls
> ```

## Local Login Restrictions

```bash
# Restrict one local user
usermod -s /sbin/nologin <username>
passwd -l <username>
chage -E 0 <username>
chage -E -1 <username>

# Temporarily block non-root PAM logins
cat > /etc/nologin <<'EOF'
System maintenance in progress. Non-root logins are temporarily unavailable.
EOF
rm -f /etc/nologin
```

| Method | Effect | Password authentication | SSH public-key authentication |
|---|---|---|---|
| `usermod -L` or `passwd -l` | Locks local password hash | Blocks local password authentication | Does not independently disable key login |
| `chage -E 0` | Expires local account | PAM account checks block access | Normally blocks SSH when `sshd` uses PAM |
| `usermod -s /sbin/nologin` | Changes login shell | Blocks interactive shells for services honoring the shell | Can block interactive SSH, depending on service and PAM configuration |
| `/etc/nologin` | Activates `pam_nologin` | Blocks non-root PAM logins while present | Blocks non-root PAM logins while present |

{: .warning }
> `passwd -l` and `usermod -L` lock only the password hash; they do not independently disable SSH public-key access. For emergency restrictions, use the approved method and validate it with an authorized test account.

## Password and Account Management

These commands apply to **local** accounts. AD password expiration, history, and account policies are normally managed in AD.

| Task | Command |
|---|---|
| Change own / user password | `passwd`; `passwd <username>` |
| Display password status | `passwd -S <username>` |
| Lock / unlock local password | `passwd -l <username>`; `passwd -u <username>` |
| Set min, warn, and max password days | `passwd -n <min> -w <warn> -x <max> <username>` |
| Display account aging details | `chage -l <username>` |
| Set account expiration date / disable | `chage -E <YYYY-MM-DD> <username>`; `chage -E -1 <username>` |
| Set max / min / warn / inactive days | `chage -M <days> <username>`; `chage -m <days> <username>`; `chage -W <days> <username>`; `chage -I <days> <username>` |
| Disable password expiration | `chage -M -1 <username>` |

| `chage` option | Description |
|---|---|
| `-l` | Display password and account-expiration details. |
| `-M days` / `-m days` | Maximum / minimum password age; `-M -1` disables password expiration. |
| `-W days` | Password-expiration warning period. |
| `-I days` | Inactive days after password expiration before disabling the account. |
| `-E YYYY-MM-DD` | Account-expiration date; `-E -1` disables account expiration. |

## Expired Local Passwords with SSH Key or Smart Card

For an approved **local** account using SSH public-key or smart-card authentication, PAM account checks can deny login when the local password is expired. Add `no_pass_expiry` to the `pam_unix.so` **account** rule to permit an otherwise successful non-password authentication method.

`no_pass_expiry` applies only after another method succeeds; it does **not** permit password authentication with an expired password.

{: .warning }
> **Use an `authselect` custom profile.** Do not edit generated `/etc/pam.d/system-auth` or `/etc/pam.d/password-auth` directly; `authselect` can overwrite them. This profile-wide change requires nonproduction testing with an authorized local account.

### 1. Record the Current Configuration

```bash
# Validate and record current authselect profile and features
authselect check
authselect current
authselect current -r
```

Record the profile ID, enabled features (for example, `with-smartcard`, `with-sudo`, `with-mkhomedir`, and `with-faillock`), and `authselect check` result.

> **Note:** AD-integrated RHEL hosts commonly use `sssd`. Preserve every currently enabled feature when selecting a replacement custom profile.

### 2. Use or Create a Custom Profile

If the active profile begins with `custom/`, modify that approved profile (for example, `custom/company-sssd` at `/etc/authselect/custom/company-sssd/`). Otherwise, create a custom profile based on `sssd`:

```bash
authselect create-profile company-sssd-no-pass-expiry -b sssd --symlink-meta
```

> **Important:** Do **not** use `--symlink-pam`; custom `system-auth` and `password-auth` templates must be copied locally for changes to persist.

The new profile directory is `/etc/authselect/custom/company-sssd-no-pass-expiry/`.

### 3. Back Up and Edit PAM Templates

```bash
# Back up custom PAM templates before editing
cp -a \
  /etc/authselect/custom/<custom-profile>/system-auth \
  /etc/authselect/custom/<custom-profile>/system-auth.pre-no-pass-expiry

cp -a \
  /etc/authselect/custom/<custom-profile>/password-auth \
  /etc/authselect/custom/<custom-profile>/password-auth.pre-no-pass-expiry

# Edit PAM templates
vi /etc/authselect/custom/<custom-profile>/system-auth
vi /etc/authselect/custom/<custom-profile>/password-auth
```

In **both** files, change only the existing `pam_unix.so` account line:

```text
# Before
account     required      pam_unix.so

# After
account     required      pam_unix.so no_pass_expiry
```

> Preserve the control flag, spacing, and existing options. Add only `no_pass_expiry`; do not add a second `pam_unix.so` account line.

### 4. Test and Apply

Test rendered output before applying. Include the same features recorded from `authselect current` when required.

```bash
# Preview rendered PAM configuration before applying
authselect test custom/<custom-profile> --system-auth
authselect test custom/<custom-profile> --password-auth

# Example with existing features preserved
authselect test \
  custom/company-sssd-no-pass-expiry \
  with-smartcard \
  with-sudo \
  with-mkhomedir \
  with-faillock \
  --system-auth
```

Confirm rendered output contains `account     required      pam_unix.so no_pass_expiry`.

Select a new profile with its existing required features and create a backup:

```bash
# Select the custom profile with existing features and create a backup (-b)
authselect select \
  custom/<custom-profile> \
  <enabled-feature-1> \
  <enabled-feature-2> \
  -b
```

Example:

```bash
# Example selection with all existing features preserved
authselect select \
  custom/company-sssd-no-pass-expiry \
  with-smartcard \
  with-sudo \
  with-mkhomedir \
  with-faillock \
  -b
```

If the custom profile is already active, apply template changes instead with `authselect apply-changes -b`.

Validate the generated configuration and SSH PAM includes:

```bash
# Verify authselect integrity and active PAM configuration
authselect check

grep -nE \
  '^[[:space:]]*account.*pam_unix\.so.*no_pass_expiry' \
  /etc/pam.d/system-auth \
  /etc/pam.d/password-auth

grep -nE \
  '^(auth|account).*(system-auth|password-auth)' \
  /etc/pam.d/sshd
```

### 5. Test and Roll Back

From a separate SSH session, while retaining the current administrative session:

1. Confirm the local password is expired: `chage -l <local-username>`.
2. Confirm approved SSH public-key or smart-card authentication succeeds.
3. Confirm password authentication remains unavailable or requires remediation as policy requires.
4. Confirm the account can perform only authorized actions.

{: .warning }
> Test actual SSH authentication. A successful `su` test does not substitute for SSH validation.

RHEL 10 does not provide `pam_ssh_agent_auth`; do not rely on it for smart-card SSH or sudo workflows. `pam_unix.so no_pass_expiry` remains applicable to local accounts using supported non-password methods.

```bash
# List and restore authselect backups
authselect backup-list
authselect backup-restore <backup-name>

# Restore custom-template backups, then reapply
cp -a \
  /etc/authselect/custom/<custom-profile>/system-auth.pre-no-pass-expiry \
  /etc/authselect/custom/<custom-profile>/system-auth

cp -a \
  /etc/authselect/custom/<custom-profile>/password-auth.pre-no-pass-expiry \
  /etc/authselect/custom/<custom-profile>/password-auth

authselect apply-changes -b
authselect check
```

> **Maintenance:** Review custom profiles after relevant RHEL or `authselect` updates; compare their PAM templates with the current vendor `sssd` profile.

## Password Complexity, Aging, and History

Requirements vary by baseline, role, and STIG release. Confirm approved values before implementation.

```ini
# /etc/security/pwquality.conf.d/local_policy.conf
minlen = 15
dcredit = -1
ucredit = -1
lcredit = -1
ocredit = -1
difok = 8
maxrepeat = 3
dictcheck = 1
```

```ini
# /etc/login.defs
PASS_MAX_DAYS   60
PASS_MIN_DAYS   1
PASS_WARN_AGE   7
```

> `/etc/login.defs` changes apply to newly created local users. Update existing accounts separately with `chage` or `passwd` when required.

Password history can be configured in `/etc/security/pwhistory.conf`:

```ini
remember = 5
```

`enforce_for_root` applies applicable password-quality or history rules when `root` uses `passwd`:

```ini
enforce_for_root
```

> **Caution:** Validate root password policy against the approved baseline before changing `enforce_for_root`.

## Group Management

| Task | Command |
|---|---|
| Create a local group (with optional GID) | `groupadd <groupname>`; `groupadd -g <gid> <groupname>` |
| Rename / delete a local group | `groupmod -n <newname> <oldname>`; `groupdel <groupname>` |
| Add a user to a local secondary group | `usermod -aG <groupname> <username>`; `gpasswd -a <username> <groupname>` |
| Remove a user from a local group | `gpasswd -d <username> <groupname>` |
| Display local or AD-resolved group | `getent group <groupname>`; `getent group '<group>@<ad-domain>'` |
| List / add / remove members via `groupmems` | `groupmems -g <groupname> -l`; `groupmems -g <groupname> -a <user>`; `groupmems -g <groupname> -d <user>` |

> `usermod`, `gpasswd`, and `groupmems` modify local data only. Manage AD membership in AD and verify resolution with `getent group '<group>@<ad-domain>'`.

## Active Directory Administrative Access

Grant AD users or groups sudo through a sudoers drop-in, using the exact `getent` identity format.

```bash
# Verify AD resolution and create sudoers drop-in
getent passwd 'jdoe@ad.example.com'
getent group 'Linux Server Admins@ad.example.com'
visudo -f /etc/sudoers.d/ad_admins
```

Example `/etc/sudoers.d/ad_admins`:

```sudoers
# AD user
"jdoe@ad.example.com" ALL=(ALL) ALL

# AD group
"%Linux Server Admins@ad.example.com" ALL=(ALL) ALL
```

```bash
# Validate drop-in syntax and effective sudo privileges
visudo -c -f /etc/sudoers.d/ad_admins
sudo -l -U 'jdoe@ad.example.com'
```

> AD sudo rules grant equivalent privileges but do not make AD identities literal local `wheel` members. Prefer approved AD administrator groups over individual user rules.

## Account Locking with `faillock`

`pam_faillock` behavior depends on `/etc/security/faillock.conf`, the selected `authselect` profile, and policy.

```ini
# Example only; validate approved values
dir = /var/log/faillock
deny = 3
fail_interval = 900
unlock_time = 0
```

If using a non-default tally directory:

```bash
# Inspect or reset failed login attempts using a custom faillock directory
faillock --dir /var/log/faillock --user <username>
faillock --dir /var/log/faillock --user <username> --reset
faillock --dir /var/log/faillock
```

Troubleshoot a locked local account:

```bash
# Check faillock PAM configuration, inspect/reset lockouts, and test password
authselect current
grep -r "pam_faillock.so" /etc/pam.d
faillock --user <username>
faillock --user <username> --reset
passwd <username>
```

Check `/etc/security/faillock.conf` for `dir=`. Reset the password only when unknown or required to change.

> **Note:** Systems using `silent` might not display lockout messages.

## Local Account Database Integrity

```bash
# Read-only integrity checks
pwck -r
grpck -r

# Compare passwd and shadow usernames
diff \
  <(awk -F: '{print $1}' /etc/passwd | sort) \
  <(awk -F: '{print $1}' /etc/shadow | sort)

# Identify malformed records
awk -F: 'NF != 7 {print "Line " NR ": " $0}' /etc/passwd
awk -F: 'NF != 9 {print "Line " NR ": " $0}' /etc/shadow

# Back up before manual editing
cp -a /etc/passwd /etc/passwd.backup
cp -a /etc/shadow /etc/shadow.backup
cp -a /etc/group /etc/group.backup
cp -a /etc/gshadow /etc/gshadow.backup
```

- `/etc/passwd` entries require **seven fields** separated by **six colons**.
- `/etc/shadow` entries require **nine fields** separated by **eight colons**.
- Entries found in only one of `/etc/passwd` or `/etc/shadow` can indicate out-of-sync local account data.
- Use `pwck` without `-r` only when prepared to correct issues interactively.
- Use `vipw` for `/etc/passwd` and `vipw -s` for `/etc/shadow`.

## Practical Tips

- System accounts commonly use UIDs below `1000`; normal local users commonly use `1000` or higher. Confirm local ranges in `/etc/login.defs`.
- On AD-integrated hosts, verify identities with `getent`, not only `/etc/passwd` or `/etc/group`.
- Manage local identities locally; manage AD membership in AD.
- Validate AD identity resolution before creating related sudoers rules; use `visudo` for every sudoers change.
- Test local login behavior after changes:

```bash
# Switch to a user with default or explicit login shell
su - <username>
su -s /bin/bash - <username>
```

## References

| Topic | Reference |
|---|---|
| RHEL 8 documentation | [Red Hat Enterprise Linux 8 documentation](https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/8/) |
| RHEL 9 documentation | [Red Hat Enterprise Linux 9 documentation](https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/9/) |
| Authentication and authorization (RHEL 10) | [Red Hat Enterprise Linux 10: Configuring authentication and authorization](https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/10/html/configuring_authentication_and_authorization_in_rhel/) |
| Integrating RHEL with Windows AD | [Red Hat Enterprise Linux 10: Integrating RHEL systems directly with Windows Active Directory](https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/10/html/integrating_rhel_systems_directly_with_windows_active_directory/) |
| Managing smart card authentication | [Red Hat Enterprise Linux 10: Managing smart card authentication](https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/10/html/managing_smart_card_authentication/) |
| Managing sudo access | [Red Hat Enterprise Linux 10: Managing sudo access](https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/10/html/security_hardening/managing-sudo-access) |
| `pam_ssh_agent_auth` removed in RHEL 10 | [Red Hat Knowledgebase: `pam_ssh_agent_auth` removed in RHEL 10](https://access.redhat.com/kb/7148104) |
| Authselect & PAM | `man authselect`; `man authselect-profiles`; `man pam_unix` |
| SSH | `man sshd`; `man sshd_config` |
| Local users & groups | `man useradd`; `man usermod`; `man userdel`; `man groupadd`; `man groupmod`; `man groupdel` |
| Passwords & lockout | `man passwd`; `man chage`; `man faillock`; `man faillock.conf`; `man pwquality.conf`; `man pwhistory.conf` |
| SSSD & `realmd` | `man sssd`; `man sssctl`; `man realm` |
| Sudo & database integrity | `man sudoers`; `man visudo`; `man pwck`; `man grpck`; `man vipw` |

---
layout: default
title: "Users & Groups"
parent: Quick Reference
grand_parent: RHEL
nav_order: 4
---

# User and Group Management

Local user, group, password aging, account lockout, Active Directory identity, and baseline-aligned configuration essentials for RHEL.

> **Scope:** RHEL 8–10 systems using Bash.
>
> **Administrative workflow:** Authorized administrators begin administrative work with `sudo -i`. Unless otherwise noted, commands that modify system state are intended to run from the resulting root shell.
>
> **Identity scope:** `useradd`, `usermod`, `userdel`, `groupadd`, `groupmod`, and `groupdel` manage **local** accounts and groups only. Active Directory users and groups are managed through Active Directory and resolved on RHEL through SSSD.

{: .note }
> Validate password, account-lockout, home-directory, and mount requirements against the currently applicable organizational baseline and STIG before implementing changes in a production environment.

## Local and Active Directory Identities

| Identity Type | Management Method | Example Verification |
|---|---|---|
| Local user | `/etc/passwd`, `/etc/shadow`, and local account-management commands | `getent passwd <username>` |
| Local group | `/etc/group`, `/etc/gshadow`, and local group-management commands | `getent group <groupname>` |
| Active Directory user | Active Directory; resolved through SSSD | `getent passwd '<user>@<ad-domain>'` |
| Active Directory group | Active Directory; resolved through SSSD | `getent group '<group>@<ad-domain>'` |

Verify domain membership and SSSD identity resolution:

```bash
realm list
systemctl status sssd
getent passwd 'jdoe@ad.example.com'
getent group 'Linux Server Admins@ad.example.com'
```

> **Offline operation:** On disconnected managed hosts, Active Directory user and group resolution depends on the SSSD cache and its configured offline-login behavior. Confirm that the required identity resolves with `getent` before relying on it for access validation.

## Managing Local Users

### Create Local Users

```bash
# Create a local user with a home directory
useradd -m jsmith

# Create a local user and add the user to wheel for sudo access
useradd -m -G wheel jsmith

# Create a non-interactive local service account
useradd -r -s /sbin/nologin svc_app

# Create a local user with multiple secondary groups
useradd -m -G sales,ops linda
```

### Common `useradd` Options

| Option | Description |
|---|---|
| `-m` | Create the user's home directory. |
| `-u UID` | Specify the user ID. |
| `-G groups` | Assign secondary groups. |
| `-g GID` | Specify the primary group. |
| `-c comment` | Set the GECOS comment field. |
| `-s shell` | Specify the login shell. |
| `-d dir` | Specify the home directory. |
| `-r` | Create a system account. |

### Modifying `useradd` Defaults

```bash
# View current defaults
useradd -D

# Change the default shell for newly created local users
useradd -D -s /sbin/nologin

# Change the default home-directory base
useradd -D -b /home
```

> **Caution:** Changing `useradd -D` affects future locally created users. It does not change existing accounts.

### Key User and Group Configuration Files

| File or Directory | Purpose |
|---|---|
| `/etc/passwd` | Local user accounts: username, UID, primary GID, GECOS field, home directory, and login shell. |
| `/etc/shadow` | Local password hashes and password/account-aging fields. |
| `/etc/group` | Local group definitions and explicit secondary-group members. |
| `/etc/gshadow` | Secure group passwords and group-administrator information. |
| `/etc/default/useradd` | Default values used by `useradd`. |
| `/etc/skel/` | Template files copied into newly created local user home directories. |
| `/etc/login.defs` | System-wide defaults for local user creation, UID/GID ranges, `UMASK` or `HOME_MODE`, and password aging. |
| `/etc/security/pwquality.conf` | Password-complexity requirements. |
| `/etc/security/pwquality.conf.d/*.conf` | Drop-in password-complexity configuration files. |
| `/etc/security/pwhistory.conf` | Password-history settings, when configured separately from PAM. |
| `/etc/security/faillock.conf` | Account-lockout thresholds and failed-login tally configuration. |
| `/etc/nologin` | Prevents non-root logins for PAM-aware services when present. |

### Home Directory and Skeleton File Permissions

When `useradd -m` creates a home directory, the directory mode is determined by `HOME_MODE` or `UMASK` in `/etc/login.defs`. Files copied from `/etc/skel/` retain their source permissions.

Inspect current settings:

```bash
grep -E '^(UMASK|HOME_MODE)' /etc/login.defs
find /etc/skel -maxdepth 1 -type f -printf '%m %u:%g %p\n'
```

Set permissions on an individual skeleton file when required by the approved baseline:

```bash
chmod 0600 /etc/skel/.bash_profile
chmod 0600 /etc/skel/.bashrc
```

Inspect an individual local user's home directory and initialization files:

```bash
stat -c '%a %U:%G %n' /home/<username>
find /home/<username> -maxdepth 1 -name '.bash*' -printf '%m %u:%g %p\n'
```

> **Caution:** Do not use broad commands such as `chmod 0700 /home/*` or `chmod 0600 /home/*/.bash*` without reviewing each target. They can affect service accounts, mounted home directories, shared directories, and files that require different permissions.

### Modify Local Users

```bash
# Add an existing local user to wheel
# -a appends the group; omitting it replaces existing secondary groups
usermod -aG wheel jsmith

# Set secondary groups; replaces all current secondary groups
usermod -G sales,ops linda

# Set the login shell to nologin
usermod -s /sbin/nologin jsmith

# Lock or unlock a local user password
usermod -L jsmith
usermod -U jsmith
```

{: .important }
> `usermod -aG` **appends** groups. Using `usermod -G` without `-a` replaces the user's existing secondary-group memberships.

### Delete Local Users

```bash
# Delete a local user but retain the home directory and mail spool
userdel jsmith

# Delete a local user and remove the home directory and mail spool
userdel -r jsmith

# Force-delete a local user account
userdel -f jsmith
```

{: .warning }
> Before deleting a local account, identify active processes, file ownership, scheduled jobs, service dependencies, and retained-data requirements.
>
> ```bash
> loginctl user-status jsmith
> ps -u jsmith
> find / -xdev -uid "$(id -u jsmith)" -ls
> ```

## Local Account Login Restrictions

### Restrict One Local User

```bash
# Set one local user's shell to nologin
usermod -s /sbin/nologin <username>

# Lock a local account password
passwd -l <username>

# Set a local account expiration date in the past
chage -E 0 <username>

# Remove account expiration
chage -E -1 <username>
```

### Restrict Non-Root Interactive Logins

```bash
# Create a maintenance-login message and block non-root PAM logins
cat > /etc/nologin <<'EOF'
System maintenance in progress. Non-root logins are temporarily unavailable.
EOF

# Remove the block when maintenance is complete
rm -f /etc/nologin
```

| Method | What It Changes | Password Authentication | SSH Public-Key Authentication |
|---|---|---|---|
| `usermod -L` or `passwd -l` | Locks the local password hash | Blocks local password authentication | Does not by itself disable key-based login |
| `chage -E 0` | Expires the local account | Blocks account access through PAM account checks | Normally blocks SSH access when `sshd` uses PAM |
| `usermod -s /sbin/nologin` | Changes the configured login shell | Blocks interactive shell access for services that honor the shell | Can block interactive SSH sessions, depending on service and PAM configuration |
| `/etc/nologin` | Activates `pam_nologin` behavior | Blocks non-root PAM logins while present | Blocks non-root PAM logins while present |

{: .warning }
> `passwd -l` and `usermod -L` lock only the password hash. They do not independently disable SSH public-key access.
>
> For emergency access restriction, use the method approved by your organization and validate the result with an authorized test account. Do not assume that a password lock alone disables all authentication methods.

## Password and Account Management

The commands in this section apply to **local accounts**. Active Directory password expiration, password history, and account policies are normally managed in Active Directory.

### Common Password Commands

```bash
# Change the current user's password
passwd

# Set or change a local user's password
passwd <username>

# Check local password status and aging
passwd -S <username>

# Lock or unlock a local account password
passwd -l <username>
passwd -u <username>

# Set password aging values: minimum 30, warning 3, maximum 90 days
passwd -n 30 -w 3 -x 90 <username>
```

### Account Aging with `chage`

```bash
# Display local password and account-expiration details
chage -l <username>

# Set a local account-expiration date
chage -E 2027-12-31 <username>

# Set maximum, minimum, warning, and inactive days
chage -M 90 <username>
chage -m 7 <username>
chage -W 14 <username>
chage -I 30 <username>

# Set local password or account expiration to never expire
chage -M -1 <username>
chage -E -1 <username>
```

### Common `chage` Options

| Option | Description |
|---|---|
| `-l` | Display current password and account-expiration details. |
| `-M days` | Set maximum number of days before a password change is required; `-1` disables password expiration. |
| `-m days` | Set minimum number of days between password changes. |
| `-W days` | Set number of warning days before password expiration. |
| `-I days` | Set number of inactive days after password expiration before the account is disabled. |
| `-E date` | Set account expiration date in `YYYY-MM-DD` format; `-1` disables account expiration. |

### Allowing Key-Based or Smart-Card SSH Login When a Local Password Is Expired

Some local accounts authenticate to SSH using an approved smart card or SSH public key rather than a local password. By default, the PAM account phase can deny these logins when the local password is expired.

To allow approved key-based or smart-card SSH authentication for a **local account** with an expired password, add the `no_pass_expiry` option to the `pam_unix.so` **account** rule.

The `no_pass_expiry` option applies only when another authentication method succeeds, such as SSH public-key authentication or smart-card authentication. It does not allow password authentication with an expired password.

{: .warning }
> **Use an `authselect` custom profile**
>
> Do not directly edit `/etc/pam.d/system-auth` or `/etc/pam.d/password-auth`. On systems managed by `authselect`, those generated files can be overwritten.
>
> Make this change only in an approved custom `authselect` profile. Because this change affects all users of the selected profile, test it first with an authorized nonproduction local account.

#### 1. Record and Validate the Current `authselect` Configuration

Run these commands from the root shell:

```bash
authselect check
authselect current
authselect current -r
```

Record the following information before making changes:

- Current profile ID, such as `sssd` or `custom/<profile-name>`
- Enabled features, such as `with-smartcard`, `with-sudo`, `with-mkhomedir`, or `with-faillock`
- Current `authselect check` result

> **Note:** RHEL systems joined to Active Directory through `realm` and SSSD commonly use the `sssd` profile. Preserve all currently enabled profile features when selecting a replacement custom profile.

#### 2. Determine Whether a Custom Profile Already Exists

If `authselect current` shows a profile ID beginning with `custom/`, modify that existing approved custom profile.

For example:

```text
Profile ID: custom/company-sssd
Enabled features:
- with-smartcard
- with-sudo
- with-mkhomedir
- with-faillock
```

In this example, the editable profile files are located in:

```text
/etc/authselect/custom/company-sssd/
```

If the current profile is a standard profile, such as `sssd`, create a custom profile.

#### 3. Create a Custom Profile When Needed

Create a custom profile based on the active `sssd` profile:

```bash
authselect create-profile company-sssd-no-pass-expiry -b sssd --symlink-meta
```

> **Important:** Do **not** use `--symlink-pam` when creating a profile that requires changes to `system-auth` or `password-auth`. The PAM template files must be copied into the custom profile so local changes persist.

The command creates the profile directory:

```text
/etc/authselect/custom/company-sssd-no-pass-expiry/
```

#### 4. Back Up and Modify the Custom PAM Templates

Back up the custom profile templates before editing:

```bash
cp -a \
  /etc/authselect/custom/<custom-profile>/system-auth \
  /etc/authselect/custom/<custom-profile>/system-auth.pre-no-pass-expiry

cp -a \
  /etc/authselect/custom/<custom-profile>/password-auth \
  /etc/authselect/custom/<custom-profile>/password-auth.pre-no-pass-expiry
```

Edit both custom profile templates:

```bash
vi /etc/authselect/custom/<custom-profile>/system-auth
vi /etc/authselect/custom/<custom-profile>/password-auth
```

Locate the `pam_unix.so` account line in each file.

Before:

```text
account     required      pam_unix.so
```

After:

```text
account     required      pam_unix.so no_pass_expiry
```

> **Important:** Preserve the existing control flag, spacing, and any existing module options. Add only `no_pass_expiry` to the existing `pam_unix.so` **account** line.
>
> Do not add a second `pam_unix.so` account line.

#### 5. Test the Generated Configuration Before Applying It

Test the custom profile output before changing the active configuration:

```bash
authselect test custom/<custom-profile> --system-auth
authselect test custom/<custom-profile> --password-auth
```

If the profile requires features, include the same enabled features recorded from `authselect current`.

Example:

```bash
authselect test \
  custom/company-sssd-no-pass-expiry \
  with-smartcard \
  with-sudo \
  with-mkhomedir \
  with-faillock \
  --system-auth
```

Confirm that the rendered output contains the intended line:

```text
account     required      pam_unix.so no_pass_expiry
```

#### 6. Select or Reapply the Custom Profile

If selecting a newly created custom profile, include the currently required features and create an `authselect` backup:

```bash
authselect select \
  custom/<custom-profile> \
  <enabled-feature-1> \
  <enabled-feature-2> \
  -b
```

Example:

```bash
authselect select \
  custom/company-sssd-no-pass-expiry \
  with-smartcard \
  with-sudo \
  with-mkhomedir \
  with-faillock \
  -b
```

If the custom profile is already selected and you only modified its templates, apply the changes and create a backup:

```bash
authselect apply-changes -b
```

Validate the resulting configuration:

```bash
authselect check

grep -nE \
  '^[[:space:]]*account.*pam_unix\.so.*no_pass_expiry' \
  /etc/pam.d/system-auth \
  /etc/pam.d/password-auth
```

Confirm that `sshd` includes the relevant generated PAM stack:

```bash
grep -nE \
  '^(auth|account).*(system-auth|password-auth)' \
  /etc/pam.d/sshd
```

#### 7. Test with an Authorized Nonproduction Local Account

Test from a separate SSH session. Do not disconnect the current administrative session until validation is complete.

1. Confirm the account's local password is expired:

   ```bash
   chage -l <local-username>
   ```

2. Confirm SSH public-key or smart-card authentication succeeds using the approved organizational authentication method.

3. Confirm password authentication remains unavailable or requires password remediation, as required by policy.

4. Confirm the account can establish an SSH session and perform only its authorized actions.

{: .warning }
> **Test both paths**
>
> Verify that the approved smart-card or SSH key method succeeds while password authentication remains restricted for the expired-password account. Do not treat a successful `su` test as a substitute for an actual SSH test.

#### RHEL 10 Compatibility

The `pam_ssh_agent_auth` module is not available in RHEL 10. Do not rely on that module for smart-card-based SSH authentication or sudo authentication workflows on RHEL 10.

The `pam_unix.so no_pass_expiry` configuration remains relevant for local accounts that authenticate through another supported method, such as SSH public-key authentication or an approved smart-card authentication configuration. It prevents an expired local password from causing the PAM account phase to deny an otherwise successful non-password authentication.

#### Rollback

List available `authselect` backups:

```bash
authselect backup-list
```

Restore a previous generated configuration if required:

```bash
authselect backup-restore <backup-name>
```

If the issue is limited to the custom template change, restore the saved custom template backups and reapply the profile:

```bash
cp -a \
  /etc/authselect/custom/<custom-profile>/system-auth.pre-no-pass-expiry \
  /etc/authselect/custom/<custom-profile>/system-auth

cp -a \
  /etc/authselect/custom/<custom-profile>/password-auth.pre-no-pass-expiry \
  /etc/authselect/custom/<custom-profile>/password-auth

authselect apply-changes -b
authselect check
```

> **Maintenance requirement:** Custom `authselect` profiles require review after relevant operating-system or `authselect` updates. Compare the custom PAM templates with the current vendor `sssd` profile when updating RHEL.

## Password Complexity and Aging Requirements

Password-policy requirements vary by organizational baseline, system role, and applicable STIG release. Use the following examples only after confirming approved values.

### Password Complexity: `pwquality`

Password complexity is configured in:

- `/etc/security/pwquality.conf`
- `/etc/security/pwquality.conf.d/*.conf`

Example local policy drop-in:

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

### Password Aging: `/etc/login.defs`

Default local password-aging and account-creation policies are configured in `/etc/login.defs`.

```ini
PASS_MAX_DAYS   60
PASS_MIN_DAYS   1
PASS_WARN_AGE   7
```

> **Note:** Changes to `/etc/login.defs` apply to newly created local accounts. Review and update existing local accounts separately with `chage` or `passwd` where required.

### Password History

Password-history settings can be configured in:

```text
/etc/security/pwhistory.conf
```

Example:

```ini
remember = 5
```

### `enforce_for_root`

The `enforce_for_root` setting controls whether applicable password-quality or password-history rules apply when `root` uses `passwd`.

Example:

```ini
enforce_for_root
```

> **Caution:** Validate root-account password policy against the approved baseline before enabling or changing `enforce_for_root`.

## Group Management

### Common Local Group Commands

```bash
# Create a local group
groupadd appadmins

# Create a local group with a specific GID
groupadd -g 2050 appadmins

# Rename a local group
groupmod -n newname oldname

# Delete a local group
groupdel appadmins
```

### Add or Remove Local Group Members

```bash
# Add a local user to a local group
usermod -aG appadmins jsmith

# Add or remove a local user using gpasswd
gpasswd -a jsmith appadmins
gpasswd -d jsmith appadmins

# Display a local or AD-resolved group
getent group appadmins
getent group 'Linux Server Admins@ad.example.com'

# List, add, or remove members in a local group
groupmems -g appadmins -l
groupmems -g appadmins -a jsmith
groupmems -g appadmins -d jsmith
```

{: .note }
> `usermod`, `gpasswd`, and `groupmems` modify local account and group data. Do not use them to attempt to change Active Directory membership.
>
> Manage AD group membership in Active Directory, then verify RHEL resolution with `getent group '<group>@<ad-domain>'`.

## Active Directory Administrative Access

Grant Active Directory users or groups sudo access through a `sudoers` drop-in. Use the exact identity format returned by `getent`.

Verify identity resolution first:

```bash
getent passwd 'jdoe@ad.example.com'
getent group 'Linux Server Admins@ad.example.com'
```

Example `/etc/sudoers.d/ad_admins` file:

```sudoers
# Active Directory user with full administrative access
"jdoe@ad.example.com" ALL=(ALL) ALL

# Active Directory group with full administrative access
"%Linux Server Admins@ad.example.com" ALL=(ALL) ALL
```

Create or edit the file safely:

```bash
visudo -f /etc/sudoers.d/ad_admins
```

Validate the configuration:

```bash
visudo -c -f /etc/sudoers.d/ad_admins
sudo -l -U 'jdoe@ad.example.com'
```

> **Note:** A direct AD user or AD group rule grants equivalent full sudo privileges, but it does not make that AD identity a literal member of the local `wheel` group.
>
> Prefer granting administrator access to an approved AD group rather than creating identical rules for individual AD users.

## Account Locking with `faillock`

`pam_faillock` tracks failed authentication attempts. The configured behavior depends on `/etc/security/faillock.conf`, the selected `authselect` profile, and applicable organizational policy.

### Example `/etc/security/faillock.conf`

```ini
# Example only; validate approved values before use
dir = /var/log/faillock
deny = 3
fail_interval = 900
unlock_time = 0
```

When using a non-default tally directory, specify it with `--dir`:

```bash
# View failed-login attempts for a user
faillock --dir /var/log/faillock --user <username>

# Reset failed-login attempts
faillock --dir /var/log/faillock --user <username> --reset

# View failure records for all users
faillock --dir /var/log/faillock
```

### Troubleshooting a Locked Local Account

1. Confirm the active `authselect` configuration:

   ```bash
   authselect current
   ```

2. Check whether `pam_faillock.so` is included in the PAM configuration:

   ```bash
   grep -r "pam_faillock.so" /etc/pam.d
   ```

3. Check `/etc/security/faillock.conf` for a configured `dir=` setting.

4. View and, when authorized, reset the user's failed-login tally:

   ```bash
   faillock --user <username>
   faillock --user <username> --reset
   ```

5. Reset the user's password only when the password is unknown or must be changed:

   ```bash
   passwd <username>
   ```

{: .note }
> Systems configured with the `silent` option might not display lockout messages to users.

## Password and Group File Integrity

### Verify Local Account Database Files

```bash
# Check passwd-file integrity without making changes
pwck -r

# Check group-file integrity without making changes
grpck -r

# Compare usernames in passwd and shadow
diff \
  <(awk -F: '{print $1}' /etc/passwd | sort) \
  <(awk -F: '{print $1}' /etc/shadow | sort)

# Identify malformed passwd entries; valid records have seven fields
awk -F: 'NF != 7 {print "Line " NR ": " $0}' /etc/passwd

# Identify malformed shadow entries; valid records have nine fields
awk -F: 'NF != 9 {print "Line " NR ": " $0}' /etc/shadow
```

### Common Issues

- Each `/etc/passwd` entry requires **seven fields** separated by **six colons**.
- Each `/etc/shadow` entry requires **nine fields** separated by **eight colons**.
- A local user appearing in `/etc/passwd` but not `/etc/shadow`, or vice versa, can indicate out-of-sync local account data.
- Use `pwck` without `-r` only when prepared to correct issues interactively.
- Use `vipw` to safely edit `/etc/passwd`.
- Use `vipw -s` to safely edit `/etc/shadow`.

Back up local account files before manual editing:

```bash
cp -a /etc/passwd /etc/passwd.backup
cp -a /etc/shadow /etc/shadow.backup
cp -a /etc/group /etc/group.backup
cp -a /etc/gshadow /etc/gshadow.backup
```

## Practical Tips

- System accounts commonly use UIDs below `1000`; normal local user accounts commonly use UIDs of `1000` or higher. Confirm local UID/GID ranges in `/etc/login.defs`.
- Use `getent`, not only `/etc/passwd` or `/etc/group`, when verifying identities on AD-integrated systems.
- Manage local users and groups with local account commands; manage AD user and group membership through Active Directory.
- Validate identity resolution before creating an AD-related sudoers rule.
- Use `visudo` for all sudoers changes.
- Test a local user's login environment after making changes:

```bash
# Start a login shell as a local user
su - <username>

# Test an account configured with /sbin/nologin
su -s /bin/bash - <username>
```

## References

- [Red Hat Enterprise Linux 8 documentation](https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/8/)
- [Red Hat Enterprise Linux 9 documentation](https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/9/)
- [Red Hat Enterprise Linux 10: Configuring authentication and authorization](https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/10/html/configuring_authentication_and_authorization_in_rhel/)
- [Red Hat Enterprise Linux 10: Integrating RHEL systems directly with Windows Active Directory](https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/10/html/integrating_rhel_systems_directly_with_windows_active_directory/)
- [Red Hat Enterprise Linux 10: Managing smart card authentication](https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/10/html/managing_smart_card_authentication/)
- [Red Hat Enterprise Linux 10: Managing sudo access](https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/10/html/security_hardening/managing-sudo-access)
- [Red Hat Knowledgebase: `pam_ssh_agent_auth` removed in RHEL 10](https://access.redhat.com/kb/7148104)
- `man authselect`
- `man authselect-profiles`
- `man pam_unix`
- `man sshd`
- `man sshd_config`
- `man useradd`
- `man usermod`
- `man userdel`
- `man groupadd`
- `man groupmod`
- `man groupdel`
- `man passwd`
- `man chage`
- `man faillock`
- `man faillock.conf`
- `man pwquality.conf`
- `man pwhistory.conf`
- `man sssd`
- `man sssctl`
- `man realm`
- `man sudoers`
- `man visudo`
- `man pwck`
- `man grpck`
- `man vipw`

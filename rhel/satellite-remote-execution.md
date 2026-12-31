---
layout: default
title: Satellite Remote Execution
parent: RHEL
nav_order: 6
has_children: true
permalink: /rhel/satellite-remote-execution/
---

# Red Hat Satellite Remote Execution Configuration

Configure Red Hat Satellite remote execution on RHEL hosts using a non-root service account (`satserv`), SSH key-only authentication, passwordless `sudo`, a custom working directory (`/var/satellite`), SELinux labeling, and `fapolicyd` compatibility.

> **Scope:** RHEL 8–10 managed hosts and Red Hat Satellite / Capsule servers.  
> **Workflow:** Run host setup commands from the root shell after `sudo -i`.

## Overview

This configuration avoids `faillock` lockouts and password storage in Satellite by:

- Creating a password-locked `satserv` user with SSH key-only authentication.
- Configuring passwordless `sudo` at `/etc/sudoers.d/satserv`.
- Using `/var/satellite` (`1777`, SELinux `tmp_t`) as the remote-execution working directory.
- Adding a high-priority `fapolicyd` rule (`/etc/fapolicyd/rules.d/05-satellite-rex.rules`) when `fapolicyd` is active.

## Automated Setup

### 1. Create the Setup Script

On the target host, create `/root/setup-satellite-rex.sh`:

```bash
vi /root/setup-satellite-rex.sh
```

Paste the following script:

```bash
#!/bin/bash
# ============================================================================
# Red Hat Satellite Remote Execution Setup Script
# ============================================================================
# This script configures a RHEL host for remote execution via Satellite
# using a non-root user (satserv) with SSH key-only authentication
# ============================================================================
set -e  # Exit on error

# Color codes for output
RED='\033[0;31m'
GREEN='\033[0;32m'
YELLOW='\033[1;33m'
BLUE='\033[0;34m'
NC='\033[0m' # No Color

# Functions
print_header() {
    echo -e "${BLUE}========================================${NC}"
    echo -e "${BLUE}$1${NC}"
    echo -e "${BLUE}========================================${NC}"
}
print_success() {
    echo -e "${GREEN}✓ $1${NC}"
}
print_warning() {
    echo -e "${YELLOW}⚠ $1${NC}"
}
print_error() {
    echo -e "${RED}✗ $1${NC}"
}
print_info() {
    echo -e "${BLUE}ℹ $1${NC}"
}

# Check if running as root
if [ "$EUID" -ne 0 ]; then 
    print_error "This script must be run as root"
    exit 1
fi

# ============================================================================
# STEP 1: User Input
# ============================================================================
print_header "Red Hat Satellite Remote Execution Setup"
echo ""

# Get Capsule SSH public key
echo -e "${YELLOW}Please paste the Capsule/Satellite SSH public key below.${NC}"
echo -e "${YELLOW}(Find it on Capsule with: cat /usr/share/foreman-proxy/.ssh/id_rsa_foreman_proxy.pub)${NC}"
echo -e "${YELLOW}Press Enter after pasting the key:${NC}"
read -r CAPSULE_SSH_KEY

if [ -z "$CAPSULE_SSH_KEY" ]; then
    print_error "No SSH key provided. Exiting."
    exit 1
fi
echo ""
print_info "SSH key received (${#CAPSULE_SSH_KEY} characters)"
echo ""

# ============================================================================
# STEP 2: Create satserv User
# ============================================================================
print_header "Step 1/8: Creating satserv User"

if id "satserv" &>/dev/null; then
    print_warning "User 'satserv' already exists. Skipping creation."
else
    useradd satserv
    print_success "User 'satserv' created"
fi

# Set random password and lock it
RANDOM_PASSWORD=$(openssl rand -base64 32)
echo "satserv:$RANDOM_PASSWORD" | chpasswd
chage -M -1 satserv
passwd -l satserv
print_success "Random password set and account locked (SSH key authentication only)"
unset RANDOM_PASSWORD

# ============================================================================
# STEP 3: Configure Sudo Access
# ============================================================================
print_header "Step 2/8: Configuring Sudo Access"
SUDOERS_FILE="/etc/sudoers.d/satserv"

echo "satserv ALL=(ALL) NOPASSWD: ALL" > "$SUDOERS_FILE"
chmod 440 "$SUDOERS_FILE"
print_success "Sudo configuration created at $SUDOERS_FILE"
print_info "Passwordless sudo configured for satserv"

# ============================================================================
# STEP 4: Deploy SSH Key
# ============================================================================
print_header "Step 3/8: Deploying SSH Key"
SATSERV_HOME="/home/satserv"
SSH_DIR="$SATSERV_HOME/.ssh"
AUTH_KEYS="$SSH_DIR/authorized_keys"

# Create .ssh directory
if [ ! -d "$SSH_DIR" ]; then
    mkdir -p "$SSH_DIR"
    print_success "Created $SSH_DIR"
fi

# Add SSH key
echo "$CAPSULE_SSH_KEY" >> "$AUTH_KEYS"
print_success "SSH key added to $AUTH_KEYS"

# Set correct permissions and ownership
chown -R satserv:satserv "$SSH_DIR"
chmod 700 "$SSH_DIR"
chmod 600 "$AUTH_KEYS"
print_success "SSH directory permissions set correctly"

# ============================================================================
# STEP 5: Disable Password Authentication for satserv
# ============================================================================
print_header "Step 4/8: Configuring SSH"

# Append to main config instead
SSHD_CONFIG="/etc/ssh/sshd_config"
cat >> "$SSHD_CONFIG" << 'EOF'

# Satellite server SSH configuration
Match User satserv
    PasswordAuthentication no
    PubkeyAuthentication yes
EOF

chmod 600 "$SSHD_CONFIG"
print_success "SSH configuration created at $SSHD_CONFIG"
systemctl restart sshd
print_success "SSH service restarted"

# ============================================================================
# STEP 6: Create Custom Working Directory
# ============================================================================
print_header "Step 5/8: Creating Custom Working Directory"
WORKING_DIR="/var/satellite"

if [ ! -d "$WORKING_DIR" ]; then
    mkdir -p "$WORKING_DIR"
    print_success "Created $WORKING_DIR"
else
    print_warning "$WORKING_DIR already exists"
fi

chown root:root "$WORKING_DIR"
chmod 1777 "$WORKING_DIR"
print_success "Working directory ownership and permissions set"

# ============================================================================
# STEP 7: Configure SELinux Context
# ============================================================================
print_header "Step 6/8: Configuring SELinux Context"

# Check if SELinux is enabled
if command -v getenforce &> /dev/null && [ "$(getenforce)" != "Disabled" ]; then
    semanage fcontext -a -t tmp_t "${WORKING_DIR}(/.*)?" 2>/dev/null || \
    print_warning "SELinux context already exists or semanage not available"
    
    restorecon -Rv "$WORKING_DIR"
    print_success "SELinux context applied to $WORKING_DIR"
else
    print_warning "SELinux is disabled. Skipping SELinux configuration."
fi

# ============================================================================
# STEP 8: Configure fapolicyd (if enabled)
# ============================================================================
print_header "Step 7/8: Configuring fapolicyd"

if systemctl is-active --quiet fapolicyd; then
    print_info "fapolicyd is active. Creating rule..."
    FAPOLICYD_RULE="/etc/fapolicyd/rules.d/05-satellite-rex.rules"
    
    echo "allow perm=execute all : dir=/var/satellite/" > "$FAPOLICYD_RULE"
    print_success "Created fapolicyd rule at $FAPOLICYD_RULE"
    print_info "Rule number 05 ensures highest priority (processes before other rules)"
    
    fapolicyd-cli --update
    systemctl restart fapolicyd
    print_success "fapolicyd updated and restarted"
else
    print_warning "fapolicyd is not active. Skipping fapolicyd configuration."
fi

# ============================================================================
# COMPLETION
# ============================================================================
echo ""
print_header "Setup Complete!"
echo ""
print_success "Host configuration completed successfully"
echo ""
print_info "Next steps:"
echo "  1. Configure Satellite host parameters:"
echo "     - remote_execution_ssh_user = satserv"
echo "     - remote_execution_effective_user = root"
echo "     - remote_execution_working_dir = /var/satellite"
echo ""
echo "  2. No global Satellite settings needed (passwordless sudo)"
echo ""
echo "  3. Test remote execution:"
echo "     hammer job-invocation create \\"
echo "       --job-template \"Run Command - Script Default\" \\"
echo "       --inputs command=\"whoami && pwd\" \\"
echo "       --search-query \"name = $(hostname)\""
echo ""
print_info "Configuration Summary:"
echo "  • User: satserv (password locked, SSH key only)"
echo "  • Working Directory: /var/satellite"
echo "  • SSH Key: Deployed"
echo "  • Sudo: Configured (passwordless)"
echo "  • SELinux: $(getenforce 2>/dev/null || echo 'N/A')"
echo "  • fapolicyd: $(systemctl is-active fapolicyd 2>/dev/null || echo 'inactive')"
echo ""
```

### 2. Retrieve the Capsule SSH Key and Run the Script

On your Capsule or Satellite server, copy the public key:

```bash
cat /usr/share/foreman-proxy/.ssh/id_rsa_foreman_proxy.pub
```

On the target host, run the script and remove it afterward:

```bash
chmod +x /root/setup-satellite-rex.sh
/root/setup-satellite-rex.sh
rm /root/setup-satellite-rex.sh
```

## Configure Satellite Remote Execution Settings and Parameters

Satellite resolves Remote Execution settings from global defaults (**Administer > Settings > Remote Execution**) first, and applies per-host **Parameters** to override those defaults for exceptions such as non-domain-joined hosts or `satserv` key-based hosts.

### Domain-Joined Hosts (Global Satellite Settings)

When the majority of managed RHEL hosts are domain-joined and use `sudo` for privilege escalation, configure the domain account globally:

1. In Satellite, navigate to **Administer > Settings > Remote Execution**.
2. Configure the following settings:

| Setting | Value |
|---|---|
| **SSH User** | `<allowed-domain-user>@<domain.fqdn>` |
| **SSH User password** | Domain user's password |
| **Effective user method** | `sudo` |
| **Effective user password** | Domain user's password |

### Non-Domain-Joined Hosts (Per-Host Parameter Overrides)

For standalone hosts that are not joined to Active Directory, override the global credentials per host:

1. Navigate to **Hosts > All Hosts > [target host] > Edit**.
2. Open the **Parameters** tab and click **Add Parameter** for each entry below:

| Parameter Name | Type | Hidden Value | Value |
|---|---|---|---|
| `remote_execution_ssh_user` | `string` | No | Local SSH username |
| `remote_execution_ssh_password` | `string` | **Yes** | Local account SSH password |
| `remote_execution_effective_user_password` | `string` | **Yes** | Local account `sudo` password |

3. Click **Submit** to save.

{: .warning }
> Check **Hidden Value** on `remote_execution_ssh_password` and `remote_execution_effective_user_password` so passwords are masked in the Satellite UI.

### Key-Based Service Account (`satserv`) Host Parameters

For hosts configured with the passwordless `satserv` SSH-key workflow above:

1. Navigate to **Hosts > All Hosts > [target host] > Edit > Parameters**.
2. Add the following parameters (no global password settings are required):

| Parameter Name | Value |
|---|---|
| `remote_execution_ssh_user` | `satserv` |
| `remote_execution_effective_user` | `root` |
| `remote_execution_working_dir` | `/var/satellite` |

### Set the Remote Execution Working Directory via Hammer

On the Satellite server, use `hammer` to assign the custom working directory (`/var/satellite`) per host:

```bash
hammer host set-parameter \
  --host <host.domain.fqdn> \
  --name remote_execution_working_dir \
  --parameter-type string \
  --value /var/satellite
```

Verify the parameter on a host:

```bash
hammer host info --name <host.domain.fqdn>
```

## Security Considerations

### Benefits

- **Eliminates `faillock` issues:** No password attempts means no account lockouts.
- **No password management:** Cannot be brute-forced, phished, or reused.
- **Audit trail:** SSH key usage is logged with a clear source.
- **Centralized control:** Revoke access by removing the public key.
- **STIG alignment:** Key-based authentication is preferred over passwords.

### Risks and Mitigations

| Risk | Mitigation |
|---|---|
| Root-equivalent access from a single server | Restrict Satellite server network access; monitor for compromises. |
| Key compromise grants full infrastructure access | Protect the private key with `0600` permissions and rotate keys regularly. |
| No password prompt for `sudo` | Implement `sudo` logging and alerting on unusual commands. |
| Lost key causes lost access | Maintain a secure backup of the private key and document recovery procedures. |

### Additional Hardening Recommendations

- Restrict `satserv` SSH access to the Satellite IP only (via `firewalld` or TCP wrappers).
- Keep SELinux in enforcing mode.
- Monitor `/var/log/secure` for `satserv` activity.
- Maintain a regular key-rotation schedule and audit `sudo` command execution logs.

## Verification

### Test via Hammer CLI

```bash
hammer job-invocation create \
  --job-template "Run Command - Script Default" \
  --inputs command="whoami && pwd" \
  --search-query "name = your-hostname"
```

Expected output shows `root` and `/var/satellite`.

### Test via Web UI

1. Navigate to **Hosts > All Hosts > [target host]**.
2. Click **Schedule Remote Job**.
3. Select the job template **Run Command - Script Default**.
4. Enter the command `whoami && pwd`.
5. Click **Submit** and confirm the job output shows `root` and `/var/satellite`.

## Troubleshooting

### Diagnostic Commands

```bash
# Test SSH key authentication from Capsule/Satellite
ssh -i /usr/share/foreman-proxy/.ssh/id_rsa_foreman_proxy satserv@target-host

# Verify password is locked (expected status: L)
passwd -S satserv

# Check fapolicyd rules (rule 05 processes before standard system rules)
fapolicyd-cli --list

# Check recent SELinux denials
ausearch -m avc -ts recent | grep satellite

# Verify working directory permissions and SELinux context (tmp_t)
ls -ldZ /var/satellite

# Check sudo configuration
sudo -l -U satserv

# Verify SSH configuration
cat /etc/ssh/sshd_config.d/satserv.conf
```

### Common Issues and Solutions

| Issue | Solution |
|---|---|
| SSH key authentication fails | Verify key permissions (`700` for `.ssh`, `600` for `authorized_keys`) and confirm the key was copied cleanly. |
| `sudo` still prompts for a password | Verify `/etc/sudoers.d/satserv` contains `NOPASSWD: ALL`. |
| Permission denied in `/var/satellite` | Check ownership (`root:root`) and permissions (`1777` with sticky bit). |
| Script execution blocked | Verify `/etc/fapolicyd/rules.d/05-satellite-rex.rules` exists and is loaded. |
| SELinux denials | Ensure `tmp_t` context is applied with `restorecon -Rv /var/satellite`. |
| User `satserv` already exists | The setup script skips user creation, resets the password to a random value, and locks it. |

## SSH Key Replacement Procedure

When replacing a Satellite server or rotating SSH keys:

1. On the new Satellite server, retrieve the public key:

   ```bash
   cat /usr/share/foreman-proxy/.ssh/id_rsa_foreman_proxy.pub
   ```

2. On each managed host, replace `authorized_keys`:

   ```bash
   echo "NEW_PUBLIC_KEY" > /home/satserv/.ssh/authorized_keys
   ```

3. Or automate across hosts with Ansible:

   ```yaml
   ---
   - hosts: all
     tasks:
       - name: Update satserv SSH key
         authorized_key:
           user: satserv
           key: "{{ lookup('file', '/path/to/new_public_key.pub') }}"
           state: present
           exclusive: yes
   ```

## Manual Configuration (Alternative)

Use these steps only if you need to customize the configuration instead of running the automated script:

1. Create and lock the `satserv` user:

   ```bash
   useradd satserv
   openssl rand -base64 32 | passwd --stdin satserv
   passwd -l satserv
   ```

2. Configure passwordless `sudo` with `visudo -f /etc/sudoers.d/satserv`:

   ```text
   satserv ALL=(ALL) NOPASSWD: ALL
   ```

   ```bash
   chmod 440 /etc/sudoers.d/satserv
   ```

3. Deploy the Capsule public key:

   ```bash
   su - satserv
   mkdir ~/.ssh
   touch ~/.ssh/authorized_keys
   # Paste Capsule public key into ~/.ssh/authorized_keys
   chmod 700 ~/.ssh
   chmod 600 ~/.ssh/authorized_keys
   exit
   ```

4. Disable password authentication in `/etc/ssh/sshd_config.d/satserv.conf`:

   ```sshdconfig
   Match User satserv
       PasswordAuthentication no
       PubkeyAuthentication yes
   ```

   ```bash
   systemctl restart sshd
   ```

5. Create `/var/satellite` and apply SELinux labeling:

   ```bash
   mkdir /var/satellite
   chown root:root /var/satellite
   chmod 1777 /var/satellite
   semanage fcontext -a -t tmp_t "/var/satellite(/.*)?"
   restorecon -Rv /var/satellite
   ```

6. Configure `fapolicyd` (if enabled) in `/etc/fapolicyd/rules.d/05-satellite-rex.rules`:

   ```text
   allow perm=execute all : dir=/var/satellite/
   ```

   ```bash
   fapolicyd-cli --update
   systemctl restart fapolicyd
   ```

## Key Files and Locations

| Component | Location |
|---|---|
| Sudoers configuration | `/etc/sudoers.d/satserv` |
| SSH authorized keys | `/home/satserv/.ssh/authorized_keys` |
| SSH configuration | `/etc/ssh/sshd_config.d/satserv.conf` |
| Working directory | `/var/satellite` |
| `fapolicyd` rule | `/etc/fapolicyd/rules.d/05-satellite-rex.rules` |
| Capsule SSH key | `/usr/share/foreman-proxy/.ssh/id_rsa_foreman_proxy.pub` |

{: .warning }
> **Security reminder:** The `satserv` user has full `sudo` privileges without a password prompt. Protect the SSH private key on the Capsule/Satellite server, restrict network access to the Satellite server, and regularly audit remote execution logs.

## Yum and Subscription-Manager Errors

### Issue 1: Local SSL Certificate / Entitlement Key Error

An error such as `Curl error (58): Problem with the local SSL certificate ... [unable to set private key file: '/etc/pki/entitlement/...-key.pem' type PEM]` indicates a corrupt or out-of-sync subscription profile.

Clean local subscription data and re-register the host:

```bash
subscription-manager clean
subscription-manager register --org="ORG_NAME" --activationkey="ACTIVATION_KEY"
```

### Issue 2: DMI UUID Conflict During Registration

If `subscription-manager register` fails with HTTP 422 (`The DMI UUID of this host (...) matches other registered hosts`), delete the conflicting host entry from the Satellite UI:

1. Log into the Red Hat Satellite web UI and navigate to **Hosts > All Hosts**.
2. Search for the conflicting hostname shown in the error message.
3. Under **Actions**, select **Delete** and confirm.
4. Re-register the host and refresh `yum` metadata:

   ```bash
   subscription-manager register --org="ORG_NAME" --activationkey="ACTIVATION_KEY"
   yum clean all
   yum repolist
   ```

### Issue 3: Hostname Resolution Error

If a remote job fails with `ssh: Could not resolve hostname ...: Name or service not known`, align the hostname across Satellite, the host, and DNS using one of these options:

- **Option 1 (Easiest):** In Satellite, go to **Hosts > All Hosts**, edit the host, and update **Name** to the DNS-resolvable FQDN.
- **Option 2:** On the host, update the system hostname to match Satellite and DNS:

  ```bash
  hostnamectl set-hostname your-correct-hostname.domain.com
  ```

- **Option 3:** Create or update the DNS `A` or `CNAME` record so the registered name resolves to the correct IP address.

---
layout: default
title: ACAS/Tenable SSH Key Setup
parent: RHEL
nav_order: 5
permalink: /rhel/acas-tenable-ssh-setup/
---

# ACAS/Tenable SSH Key Generation and Setup

Standard operating procedure for generating FIPS-compliant SSH keys, configuring Tenable Nessus credentials, provisioning the `<service_account>` scanner user on RHEL hosts, and rotating or remediating keys.

> **Scope:** RHEL 8–10 systems scanned by ACAS/Tenable Nessus using SSH key authentication and `sudo`.  
> **Workflow:** Run host provisioning and remediation commands from the root shell after `sudo -i`.

{: .note }
> A single standardized service account (`<service_account>`) is used for scanning across all authorized domains.

## Generate the SSH Key Pair

Generate the key pair directly on a secure RHEL server rather than on a local client.

| Step | Action | Details |
|---|---|---|
| **1** | Connect to Server | SSH into an existing RHEL server where you have authorization to generate keys. |
| **2** | Generate Key | Run `ssh-keygen -t rsa -b 4096 -f <key_filename> -C "<service_account>@<scanner_hostname>"`. |
| **3** | Set Passphrase | When prompted, **specify a secure passphrase** to satisfy the two-factor authentication (2FA) requirement for service accounts. |

### FIPS-Compliant PEM Alternative

Modern Tenable Nessus supports the default OpenSSH key format produced above, which encrypts the private key natively under FIPS without overriding `OPENSSL_CONF`.

If an older Nessus scanner specifically requires a **PEM** private key, generate a FIPS-compliant **PKCS#8 PEM** key with `openssl` (AES-256-CBC with SHA-256 PBES2) and derive the public key from it:

```bash
# Generate an encrypted 4096-bit RSA PKCS#8 PEM private key (prompts for passphrase)
openssl genpkey -algorithm RSA -pkeyopt rsa_keygen_bits:4096 -aes-256-cbc -out <key_filename>
chmod 600 <key_filename>

# Derive the OpenSSH public key
ssh-keygen -y -f <key_filename> > <key_filename>.pub
```

{: .note }
> **Why `-m PEM` is avoided:** Passing `-m PEM` with a passphrase to `ssh-keygen` uses legacy MD5-based PEM encryption, which FIPS mode blocks. Working around that with `OPENSSL_CONF=/etc/pki/tls/openssl-fips.cnf ssh-keygen ... -m PEM` bypasses `/etc/pki/tls/openssl.cnf` (and FIPS enforcement) if that file is absent, so prefer the default OpenSSH format or `openssl genpkey` above.

## Export Keys via SFTP

Using an SFTP client, download the following files to a secure local folder **not backed up by OneDrive**:

- `<key_filename>` (Private Key)
- `<key_filename>.pub` (Public Key)

## Tenable Nessus Configuration

1. Open your Tenable Nessus scanner interface.
2. Navigate to **Policies** > **Credentials** > **SSH settings** and create a new credential.
3. Set **Username** to `<service_account>`.
4. Upload `<key_filename>` for **Private Key**.
5. Enter the secure passphrase created during key generation for **Passphrase**.
6. Set **Privilege Escalation** to **sudo**.

## Automated Scanner Account Provisioning

Create the setup script at `/root/setup-acas-scanner.sh`:

```bash
vi /root/setup-acas-scanner.sh
```

Paste the following script content:

```bash
#!/bin/bash
# ACAS/Tenable Provisioning - <service_account>
SCAN_USER="<service_account>"

echo "Please paste the Tenable Nessus SSH public key below:"
read -r SCANNER_SSH_KEY

if [ -z "$SCANNER_SSH_KEY" ]; then
    echo "No SSH key provided. Exiting."
    exit 1
fi

# Create User (Not a member of wheel)
if id "$SCAN_USER" &>/dev/null; then
    echo "User '$SCAN_USER' already exists."
else
    useradd "$SCAN_USER"
fi

RANDOM_PASSWORD=$(openssl rand -base64 32)
echo "$SCAN_USER:$RANDOM_PASSWORD" | chpasswd
chage -M -1 "$SCAN_USER"
passwd -l "$SCAN_USER"
unset RANDOM_PASSWORD

# Configure Sudo Access
SUDOERS_FILE="/etc/sudoers.d/<sudoers_filename>"
echo "$SCAN_USER ALL=(ALL) NOPASSWD: ALL" > "$SUDOERS_FILE"
chmod 440 "$SUDOERS_FILE"

# Deploy SSH Key
USER_HOME="/home/$SCAN_USER"
SSH_DIR="$USER_HOME/.ssh"
AUTH_KEYS="$SSH_DIR/authorized_keys"

mkdir -p "$SSH_DIR"
echo "$SCANNER_SSH_KEY" > "$AUTH_KEYS"
chown -R "$SCAN_USER:$SCAN_USER" "$SSH_DIR"
chmod 700 "$SSH_DIR"
chmod 600 "$AUTH_KEYS"

# Configure SSH Match Block
cat >> /etc/ssh/sshd_config << EOF
Match User $SCAN_USER
    PasswordAuthentication no
    PubkeyAuthentication yes
EOF

systemctl restart sshd
echo "Setup complete for $SCAN_USER"
```

Run the script and remove it when finished:

```bash
chmod +x /root/setup-acas-scanner.sh
/root/setup-acas-scanner.sh
rm -f /root/setup-acas-scanner.sh
```

## Key Rotation

Replace the existing public key for `<service_account>`:

```bash
echo "ssh-rsa [INSERT NEW KEY HERE] <service_account>@<scanner_hostname>" > /home/<service_account>/.ssh/authorized_keys
chown -R <service_account>:<service_account> /home/<service_account>/.ssh
chmod 700 /home/<service_account>/.ssh
chmod 600 /home/<service_account>/.ssh/authorized_keys
```

## Legacy Account Remediation

If the account was previously configured with legacy settings (`wheel` group membership or custom `semanage` contexts), standardize it with:

```bash
# Remove SEManage login entry
semanage login -d <service_account>

# Remove user from wheel group
gpasswd -d <service_account> wheel

# Update the sudoers file to the simplified standard
echo "<service_account> ALL=(ALL) NOPASSWD: ALL" | tee /etc/sudoers.d/<sudoers_filename>
```

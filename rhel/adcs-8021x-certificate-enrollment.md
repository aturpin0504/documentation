---
layout: default
title: RHEL 10 AD CS 802.1X Certificate Enrollment
parent: Active Directory Integration
nav_order: 2
permalink: /rhel/adcs-8021x-certificate-enrollment/
---

# RHEL 10 AD CS 802.1X Certificate Enrollment

> **Status:** Draft — validate in a non-production environment and obtain required technical, security, and change approvals before deployment.

## Overview

This guide describes a generalized approach for configuring automatic machine-certificate enrollment and renewal on Red Hat Enterprise Linux (RHEL) 10 systems joined to Active Directory (AD) through System Security Services Daemon (SSSD).

The workflow uses:

- **Active Directory Certificate Services (AD CS)** Certificate Enrollment Policy Web Service (CEP) and Certificate Enrollment Web Service (CES).
- **Certmonger** to request, track, and renew certificates.
- **cepces** to use Kerberos/GSSAPI authentication with the local host keytab, typically `/etc/krb5.keytab`.
- **NetworkManager** to bind the enrolled certificate to an 802.1X Extensible Authentication Protocol–Transport Layer Security (EAP-TLS) connection.

This example assumes two independent intermediate certification authorities (CAs):

- Primary CA: `ca01.<ad-domain>`
- Secondary CA: `ca02.<ad-domain>`

Replace all angle-bracket placeholders with approved environment-specific values.

> **Important:** Test the Kerberos authentication flow, CEP/CES endpoints, certificate-template behavior, and `getcert` request syntax on a non-production SSSD-joined RHEL 10 host before deployment.

---

## 1. Windows CA Server Configuration

Install and configure CEP and CES on each intermediate CA. Perform these steps on both `ca01.<ad-domain>` and `ca02.<ad-domain>` using an account with delegated AD CS administrative permissions.

### 1.1 Install CEP, CES, and IIS Roles

Run the following command from an elevated PowerShell session:

```powershell
Install-WindowsFeature -Name ADCS-Enroll-Web-Pol, ADCS-Enroll-Web-Svc -IncludeManagementTools
```

### 1.2 Configure CEP and CES

1. In **Server Manager**, select the notification flag and choose **Configure Active Directory Certificate Services on the destination server**.
2. On the **Credentials** page, specify an account with delegated enterprise or CA administrative permissions.
3. On the **Role Services** page, select both:
   - **Certificate Enrollment Policy Web Service**
   - **Certificate Enrollment Web Service**
4. On the **CA for CES** page, select the local CA instance.
5. For both CEP and CES authentication, select **Windows Integrated Authentication**.
   - This supports Kerberos/GSSAPI authentication for SSSD-joined RHEL clients.
6. On the **CES Service Account** page, select **Use the built-in application pool identity**, unless local architecture requires a dedicated service account.
7. On the **Server Certificate** page, select an existing certificate that:
   - Includes the **Server Authentication** enhanced key usage.
   - Contains the CA server's fully qualified domain name in a Subject Alternative Name (SAN).
   - Is trusted by the RHEL client.
   - Is not the subordinate CA signing certificate unless that certificate also meets the HTTPS server-certificate requirements.
8. Complete the wizard. The configuration process should bind the selected certificate to HTTPS port `443` in Internet Information Services (IIS).

### 1.3 Verify IIS Configuration

Perform these checks for both the CEP and CES virtual applications.

1. Open **IIS Manager**.
2. Expand **Default Web Site** and select the CEP or CES virtual directory.
3. Open **Authentication**.
4. Verify that:
   - **Windows Authentication** is enabled.
   - **Negotiate** is listed above **NTLM** in the Windows Authentication providers list.
   - **Anonymous Authentication** is disabled.
5. Restart IIS:

```powershell
iisreset
```

> **Note:** If the CAs operate independently without a load-balanced virtual IP, each CA normally uses its own machine identity and associated Kerberos service principal names.

---

## 2. Active Directory Group and Certificate Template Configuration

### 2.1 Create AD Security Groups

Use an AD group design that supports certificate enrollment across the forest or between participating domains.

1. In each participating child domain, create a **Global Security Group** such as:

   ```text
   Linux-8021X-Computers
   ```

2. Add the applicable RHEL computer accounts to that group.

3. In the forest root domain, create a **Universal Security Group** such as:

   ```text
   Linux-8021X-Enrollment
   ```

4. Add the participating domain-level `Linux-8021X-Computers` groups to the forest-root `Linux-8021X-Enrollment` group.

### 2.2 Create a Linux 802.1X Certificate Template

1. Open the **Certificate Templates** console:

   ```text
   certtmpl.msc
   ```

2. Duplicate an approved machine or device certificate template.

3. Configure the template as required by local PKI policy. Example settings:

| Template tab | Example configuration |
|---|---|
| **General** | Display name: `Linux 802.1X Device`; Template name: `Linux8021xDevice` |
| **Subject Name** | Select **Supply in the request**. Do not enable reuse of subject information from an existing certificate for autoenrollment renewal requests when Certmonger will generate a new certificate signing request. |
| **Cryptography** | Provider category: **Key Storage Provider**; Algorithm: **RSA**; Minimum key size: **2048**; Request hash: **SHA256**. |
| **Cryptography providers** | Allow requests to use an appropriate provider available on the subject computer. Do not restrict enrollment to a Windows-only provider when RHEL generates the key locally with OpenSSL. |
| **Extensions** | Confirm **Client Authentication** is present as an application policy. |
| **Security** | Grant the enrollment group **Read** and **Enroll** permissions. Do not grant **Autoenroll** unless specifically required and approved. |

4. Select **Apply**, then **OK**.

### 2.3 Publish the Template on Each CA

Publish the template on every CA that will issue the certificate.

1. Open the **Certification Authority** console:

   ```text
   certsrv.msc
   ```

2. Select **Certificate Templates**.
3. Right-click and choose **New** → **Certificate Template to Issue**.
4. Select the approved Linux 802.1X template, for example:

   ```text
   Linux 802.1X Device
   ```

5. Repeat on the secondary CA.

---

## 3. RHEL 10 Configuration

### 3.1 Preconditions

Confirm the RHEL system:

- Is joined to AD through `realmd` and SSSD.
- Can resolve and reach the CEP/CES endpoints over HTTPS.
- Trusts the issuing CA chain through the RHEL system trust store.
- Has a valid machine principal and keytab at `/etc/krb5.keytab`.
- Is a member of the AD security group granted **Enroll** permission on the certificate template.
- Has an 802.1X NetworkManager connection profile already created.

For administrative commands, start a root shell:

```bash
sudo -i
```

> **Connection warning:** Applying or reactivating an 802.1X NetworkManager profile may interrupt network connectivity. Perform NetworkManager changes from the VM console, physical console, or approved out-of-band access path rather than relying solely on SSH.

### 3.2 Install Required Packages

Install the certificate enrollment packages:

```bash
dnf install -y certmonger cepces cepces-certmonger
```

Confirm package availability through the organization's approved RHEL repository or Satellite content source.

### 3.3 Verify Kerberos and CEP Connectivity

Set environment-specific values for the current shell:

```bash
PRIMARY_CA="ca01.<ad-domain>"
SECONDARY_CA="ca02.<ad-domain>"
MACHINE_PRINCIPAL="<machine-account>@<AD.REALM>"
```

Identify the host principal in the local keytab:

```bash
klist -k /etc/krb5.keytab
```

Acquire a test ticket-granting ticket using the keytab:

```bash
kinit -k -t /etc/krb5.keytab "$MACHINE_PRINCIPAL"
```

Test Kerberos negotiation with each CEP endpoint:

```bash
curl -I --negotiate -u : \
  "https://${PRIMARY_CA}/ADPolicyProvider_CEP_Kerberos/service.svc/CEP"

curl -I --negotiate -u : \
  "https://${SECONDARY_CA}/ADPolicyProvider_CEP_Kerberos/service.svc/CEP"
```

Expected results commonly include HTTP `200` or `405`. An HTTP `401` response generally indicates an authentication, service-principal-name, delegation, or IIS authentication configuration issue.

Remove the temporary Kerberos credentials when testing is complete:

```bash
kdestroy
```

### 3.4 Configure `cepces`

Create the configuration file from the distributed template:

```bash
cp -n /etc/cepces/cepces.conf.dist /etc/cepces/cepces.conf
vi /etc/cepces/cepces.conf
```

Configure the primary CEP endpoint and Kerberos settings:

```ini
[global]
server = ca01.<ad-domain>
auth = Kerberos
cas = /etc/pki/ca-trust/extracted/pem/tls-ca-bundle.pem

[kerberos]
keytab = /etc/krb5.keytab
principals = <machine-account>@<AD.REALM>
```

Replace:

- `ca01.<ad-domain>` with the approved primary CEP/CES server.
- `<machine-account>@<AD.REALM>` with the machine principal identified in the host keytab.

### 3.5 Enable Certmonger and Register CA Helpers

Enable Certmonger:

```bash
systemctl enable --now certmonger
```

List registered certificate authorities:

```bash
getcert list-cas
```

The default `cepces` helper uses the server configured in `/etc/cepces/cepces.conf`.

Optionally register the secondary CA as an additional Certmonger helper:

```bash
getcert add-ca -c cepces-secondary \
  -e "/usr/libexec/certmonger/cepces-submit \
--server=${SECONDARY_CA} \
--keytab=/etc/krb5.keytab \
--principals=${MACHINE_PRINCIPAL}"
```

### 3.6 Request and Track the 802.1X Certificate

Set the certificate template and NetworkManager profile name:

```bash
CERT_TEMPLATE="Linux8021xDevice"
CONNECTION_NAME="<networkmanager-connection-name>"
```

Request the certificate and configure Certmonger to track renewal:

```bash
getcert request \
  -c cepces \
  -I 8021x-machine-cert \
  -T "$CERT_TEMPLATE" \
  -N "CN=$(hostname -f)" \
  -D "$(hostname -f)" \
  -g 2048 \
  -k /etc/pki/tls/private/8021x.key \
  -f /etc/pki/tls/certs/8021x.crt \
  -C "nmcli connection up \"$CONNECTION_NAME\""
```

The `-C` post-save command reactivates the NetworkManager profile after the initial certificate retrieval and after subsequent successful renewals.

### 3.7 Verify Enrollment

Verify that Certmonger is monitoring the certificate request:

```bash
getcert list -i 8021x-machine-cert
```

Expected tracking state:

```text
status: MONITORING
```

Verify the certificate chain with the system trust bundle:

```bash
openssl verify \
  -CAfile /etc/pki/ca-trust/extracted/pem/tls-ca-bundle.pem \
  /etc/pki/tls/certs/8021x.crt
```

---

## 4. Bind the Certificate to NetworkManager 802.1X

Configure the NetworkManager connection profile to use the Certmonger-tracked certificate and private key.

Replace `<eap-tls-identity>` with the identity required by the RADIUS or network-access policy.

```bash
nmcli connection modify "$CONNECTION_NAME" \
  802-1x.eap tls \
  802-1x.identity "<eap-tls-identity>" \
  802-1x.client-cert /etc/pki/tls/certs/8021x.crt \
  802-1x.private-key /etc/pki/tls/private/8021x.key \
  802-1x.ca-cert /etc/pki/ca-trust/extracted/pem/tls-ca-bundle.pem
```

Reactivate the connection from the local console or approved out-of-band access path:

```bash
nmcli connection up "$CONNECTION_NAME"
```

Verify the active connection and 802.1X properties:

```bash
nmcli connection show "$CONNECTION_NAME"
nmcli device status
```

---

## 5. Troubleshooting and Operational Notes

### AD Group Membership

After adding a computer account to an AD enrollment group, the host may need a new Kerberos ticket to receive updated group information.

Recommended actions:

1. Reboot the host during an approved maintenance window; or
2. Renew the host Kerberos ticket and clear SSSD cache according to local procedures.

Do not delete SSSD cache databases manually unless directed by an approved troubleshooting procedure.

### SELinux Contexts

Store the key and certificate in standard RHEL PKI paths:

```text
/etc/pki/tls/private/8021x.key
/etc/pki/tls/certs/8021x.crt
```

These paths normally receive expected SELinux labels for certificate and private-key content. Verify labels if certificate enrollment or NetworkManager cannot access the files:

```bash
ls -lZ /etc/pki/tls/private/8021x.key /etc/pki/tls/certs/8021x.crt
restorecon -v /etc/pki/tls/private/8021x.key /etc/pki/tls/certs/8021x.crt
```

### Firewall and Network Access

Ensure the RHEL host can reach each configured CEP/CES endpoint over HTTPS:

```text
TCP 443 from the RHEL host or subnet to each approved CA web-service endpoint
```

Also verify:

- DNS resolution for each CA endpoint.
- AD/Kerberos connectivity required by the SSSD domain join.
- Trust of the CA web-service TLS certificate.
- IIS Windows Authentication and Kerberos provider configuration.
- Certificate-template permissions for the computer account's effective AD group membership.

### Useful Diagnostic Commands

```bash
systemctl status certmonger
getcert list
journalctl -u certmonger -b
klist
klist -k /etc/krb5.keytab
nmcli connection show "$CONNECTION_NAME"
```

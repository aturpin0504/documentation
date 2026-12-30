---
layout: default
title: Smart Card Authentication and AD Certificate Mapping
parent: RHEL
nav_order: 9
permalink: /rhel/smart-card-ad-certificate-mapping/
---

# Smart Card Authentication and AD Certificate Mapping

> **Status:** Technical architecture draft. Validate behavior against the installed RHEL, OpenSSH, SSSD, PAM, Active Directory, PKI, smart-card middleware, and security-baseline versions before implementation.

## 1. Executive Summary

### Bottom Line Up Front

In an architecture that uses Active Directory's `userCertificate` attribute as the source of certificate-backed SSH authorized keys, publishing each user's **public certificate** to Active Directory is required for that design to work.

This is **not the only possible SSH authorization design**. An environment could instead use local `authorized_keys` files, LDAP `sshPublicKey` attributes, OpenSSH certificates, or another approved identity service. This guide specifically describes a design where SSSD retrieves an AD user's `userCertificate` attribute and derives an SSH public key for use by OpenSSH.

Key points:

- Standard OpenSSH authenticates public keys using SSH public-key algorithms and does not natively perform RFC 6187 X.509 certificate authentication over the SSH protocol.
- OpenSSH supports its own OpenSSH certificate format, which is distinct from X.509 certificates used by most smart cards and enterprise PKIs.
- A smart-card-capable SSH client uses the token's private key to sign an SSH authentication challenge. The private key remains on the hardware token.
- The RHEL server receives an SSH public key and must have an approved source of authorized public keys.
- In this design, `sshd` calls SSSD through `sss_ssh_authorizedkeys %u`; SSSD retrieves the user's public certificate from Active Directory and returns an authorized SSH public key.
- Certificate-chain and revocation validation behavior depends on the installed SSSD version and the configured certificate-verification policy. Validate those controls in the target environment rather than assuming they occur on every authentication attempt.

## 2. Protocol Comparison

| Architecture parameter | SSSD authorized-key architecture | Direct X.509-over-SSH architecture |
|---|---|---|
| **Wire payload** | An SSH public key is offered to `sshd`. | The full X.509 certificate is sent to the SSH server. |
| **Native OpenSSH support** | Supported through standard SSH public-key authentication and `AuthorizedKeysCommand`. | Not generally supported by stock upstream OpenSSH through RFC 6187. |
| **Certificate identity handling** | SSSD can retrieve a certificate from AD and derive an SSH key when configured for that workflow. | The SSH daemon would need to parse and validate the incoming X.509 certificate. |
| **AD certificate storage** | Required when `userCertificate` is the approved key source. | May not be required if the SSH server obtains identity and authorization directly from the incoming certificate. |
| **Trust and revocation processing** | Depends on SSSD certificate-verification configuration, trust anchors, CRL/OCSP reachability, and cache behavior. | Would be implemented by the X.509-capable SSH daemon. |
| **Client compatibility** | Compatible with SSH clients that support smart-card or PKCS#11-backed SSH public-key authentication. | Requires a client and SSH daemon that both support the selected X.509-over-SSH implementation. |

> **Note:** The correct design depends on the organization's approved identity architecture. Do not introduce a patched or third-party SSH daemon without applicable security, configuration-management, and authorization review.

## 3. Authentication Transaction Flow

```text
+-------------------------+             +-------------------------+             +-------------------------+
| Administrator Client    |             | RHEL Server             |             | Active Directory        |
| SSH Client + Middleware |             | OpenSSH + SSSD          |             | LDAP / Kerberos         |
+-------------------------+             +-------------------------+             +-------------------------+
             |                                       |                                       |
             | [1] Read Smart Card or PIV Token      |                                       |
             |     Client accesses token key pair    |                                       |
             |                                       |                                       |
             | [2] SSH public-key authentication     |                                       |
             |     User: "<user-name>"               |                                       |
             |     Key: "<ssh-public-key>"           |                                       |
             |-------------------------------------->|                                       |
             |                                       |                                       |
             |                                       | [3] Query authorized keys            |
             |                                       |     AuthorizedKeysCommand:           |
             |                                       |     sss_ssh_authorizedkeys %u        |
             |                                       |-------------------------------------->|
             |                                       |                                       |
             |                                       |                                       | [4] Retrieve user object
             |                                       |                                       |     Read userCertificate
             |                                       |                                       |
             |                                       | [5] Return public certificate data   |
             |                                       |<--------------------------------------|
             |                                       |                                       |
             |                                       | [6] SSSD certificate processing      |
             |                                       |     - Apply configured trust policy  |
             |                                       |     - Apply configured revocation    |
             |                                       |       policy and cache behavior      |
             |                                       |     - Derive authorized SSH key      |
             |                                       |                                       |
             | [7] SSH challenge                     |                                       |
             |<--------------------------------------|                                       |
             |                                       |                                       |
             | [8] Token PIN authorization           |                                       |
             |     Token signs challenge with        |                                       |
             |     non-exportable private key        |                                       |
             |                                       |                                       |
             | [9] Return signature                  |                                       |
             |-------------------------------------->|                                       |
             |                                       |                                       |
             |                                       | [10] Validate signature              |
             |                                       |      against authorized public key   |
             |                                       |                                       |
             | [11] Authentication success           |                                       |
             |<--------------------------------------|                                       |
             |                                       |                                       |
```

### Processing Summary

1. The SSH client accesses the public certificate and private key on the smart card or Personal Identity Verification (PIV) token through approved middleware.
2. The client offers an SSH public key to the RHEL host.
3. OpenSSH calls the configured `AuthorizedKeysCommand`.
4. SSSD retrieves the user's configured certificate or authorized-key data from Active Directory.
5. SSSD evaluates certificate data according to the installed version and configured policy.
6. OpenSSH verifies that the public key offered by the client is authorized.
7. The client proves possession of the private key by signing the SSH authentication challenge.
8. The private key remains protected on the hardware token.

## 4. Smart-Card-Backed Privilege Escalation

Privilege escalation with `sudo` requires both:

1. **Authentication** — verification that the user is authentic.
2. **Authorization** — evaluation of whether the user or group is permitted to run the requested command.

The following sections describe two possible architectures.

### 4.1 Legacy or Existing PAM Agent-Forwarding Model

Some RHEL 8 or RHEL 9 environments may use `pam_ssh_agent_auth` to allow `sudo` to authenticate through a forwarded SSH agent.

> **Compatibility note:** Confirm that `pam_ssh_agent_auth` is available, supported, approved, and compatible with the target RHEL release. Do not assume it is available on RHEL 10.

Example `/etc/pam.d/sudo` configuration:

```text
#%PAM-1.0
auth       sufficient   pam_ssh_agent_auth.so authorized_keys_command=/usr/bin/sss_ssh_authorizedkeys
auth       include      system-auth
account    include      system-auth
password   include      system-auth
session    include      system-auth
```

Example `/etc/sudoers.d/ssh_agent_auth` configuration:

```text
Defaults env_keep += "SSH_AUTH_SOCK"
```

Validate the sudoers syntax before use:

```bash
visudo -cf /etc/sudoers.d/ssh_agent_auth
```

#### Why `SSH_AUTH_SOCK` Matters

By default, `sudo` removes many environment variables. The `SSH_AUTH_SOCK` variable identifies the forwarded SSH agent socket. If it is removed, `pam_ssh_agent_auth` cannot communicate with the client-side agent and hardware token.

The authentication sequence is generally:

```text
Administrator runs: sudo -i
             |
             v
PAM evaluates /etc/pam.d/sudo
             |
             +--> pam_ssh_agent_auth.so
             |    - Uses SSH_AUTH_SOCK
             |    - Requests a signature from the forwarded SSH agent
             |    - Uses the configured AuthorizedKeysCommand
             |    - Validates the signature against an authorized key
             |
             +--> Fallback: system-auth
                  - Used when the agent path does not authenticate
                  - May prompt for a password, subject to PAM policy
             |
             v
sudoers authorization evaluation
             |
             +--> Matches local sudoers rules or directory-backed sudo rules
             +--> Allows or denies the requested command
```

### 4.2 Modern RHEL 10 GSSAPI and S4U2Self Approach

RHEL releases that include OpenSSH support for GSSAPI S4U2Self protocol transition may support passwordless `sudo` authentication through Kerberos after SSH public-key authentication.

This approach generally works as follows:

1. The user authenticates to SSH with an approved public key or smart-card-backed key.
2. OpenSSH performs an S4U2Self request for a Kerberos service ticket on behalf of the authenticated user.
3. The ticket is placed in the user's credential cache.
4. `pam_sss_gss` uses the credential cache to authenticate the user to `sudo`.
5. Standard sudoers policy determines whether the user is authorized for the requested command.

> **Version requirement:** Verify that the installed RHEL release and `openssh-server` package support `GSSAPIAllowS4U2Self`. Do not rely on package-version examples from another environment.

Check the installed package version:

```bash
rpm -q openssh-server
```

Validate the OpenSSH configuration syntax after adding the setting:

```bash
sshd -t
```

### 4.3 Configure SSSD PAM GSSAPI Services

In `/etc/sssd/sssd.conf`, add or update the PAM section as required:

```ini
[pam]
pam_gssapi_services = sudo, sudo-i
```

Maintain appropriate ownership and permissions:

```bash
chown root:root /etc/sssd/sssd.conf
chmod 0600 /etc/sssd/sssd.conf
```

### 4.4 Enable the Authselect GSSAPI Feature

Enable the feature only after confirming the active authselect profile supports it:

```bash
authselect enable-feature with-gssapi
authselect apply-changes
```

Review the resulting PAM configuration before deployment:

```bash
authselect current
```

### 4.5 Configure OpenSSH S4U2Self

Create an OpenSSH drop-in, such as `/etc/ssh/sshd_config.d/99-s4u2self.conf`:

```text
GSSAPIDelegateCredentials no

Match Group <approved-administrator-group>@<ad-domain>
    GSSAPIAllowS4U2Self yes
```

Replace:

- `<approved-administrator-group>` with the approved AD group.
- `<ad-domain>` with the directory domain format required by the SSSD and sudo configuration.

Validate and reload OpenSSH:

```bash
sshd -t
systemctl reload sshd
```

### 4.6 Configure Sudo Authorization

Use a standard sudoers rule that requires authentication. Do not use `NOPASSWD` unless specifically approved.

Example:

```text
"%<approved-administrator-group>@<ad-domain>" ALL=(ALL) ALL
```

Validate the rule:

```bash
visudo -cf /etc/sudoers.d/<administrator-policy-file>
```

### 4.7 Restart SSSD

After changing `/etc/sssd/sssd.conf`, restart SSSD:

```bash
systemctl restart sssd
```

### 4.8 Verify S4U2Self and `sudo`

1. Log in through SSH using the approved smart-card or SSH public-key method.
2. Review the Kerberos credential cache:

   ```bash
   klist
   ```

3. Look for a service ticket similar to:

   ```text
   host/<rhel-host-fqdn>@<AD.REALM>
   ```

4. Test privilege escalation:

   ```bash
   sudo -i
   ```

If authentication fails, collect applicable logs and verify:

- The installed OpenSSH version supports the configured S4U2Self setting.
- The host has an appropriate Kerberos service principal and keytab.
- The user is a member of the matched AD administrator group.
- SSSD is healthy and can resolve users and groups.
- The PAM configuration includes the intended GSSAPI support.
- The sudoers policy permits the requested command.

## 5. Technical Breakdown of SSH Login

### Phase 1: Smart Card or PIV Token Use on the Client

1. The administrator inserts the smart card or PIV token.
2. The SSH client accesses the token through approved PKCS#11 middleware.
3. The client reads the public certificate and accesses the private key only through the token.
4. The client presents an SSH public key during SSH authentication.
5. The client uses the token to sign an SSH authentication challenge after the user enters the token PIN.

### Phase 2: Authorized-Key Retrieval on RHEL

1. OpenSSH receives the SSH public-key authentication request.
2. OpenSSH invokes the configured authorized-key command, for example:

   ```text
   AuthorizedKeysCommand /usr/bin/sss_ssh_authorizedkeys %u
   ```

3. SSSD queries the configured identity provider, such as Active Directory.
4. In a certificate-backed AD design, SSSD retrieves the public certificate from `userCertificate`.
5. SSSD processes the certificate according to its configured trust, expiration, mapping, and revocation policies.
6. SSSD returns authorized public-key material to OpenSSH.
7. OpenSSH compares the offered public key to the authorized key.

### Phase 3: Proof of Private-Key Possession

1. OpenSSH sends an authentication challenge to the client.
2. The smart card or PIV token signs the challenge with the non-exportable private key.
3. The client returns the signature.
4. OpenSSH verifies the signature using the authorized public key.
5. If verification succeeds, OpenSSH grants the session.

## 6. Native RHEL and Third-Party Identity-Suite Considerations

Some enterprise identity suites provide their own SSH daemon, privilege-elevation utility, directory policy model, session recording, or smart-card authentication workflow.

| Capability | Native RHEL, OpenSSH, SSSD, and sudo | Third-party identity or privilege suite |
|---|---|---|
| **SSH server** | Vendor-provided OpenSSH service. | May use an agent, wrapper, or custom SSH service. |
| **Key authorization** | Local authorized keys, SSSD, LDAP, AD attributes, or OpenSSH certificates, depending on configuration. | Often uses proprietary directory integration or policy services. |
| **Privilege elevation** | Standard `sudo`, local sudoers, LDAP sudoers, or another approved policy source. | May use a proprietary privilege-elevation utility and centrally stored policy. |
| **Smart-card integration** | Depends on OpenSSH, SSSD, PAM, Kerberos, PKCS#11 middleware, and local policy configuration. | May provide integrated smart-card, Kerberos, or certificate-mapping capabilities. |
| **Auditing** | Uses standard Linux audit, syslog, session logging, and approved enterprise log forwarding. | May add centralized command or session recording features. |
| **Lifecycle management** | Managed through RHEL updates, configuration management, and applicable security baselines. | Requires lifecycle management of third-party agents, policies, and any approved exceptions. |

> **Decision consideration:** Use of a third-party suite is an architectural and acquisition decision. Compare supportability, security controls, operating cost, configuration-management burden, logging requirements, and compliance requirements before adoption.

## 7. Security and Implementation Considerations

### Certificate Publishing

If this design uses `userCertificate` as the authorized-key source:

- Publish only the user's public certificate to Active Directory.
- Never store or transmit smart-card private keys outside the approved hardware token.
- Ensure the certificate template and issuance process include the intended user identity and appropriate enhanced key usages.
- Define an approved process for certificate renewal, replacement, revocation, and user offboarding.

### Certificate Verification

Validate the behavior of the target SSSD configuration:

- Trusted root and intermediate CA certificates.
- Certificate expiration validation.
- Certificate revocation policy.
- CRL and Online Certificate Status Protocol (OCSP) network reachability.
- SSSD caching and offline behavior.
- Certificate mapping and identity-match requirements.
- The effect of unavailable revocation infrastructure.

Do not assume that revocation takes effect immediately in all cases; the effective timing depends on the configured validation and caching policy.

### Smart Card and PIV Requirements

- Remote SSH smart-card authentication requires approved client middleware, token drivers, and PKCS#11 support on the client workstation.
- Physical RHEL server consoles may require separate smart-card, PIV, display-manager, and PAM integration.
- Do not assume that remote SSH smart-card authentication automatically enables physical-console smart-card logon.

### Sudo Controls

- Separate authentication from authorization in design reviews.
- Restrict privileged access through approved directory groups and least-privilege sudo rules.
- Require authentication unless an explicitly authorized exception exists.
- Validate sudoers files with `visudo -cf`.
- Log privilege-elevation events through the approved audit and log-forwarding architecture.

## 8. Recommended Validation Checklist

Before production deployment, validate the following in a non-production environment:

- [ ] Smart card or PIV token signs SSH authentication challenges successfully.
- [ ] OpenSSH invokes `sss_ssh_authorizedkeys` as intended.
- [ ] SSSD resolves the user and appropriate directory groups.
- [ ] SSSD retrieves and processes the intended certificate or SSH key.
- [ ] Certificate trust, expiration, and revocation behavior match the approved policy.
- [ ] Directory group membership correctly controls SSH and sudo authorization.
- [ ] `sudo` authentication works through the approved PAM mechanism.
- [ ] S4U2Self behavior is supported by the installed RHEL and OpenSSH versions, if used.
- [ ] Network loss or certificate-renewal events do not cause unintended lockouts.
- [ ] Audit and centralized logging capture authentication and privilege-elevation events.
- [ ] Physical-console smart-card requirements are validated separately for physical RHEL servers.

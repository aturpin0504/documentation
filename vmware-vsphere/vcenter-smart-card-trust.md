---
layout: default
title: vCenter Smart Card Authentication Trust
parent: VMware vSphere
nav_order: 1
---

# vCenter Smart Card Authentication Trust

Resolve `"Unable to validate the submitted credential"` errors during smart-card authentication to VMware vCenter by adding missing Root and Intermediate CA certificates to both the vSphere Client trust store and `clienttrustCA.pem`.

> **Scope:** VMware vCenter Server Appliance (VCSA) with Smart Card Authentication enabled, using ActivClient, Notepad++, and SSH access to vCenter.  
> **Permissions:** Requires vSphere Administrator access, SSH root/shell access to vCenter, and a smart card with ActivClient to inspect the certification path.

## Procedure

| Step | Action | Details |
|---|---|---|
| **1** | Verify Current | In vSphere Client, navigate to **Administration** > **Single Sign-On** > **Configuration** > **Smart Card Authentication**. |
| **2** | Identify Missing | Open **ActivClient**, check the **Certification Path** of your smart card, and note any missing Root or Intermediate CAs. |
| **3** | Export DER | Export each missing CA as **DER encoded binary X.509 (.CER)**. |
| **4** | Upload to GUI | In the vSphere Client under **Trusted CA Certificates**, click **Add** and upload the exported DER-encoded `.cer` files. |
| **5** | Export Base-64 | Export the same missing certificates again as **Base-64 encoded X.509 (.CER)**. |
| **6** | Convert Line Endings | Open each Base-64 file in Notepad++ and select **Edit** > **EOL Conversion** > **Unix (LF)**. |
| **7** | Append to vCenter | SSH into vCenter, run `shell`, and edit `/usr/lib/vmware-sso/vmware-sts/conf/clienttrustCA.pem` with `vi`. Paste Root CAs first, then Intermediate CAs. |
| **8** | Verify | Run `keytool -printcert -file /usr/lib/vmware-sso/vmware-sts/conf/clienttrustCA.pem | grep -i "owner\|sha1\|issuer:\|valid"`. |
| **9** | Restart Service | Run `service-control --restart sts`. |

---
layout: default
title: AD Domain Join Delegation
parent: Active Directory
nav_order: 4
---

# AD Domain Join Delegation

Delegate Active Directory permissions for a dedicated service account to create computer objects in a target container or OU, and update the corresponding MECM imaging Task Sequence.

> **Scope:** Windows Active Directory environments using **Active Directory Users and Computers** (`dsa.msc`), TeamPass, and MECM Task Sequences.  
> **Note:** For Linux/RHEL-specific AD join delegation (including `msDS-SupportedEncryptionTypes` and OS attributes), see the [RHEL Active Directory Integration]({{ '/rhel/active-directory/' | relative_url }}) runbook.

## Procedure

| Step | Phase | Action to be Taken |
|---|---|---|
| **1** | Prerequisite | Create the dedicated service account in Active Directory. |
| **2** | Prerequisite | Immediately record the service account credentials in **TeamPass**. |
| **3** | Delegation | Open the **Active Directory Users and Computers** snap-in (`dsa.msc`). |
| **4** | Delegation | Right-click the container under which you want computers added, and select **Delegate Control**. |
| **5** | Delegation | Click **Next**. |
| **6** | Delegation | Click **Add**, add the newly created service account, and click **Next**. |
| **7** | Delegation | Select **Create a custom task to delegate** and click **Next**. |
| **8** | Delegation | Select **Only the following objects in the folder**, check **Computer objects**, check **Create selected objects in this folder**, and click **Next**. |
| **9** | Delegation | Check **Create all child objects** and click **Next**. |
| **10** | Delegation | Click **Finish**. |
| **11** | MECM Update | Open the MECM Console, edit the target imaging Task Sequence, navigate to the **Join Domain** step, and update it with the new service account credentials from TeamPass. |

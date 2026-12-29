---
layout: default
title: Block Internet via Loopback Proxy
parent: Group Policy
nav_order: 1
---

# Forest GPO: Block Internet via Loopback Proxy

Restrict outbound browser traffic on target servers by configuring a local loopback proxy through Group Policy Preferences.

> **Scope:** Windows systems targeted by Group Policy Preferences (`User Configuration\Preferences\Windows Settings\Registry`), such as Certificate Authority (CA) servers.

## Overview

This policy redirects outbound HTTP and HTTPS browser traffic to a non-existent local proxy (`127.0.0.1:80`) while allowing internal/intranet traffic to bypass the proxy.

## Registry Configuration

Configure the following settings under **User Configuration** > **Preferences** > **Windows Settings** > **Registry**:

| Registry Value Name | Value Type | Value Data | Purpose |
|---|---|---|---|
| `ProxyEnable` | `REG_DWORD` | `1` | Enables the proxy redirect. |
| `ProxyServer` | `REG_SZ` | `127.0.0.1:80` | Routes browser traffic to a non-existent local proxy. |
| `ProxyOverride` | `REG_SZ` | `<local>` | Bypasses the block for internal/intranet traffic only. |

{: .warning }
> **Operational impact:** Outbound HTTP/HTTPS browser traffic fails while this policy is applied; internal domain services and Active Directory traffic remain operational.

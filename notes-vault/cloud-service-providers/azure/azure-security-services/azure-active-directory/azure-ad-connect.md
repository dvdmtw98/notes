---
title: Azure AD Connect
aliases:
  - Entra Connect
tags:
  - active-directory
  - cloud
  - azure
date: 2024-01-28 14:15:56 -0600
updated: 2026-12-20 23:38:29 +0530
---

### Entra Connect
Entra Connect Sync (formerly Azure AD Connect) is a hybrid identity synchronization solution used to integrate on-premises [[microsoft-active-directory|Active Directory Domain Services (AD DS)]] with Microsoft Entra ID.  
Entra Connect Sync has to be installed on a domain-joined Windows Server.  
The service primarily synchronizes on-premises identities (users, groups, contacts and supported attributes) to their corresponding cloud identities in Entra ID.  
The synchronization direction is primarily from on-premises AD to Entra ID.  
However, writeback is supported for some attributes like password.  

### Entra Sync
There is also a newer, lightweight synchronization solution called **Entra Cloud Sync**.  
Cloud Sync requires a lightweight agent installed on an on-premises Windows Server but the main synchronization, configuration and orchestration are managed through on the cloud.  
It also supports additional cloud-to-on-premises provisioning for users and groups.  

### Authentication Types

#### Cloud-based/ Password Hash
Uses Password Hash  
For on-prem identities the hash of the hash is stored in AAD  
No on-prem component is involved

#### Pass-through  
Authentication request is sent to AAD from where it is sent to on-prem AD  
The result of the authentication is then sent back to AAD  
The actual authentication is performed by on-prem AD

#### Federated    
The Federation service creates a SAML token which is passed to AAD  
AAD in turn creates a access and refresh token which is used by the service

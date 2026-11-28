---
title: Kerberos
tags:
  - security
  - windows
  - active-directory
  - index
date: 2026-11-17 22:30:31 +0530
updated: 2026-11-24 16:39:11 +0530
---

### Kerberos
Kerberos is an *authentication key agreement* protocol.  
It allows two entities to establish a *shared secret key* securely, starting from an insecure communication channel.  

Kerberos is based on symmetric key cryptography (SKC).  
Entities rely on a centralized server called *KDC* (Key Distribution Center).  
KDC knows long term secret keys for all the entities involved in the communication.  
Using the long term secret keys its possible for KDC to generate *ephemeral session keys* that allow clients to authenticate with services.  
Ephemeral here means an key that is only valid for the length of the session.  
As soon as the session ends the key is destroyed.  

Kerberos is built on top of the *Needham-Schroder Symmetric Key Protocol*.  

[Needham–Schroeder Protocol - Wikipedia](https://en.wikipedia.org/wiki/Needham%E2%80%93Schroeder_protocol)  
[RFC 1510 - The Kerberos Network Authentication Service (V5)](https://datatracker.ietf.org/doc/html/rfc1510)

```
1) AS-REQ (Client -> KDC/AS)
   - Timestamp 🔑 Client key

2) AS-REP (KDC/AS -> Client)
   - TGT 🔑 KDC key
   - TGS Session Key 🔑 Client key

------

3) TGS-REQ (Client -> KDC/TGS)
   - TGT 🔑 KDC key
   - Authenticator data 🔑 Client-TGS Session Key

4) TGS-REP (KDC/TGS -> Client)
   - ST 🔑 Service key
   - Service Session key 🔑 Client-TGS Session Key

------

5) AP-REQ (Client -> Service)
   - ST 🔑 Service key
   - Authenticator data 🔑 Client-Service Session key 

6) AP-REP (Service -> Client)
   - Timestamp 🔑 Client-Service Session key
```

### Table of Content

- [[kerberos-components|Kerberos Components]]
- [[kerberos-messages|Kerberos Messages]]

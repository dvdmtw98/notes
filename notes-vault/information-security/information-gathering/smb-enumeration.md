---
title: SMB Enumeration
tags:
  - security
  - enumeration
  - smb
date: 2024-01-28 14:15:56 -0600
updated: 2026-12-13 22:26:29 +0530
---

#### SMB Access

```bash
# List SMB Shares
smbclient -L //<ip-address>
# Connect to SMB Share
smbclient //<ip-address>/<share-name>

# Recursively Download Share Content
smbget -R smb:/<ip-address>/anonymous
```

#### SMB Enumeration

```bash
# Enumerate SMB 
enum4linux -a <ip-address>
enum4linux -U -o <ip-address>

# Nmap SMB Scripts
nmap -p 445 --script=smb-enum-shares,smb-enum-users <ip-address>

# SMB Version (Metasploit)
auxiliary/scanner/smb/smb_version
```
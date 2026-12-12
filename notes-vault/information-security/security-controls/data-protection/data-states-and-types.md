---
title: Data States & Types
tags:
  - security
  - data
  - access
date: 2024-01-28 14:15:56 -0600
updated: 2026-12-08 00:06:00 +0530
---

### Data Protection
Set of strategies, controls, and tools an organization uses to keep sensitive data away from people who should not have it, and to prevent it from leaking outside the environment.  

### Data States

#### Data at Rest
Data sitting in storage.  

**Protection Strategies**  
Full Disk Encryption: BitLocker (Windows) , FileVault (MacOS)  
Database Encryption: Protects data at the storage level.    
Partition Encryption: Encrypt specific partitions of a hard drive.    
Volume Encryption: Encrypt a set of selected files and directories.  
Record Encryption: Encrypt specific fields within a database record.

Data in Cloud Storage like S3, Blob Storage protects using AES 256.  

[[data-encryption|Data Encryption]]

#### Data in Motion
Data moving across a network.  

**Protection Strategies**  
SSL/TLS: Cryptographic protocol (HTTPS, FTPS, etc.)  
End-to-End Encryption  
IPSec: Protect IP communication by authenticating and encrypting each packet

[[ipsec-protocol-suite|IPsec Protocol Suite]]

#### Data in Use
Data actively being processed.  
The **trickiest** state to protect.  

**Protection Strategies**  
Application Level Encryption  
Access Controls & Secure Enclaves  

### Data Types

#### Personal Identifiable Information (PII)
Any information that can be used to identify an individual.  
e.g.) Names, Addresses, Email addresses, Phone numbers, SSN, Biometric data.  

#### Personal Health Information (PHI)
PII in the healthcare context, it covers anything related to a patients past, present, or future health condition, treatment, or payment.  
Protected by HIPAA in the United States.  

#### Card Holder Data (CHD)
Payment card information protected by PCI DSS, the full card number, the cardholder name, the expiration date, and the security code are all CHD.  

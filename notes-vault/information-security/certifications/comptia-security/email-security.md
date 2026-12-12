---
title: Email Security
tags:
  - security
  - protect
  - protocol
date: 2024-01-28 14:15:56 -0600
updated: 2026-12-09 23:24:08 +0530
---

### Email Message Security

#### S/MIME
Secure/Multipurpose Internet Mail Extensions.  
Uses PKI certificates to sign and encrypt emails.  
Requires each user to have a certificate.  

#### Pretty Good Privacy (PGP)
OpenPGP is the open source implementation of PGP.  
Uses a web of trust model instead of a centralized CA.  
Users sign each others public keys, building a network of trust without needing a commercial CA.  

### Email Authentication

#### Domain Keys Identified Mail (DKIM)
Allows the receiver to check if the email was actually send by the domain it claims to be sent from and if the content was tampered with during transit  
A digital certificate is added in the email header which can verified with the public key stored on the domains DNS records

#### Sender Policy Framework (SPF)
Email authentication method designed to prevent forging sender addresses during email delivery  
When server receives an email it can check the senders IP address against the SPF record of valid IP addresses on the senders domain

#### Domain-based Message Authentication, Reporting & Conformance (DMARC)
An email-validation system designed to detect and prevent email spoofing
DMARC can work with SPF, DKIM or both

### Other Concepts

#### Email Gateway
Server that serves as the entry and exit point for emails  
Connects the sender and receiver over the Internet  
Can be on-premise, cloud-based or hybrid solution

#### Spam Filtering
Process of detecting unwanted and unsolicited emails and preventing them from reaching a users email inbox

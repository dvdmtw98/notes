---
title: Indicators of Compromise
aliases:
  - IoC
tags:
  - security
  - defense
  - adversary
date: 2026-12-12 18:56:29 +0530
updated: 2026-12-12 19:34:59 +0530
---

### Indicators of Compromise (IoC)
A piece of observable evidence found in log data, network traffic, endpoint telemetry, or system artifacts **suggests** a system or network may have been compromised.  
IOCs are **retrospective** forensic evidence.  
IOAs are real-time **behavioral** signals.  

### IoC Types

#### Atomic Indicator
A single, discreet, observable artifact.  
e.g.) IP address, domain name, file hash, URL, email address, file paths.  
[[pyramid-of-pain|Pyramid of Pain]]

#### Behavioral Indicator
Describes patterns of activity.  
e.g.) Sequence of actions, techniques used, etc.  

### Threat Intelligence Sharing

**Structured Threat Information Expression (STIX)**  
A standardized language used to describe IOCs and threat intelligence data.  
Language for sharing IOCs.  

Describes IoC objects as structured JSON.  
The JSON includes the indicator, valid time range, confidence score and related information.  
Related STIX objects area called STIX bundles.  

**Trusted Automated eXchange of Indicator Information (TAXII)**  
The transport mechanism that move that data between organizations and platforms.  
Delivery service (Protocol) used for sharing IOCs.  

### Information Sharing and Analysis Center (ISAC)
A not-for-profit group set up to share sector-specific threat intelligence and security best practices amongst its members.  

Critical Infrastructure (ICS, SCADA, Embedded Systems)  
Government (State, Local, Tribal and Territorial Government)  
Healthcare (Patient Records)  
Financial (Prevent frauds and Extortion)  
Aviation (Fraud, Terrorism, Service Disruptions, and Unsafe Operations)

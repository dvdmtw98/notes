---
title: Cyber Threat Intelligence
aliases:
  - CTI
tags:
  - security
  - threat
  - intelligence
date: 2024-01-28 14:15:56 -0600
updated: 2026-12-12 19:49:15 +0530
---

### Security Intelligence
The process where data is generated and is then collected, processed, analyzed, and disseminated to provide insights into the security stats of information systems.  
e.g. Reviewing Application, IDS/IPS, Firewall logs.

### Cyber Threat Intelligence
Investigation, collection, analysis, and dissemination of information about emerging threats and threat sources to provide data about the external threat landscape.  

Evidence based knowledge about adversaries.  
Includes indicators, tactics, motivations, & actionable insights about adversaries.

**Narrative Report**   
Report generated based on the analysis performed by a analyst.  
Useful at strategic level. Big picture overview of threats. 

**Data Feed**  
List of known bad indicators.  
Provides us with tactical level information. Can be monitored using security tools.  
e.g. IOCs, Domain Names, IP Addresses, Hashes

### CTI Properties

**Timeliness**  
Ensures an intelligence source is up-to-date.  

**Relevancy**  
Ensuring a intelligence source matches its intended use case.  

**Accuracy**  
Ensuring an intelligence source produces effective results.  

**Confidence Level**  
Ensuring an intelligence source produces qualified statements about reliability.  
e.g. Admiralty Scale (Source - A to F, Information Content - 1 to 6)

### CTI Types

#### Closed-Source
Data derived from the providers own research and analysis efforts.  
This could include data from honeynets that they operate, information mined from their customers systems.  
Generally higher confidence and contains more context.  
e.g. Mandiant, Recorded Future  

#### Open-Source
Data that’s available without subscription, which may include threat feeds, reputation lists, and malware signature databases.  
Free by generally lower confidence.  
e.g. US-CERT, UK NCSC, AT&T Security (OTX), MISP, Spamhaus, VirusTotal  

### Threat Intelligence Platform (TIP)

#### MISP
The leading open-source threat intelligence platform (TIP) that can be run in a local environment or connected to public MISP instances maintained by the security community.  

![[misp-workflow.png|640]]

#### OpenCTI
A newer open-source IP with a strong focus on structured, graph-based threat intelligence.  

---
title: Cyber Threat Intel Lifecycle
tags:
  - security
  - threat
  - adversary
date: 2026-12-12 18:59:37 +0530
updated: 2026-12-12 19:17:47 +0530
---

### Cyber Threat Intel (CTI) Lifecycle

![[cti-lifecycle.png|360]]

#### Planning & Direction (Requirements)
Deciding the objectives and **goals** of the threat intel gathering effort.  
e.g. Systems to be protected, source of data and intel to use, tools and resources required, etc.

#### Collection
Gather the required data from different sources.  
SIEM is used to store the collected data.  

#### Processing
Data collected from different sources use different structures and are not correlated. Normalize the data for later analysis.  

#### Analysis
Derive insights from the information based on the use cases decided during  the planning phase.  
Due to the large volume of data may utilize automated analysis, AI and ML.  
e.g. Defining action plan to avert an attack, strengthening security controls, etc.

#### Dissemination
Publishing information produced by analysts to consumers who need to act on the insights developed.  
Different organizational stakeholders will consume the intelligence in different ways.

**Strategic Intel**  
High-level intel that looks into the organizations threat landscape.  
Information that is useful on the timescale of weeks, and months.  
Often presented as a report to executives or a PPT presented to a large group.

**Operational Intel**  
Looks into the day-to-day priority of managers and specialist.  
Often put out in the form of a checklist.  

**Tactical Intel**  
Real-time decisions made by staff as they encounter different alerts.  
e.g. Alerts/Incidents that are generated when working in a SOC.  

#### Feedback
Use the feedback provided by the various stakeholders to improve the collection, analysis, and dissemination of information by reviewing current inputs and outputs.  

**Lessons Learned**: What went wrong and how can it be improved.  
**Measurable Success**: Metrics for success/failure.  
**Evolving Threat Landscape**: Shifting collection based on current landscape.  

---
title: Data Loss Prevention (DLP)
tags:
  - cloud
  - security
date: 2024-01-28 14:15:56 -0600
updated: 2026-12-09 23:42:03 +0530
---

A category of tools and policies designed to detect and prevent sensitive data from being accessed or transmitted in unauthorized ways.  

### Components

#### Policy Server
Brain of the DLP solution, it holds all the classification rules, the data handling policies, and it generates reports and alerts when policy violations occurs.  

#### Endpoint Agents
Runs on user machines and enforces policy even when the device is off the corporate network.  
Can block USB transfers, prevent sensitive data from being printed, etc.  

#### Network Agents
Sit at the network perimeter and inspect traffic flowing in and out.  

### Data Recognition

#### Pattern Matching
Uses regular expressions to find patterns that look like sensitive data.  

#### Classification Labels
If documents were tagged with a sensitivity label, like Confidential or Restricted, DLP can enforce handling rules based on the label.  

[[data-classification|Data Classification]]

### Types

#### Endpoint DLP
Software that monitors the data in use on a computer.  
Can stop malicious activities or alert an administrator of the occurrence.

#### Network DLP
Software or hardware-based system that is installed on the perimeter of the network.  
Used to monitor detect data in-transit.  

#### Storage DLP
Software installed on servers in the data centers to protect data at rest.  

#### Cloud DLP
Cloud SaaS that protects the data being stored in the cloud.  


# Project 6: Design and Implement a Custom SIEM Dashboard

## Overview
This project focuses on designing and implementing
custom security monitoring dashboards using Elastic.

The objective was to centralize security events,
visualize suspicious activities and improve the
visibility of potential security threats.

## Objectives
- Configure centralized security monitoring.
- Collect and analyse security logs.
- Monitor authentication activities.
- Identify privilege-related events.
- Investigate simulated data-exfiltration activity.
- Build custom SIEM dashboards.

## Tools & Technologies
- Elasticsearch
- Kibana
- Elastic Agent
- Windows Event Logs
- KQL
- PowerShell
- Security Monitoring Dashboards

## Implementation

### 1. Log Collection
Collected and integrated relevant security events
into the Elastic environment.

### 2. Brute-Force Monitoring
Monitored authentication failures and suspicious
login activity to identify potential brute-force attempts.

### 3. Privilege Escalation Monitoring
Investigated privilege-related activities and
monitored relevant security events.

### 4. Data Exfiltration Monitoring
Performed a simulated HTTP POST activity and
examined Windows Event ID 5156 for evidence
of an allowed outbound network connection.

Note: Event ID 5156 confirmed an allowed connection.
It did not independently establish successful
payload transfer or confirmed data exfiltration.

### 5. Dashboard Development
Created visualizations to monitor:

- Authentication and brute-force activity.
- Privilege-related events.
- Simulated data-exfiltration indicators.
- Overall security events and suspicious activities.

## Key Learning Outcomes
- Practical experience with Elastic dashboards.
- Understanding centralized log monitoring.
- Improved security event visualization.
- Experience analysing Windows security events.
- Understanding network connection monitoring.
- Improved SIEM investigation capabilities.

## Conclusion
This project provided hands-on experience in
security monitoring, SIEM dashboard development
and investigation of suspicious security activities.

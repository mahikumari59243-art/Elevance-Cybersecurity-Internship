# Project 5: Linux Log Analysis and Security Investigation

## Overview
This project focuses on analysing Linux system logs
to identify suspicious activities, authentication failures
and potential security-related events.

The project demonstrates how Linux logs can be used
for monitoring, troubleshooting and security investigations.

## Objectives
- Understand Linux logging mechanisms.
- Investigate authentication-related events.
- Identify failed login attempts.
- Analyse application and system logs.
- Use Linux commands for log investigation.

## Tools & Technologies
- Linux
- Terminal
- grep
- cat
- less
- tail
- Authentication Logs (auth.log)

## Implementation

### 1. Log Examination
Examined Linux log files to understand system
and authentication activities.

### 2. Authentication Investigation
Analysed authentication logs to identify
failed login attempts and suspicious entries.

### 3. Log Filtering

Used grep to search for specific patterns.

Example:

```bash
grep -i "failed" auth.log

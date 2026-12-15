# windows-security-log-analysis
Beginner SOC Analyst Project - Windows Security Event Log Investigation
# Windows Security Log Analysis

## Project Overview
This project demonstrates practical Windows Security Event Log investigation using Windows Event Viewer.

## Objectives
- Identify failed login attempts.
- Investigate successful login events.
- Correlate authentication events.
- Detect suspicious login patterns.
- Document security findings.

## Tools Used
- Windows Event Viewer
- Windows Security Logs
- GitHub

## Investigations
1. Failed Login Analysis (Event ID 4625)
2. Authentication Correlation
3. Successful Login Analysis (Event ID 4624)

## Project Structure
- evidence/: Investigation screenshots.
- reports/: Investigation reports.

## Author
Beginner SOC Analyst Portfolio Project

## Investigation Findings

### 1. Failed Login Attempts – Event ID 4625

Two failed login events were identified.

- Date: 14-12-2026
- First failed attempt: 23:45:11
- Second failed attempt: 23:55:53
- Target Account: Kowsic
- Logon Type: 2 (Interactive)
- Failure Reason: Unknown user name or bad password
- Source Network Address: 127.0.0.1

### 2. Successful Logon Events – Event ID 4624

Successful audit events were identified.

- First event: 23:45:05
- Second event: 23:55:47
- Logon Type: 5 (Service)
- Account: SYSTEM

Note: These are service logon events, not confirmed successful interactive logins by Kowsic.

### 3. Investigation Conclusion

The investigation identified two failed interactive login attempts for the Kowsic account.

The successful events were service logons under the SYSTEM account. They cannot be directly correlated with the failed attempts.

### 4. Tools Used

- Windows Event Viewer
- Windows Security Logs
- GitHub

### Investigation Report

[View Windows Security Log Analysis Report](reports/Windows_Security_Log_Analysis_Report.pdf)
### 5. Evidence

Screenshots are available in the evidence folder.

Detailed investigation report is available in the reports folder.

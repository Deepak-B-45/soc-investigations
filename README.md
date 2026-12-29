# SOC Investigation Practice – Wazuh SIEM Home Lab

## Project Overview
This project demonstrates hands-on SOC investigation practice using Wazuh SIEM in a home lab environment. It focuses on reviewing security alerts, analysing suspicious activity, identifying indicators of compromise (IOCs), and documenting investigation findings.

## Lab Environment
- Wazuh SIEM installed on Ubuntu VM
- Windows 11 endpoint
- Linux endpoint
- VMware virtualisation environment

## Tools Used
- Wazuh SIEM
- Ubuntu Linux
- Windows 11
- Linux
- Wireshark
- Nmap
- hping3
- Sysmon

## SOC Investigation Scenarios
The following eight scenarios were investigated and documented:

1. RDP Brute-Force Activity
2. SSH Brute-Force Activity
3. SYN Flood (DoS) Activity
4. Suspicious PowerShell Activity
5. Suspicious File Drop
6. Network Port Scanning
7. Web Server Attack Log Analysis
8. Phishing Email Header Analysis

## Investigation Methodology
Each investigation report follows this structure:

- Alert identification
- Investigation and analysis
- Indicators of Compromise (IOCs)
- Investigation verdict
- Recommended action

## Evidence

Screenshots of the Wazuh dashboard, authentication events, and security alerts captured during the lab:

1. [Wazuh Dashboard](01-Wazuh-Dashboard.png.png)
2. [Windows Failed Login – Event ID 4625](02-Failed-Login-4625.png.png)
3. [Ubuntu SSH Failed Login Logs](03-SSH-Failed-Login-Logs.webp.png)
4. [Wazuh Security Events Overview](04-Wazuh-Security-Events-Overview.webp.png)
5. [Wazuh Failed Login Detection – Rule ID 60122](05-Failed-Login-Detection-60122.webp.png)

## Learning Outcomes
- Security event monitoring
- Alert investigation and analysis
- Windows and Linux authentication log analysis
- Understanding common attack techniques
- IOC identification
- SOC investigation documentation

## Disclaimer
All activities were performed for educational purposes in a controlled lab environment.

# Port Scan Detection & Investigation

**Date:** 28 Dec 2026
**Analyst:** Deepak B
**Environment:** Wazuh 4.7 home lab

## Alert
- Source: Kali terminal (nmap output)
- Source IP: 10.178.90.195
- Target: 10.178.90.122
- Scan Range: Ports 1-1024
- Scan Type: SYN (TCP)

## Investigation
- Ran nmap -sS -p 1-1024 against target
- Identified open/closed/filtered ports
- Windows Firewall filtered most ports (expected)
- Scan pattern consistent with reconnaissance phase

## IOCs
| Type | Value |
|---|---|
| Source IP | 10.178.90.195 |
| Target | 10.178.90.122 |
| Ports Scanned | 1-1024 |
| Scan Type | SYN (half-open) |
| Open Ports | [list from nmap output] |

## Verdict
**True Positive** — Port scan / reconnaissance activity detected.

## Action Taken
- Would block source IP after threshold exceeded
- Would enable SYN rate limiting
- Would correlate with other scan activity from same IP

## Lessons
- Port scans are the first step in most attack chains
- SYN scans avoid triggering IDS on the target
- Correlating multiple scans from same IP is key   

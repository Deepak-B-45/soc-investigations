# Suspicious PowerShell Execution Detection

**Date:** 28 Dec 2026
**Analyst:** Deepak B
**Environment:** Wazuh 4.7 home lab

## Alert
- Source: Windows Application/Security Log
- Process: powershell.exe
- Flags: -nop (no profile), -c (command)
- Command: IEX + DownloadString (download cradle)

## Investigation
- Executed encoded PowerShell download cradle on target
- Command pattern: Invoke-Expression + WebClient.DownloadString
- This is a common initial access technique (MITRE T1059.001)
- Error generated (no real server) but process creation was logged

## IOCs
| Type | Value |
|---|---|
| Process | powershell.exe |
| Flags | -nop -c |
| Pattern | IEX + DownloadString |
| URL | http://1.2.3.4/x.ps1 |
| MITRE | T1059.001 (PowerShell) |

## Verdict
**True Positive** — Suspicious PowerShell download cradle detected.

## Action Taken
- Would block outbound HTTP to untrusted IPs
- Would enable PowerShell constrained language mode

## Lessons
- Download cradles are the #1 initial access vector in APTs
- -nop -w hidden flags are strong indicators of malicious intent   

# Malicious File Drop Detection

**Date:** 28 Dec 2026
**Analyst:** Deepak B
**Environment:** Wazuh 4.7 home lab

## Alert
- Source: Windows File System
- File Created: C:\Users\Public\invoice.exe
- Source: C:\Windows\System32\calc.exe (renamed)
- Location: User-writable directory (Public)

## Investigation
- Copied calc.exe as "invoice.exe" to C:\Users\Public\
- This simulates a common malware delivery technique
- Executable dropped in a public, user-writable directory
- File name suggests social engineering (invoice theme)

## IOCs
| Type | Value |
|---|---|
| Dropped File | C:\Users\Public\invoice.exe |
| Source | C:\Windows\System32\calc.exe |
| Directory | C:\Users\Public\ (user-writable) |
| Technique | Social engineering file drop |

## Verdict
**True Positive** — Suspicious executable dropped in public directory.

## Action Taken
- Would quarantine the file
- Would check for execution (Event 4688)
- Would review email gateway for phishing attachment

## Lessons
- C:\Users\Public is a common malware staging location
- Renaming system binaries is a basic obfuscation technique   

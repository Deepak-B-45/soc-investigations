# SYN Flood (DoS) Detection & Investigation

**Date:** 28 Dec 2026
**Analyst:** Deepak B
**Environment:** Wazuh 4.7 home lab

## Alert
- Source: Kali terminal (hping3 output)
- Source IP: 10.178.90.195
- Target: 10.178.90.122:3389
- Attack Type: SYN flood

## Investigation
- Ran hping3 -S --flood -p 3389 against target
- Observed continuous SYN packets at maximum rate
- Target RDP service would experience connection exhaustion
- Stopped after 10 seconds

## IOCs
| Type | Value |
|---|---|
| Source IP | 10.178.90.195 |
| Target Port | 3389 (RDP) |
| Attack Type | SYN Flood |
| Duration | 10 seconds |

## Verdict
**True Positive** — DoS (SYN flood) attack simulated.

## Action Taken
- Stopped attack (Ctrl+C)
- Would enable SYN cookies / rate limiting at firewall

## Lessons
- SYN floods exhaust the half-open connection table
- RDP is a common target due to remote access   

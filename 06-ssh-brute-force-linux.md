# SSH Brute-Force on Linux Detection

**Date:** 29 Dec 2026
**Analyst:** Deepak B
**Environment:** Wazuh 4.7 home lab (Ubuntu VM)

## Alert
- Source: Ubuntu auth.log
- Source IP: 10.178.90.195
- Target: 10.178.90.113
- Target Account: root
- Failed Attempts: 287

## Investigation
- Ran hydra brute-force against SSH on Wazuh Manager
- Multiple failed SSH authentication attempts from single source IP
- All targeting "root" account
- No successful login during the window

## IOCs
| Type | Value |
|---|---|
| Source IP | 10.178.90.195 |
| Target | 10.178.90.113 |
| Service | SSH (port 22) |
| Target Account | root |
| Failed Attempts | 287 |

## Verdict
**True Positive** — SSH brute-force attack detected.

## Action Taken
- Would block source IP via iptables
- Would enable fail2ban for auto-blocking
- Would disable root SSH login (PermitRootLogin no)

## Lessons
- SSH brute-force is the #1 attack on Linux servers
- fail2ban should be standard on any exposed SSH service   

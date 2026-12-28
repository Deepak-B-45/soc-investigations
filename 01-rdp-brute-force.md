# RDP Brute-Force Detection & Investigation

**Date:** 28 Dec 2026
**Analyst:** Deepak B
**Environment:** Wazuh 4.7 home lab (isolated WiFi network)

## Alert
- Source: Windows Security Log (Event ID 4625)
- Source IP: 10.178.90.195
- Target: 10.178.90.122
- Target Account: administrator
- Failed Attempts: 16
- Time Window: 14:12:35

## Investigation
- Wazuh Discover filtered for eventID:4625
- Observed 16 failed logon attempts from single source IP
- All targeting "administrator" account via RDP (port 3389)
- No successful logon during the window
- Cross-referenced source IP — maps to Kali attacker machine

## IOCs
| Type | Value |
|---|---|
| Source IP | [Kali IP] |
| Target | [Windows IP] |
| Target Account | administrator |
| Protocol | RDP (3389) |
| Failed Attempts | 16 |

## Verdict
**True Positive** — RDP brute-force attack detected.

## Action Taken
- Blocked source IP at Windows Firewall
- Would escalate to L2 for account lockout policy review

## Lessons
- Wazuh correctly aggregated multiple 4625 events
- Default threshold could be tightened for high-security environments   

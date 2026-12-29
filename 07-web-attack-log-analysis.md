# Web Server Attack Log Analysis

**Date:** 29 Dec 2026
**Analyst:** Deepak B
**Environment:** Wazuh 4.7 home lab (Nginx on Ubuntu)

## Alert
- Source: Nginx access.log
- Source IP: 10.0.0.4
- Multiple attack vectors in 4 seconds

## Investigation
- Reviewed Nginx access.log for attack patterns
- Path traversal attempt: GET /../../etc/passwd (404)
- Admin panel probing: GET /admin (403)
- WordPress brute-force: POST /wp-login.php (401)
- Web shell check: GET /shell.php (404)
- All 4 requests from same source IP within 4 seconds

## IOCs
| Type | Value |
|---|---|
| Source IP | 10.0.0.4 |
| Attack 1 | Path traversal (/../../etc/passwd) |
| Attack 2 | Admin probe (/admin) |
| Attack 3 | WordPress brute-force (/wp-login.php) |
| Attack 4 | Web shell check (/shell.php) |
| Time Window | 4 seconds |

## Verdict
**True Positive** — Multi-vector web attack reconnaissance.

## Action Taken
- Would block source IP at firewall
- Would enable fail2ban for repeated 401/403 responses
- Would review web app for path traversal vulnerability

## Lessons
- Attackers often test multiple vectors in rapid succession
- A single IP hitting /etc/passwd, /admin, /wp-login.php, /shell.php is 100% malicious
- Nginx logs are the first line of defense for web attacks   

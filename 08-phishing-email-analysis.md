# Phishing Email Header Analysis

**Date:** 29 Dec 2026
**Analyst:** Deepak B
**Environment:** Manual analysis (Gmail headers)

## Email Details
- From: Gautam Kumawat <support@hackingflix.com>
- Reply-To: support@hackingflix.com
- Subject: 💵 ₹3,00,000 Credited to Your Account
- SPF: PASS (IP 192.254.118.25)
- DKIM: PASS (domain: hackingflix.com)
- DMARC: PASS
- Sender IP: 192.254.118.25

## Findings
- SPF/DKIM/DMARC all PASS — email was genuinely sent from hackingflix.com's own servers
- However, the sender domain (hackingflix.com) is a known scam/phishing site
- Subject line uses classic financial lure ("₹3,00,000 Credited")
- No legitimate business reason for unsolicited credit notification
- Authentication passing only confirms the email came from hackingflix.com, NOT that it is legitimate

## IOCs
| Type | Value |
|---|---|
| Sender IP | 192.254.118.25 |
| Sender Domain | hackingflix.com |
| Sender Name | Gautam Kumawat |
| Subject Pattern | Financial lure (₹3,00,000 Credited) |
| SPF | PASS |
| DKIM | PASS |
| DMARC | PASS |

## Verdict
**True Positive** — Scam/phishing email. Authentication passes because attacker controls their own domain, but content and sender are malicious.

## Action Taken
- Would block sender domain (hackingflix.com) at email gateway
- Would add sender IP to blocklist
- Would alert users about this specific scam pattern

## Lessons
- SPF/DKIM/DMARC passing does NOT mean an email is safe
- Attackers register their own domains, so authentication always passes
- Content analysis (subject, sender reputation, urgency) is just as important as header checks
- "Money credited" lures are one of the top phishing patterns in India   

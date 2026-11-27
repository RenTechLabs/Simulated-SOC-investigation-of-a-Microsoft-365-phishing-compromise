# 06 · Final Incident Report

**Case:** MS-SOC-2026-0142 · **Classification:** Account compromise (BEC precursor) · **Severity:** High · **Status:** Contained, eradication in progress

## Executive Summary
On Tuesday morning a MediSure finance employee was phished and entered their Microsoft 365 password on a fake login page. An attacker used the stolen credentials to sign in, hid replies with an inbox rule and sent the same phish to 38 colleagues. The SOC detected the activity through correlated SIEM alerts, validated it within 6 minutes, escalated within 13 minutes and the account was contained 19 minutes after the alert.

## What Happened
| Time | Event |
|---|---|
| 08:17 | Phishing email delivered |
| 08:20 | User clicked link |
| 08:22 | Credentials submitted |
| 08:24 | Attacker sign-in from `203.0.113.45` |
| 08:31 | Inbox rule created to hide replies |
| 08:42 | 38 internal phishing emails sent |
| 09:12 | SIEM alert |
| 09:18 | Tier 1 validation |
| 09:25 | Escalation |
| 09:31 | Account disabled, sessions revoked |

## How It Was Confirmed
Correlation of four sources: message trace, EDR/browser, Entra ID sign-ins and unified audit log. Benign explanations (travel, VPN, user-created rule, legitimate bulk mail) were tested and ruled out. Threat intel corroborated the IP and domain as malicious.

## Actions Taken
Account disabled; sessions revoked; password reset; MFA reset; phish purged org-wide; domain/IP/URL blocked; malicious rule removed.

## Outstanding Actions
- Full OAuth consent and delegate review
- MailItemsAccessed review to determine data exposure
- Follow-up on 38 recipients
- 30-day monitoring

## Evidence Gaps / Uncertainty
- Data exfiltration not yet confirmed or ruled out.
- Unknown whether any secondary user entered credentials.
- MFA bypass method not yet determined (single-factor path vs. token theft).

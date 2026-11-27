# 01 · SOC Case Ticket

| Field | Value |
|---|---|
| Case ID | MS-SOC-2026-0142 *(simulated)* |
| Title | Suspected M365 account compromise: finance user |
| Opened | Tuesday 09:12 (SIEM correlated alert) |
| Analyst | Tier 1: Shenee |
| Affected user | `j.finance@medisure.example` *(fictional)* |
| Department | Finance (high-value identity group) |
| Initial severity | Medium → **raised to High** after triage |
| Status | Escalated to Tier 2 / IR, contained |

## Triggering Alerts
1. Sign-in from unfamiliar geolocation
2. Multiple failed sign-ins followed by success
3. Suspicious inbox rule created
4. Anomalous internal email volume from single sender

## Initial Hypothesis (Day 1)
> The user *may* have been phished and the account *may* be in use by an unauthorised party. This is a hypothesis to be tested, not a verdict. Benign explanations (travel, VPN egress, user-created rule) must be ruled out first.

## Investigation Plan
1. Pull 7-day sign-in history for the user (IP, location, device, app, MFA result).
2. Review unified audit log for mailbox rules, forwarding, delegates, OAuth consents.
3. Run message trace: inbound email at ~08:17 and outbound from the user after 08:24.
4. Check EDR/browser telemetry for the link click and any downloads.
5. Enrich source IP and URL/domain with threat intelligence.
6. Build timeline → validate → escalate.

## Work Log
| Time | Action |
|---|---|
| 09:12 | Alert received, case opened |
| 09:14 | Sign-in logs reviewed: unfamiliar IP `203.0.113.45` |
| 09:16 | Inbox rule found in audit log (08:31) |
| 09:18 | Message trace confirms outbound phish burst (08:42). Behaviour validated as suspicious |
| 09:25 | Escalated to Tier 2 / IR / Identity / Email admins |
| 09:31 | Identity team disabled account and revoked sessions |

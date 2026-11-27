# 02 · Initial Alert Triage Record

## Alert Summary
| # | Alert | Time | Source | Initial Read |
|---|---|---|---|---|
| A1 | Sign-in from unfamiliar location | 08:24 | Entra ID | Unusual: IP and country never seen for this user |
| A2 | Failed → successful authentication | 08:23–08:24 | Entra ID | Consistent with an attacker testing stolen credentials |
| A3 | New inbox rule (move/delete replies) | 08:31 | Unified audit log | High-risk: typical BEC concealment |
| A4 | Burst of internal emails from one sender | 08:42 | Message trace | Possible internal phishing propagation |

## Triage Questions
| Question | Finding |
|---|---|
| Who? | Finance user, high-value identity group |
| When? | Business hours, within 7 min of a phishing email being delivered |
| Where from? | `203.0.113.45`, foreign geolocation, no history for user |
| Normal pattern? | User normally signs in from Lakeland office IP / corporate VPN only |
| Mailbox changes? | Yes: new rule 7 minutes after suspicious login |
| Other users affected? | Yes: internal recipients of 08:42 emails |

## Severity Drivers
**Increases severity**
- High-value finance account
- Multiple independent alerts correlate on the same user within 25 minutes
- Mailbox concealment rule (attacker intent to hide activity)
- Active spread to other staff

**Reduces severity**
- No evidence (yet) of data exfiltration or payment-fraud emails
- Detected within ~1 hour

## Triage Decision
☐ Close (false positive) ☐ Monitor ☑ **Escalate**

**Severity: High.** Correlated identity + mailbox + email evidence on a high-value account with active internal propagation. Risk is increasing, so escalation is required without waiting for full investigation.

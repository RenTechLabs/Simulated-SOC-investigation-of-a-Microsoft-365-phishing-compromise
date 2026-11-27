# 07 · Lessons Learned

## Why the Phish Succeeded
- Look-alike sender domain passed casual inspection; external-sender banner was easy to miss.
- Finance-themed lure ("invoice/payment") matched the user's normal work.
- The cloned M365 login page looked legitimate.

## Were MFA Controls Sufficient?
No. The attacker signed in through a path that did not enforce MFA (or captured the session in a manner MFA didn't stop). Recommendations:
- Enforce MFA for all users via Conditional Access, block legacy authentication.
- Move high-value groups (finance) to **phishing-resistant MFA** (FIDO2 / Windows Hello / number-matching at minimum).
- Require compliant/known devices for finance users.

## Detection & Response Speed
| Metric | Value | Assessment |
|---|---|---|
| Compromise → detection | 48 min | Too slow; attacker had time to propagate |
| Alert → validation | 6 min | Good |
| Alert → containment | 19 min | Good |

Biggest gain: detect earlier, at the 08:24 risky sign-in or the 08:31 inbox rule, not at the 08:42 propagation.

## Detection Improvements
- Real-time alert on **inbox rules that delete/move/mark-read** or target keywords like "invoice", "payment", "phish".
- Alert on **new sign-in from new country + new device** for high-value groups.
- Alert on **newly registered domains** in clicked URLs.

## SOAR / Automation Opportunities
1. On high-risk sign-in + new inbox rule for the same user within 30 min → auto-revoke sessions and require password reset.
2. Auto-search and purge copies of a confirmed phish across all mailboxes.
3. Auto-enrich IPs/domains with TI and attach results to the case.
4. Auto-notify recipients of internal phish with a warning.

## Personal Takeaways
- Correlation is what turned four "maybe" alerts into one confirmed incident.
- Writing the escalation note so Tier 2 could act without re-investigating was as important as finding the evidence.

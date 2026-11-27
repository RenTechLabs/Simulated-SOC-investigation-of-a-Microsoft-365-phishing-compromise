# 03 · Investigation, Threat-Intel Enrichment & Validation

## Evidence Collection & Correlation
| Source | What was checked | Finding | Confirmed? |
|---|---|---|---|
| Email security / message trace | Inbound mail at 08:17 | Email from look-alike sender with link to `login-m365-secure[.]example` | ✅ |
| EDR / browser | User activity 08:15–08:30 | Browser visited phishing URL at 08:20; form POST at 08:22; no file download | ✅ |
| Entra ID sign-in logs | 7-day history | 3 failures then success from `203.0.113.45` at 08:24; new device/browser; legacy/single-factor auth path | ✅ |
| Unified audit log | Mailbox operations | `New-InboxRule` at 08:31: move messages containing "invoice", "payment", "phish" to RSS Feeds and mark read | ✅ |
| Message trace (outbound) | Sent items after 08:24 | 38 internal emails at 08:42 with same phishing link | ✅ |
| VPN / DNS | Corporate access | No VPN session from `203.0.113.45`; DNS lookup of phishing domain from user's workstation at 08:20 | ✅ |
| OAuth consents | New app grants | None found at time of review | ⚠️ Pending full review |
| Data access | Mail read/download (MailItemsAccessed) | Not yet confirmed | ⚠️ Unconfirmed |

## Threat-Intelligence Enrichment
| Indicator | Type | Enrichment | Assessment |
|---|---|---|---|
| `203.0.113.45` | IP | Hosting/VPS provider, flagged in abuse feeds for credential stuffing | Malicious |
| `login-m365-secure[.]example` | Domain | Registered < 7 days ago, M365 login page clone, flagged by URL reputation | Malicious |
| Sender `billing@medisure-payments[.]example` | Email | Look-alike domain, fails SPF/DMARC alignment | Malicious |

> Threat intel supported the verdict but did not create it. The verdict rests on internal evidence.

## Alternative Explanations Tested
| Hypothesis | Test | Result |
|---|---|---|
| User is travelling | Checked HR/manager and user's own office sign-in at 08:10 | ❌ User was in the office |
| Legitimate VPN egress | Compared IP to corporate VPN ranges | ❌ Not a corporate IP |
| User created the rule | Rule created from attacker session ID/IP, not user's device | ❌ Attacker-created |
| Legitimate bulk email | Content identical to inbound phish, sent to unrelated staff | ❌ Malicious propagation |

## Verdict
**✅ Confirmed account compromise: True Positive, Severity High.**

**Rationale:** Four independent evidence sources (email, endpoint, identity, mailbox audit) line up in a single causal chain within 25 minutes. Each benign explanation was tested and ruled out.

## Impact Assessment
- **Directly compromised:** 1 finance user account and mailbox
- **Potentially exposed:** 38 internal recipients of the 08:42 phish
- **Data risk:** finance mailbox contents (invoices, payment details), with exposure under review
- **Unknowns:** whether any recipient clicked/entered credentials; whether mail was exfiltrated

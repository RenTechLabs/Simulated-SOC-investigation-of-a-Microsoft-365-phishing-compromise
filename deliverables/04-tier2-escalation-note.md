# 04 · Tier 2 Escalation Note

**To:** Tier 2 / Incident Response
**Cc:** Identity team, Email administrators, SOC manager
**Case:** MS-SOC-2026-0142 · **Severity:** High · **Sent:** 09:25

---

**Summary:** Confirmed M365 account compromise of finance user `j.finance@medisure.example` via credential phishing. Attacker is actively using the mailbox to phish internal staff.

**Evidence**
- 08:17 phishing email delivered; user clicked at 08:20 and submitted credentials at 08:22 (EDR/browser).
- 08:24 successful sign-in from `203.0.113.45` (foreign, VPS, flagged in TI) after 3 failures.
- 08:31 attacker-created inbox rule hiding replies containing "invoice/payment/phish".
- 08:42 38 internal emails sent from the account containing the same phishing link.

**Risk:** Ongoing attacker access to a finance mailbox, likely BEC/payment-fraud intent, and spread to 38 internal users.

**Requested immediate actions**
1. Identity: disable account, revoke all sessions/refresh tokens, reset password, review MFA methods.
2. Email admins: purge the phishing email (inbound and the 08:42 internal batch) from all mailboxes; block sender domain and URL.
3. Network/Security: block `203.0.113.45` and `login-m365-secure[.]example`.
4. IR: check the 38 recipients for clicks and sign-ins; review OAuth consents and MailItemsAccessed.

**Already done:** case opened, evidence preserved (exports attached), timeline built.

**Open questions:** data exfiltration extent; whether any recipient entered credentials.

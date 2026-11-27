# 05 · Containment, Eradication & Recovery Checklist

## Containment (stop the damage)
- [x] Disable user account (09:31)
- [x] Revoke all sessions and refresh tokens (09:31)
- [x] Reset password
- [x] Remove attacker-registered MFA methods; require MFA re-registration
- [x] Purge inbound phishing email and internal 08:42 batch from all mailboxes
- [x] Block sender domain, phishing URL/domain and source IP
- [ ] Check 38 internal recipients for clicks/sign-ins; contain any secondary victims

## Eradication (remove persistence)
- [x] Delete malicious inbox rule(s); check for hidden rules
- [x] Check and remove mail forwarding (SMTP / rule-based)
- [ ] Review and revoke suspicious OAuth app consents
- [ ] Review mailbox delegates and Send-As/Send-On-Behalf permissions
- [ ] Review newly registered devices in Entra ID
- [ ] EDR scan of user's workstation; clear browser saved credentials

## Recovery (return to normal safely)
- [ ] Re-enable account only after MFA verified in person/by phone
- [ ] Confirm mailbox integrity (rules, forwarding, delegates clean)
- [ ] Brief user on what happened and how to spot similar emails
- [ ] Notify finance leadership to verify any payment requests sent during the window
- [ ] Monitor account for 30 days: risky sign-ins, new rules, new MFA methods
- [ ] Add IOCs to watchlists in SIEM

## Monitoring for Re-entry
| Watch for | Source |
|---|---|
| Sign-ins from IOC IP/ASN | Entra ID / SIEM |
| New inbox rules or forwarding | Unified audit log |
| New MFA method registered | Entra audit logs |
| Emails referencing the phishing domain | Email security |

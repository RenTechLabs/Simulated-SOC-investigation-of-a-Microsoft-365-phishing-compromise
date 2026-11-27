# 🛡️ The Tuesday Morning Phish: SOC Investigation Case Study

> **Microsoft 365 account compromise investigation:** a simulated Tier 1 SOC engagement covering triage, investigation, timeline building, validation, escalation, containment and lessons learned.

![Type](https://img.shields.io/badge/Type-SOC%20Case%20Study-blue)
![Platform](https://img.shields.io/badge/Platform-Microsoft%20365-0078D4)
![Focus](https://img.shields.io/badge/Focus-Phishing%20%7C%20BEC%20%7C%20Identity-red)
![Status](https://img.shields.io/badge/Status-Completed-success)

---

## 📌 Overview

This project was completed as part of my consultant onboarding at **AMDARI**. It walks through a full SOC incident lifecycle for a simulated phishing-driven account compromise at **MediSure Health Network**, a fictional 650-employee healthcare organisation running Microsoft 365, Windows endpoints, VPN access and an internal SOC.

The goal was not only to learn *what* a SOC does, but to **perform the work of a junior analyst**: observe, triage, investigate, build a timeline, validate, escalate, contain, document and improve.

> ⚠️ **Disclaimer:** All organisations, users, IP addresses and domains in this repository are fictional and were used in an authorised training environment. IP addresses use reserved documentation ranges (RFC 5737). No real systems were accessed.

---

## 🏦 The SOC in One Analogy

Think of a bank. Customers come and go, tellers handle transactions and managers supervise, and everything looks calm on the surface. Behind the scenes is a **security room** where trained staff watch camera feeds, track unusual behaviour and respond to alarms.

A **Security Operations Center** is that security room for an organisation's **digital environment**: endpoints, servers, user accounts, email, cloud services, applications, firewalls and network traffic. It is the central nerve center of cyber defence, where monitoring, detection, investigation and response happen continuously.

---

## 🎯 Objectives

- Explain the purpose and workflow of a SOC
- Distinguish between an **event**, an **alert** and an **incident**
- Triage suspicious Microsoft 365 authentication activity
- Investigate mailbox activity and malicious inbox-rule creation
- Correlate identity, email, endpoint and threat-intelligence evidence
- Build a defensible incident timeline and validate a compromise verdict
- Escalate to the right teams with a clear, actionable note
- Document containment, eradication and recovery actions
- Identify lessons learned and detection/automation improvements

---

## 🏥 Environment: MediSure Health Network

| Component | Details |
|---|---|
| Organisation | Fictional healthcare network, 650 employees |
| Identity & collaboration | Microsoft 365 (Entra ID, Exchange Online) |
| Endpoints | Windows workstations with EDR |
| Remote access | Corporate VPN |
| Security operations | Internal SOC with SIEM alerting |
| High-value group | Finance users (business-sensitive data) |

**Telemetry sources used:** M365 sign-in logs · Unified audit log (mailbox activity) · Email security / message trace · EDR & browser activity · VPN / DNS logs · Threat-intelligence lookups · SIEM correlated alerts

---

## 🚨 Incident Scenario

At **8:17 AM** on a Tuesday, a finance employee received a phishing email, clicked a malicious link and entered their Microsoft 365 credentials into a fake login page. The attacker then logged in, created an inbox rule to hide replies, and used the mailbox to send phishing emails to other staff. The SIEM raised correlated alerts at **9:12 AM**.

### Incident Timeline

| Time | Event | Source | Phase |
|---|---|---|---|
| 08:17 | Phishing email delivered to finance user | Email security / message trace | Initial access |
| 08:20 | User clicks malicious link | EDR / browser / proxy logs | Initial access |
| 08:22 | Credentials submitted to phishing page | Browser activity, TI on domain | Credential access |
| 08:24 | Attacker signs in successfully from unfamiliar location (after failed attempts) | Entra ID sign-in logs | Valid account abuse |
| 08:31 | Inbox rule created to move/delete replies | Unified audit log (`New-InboxRule`) | Defence evasion |
| 08:42 | Internal phishing emails sent from compromised mailbox | Message trace | Lateral phishing |
| 09:12 | SIEM raises correlated alerts | SIEM | Detection |
| 09:18 | Tier 1 analyst validates suspicious behaviour | Analyst | Triage / validation |
| 09:25 | Escalation to Tier 2 / IR initiated | Analyst | Escalation |
| 09:31 | Account disabled and sessions revoked | Identity team | Containment |

**Key metrics**
- ⏱️ Time from compromise to detection: **48 minutes** (08:24 → 09:12)
- ⏱️ Time from alert to containment: **19 minutes** (09:12 → 09:31)
- ⏱️ Total attacker dwell time: **~67 minutes**

---

## 🔄 12-Phase SOC Workflow

| # | Phase | Key Question | Output |
|---|---|---|---|
| 1 | Visibility | What can we see? | Evidence sources identified |
| 2 | Alert Generation | What looks unusual? | Initial alert summary |
| 3 | Triage | How serious is this? | Severity and triage verdict |
| 4 | Investigation | What exactly happened? | Evidence set and findings |
| 5 | Timeline | When did each event occur? | Incident timeline |
| 6 | Validation | Is this confirmed malicious? | Incident verdict |
| 7 | Escalation | Who needs to help? | Escalation note |
| 8 | Containment | How do we stop the damage? | Containment actions |
| 9 | Eradication | How do we remove persistence? | Eradication checklist |
| 10 | Recovery | How do we return to normal safely? | Recovery checklist |
| 11 | Documentation | Can another analyst understand this? | Incident report |
| 12 | Lessons Learned | How do we improve? | Lessons-learned summary |

---

## 🔍 Key Findings

1. **Suspicious authentication:** failed sign-ins followed by a successful login from an unfamiliar geolocation and IP not seen in the user's history.
2. **Mailbox manipulation:** an inbox rule was created minutes after the suspicious login to hide replies, a classic indicator of business email compromise.
3. **Internal propagation:** the compromised mailbox sent a burst of phishing emails to internal staff, expanding the potential blast radius.
4. **Threat-intel enrichment:** the phishing domain and source IP were flagged as malicious / newly registered.
5. **Correlation:** no single log proved compromise on its own; the **combination** of identity, mailbox, email and endpoint evidence did.

### ✅ Verdict: **Confirmed account compromise (True Positive), Severity High**

Alternative explanations (user travel, legitimate VPN egress, user-created rule) were tested and ruled out. See [`deliverables/03-investigation-and-validation.md`](deliverables/03-investigation-and-validation.md).

---

## 🧭 MITRE ATT&CK Mapping

| Tactic | Technique | ID | Evidence |
|---|---|---|---|
| Initial Access | Phishing: Spearphishing Link | T1566.002 | Malicious link in email to finance user |
| Credential Access | Credentials from web form (phishing page) | T1056.003 / T1566 | Credentials entered on fake M365 page |
| Initial Access / Persistence | Valid Accounts: Cloud Accounts | T1078.004 | Successful attacker sign-in |
| Defence Evasion | Hide Artifacts: Email Hiding Rules | T1564.008 | Inbox rule hiding replies |
| Lateral Movement | Internal Spearphishing | T1534 | Phishing sent from compromised mailbox |

---

## 🧯 Response Summary

**Containment:** disable account · revoke all sessions/refresh tokens · reset password · enforce/re-register MFA · purge phishing emails from all mailboxes · block phishing domain and source IP

**Eradication:** remove malicious inbox rules and forwarding · review OAuth app consents · check mailbox delegates and new MFA methods · scan endpoint for artifacts

**Recovery:** restore access with verified MFA · confirm mailbox integrity · monitor for re-entry for 30 days · notify and check internal recipients who received the phish

---

## 📁 Repository Structure

```
soc-tuesday-morning-phish/
├── README.md
├── deliverables/
│   ├── 01-case-ticket.md
│   ├── 02-alert-triage-record.md
│   ├── 03-investigation-and-validation.md
│   ├── 04-tier2-escalation-note.md
│   ├── 05-containment-eradication-recovery.md
│   ├── 06-final-incident-report.md
│   ├── 07-lessons-learned.md
│   └── 08-analyst-self-assessment.md
└── screenshots/          # add redacted lab screenshots here
```

---

## 💡 Key Takeaways

- **An alert is a signal, not a verdict.** Triage establishes context before action.
- **Correlation beats single logs.** Authentication plus mailbox rules plus email bursts told the real story.
- **Inbox rules are a high-value indicator** of mailbox compromise and should be alerted on.
- **Threat intel enriches but doesn't replace** contextual investigation.
- **Documentation is a skill.** A good note lets the next analyst continue without starting over.
- **Most defensible conclusion beats fastest conclusion,** but escalate quickly when risk is rising.

---

## 🛠️ Skills Demonstrated

`SOC Operations` · `Alert Triage` · `Incident Response (NIST lifecycle)` · `Microsoft 365 / Entra ID Investigation` · `Phishing & BEC Analysis` · `Log Correlation` · `Threat Intelligence Enrichment` · `MITRE ATT&CK Mapping` · `Timeline Construction` · `Escalation & Stakeholder Communication` · `Incident Documentation` · `Detection Engineering / SOAR Ideas`

---

## 👤 Author

**Shenee**: Security+ certified analyst transitioning into SOC and cloud security, bringing a background in regulated laboratory quality control, documentation and compliance.

📫 *[LinkedIn link]* · *[Portfolio link]*

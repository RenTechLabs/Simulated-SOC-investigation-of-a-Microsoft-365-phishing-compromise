# 08 · Analyst Self-Assessment

| Skill | Confidence (1–5) | Evidence / Notes |
|---|---|---|
| Explain SOC purpose and workflow | 5 | Can explain via the bank security-room analogy and 12-phase workflow |
| Event vs alert vs incident | 5 | Applied in triage record |
| Triage M365 sign-in activity | 4 | Identified failed→success pattern and unfamiliar IP |
| Investigate inbox rules / mailbox activity | 4 | Found and interpreted `New-InboxRule` |
| Correlate multi-source evidence | 4 | Built evidence table across 6 sources |
| Threat-intel enrichment | 4 | Enriched IP, domain, sender |
| Build a timeline | 5 | Full timeline with sources and phases |
| Validate verdict / test alternatives | 4 | Tested 4 alternative explanations |
| Escalation writing | 4 | Actionable Tier 2 note |
| Containment / eradication / recovery planning | 4 | Full checklist |
| Lessons learned / automation ideas | 4 | Detection + SOAR recommendations |

## Quality Review Checklist
- [x] Every conclusion is backed by named evidence
- [x] Unconfirmed findings are labelled as such
- [x] Timeline is consistent across all documents
- [x] Escalation note can be acted on without re-reading the case
- [x] No real data, users or IPs used

## Areas to Develop
- KQL queries for Sentinel / Defender hunting
- Deeper OAuth and token-theft (AiTM) investigation
- Hands-on SOAR playbook building

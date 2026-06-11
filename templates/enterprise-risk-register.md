# Enterprise Risk Register

**Organization:** [Organization Name]
**Version:** 1.0
**Last Reviewed:** [Date]
**Risk Register Owner:** [CISO / VP Risk / Chief Risk Officer]
**Review Frequency:** Quarterly

---

## Risk Scoring Methodology

### Likelihood Scale

| Score | Rating | Description |
|:---:|:---|:---|
| 5 | Critical | Expected to occur within 1 year — historically observed or active threat |
| 4 | High | Likely to occur within 1–2 years — multiple credible threat indicators |
| 3 | Medium | May occur within 3–5 years — some threat indicators present |
| 2 | Low | Unlikely in near term — limited threat indicators |
| 1 | Minimal | Very unlikely — theoretical threat only |

### Impact Scale

| Score | Rating | Financial Impact | Operational | Reputational |
|:---:|:---|:---|:---|:---|
| 5 | Critical | > $10M or existential | Complete service failure > 72hrs | Regulatory action, public breach |
| 4 | High | $1M–$10M | Significant degradation > 24hrs | Major press, customer attrition |
| 3 | Medium | $100K–$1M | Partial degradation > 8hrs | Internal escalation, regulator inquiry |
| 2 | Low | $10K–$100K | Minor impact < 8hrs | Minimal, contained to team |
| 1 | Minimal | < $10K | Negligible | None |

### Risk Score = Likelihood × Impact

| Score Range | Risk Rating | Treatment Requirement |
|:---:|:---|:---|
| 20–25 | 🔴 Critical | Immediate executive escalation + emergency remediation |
| 15–19 | 🟠 High | CISO notification + remediation plan within 30 days |
| 10–14 | 🟡 Medium | Risk owner remediation plan within 90 days |
| 5–9 | 🔵 Low | Monitor + annual review |
| 1–4 | ⚪ Minimal | Accept or monitor |

---

## Risk Register

| Risk ID | Risk Title | Category | Asset | Threat Actor | Vulnerability | Likelihood | Impact | Inherent Score | Current Controls | Residual Likelihood | Residual Impact | Residual Score | Rating | Treatment | Owner | Target Date | Status |
|:---|:---|:---|:---|:---|:---|:---:|:---:|:---:|:---|:---:|:---:|:---:|:---|:---|:---|:---|:---|
| RSK-001 | Ransomware attack on production systems | Cyber | Production servers | Ransomware operators | Unpatched systems, phishing susceptibility | 4 | 5 | 20 | EDR, email filtering, immutable backups | 2 | 4 | 8 | 🔵 Low | Mitigate: patch cadence + phishing simulation | CISO | Q2 2025 | In Progress |
| RSK-002 | Third-party data breach via vendor | Supply Chain | Customer PII | Malicious/negligent vendor | Inadequate vendor controls | 3 | 5 | 15 | Vendor questionnaires | 2 | 4 | 8 | 🔵 Low | Mitigate: TPRM program maturation | VP Risk | Q3 2025 | In Progress |
| RSK-003 | Insider threat — data exfiltration | Insider | IP / Sensitive data | Malicious employee | Excessive access, weak DLP | 3 | 4 | 12 | Access reviews, basic DLP | 2 | 3 | 6 | 🔵 Low | Mitigate: UEBA deployment | Security Eng | Q4 2025 | Planned |
| RSK-004 | Regulatory fine — GDPR non-compliance | Compliance | EU customer data | Data Protection Authority | Immature data governance | 2 | 4 | 8 | Privacy policy, DPIA process | 2 | 3 | 6 | 🔵 Low | Monitor: annual GDPR assessment | DPO | Annual | Active |
| RSK-005 | Cloud misconfiguration leading to data exposure | Cloud | Cloud infrastructure | External threat actors | Misconfiguration drift | 4 | 4 | 16 | CSPM tool, IaC scanning | 2 | 3 | 6 | 🔵 Low | Mitigate: CSPM policy enforcement | Cloud SecEng | Q1 2025 | Complete |
| RSK-006 | [Add Risk Title] | [Category] | [Asset] | [Threat Actor] | [Vulnerability] | — | — | — | [Controls] | — | — | — | — | [Treatment] | [Owner] | [Date] | [Status] |

---

## Risk Categories

| Category | Description |
|:---|:---|
| Cyber | Technology-based threats: malware, hacking, data breaches |
| Supply Chain | Third-party and vendor-related risks |
| Insider | Threats originating from employees, contractors, or trusted users |
| Compliance | Regulatory, legal, and contractual non-compliance risks |
| Cloud | Risks specific to cloud infrastructure and services |
| Operational | Business process failures, system outages, human error |
| Financial | Fraud, theft, financial system failures |
| Physical | Physical security, natural disasters, environmental risks |
| Strategic | Market, competitive, or business strategy risks |

---

## Treatment Options

| Treatment | Description | When to Use |
|:---|:---|:---|
| **Mitigate** | Implement controls to reduce likelihood or impact | Risk score ≥ 10 or critical asset exposure |
| **Transfer** | Shift risk via insurance or contractual clauses | High-impact, low-frequency events |
| **Accept** | Acknowledge and document residual risk | Risk score ≤ 4 or cost to treat exceeds benefit |
| **Avoid** | Eliminate the activity that creates the risk | Critical/High risk with no viable mitigation |

---

## Review and Approval

| Role | Name | Signature | Date |
|:---|:---|:---|:---|
| Risk Register Owner | | | |
| CISO | | | |
| Executive Sponsor | | | |

---

*This register should be reviewed quarterly and after any material change to the threat landscape, regulatory environment, or organizational posture.*

# ⚠️ Risk Management Playbook

<div align="center">

![ISO 31000](https://img.shields.io/badge/ISO_31000-0066CC?style=flat-square&logoColor=white)
![NIST RMF](https://img.shields.io/badge/NIST_RMF-003087?style=flat-square&logoColor=white)
![FAIR](https://img.shields.io/badge/FAIR_Model-228B22?style=flat-square&logoColor=white)
![STRIDE](https://img.shields.io/badge/STRIDE-555555?style=flat-square&logoColor=white)
![PASTA](https://img.shields.io/badge/PASTA-FF8C00?style=flat-square&logoColor=white)
![License](https://img.shields.io/badge/License-MIT-green?style=flat-square)

**A practitioner's complete enterprise risk management library — risk registers, FAIR quantitative models, threat modeling playbooks, and BIA frameworks for production security programs.**

</div>

---

## 📖 Overview

Enterprise risk management fails when it stays theoretical. This playbook provides **battle-tested, implementation-ready artifacts** for every stage of the risk management lifecycle — from initial risk identification through treatment, acceptance, and ongoing monitoring.

Designed for organizations running NIST RMF, ISO 31000, or any mature ERM program.

---

## 📂 Repository Structure

```
risk-management-playbook/
│
├── templates/
│   ├── enterprise-risk-register.md          # Full risk register with scoring methodology
│   ├── risk-treatment-plan-template.md      # Remediation planning with milestones
│   ├── risk-acceptance-form.md              # Formal risk acceptance with approvals
│   ├── business-impact-analysis.md          # BIA template for continuity planning
│   └── third-party-risk-questionnaire.md    # Vendor risk assessment questionnaire (80+ controls)
│
├── threat-modeling/
│   ├── stride-threat-model-guide.md         # STRIDE methodology with worked examples
│   ├── pasta-threat-model-guide.md          # PASTA 7-stage process guide
│   ├── threat-model-template.md             # Blank threat model artifact template
│   └── data-flow-diagram-guide.md           # DFD creation for threat modeling scope
│
├── fair-model/
│   ├── fair-methodology-guide.md            # FAIR fundamentals and terminology
│   ├── fair-analysis-worksheet.md           # Step-by-step FAIR calculation template
│   └── fair-risk-scenarios.md               # 10 sample FAIR analyses for common risks
│
├── metrics/
│   ├── risk-kri-library.md                  # 50+ Key Risk Indicators with thresholds
│   └── risk-reporting-dashboard-template.md # Executive risk reporting template
│
└── guides/
    ├── risk-appetite-framework.md           # Defining and operationalizing risk appetite
    └── risk-committee-charter.md            # Risk governance committee setup guide
```

---

## 📋 Enterprise Risk Register — Template

### Risk Scoring Methodology

**Likelihood Scale**

| Score | Rating | Description |
|:---:|:---|:---|
| 5 | Critical | Expected to occur within 1 year — historically observed or active threat |
| 4 | High | Likely to occur within 1–2 years — multiple credible threat indicators |
| 3 | Medium | May occur within 3–5 years — some threat indicators present |
| 2 | Low | Unlikely in near term — limited threat indicators |
| 1 | Minimal | Very unlikely — theoretical threat only |

**Impact Scale**

| Score | Rating | Financial Impact | Operational | Reputational |
|:---:|:---|:---|:---|:---|
| 5 | Critical | > $10M or existential | Complete service failure > 72hrs | Regulatory action, public breach |
| 4 | High | $1M–$10M | Significant degradation > 24hrs | Major press, customer attrition |
| 3 | Medium | $100K–$1M | Partial degradation > 8hrs | Internal escalation, regulator inquiry |
| 2 | Low | $10K–$100K | Minor impact < 8hrs | Minimal, contained to team |
| 1 | Minimal | < $10K | Negligible | None |

**Risk Score = Likelihood × Impact**

| Score Range | Risk Rating | Treatment Requirement |
|:---:|:---|:---|
| 20–25 | 🔴 Critical | Immediate executive escalation + emergency remediation |
| 15–19 | 🟠 High | CISO notification + remediation plan within 30 days |
| 10–14 | 🟡 Medium | Risk owner remediation plan within 90 days |
| 5–9 | 🔵 Low | Monitor + annual review |
| 1–4 | ⚪ Minimal | Accept or monitor |

---

### Sample Risk Register

| Risk ID | Risk Title | Category | Asset | Threat | Vulnerability | Likelihood | Impact | Inherent Score | Current Controls | Residual Score | Rating | Treatment | Owner | Target Date |
|:---|:---|:---|:---|:---|:---|:---:|:---:|:---:|:---|:---:|:---|:---|:---|:---|
| RSK-001 | Ransomware attack on production systems | Cyber | Production servers | Ransomware operators | Unpatched systems, phishing susceptibility | 4 | 5 | 20 | EDR, email filtering, backups | 12 | 🟡 Medium | Mitigate: patch cadence + phishing simulation | CISO | Q2 2025 |
| RSK-002 | Third-party data breach via vendor | Supply Chain | Customer PII | Malicious/negligent vendor | Inadequate vendor controls | 3 | 5 | 15 | Vendor questionnaires | 10 | 🟡 Medium | Mitigate: TPRM program maturation | VP Risk | Q3 2025 |
| RSK-003 | Insider threat — data exfiltration | Insider | IP / Sensitive data | Malicious employee | Excessive access, weak DLP | 3 | 4 | 12 | Access reviews, basic DLP | 9 | 🔵 Low | Mitigate: UEBA deployment | Security Eng | Q4 2025 |
| RSK-004 | Regulatory fine — GDPR non-compliance | Compliance | EU customer data | Data Protection Authority | Immature data governance | 2 | 4 | 8 | Privacy policy, DPIA process | 6 | 🔵 Low | Monitor: annual GDPR assessment | DPO | Annual |
| RSK-005 | Cloud misconfiguration leading to data exposure | Cloud | Cloud infrastructure | External threat actors | Misconfiguration drift | 4 | 4 | 16 | CSPM tool, IaC scanning | 8 | 🔵 Low | Mitigate: CSPM policy enforcement | Cloud SecEng | Q1 2025 |

---

## 🔬 FAIR Quantitative Risk Analysis — Sample Scenario

### Scenario: Ransomware Attack on ERP System

**Risk Question:** What is the annualized loss exposure from a ransomware attack encrypting our ERP system?

```
FAIR Ontology Breakdown:
─────────────────────────────────────────────────────────────────
Loss Event Frequency (LEF)
  ├── Threat Event Frequency (TEF):     6 per year (industry data)
  └── Vulnerability (%):                25% (EDR + patching in place)
  └── LEF Result:                       1.5 events/year

Loss Magnitude (LM) — per event
  ├── Primary Loss
  │   ├── Response costs (IR, forensics): $150,000–$400,000
  │   ├── Restoration costs:              $100,000–$300,000
  │   └── Productivity loss (72hr outage): $200,000–$500,000
  │
  └── Secondary Loss
      ├── Regulatory fines (HIPAA/PCI):   $0–$1,500,000
      ├── Reputational / customer loss:   $100,000–$800,000
      └── Legal / notification costs:     $50,000–$250,000

  Total LM Range:                        $600,000–$3,750,000
  Most Likely (Mode):                    $1,200,000

Annual Loss Exposure (ALE):
  ALE = LEF × LM = 1.5 × $1,200,000 = $1,800,000/year
─────────────────────────────────────────────────────────────────
Risk Decision: $1.8M ALE justifies investment in:
  → Advanced EDR upgrade:     $80,000/year   → reduces LEF by ~40%
  → Immutable backup solution: $30,000/year  → reduces LM by ~60%
  Total control cost:          $110,000/year
  Projected new ALE:           ~$540,000/year
  ROI of controls:             1,260,000 / 110,000 = 11.5x
```

---

## 🎯 Threat Modeling — STRIDE Quick Reference

| Threat | Property Violated | Example | NIST Control |
|:---|:---|:---|:---|
| **S**poofing | Authentication | Credential theft, session hijacking | IA-2, IA-8 |
| **T**ampering | Integrity | Log manipulation, man-in-the-middle | SI-7, SC-8 |
| **R**epudiation | Non-repudiation | User denies sending malicious transaction | AU-9, AU-10 |
| **I**nformation Disclosure | Confidentiality | Unencrypted data at rest, API key exposure | SC-28, AC-4 |
| **D**enial of Service | Availability | DDoS, resource exhaustion | SC-5, CP-10 |
| **E**levation of Privilege | Authorization | Privilege escalation, SSRF | AC-6, CM-7 |

---

## 📄 License

MIT License — free to use, adapt, and distribute with attribution.

---

<div align="center">
<i>Built by <a href="https://github.com/cyberzeshan">Zeshan Ahmad</a> · GRC Engineer & Cybersecurity SME</i>
</div>

# Risk Appetite Framework

**Organization:** [Organization Name]
**Version:** 1.0
**Approved By:** [Board of Directors / Risk Committee]
**Effective Date:** [Date]
**Review Date:** [Annual — 12 months from effective date]

---

## 1. Purpose

This framework defines the organization's risk appetite — the types and levels of risk the organization is willing to accept in pursuit of its strategic objectives — and establishes how that appetite is operationalized throughout the business.

A clear risk appetite enables:
- Consistent risk-based decision-making across the organization
- Alignment between risk-taking and strategic goals
- Efficient resource allocation to risk treatment activities
- Clear escalation thresholds for risk owners

---

## 2. Definitions

| Term | Definition |
|:---|:---|
| **Risk Appetite** | The aggregate level and types of risk the organization is willing to accept to achieve its strategic objectives, expressed before mitigation controls |
| **Risk Tolerance** | The acceptable variation around the risk appetite — the operational boundaries within which risk can fluctuate |
| **Risk Capacity** | The maximum level of risk the organization can absorb without threatening its existence or regulatory standing |
| **Risk Attitude** | The organization's disposition toward risk — risk-seeking, risk-neutral, or risk-averse — in specific domains |
| **Risk Threshold** | Quantitative or qualitative limits that trigger escalation or action when crossed |

---

## 3. Risk Appetite Hierarchy

```
Risk Capacity (Maximum survivable risk)
    │
    ├── Risk Appetite (Desired operating level)
    │       │
    │       └── Risk Tolerance (Acceptable variation band)
    │               │
    │               └── Risk Threshold (Escalation trigger point)
```

---

## 4. Strategic Risk Appetite Statement

The Board of Directors has approved the following overarching risk appetite statement:

> **"[Organization Name] accepts moderate risk in pursuit of innovation and growth, while maintaining a low tolerance for risks that threaten customer trust, regulatory standing, or operational continuity. We are not willing to accept risks that could cause irreversible harm to our customers, employees, or the integrity of our data."**

---

## 5. Risk Appetite by Domain

### 5.1 Cybersecurity and Technology Risk

| Dimension | Appetite Level | Statement |
|:---|:---:|:---|
| **Data breach / PII exposure** | Very Low | We will not knowingly accept risks that expose customer PII to unauthorized parties. Investment in preventive and detective controls is mandatory. |
| **Availability of critical systems** | Low | We target ≥99.9% uptime for critical services. Risks with potential to cause > 4 hours of critical system downtime require formal treatment plans. |
| **Ransomware / destructive attacks** | Low | We invest actively in detection, response, and recovery capabilities. Immutable backups are a minimum baseline. |
| **Security debt / unpatched systems** | Medium | We accept short-term risk from unpatched systems while in active remediation, provided critical CVEs are patched within 14 days and compensating controls exist. |

**Cybersecurity Risk Tolerance Thresholds:**

| Risk Score | Action Required |
|:---:|:---|
| ≤6 | Monitor; review at next quarterly cycle |
| 7–12 | Risk owner remediation plan within 90 days |
| 13–19 | CISO notification + treatment plan within 30 days |
| 20–25 | Executive escalation + emergency remediation |

---

### 5.2 Compliance and Regulatory Risk

| Dimension | Appetite Level | Statement |
|:---|:---:|:---|
| **Regulatory non-compliance** | Very Low | We do not accept deliberate or systematic non-compliance with applicable laws and regulations (GDPR, PCI DSS, HIPAA, etc.). |
| **Regulatory fines** | Very Low | We maintain active compliance programs to minimize regulatory fine exposure. Any risk of fine exceeding $100K must be escalated to Legal and the CRO. |
| **Privacy violations** | Zero | We treat privacy violations affecting customer data as critical risks. No risk acceptance is permitted for known privacy violations. |
| **Contractual obligations** | Low | We maintain processes to ensure material contractual security obligations are met. |

---

### 5.3 Third-Party and Supply Chain Risk

| Dimension | Appetite Level | Statement |
|:---|:---:|:---|
| **Critical vendor security posture** | Low | Tier 1 vendors (with access to our systems/data) must meet defined security baseline requirements. Vendors unable to meet baseline are subject to enhanced controls or termination. |
| **Vendor concentration risk** | Medium | We accept moderate dependency on key vendors but require continuity plans for critical services. Single-vendor dependency for critical functions is monitored. |
| **Fourth-party risk** | Medium | We require Tier 1 vendors to disclose critical sub-processors and assess associated risks. |

---

### 5.4 Operational Risk

| Dimension | Appetite Level | Statement |
|:---|:---:|:---|
| **Business continuity** | Low | Critical business processes must have documented BCPs with RTOs and RPOs meeting business requirements. |
| **Change management failures** | Medium | We accept moderate risk from technology changes provided change management processes are followed. Emergency changes require CISO sign-off when security-impacting. |
| **Human error** | Medium | We design processes to minimize human error but accept residual risk from operational mistakes provided detective controls exist. |

---

### 5.5 Reputational Risk

| Dimension | Appetite Level | Statement |
|:---|:---:|:---|
| **Customer trust** | Very Low | Risks that could materially damage customer trust — especially related to data handling — are treated as critical risks regardless of probability. |
| **Media exposure** | Low | We proactively manage risks that could result in negative media coverage affecting brand value. |
| **Executive conduct** | Zero | We do not tolerate conduct by leadership that creates material reputational risk for the organization. |

---

### 5.6 Financial Risk

| Dimension | Appetite Level | Statement |
|:---|:---:|:---|
| **Fraud** | Very Low | We maintain strong anti-fraud controls across financial processes. Dual-control requirements apply to all wire transfers above $[threshold]. |
| **Cyber insurance coverage** | Required | Minimum $[X]M cyber liability insurance coverage is maintained. Material gaps in coverage are escalated to the CFO. |
| **Risk treatment budget** | Medium | We accept budget constraints on lower-priority risk treatment but require executive authorization to defer treatment of High or Critical risks. |

---

## 6. Risk Appetite Levels — Defined

| Level | Description | Implication |
|:---:|:---|:---|
| **Zero** | No tolerance — any instance requires immediate escalation | Automatic escalation; no acceptance permitted |
| **Very Low** | Minimal tolerance — only accept with strong compensating controls and formal acceptance | Formal risk acceptance required; senior CISO/CRO sign-off |
| **Low** | Limited tolerance — accept with documented treatment plan and monitoring | Treatment plan required; quarterly review |
| **Medium** | Moderate tolerance — accept with standard monitoring and periodic review | Monitor via KRIs; annual review |
| **High** | Substantial tolerance — accept with basic awareness | Log and monitor; no mandatory treatment |

---

## 7. Risk Appetite in Practice — Decision Guide

### When should a risk be escalated regardless of score?

Escalate to CISO/CRO regardless of calculated risk score when:

- Any confirmed data breach or suspected exfiltration of PII
- Any ransomware or destructive malware on production systems
- Any security incident affecting customer-facing services
- Any regulatory enforcement action or regulator inquiry
- Any confirmed insider threat event
- Any critical vendor reporting a breach affecting our data
- Media or public inquiry relating to a security matter

### When can risk be accepted without formal escalation?

A Risk Owner may accept residual risk without escalation when:
- Residual risk score is ≤6 (Low/Minimal)
- All required compensating controls are in place
- A monitoring cadence is documented
- The acceptance is logged in the risk register

### When must a Risk Acceptance Form be completed?

A formal Risk Acceptance Form (see `risk-acceptance-form.md`) is required when:
- Any risk score remains at Medium (10–14) for > 90 days without active treatment
- A High or Critical risk is proposed for acceptance rather than treatment
- A risk falls within "Very Low" or "Zero" appetite categories

---

## 8. Risk Appetite Governance

### Roles and Responsibilities

| Role | Responsibility |
|:---|:---|
| **Board / Risk Committee** | Approves enterprise risk appetite; reviews annually |
| **CEO / CRO** | Accountable for ensuring risk-taking aligns with appetite; escalation authority |
| **CISO** | Sets cybersecurity risk thresholds; reports on cybersecurity posture vs. appetite |
| **Risk Owners** | Operate within defined appetite for their domain; escalate deviations |
| **Internal Audit** | Validates that risk-taking is within appetite; reports exceptions to the Board |

### Review and Update Cadence

| Trigger | Action |
|:---|:---|
| Annual review cycle | Full review and re-approval by Risk Committee |
| Material change in strategy | CISO/CRO assess whether appetite adjustment is needed |
| Significant security incident | Emergency review of relevant appetite statement |
| Regulatory change | Legal/Compliance assesses impact; update if necessary |
| Mergers, acquisitions, or new markets | Full re-assessment of risk appetite across new scope |

---

## 9. Operationalizing Risk Appetite

### KRI to Appetite Mapping

Each KRI in the KRI Library (`risk-kri-library.md`) maps to a risk appetite domain. Red KRIs signal potential appetite breach:

| KRI Status | Appetite Implication | Action |
|:---:|:---|:---|
| 🟢 Green | Risk within tolerance | Monitor; no action required |
| 🟡 Yellow | Risk approaching tolerance boundary | Risk owner review; consider additional controls |
| 🔴 Red | Risk potentially outside appetite | Escalate to CISO; review against appetite statement |

### Training and Communication

Risk appetite must be communicated to:
- All executive leadership (annual risk briefing)
- All risk owners (onboarding + annual refresh)
- All employees with security responsibilities (awareness training integration)
- The Board Risk Committee (quarterly reporting)

---

## 10. Approval

| Role | Name | Signature | Date |
|:---|:---|:---|:---|
| Chief Risk Officer / CISO | | | |
| Chief Executive Officer | | | |
| Board Risk Committee Chair | | | |

---

## Appendix: Appetite Level Quick Reference

| Domain | Appetite Level |
|:---|:---:|
| Customer PII / Data Breach | Very Low |
| Ransomware / Destructive Attack | Low |
| Critical System Availability | Low |
| Regulatory Non-Compliance | Very Low |
| Privacy Violation | Zero |
| Third-Party (Tier 1) Risk | Low |
| Business Continuity | Low |
| Reputational Damage | Very Low |
| Fraud | Very Low |
| Operational Change Risk | Medium |
| Security Debt (short-term) | Medium |

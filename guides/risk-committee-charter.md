# Risk Committee Charter

**Organization:** [Organization Name]
**Committee:** Information Security and Risk Committee (ISRC)
**Version:** 1.0
**Approved By:** [Board of Directors / CEO]
**Effective Date:** [Date]
**Review Date:** [Annual]

---

## 1. Purpose

The Information Security and Risk Committee (ISRC) provides executive oversight of the organization's enterprise risk management program, including information security risk, operational risk, compliance risk, and third-party risk. The Committee ensures that the organization's risk posture aligns with its approved risk appetite and that material risks receive appropriate executive attention and resources.

---

## 2. Authority and Mandate

The Committee is authorized to:

- **Review and approve** the enterprise risk register and material changes to risk ratings
- **Approve or reject** formal risk acceptance requests for High and Critical risks
- **Authorize** risk treatment budgets within delegated financial authority
- **Direct** the CISO and risk function on priority risk treatment activities
- **Escalate** material risks to the Board Risk Committee or CEO
- **Request** information, reports, and audits from any function regarding risk matters
- **Approve** the Risk Appetite Framework and annual updates

The Committee does **not** have authority to:
- Approve risk acceptance for risks outside the organization's defined risk capacity
- Waive regulatory requirements or legal obligations
- Authorize security exceptions that affect publicly disclosed compliance certifications (e.g., PCI DSS, FedRAMP) without legal review

---

## 3. Scope

The Committee's scope covers all risk domains that could materially impact the organization:

| Domain | Included |
|:---|:---:|
| Information Security / Cybersecurity | ✅ |
| Technology and Operational Risk | ✅ |
| Third-Party / Supply Chain Risk | ✅ |
| Compliance and Regulatory Risk | ✅ |
| Business Continuity and Resilience | ✅ |
| Data Privacy Risk | ✅ |
| Insider Threat | ✅ |
| Physical Security (material issues) | ✅ |
| Strategic / Market Risk | ❌ (Board-level) |
| Financial / Credit Risk | ❌ (Finance Committee) |

---

## 4. Membership

### Standing Members

| Role | Member | Voting? |
|:---|:---|:---:|
| **Chair** | Chief Risk Officer (CRO) or CISO | Yes |
| **Co-Chair** | [CTO / COO / VP Risk] | Yes |
| Chief Information Security Officer (CISO) | [if not Chair] | Yes |
| Chief Technology Officer (CTO) | | Yes |
| Chief Operating Officer (COO) | | Yes |
| General Counsel / Chief Legal Officer | | Yes |
| Data Protection Officer (DPO) | | Yes |
| VP Risk / Director of Risk | | Yes |
| Head of Compliance | | Advisory |
| Head of Internal Audit | | Advisory |

### Rotating / Subject Matter Members

The following may be invited to specific meetings based on agenda:

| Role | When Invited |
|:---|:---|
| Business Unit Heads | When presenting or discussing BU-specific risks |
| Cloud Security Engineer | Cloud risk reviews |
| Security Engineering Lead | Technical risk deep-dives |
| HR Director | Insider threat or employee-related risk items |
| CFO | Risk budget or financial impact discussions |

### Quorum

A quorum of **[5 / majority of voting members]** is required to conduct official business. Voting decisions require a simple majority of voting members present.

---

## 5. Meeting Cadence

### Scheduled Meetings

| Meeting Type | Frequency | Duration | Agenda Focus |
|:---|:---:|:---:|:---|
| **Regular ISRC Meeting** | Monthly | 90 min | KRI review, risk register updates, treatment plan progress |
| **Quarterly Risk Review** | Quarterly | 3 hours | Full risk register review, appetite assessment, Board prep |
| **Annual Strategy Session** | Annually | Half-day | Risk appetite refresh, program strategy, budget planning |
| **Emergency Meeting** | As needed | 60 min | Material incidents, critical risk escalations |

### Emergency Meeting Triggers

An emergency meeting must be convened within 48 hours of:
- A confirmed security incident rated Critical or High
- A regulatory investigation or enforcement action
- A major third-party breach affecting the organization
- Discovery of a risk scoring 20–25 (Critical) not previously in the register
- Board or executive direction to convene

---

## 6. Meeting Agenda Structure

### Standard Monthly Meeting Agenda

| Time | Agenda Item | Owner |
|:---:|:---|:---|
| 0:00–0:05 | Call to order; confirm quorum; approve prior minutes | Chair |
| 0:05–0:20 | CISO Security Posture Update | CISO |
| 0:20–0:40 | KRI Dashboard Review — Red and Yellow status | Risk Manager |
| 0:40–0:60 | Risk Register Updates (new, changed, closed risks) | Risk Owner(s) |
| 0:60–0:75 | Treatment Plan Progress Review | Risk Owners |
| 0:75–0:85 | Risk Acceptance Requests (if any) | Requesting Owner |
| 0:85–0:90 | Actions and decisions; next meeting agenda | Chair |

### Quarterly Meeting Additional Items

- Full risk register walk (all active risks)
- Risk appetite assessment vs. current posture
- Compliance status update (all frameworks)
- Third-party risk summary
- Incident trend analysis
- Board Risk Committee presentation preparation

---

## 7. Reporting Requirements

### Reporting Into the Committee

The following reports are provided to the Committee:

| Report | Source | Frequency |
|:---|:---|:---:|
| Executive Risk Dashboard | Risk Manager / CISO | Monthly |
| KRI Status Report | SecOps / Risk | Monthly |
| Incident Report | SOC / CISO | Monthly |
| Vulnerability Management Metrics | SecOps | Monthly |
| Third-Party Risk Summary | VP Risk | Quarterly |
| Compliance Status Report | Compliance | Quarterly |
| Penetration Test Results | Security | Ad hoc |
| Audit Findings | Internal Audit | Quarterly |

### Reporting Out of the Committee

The Committee produces the following reports:

| Report | Audience | Frequency |
|:---|:---|:---:|
| Board Risk Committee Report | Board / Audit Committee | Quarterly |
| Executive Risk Summary | CEO + Exec Team | Monthly |
| ISRC Meeting Minutes | All members + archive | Monthly |
| Annual Risk Program Report | CEO + Board | Annually |

### Board Reporting Escalation Triggers

The following must be escalated to the Board Risk Committee within 5 business days:

- Any confirmed Critical-rated risk (score 20–25)
- Any confirmed data breach affecting > [1,000 / X] records
- Any regulatory fine, investigation, or enforcement action
- Any risk accepted at score ≥16 without full Board authority
- Any material failure of a Critical business system > [24 hours]

---

## 8. Risk Acceptance Authority

The Committee establishes the following delegated risk acceptance authorities:

| Risk Score | Minimum Approval Required |
|:---:|:---|
| 1–9 (Low/Minimal) | Risk Owner + Risk Manager |
| 10–14 (Medium) | Risk Owner + CISO |
| 15–19 (High) | CISO + CRO + ISRC formal vote |
| 20–25 (Critical) | CEO + Board Risk Committee |

All risk acceptances require a completed Risk Acceptance Form (`risk-acceptance-form.md`) and are logged in the enterprise risk register. Acceptances expire after 12 months and must be renewed.

---

## 9. Decision-Making Process

### Standard Decisions (by vote)

Standard decisions — including risk register changes, treatment plan approvals, and budget recommendations — require a simple majority vote by voting members present at a quorate meeting.

### Risk Acceptance Decisions

Risk acceptance decisions for High/Critical risks require:
1. Formal Risk Acceptance Form submitted by the Risk Owner
2. CISO written recommendation
3. Documented discussion in meeting minutes
4. Majority vote of all voting members (not just quorum)

### Urgent Decisions Between Meetings

Between scheduled meetings, the Chair may approve:
- Risk Register changes for risks scoring ≤12
- Temporary compensating controls for emerging risks

All between-meeting decisions must be ratified at the next scheduled meeting.

---

## 10. Recordkeeping

| Record | Retention Period | Owner |
|:---|:---|:---|
| Meeting minutes | 7 years | Risk Manager |
| Risk acceptance forms | 7 years after expiry | Risk Manager |
| Risk register versions | 7 years | Risk Manager |
| Voting records | 7 years | Risk Manager |
| Committee member attendance | 3 years | Risk Manager |

All records are stored in [system/location] and accessible to Internal Audit and Legal upon request.

---

## 11. Committee Effectiveness Review

The Committee conducts an annual self-assessment to evaluate:

- Meeting effectiveness and time allocation
- Completeness of risk coverage
- Quality and timeliness of inputs/reports
- Member engagement and attendance
- Alignment with risk appetite framework
- Responsiveness to emerging risks

Results of the self-assessment are reported to the Board Risk Committee.

---

## 12. Charter Review and Amendment

This Charter is reviewed annually by the Committee Chair and approved by the [Board / CEO]. Amendments between annual reviews may be made by majority vote of the full Committee and require ratification at the next Board Risk Committee meeting.

---

## 13. Approval

| Role | Name | Signature | Date |
|:---|:---|:---|:---|
| Committee Chair (CRO / CISO) | | | |
| Chief Executive Officer | | | |
| Board Risk Committee Chair | | | |
| General Counsel | | | |

---

## Appendix A: Member Responsibilities

| Member | Primary Responsibility to Committee |
|:---|:---|
| Chair (CRO/CISO) | Set agenda; drive decisions; report to Board |
| CISO | Provide security risk input; present cybersecurity posture |
| CTO | Provide technology risk input; represent engineering |
| COO | Represent operational risk; authorize operational treatment plans |
| General Counsel | Advise on legal and regulatory risk; review risk acceptances |
| DPO | Privacy risk oversight; GDPR/CCPA compliance status |
| Internal Audit | Independent risk assurance; audit findings input |

---

## Appendix B: Escalation Matrix

| Risk Event | Notified Within | By Whom | To Whom |
|:---|:---:|:---|:---|
| Critical security incident | 1 hour | SOC / CISO | CISO → Chair → CEO |
| High security incident | 4 hours | SOC / CISO | CISO → Chair |
| New Critical risk identified | 24 hours | Risk Owner | CISO → Committee Chair |
| Regulatory inquiry received | 24 hours | Legal | General Counsel → Chair → CEO |
| Critical vendor breach | 4 hours | VP Risk | VP Risk → CISO → Chair |
| Risk score increase to High/Critical | 48 hours | Risk Owner | Risk Owner → CISO → Chair |

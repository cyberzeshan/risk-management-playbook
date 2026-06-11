# Executive Risk Reporting Dashboard Template

**Organization:** [Organization Name]
**Reporting Period:** [Month/Quarter YYYY]
**Report Date:** [Date]
**Prepared By:** [CISO / Risk Manager]
**Distribution:** [Board Risk Committee / Executive Leadership Team]

---

## 1. Executive Risk Summary

> This section must be completable in 90 seconds by any C-suite reader. One paragraph maximum.

**Overall Risk Posture:** 🔴 Critical / 🟠 High / 🟡 Medium / 🔵 Low

**Summary Statement:**
> [2–3 sentences: Overall risk posture this period, top risk movement (what went up/down), and one priority action required from leadership.]

**Compared to Last Period:** ↑ Elevated / → Unchanged / ↓ Improving

---

## 2. Risk Posture Heatmap

*[Attach or embed heat map showing all active risks by Likelihood × Impact. In text format:]*

```
          IMPACT
          1-Min  2-Low  3-Med  4-High  5-Crit
L  5-Crit |      |      |      | [R3]  | [R1]  |
I  4-High |      |      | [R5] |       |       |
K  3-Med  |      | [R4] |      | [R2]  |       |
E  2-Low  | [R6] |      |      |       |       |
L  1-Min  |      |      |      |       |       |
```

*Legend: [R1] = RSK-001 Ransomware, [R2] = RSK-002 Third-party, etc.*

---

## 3. Risk Register Summary

| Risk ID | Risk Title | Category | Residual Score | Rating | Trend | Owner | Treatment Status |
|:---|:---|:---|:---:|:---|:---:|:---|:---|
| RSK-001 | Ransomware attack on ERP | Cyber | 12 | 🟡 Medium | → | CISO | In Progress |
| RSK-002 | Third-party data breach | Supply Chain | 10 | 🟡 Medium | ↑ | VP Risk | Planned |
| RSK-003 | Insider data exfiltration | Insider | 9 | 🔵 Low | → | SecEng | In Progress |
| RSK-004 | GDPR non-compliance | Compliance | 6 | 🔵 Low | ↓ | DPO | On Track |
| RSK-005 | Cloud misconfiguration | Cloud | 6 | 🔵 Low | ↓ | Cloud SecEng | Complete |

**Trend Key:** ↑ Risk increasing · → Stable · ↓ Risk decreasing

---

## 4. New and Emerging Risks This Period

| Risk | Category | Initial Score | Status | Action Required |
|:---|:---|:---:|:---|:---|
| [e.g., AI-generated phishing increase] | Cyber | 16 | New — assessment in progress | Phishing simulation update; MFA review |
| [e.g., New EU AI Act obligations] | Compliance | 8 | Under assessment | Legal counsel engaged |
| [Risk Title] | [Category] | [Score] | [Status] | [Action] |

---

## 5. KRI Dashboard

### 5a. KRI Status Overview

| Category | Total KRIs | 🟢 Green | 🟡 Yellow | 🔴 Red |
|:---|:---:|:---:|:---:|:---:|
| Vulnerability Management | 6 | [X] | [X] | [X] |
| Identity & Access | 7 | [X] | [X] | [X] |
| Endpoint Security | 5 | [X] | [X] | [X] |
| Network Security | 6 | [X] | [X] | [X] |
| Cloud Security | 6 | [X] | [X] | [X] |
| Third-Party / Supply Chain | 5 | [X] | [X] | [X] |
| Compliance | 5 | [X] | [X] | [X] |
| Incident Response | 5 | [X] | [X] | [X] |
| Data Protection | 5 | [X] | [X] | [X] |
| Human Risk | 5 | [X] | [X] | [X] |
| **TOTAL** | **55** | **[X]** | **[X]** | **[X]** |

### 5b. Red KRIs Requiring Executive Attention

| KRI | Current Value | Red Threshold | Owner | Remediation Plan |
|:---|:---|:---:|:---|:---|
| [KRI Name] | [Value] | [Threshold] | [Owner] | [Plan + date] |
| [KRI Name] | [Value] | [Threshold] | [Owner] | [Plan + date] |

### 5c. KRI Trend Chart (Text Representation)

*[Embed line chart or table showing 6-month KRI trend for top 5 KRIs]*

| KRI | Month -5 | Month -4 | Month -3 | Month -2 | Month -1 | This Month | Trend |
|:---|:---:|:---:|:---:|:---:|:---:|:---:|:---:|
| Critical CVE MTTP | 🟢 5d | 🟢 4d | 🟡 12d | 🔴 18d | 🟡 10d | 🟢 6d | ↓ |
| MFA Enrollment | 🟢 99% | 🟢 99% | 🟢 98% | 🟡 96% | 🟡 95% | 🟢 99% | ↑ |
| EDR Coverage | 🟢 99.5% | 🟢 99.2% | 🟢 99.1% | 🟡 96% | 🟢 99% | 🟢 99.4% | → |
| Phishing Click Rate | 🟡 8% | 🟡 10% | 🔴 18% | 🟡 12% | 🟡 9% | 🟢 5% | ↓ |
| Vendor Assessments Current | 🟢 100% | 🟢 100% | 🟡 95% | 🟡 90% | 🔴 80% | 🟡 92% | ↑ |

---

## 6. Risk Treatment Progress

### Treatment Plans — Status Summary

| Risk ID | Treatment Action | Planned Date | Status | % Complete | Blocker? |
|:---|:---|:---|:---|:---:|:---:|
| RSK-001 | Immutable backup deployment | Q2 2025 | In Progress | 60% | No |
| RSK-001 | Phishing simulation program | Ongoing | Active | — | No |
| RSK-002 | TPRM platform onboarding | Q3 2025 | In Progress | 30% | Budget |
| RSK-003 | UEBA tool deployment | Q4 2025 | Planned | 0% | No |
| RSK-005 | CSPM auto-remediation policies | Q1 2025 | Complete | 100% | — |

### Remediation Budget Tracker

| Risk ID | Approved Budget | Spent to Date | Forecast | On Budget? |
|:---|:---:|:---:|:---:|:---:|
| RSK-001 | $140,000 | $45,000 | $130,000 | ✅ |
| RSK-002 | $90,000 | $15,000 | $95,000 | ⚠️ |
| RSK-003 | $75,000 | $0 | $75,000 | ✅ |

---

## 7. Incident Summary

### Incident Volume

| Severity | This Period | Prior Period | Change |
|:---|:---:|:---:|:---:|
| Critical | [X] | [X] | ↑ / → / ↓ |
| High | [X] | [X] | ↑ / → / ↓ |
| Medium | [X] | [X] | ↑ / → / ↓ |
| Low | [X] | [X] | ↑ / → / ↓ |
| **Total** | **[X]** | **[X]** | |

### Notable Incidents This Period

| Date | Incident Summary | Severity | Status | Business Impact | Lessons Learned |
|:---|:---|:---:|:---|:---|:---|
| [Date] | [Brief summary] | High | Closed | [Impact] | [Key takeaway] |
| [Date] | [Brief summary] | Medium | Open | [Impact] | [Key takeaway] |

### Mean Time Metrics

| Metric | This Period | Prior Period | Target | Status |
|:---|:---:|:---:|:---:|:---:|
| Mean Time to Detect (MTTD) | [Xh] | [Xh] | ≤1hr | 🟢 / 🟡 / 🔴 |
| Mean Time to Respond (MTTR) | [Xh] | [Xh] | ≤4hrs | 🟢 / 🟡 / 🔴 |
| Mean Time to Contain (MTTC) | [Xh] | [Xh] | ≤8hrs | 🟢 / 🟡 / 🔴 |

---

## 8. Compliance and Audit Status

| Framework / Requirement | Status | Last Assessment | Next Assessment | Open Findings | Past Due? |
|:---|:---|:---:|:---:|:---:|:---:|
| SOC 2 Type II | ✅ Current | [Month YYYY] | [Month YYYY] | 2 | No |
| ISO 27001 | ✅ Certified | [Month YYYY] | [Month YYYY] | 0 | No |
| GDPR | 🟡 In Progress | [Month YYYY] | Ongoing | 4 | No |
| PCI DSS | ✅ Current | [Month YYYY] | [Month YYYY] | 1 | No |
| [Other] | [Status] | | | | |

---

## 9. Third-Party Risk Summary

| Tier | Vendor Count | Assessed This Period | Overdue Assessments | High/Critical Findings Open |
|:---:|:---:|:---:|:---:|:---:|
| Tier 1 (Critical) | [X] | [X] | [X] | [X] |
| Tier 2 (High) | [X] | [X] | [X] | [X] |
| Tier 3 (Standard) | [X] | [X] | [X] | — |

**Vendors with Open Critical Findings:**
| Vendor | Finding | Severity | Remediation Due | Status |
|:---|:---|:---:|:---:|:---|
| [Vendor] | [Finding] | Critical | [Date] | In Remediation |

---

## 10. Risk Appetite vs. Actual Exposure

*Compare current risk posture against the organization's defined risk appetite.*

| Risk Domain | Appetite (Max Acceptable) | Current Exposure | Status |
|:---|:---:|:---:|:---:|
| Cyber / Technology Risk | Medium (score ≤12) | [Score] | 🟢 / 🟡 / 🔴 |
| Compliance / Regulatory Risk | Low (score ≤8) | [Score] | 🟢 / 🟡 / 🔴 |
| Third-Party / Supply Chain Risk | Medium (score ≤12) | [Score] | 🟢 / 🟡 / 🔴 |
| Operational Risk | Medium (score ≤10) | [Score] | 🟢 / 🟡 / 🔴 |
| Reputational Risk | Low (score ≤6) | [Score] | 🟢 / 🟡 / 🔴 |

---

## 11. Decisions and Actions Required from Leadership

> This section requires executive input or authorization. Items should be actioned within the reporting period.

| # | Decision / Action Required | Context | Options | Recommended | Owner | By When |
|:---:|:---|:---|:---|:---|:---|:---|
| 1 | [e.g., Approve FY26 security budget increase] | [Context] | [Options] | [Recommendation] | CFO | [Date] |
| 2 | [e.g., Formal risk acceptance for RSK-XXX] | [Context] | Accept / Mitigate | [Recommendation] | CISO + CRO | [Date] |
| 3 | [e.g., Authorize external IR retainer] | [Context] | [Options] | [Recommendation] | COO | [Date] |

---

## 12. Forward Look — Next Period Priorities

| Priority | Action | Owner | Target Date | Success Metric |
|:---:|:---|:---|:---|:---|
| 1 | [e.g., Complete UEBA deployment for insider risk] | SecEng | [Date] | EDR coverage >99% |
| 2 | [e.g., Finalize TPRM platform rollout] | VP Risk | [Date] | All Tier 1 vendors assessed |
| 3 | [e.g., Conduct Q3 tabletop exercise] | SOC | [Date] | Exercise completed + AAR published |

---

## Appendix: Definitions and Methodology

| Term | Definition |
|:---|:---|
| Inherent Risk | Risk level before any controls are applied |
| Residual Risk | Risk level after existing controls are accounted for |
| Risk Appetite | Maximum acceptable level of risk the organization is willing to tolerate |
| Risk Tolerance | Acceptable variation around the risk appetite |
| KRI | Key Risk Indicator — forward-looking metric that signals increasing risk |
| MTTD | Mean Time to Detect — average time from attack start to detection |
| MTTR | Mean Time to Respond — average time from detection to initial containment |

---

*Prepared by the Information Security and Risk Management function. For questions contact: [risk@organization.com]*

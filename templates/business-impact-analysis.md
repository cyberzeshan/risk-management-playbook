# Business Impact Analysis (BIA)

**Organization:** [Organization Name]
**BIA Version:** 1.0
**Analysis Date:** [Date]
**BIA Owner:** [Business Continuity Manager / CISO]
**Review Frequency:** Annual or after significant organizational change

---

## 1. Purpose and Scope

This Business Impact Analysis identifies critical business processes, supporting systems, and resources required to sustain operations. It establishes Recovery Time Objectives (RTOs) and Recovery Point Objectives (RPOs) to guide business continuity and disaster recovery planning.

**In Scope:**
- [Business unit / department / system]
- [Business unit / department / system]

**Out of Scope:**
- [Excluded areas and rationale]

---

## 2. Business Process Inventory

List all business processes within scope, rated by criticality:

| Process ID | Process Name | Business Unit | Process Owner | Criticality | Description |
|:---|:---|:---|:---|:---:|:---|
| BP-001 | [Process Name] | [BU] | [Owner] | Critical / High / Medium / Low | [Brief description] |
| BP-002 | [Process Name] | [BU] | [Owner] | Critical / High / Medium / Low | [Brief description] |
| BP-003 | [Process Name] | [BU] | [Owner] | Critical / High / Medium / Low | [Brief description] |

**Criticality Definitions:**

| Level | Definition |
|:---|:---|
| **Critical** | Failure within 0–4 hours causes existential impact (regulatory, financial, safety) |
| **High** | Failure within 4–24 hours causes significant operational or financial harm |
| **Medium** | Failure within 1–7 days causes moderate impact; workarounds exist |
| **Low** | Failure tolerable for 7+ days; manual processes available |

---

## 3. Impact Assessment by Process

For each critical/high process, complete the impact assessment:

### BP-001: [Process Name]

**Process Description:** [What this process does and why it's important]

**Financial Impact Over Time:**

| Time Without Service | Financial Impact | Basis |
|:---|:---|:---|
| 1 hour | $[Amount] | [Source / calculation basis] |
| 4 hours | $[Amount] | [Source / calculation basis] |
| 24 hours | $[Amount] | [Source / calculation basis] |
| 72 hours | $[Amount] | [Source / calculation basis] |
| 7 days | $[Amount] | [Source / calculation basis] |

**Operational Impact:**
> [Describe the operational consequences — what stops working, what workarounds exist, what cascades]

**Regulatory / Compliance Impact:**
> [Any regulatory obligations (SLAs, reporting deadlines, contractual terms) that are breached]

**Reputational Impact:**
> [Customer-facing impact, media exposure, stakeholder confidence]

**Maximum Tolerable Downtime (MTD):** [Hours/Days] — the absolute limit before impact is unacceptable

---

## 4. Recovery Objectives

### Recovery Time Objective (RTO)

The maximum acceptable time to restore a process/system after a disruption.

### Recovery Point Objective (RPO)

The maximum acceptable data loss, expressed as time (e.g., "4-hour RPO" = restore from a backup no older than 4 hours).

| Process ID | Process Name | Criticality | MTD | RTO | RPO | Notes |
|:---|:---|:---:|:---:|:---:|:---:|:---|
| BP-001 | [Process] | Critical | [Xh] | [Xh] | [Xh] | [Notes] |
| BP-002 | [Process] | High | [Xh] | [Xh] | [Xh] | [Notes] |
| BP-003 | [Process] | Medium | [Xd] | [Xd] | [Xh] | [Notes] |

---

## 5. System and Technology Dependencies

Map each process to its supporting systems:

| Process ID | System / Application | System Owner | Type | Hosting | Current RTO Capability | Current RPO Capability | Gap? |
|:---|:---|:---|:---|:---|:---:|:---:|:---:|
| BP-001 | [System name] | [Owner] | Core / Supporting | On-prem / Cloud / SaaS | [X hours] | [X hours] | Yes / No |
| BP-001 | [System name] | [Owner] | Core / Supporting | On-prem / Cloud / SaaS | [X hours] | [X hours] | Yes / No |
| BP-002 | [System name] | [Owner] | Core / Supporting | On-prem / Cloud / SaaS | [X hours] | [X hours] | Yes / No |

**Gap Analysis:** Where current RTO/RPO capability does not meet the required target, document the gap and remediation requirement.

---

## 6. Resource Requirements for Recovery

For each critical process, document minimum recovery resource requirements:

### Minimum Business Continuity Requirements

| Process | Minimum Staff | Key Roles | Technology | Facilities | Data / Access Required |
|:---|:---|:---|:---|:---|:---|
| BP-001 | [X FTE] | [Roles] | [Systems/tools] | [Location] | [Data/systems access] |
| BP-002 | [X FTE] | [Roles] | [Systems/tools] | [Location] | [Data/systems access] |

### Single Points of Failure

| SPOF | Process Affected | Risk | Mitigation |
|:---|:---|:---|:---|
| [Person / System / Facility] | [BP-XXX] | [Impact if unavailable] | [Redundancy / backup plan] |

---

## 7. Third-Party and Vendor Dependencies

| Vendor / Partner | Service Provided | Processes Dependent | Contractual SLA | Contact for Escalation | BC/DR Assessed? |
|:---|:---|:---|:---|:---|:---|
| [Vendor name] | [Service] | [BP-XXX] | [SLA terms] | [Contact] | Yes / No |

---

## 8. Scenarios Analyzed

| Scenario | Likelihood | Processes Affected | Estimated Impact | Current Preparedness |
|:---|:---:|:---|:---|:---:|
| Ransomware / cyber attack | High | BP-001, BP-002 | $[X] | Medium |
| Primary data center failure | Medium | All | $[X] | High |
| Key personnel unavailability | Medium | BP-001 | $[X] | Low |
| SaaS provider outage | High | BP-003 | $[X] | Medium |
| Natural disaster — office loss | Low | All | $[X] | Medium |
| Telecommunications failure | Medium | BP-001, BP-003 | $[X] | Low |

---

## 9. Gaps and Recommendations

| Gap ID | Gap Description | Affected Process | Priority | Recommended Action | Owner | Target Date |
|:---|:---|:---|:---:|:---|:---|:---|
| GAP-001 | [Gap description] | [BP-XXX] | Critical / High / Medium | [Action] | [Owner] | [Date] |
| GAP-002 | [Gap description] | [BP-XXX] | Critical / High / Medium | [Action] | [Owner] | [Date] |

---

## 10. BIA Summary Dashboard

| Process | Criticality | MTD | RTO Target | RPO Target | RTO Achievable? | RPO Achievable? | Overall Gap |
|:---|:---:|:---:|:---:|:---:|:---:|:---:|:---:|
| [BP-001] | Critical | [X] | [X] | [X] | ✅ / ❌ | ✅ / ❌ | High / Medium / Low / None |
| [BP-002] | High | [X] | [X] | [X] | ✅ / ❌ | ✅ / ❌ | High / Medium / Low / None |
| [BP-003] | Medium | [X] | [X] | [X] | ✅ / ❌ | ✅ / ❌ | High / Medium / Low / None |

---

## 11. Approval and Sign-Off

| Role | Name | Signature | Date |
|:---|:---|:---|:---|
| BIA Owner | | | |
| Process Owners (sampled) | | | |
| CISO | | | |
| CRO / COO | | | |
| Executive Sponsor | | | |

---

## Appendix A: Interview Log

Document BIA interviews conducted to gather process data:

| Date | Interviewee | Role | Department | Key Findings |
|:---|:---|:---|:---|:---|
| [Date] | [Name] | [Role] | [Dept] | [Summary] |

---

## Appendix B: Change Log

| Version | Date | Author | Change Description |
|:---|:---|:---|:---|
| 1.0 | [Date] | [Author] | Initial BIA |

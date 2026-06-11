# FAIR Analysis Worksheet

**Analyst:** [Name]
**Analysis Date:** [Date]
**Review Date:** [Date — typically 12 months]
**Scenario ID:** FAIR-[YYYY]-[XXX]

---

## Step 1: Risk Scenario Definition

> A good FAIR scenario must be specific enough to support quantitative estimation. Vague scenarios produce unreliable results.

| Field | Entry |
|:---|:---|
| **Risk Scenario Title** | [One-sentence descriptive title] |
| **Threat Community** | [Specific actor: ransomware operators / malicious insider / nation-state / etc.] |
| **Asset at Risk** | [Specific system, dataset, or service] |
| **Effect / Harm** | [Specific outcome: data exfiltration / service disruption / fraudulent transaction / etc.] |
| **Trigger Condition** | [What enables this to occur] |

**Full Scenario Statement:**
> "[Specific threat community] gains [type of access] to [specific asset] resulting in [specific effect], due to [vulnerability or weakness]."

**Example:**
> "A financially-motivated ransomware operator encrypts our production ERP system and associated data backups, causing a 72-hour service outage, due to a successful phishing attack bypassing email filters."

---

## Step 2: Threat Event Frequency (TEF)

**Question:** How often does this threat community attempt to act against this asset type in a year?

**Sources used:**
- [ ] DBIR (Verizon Data Breach Investigations Report)
- [ ] IBM X-Force Threat Intelligence Index
- [ ] Organization SIEM/SOC data
- [ ] ISAC threat intelligence
- [ ] Subject matter expert estimate
- [ ] Other: [Source]

| TEF Estimate | Events per Year | Basis |
|:---:|:---:|:---|
| Minimum | [X] | [Justification — conservative scenario] |
| Most Likely | [X] | [Justification — central estimate] |
| Maximum | [X] | [Justification — pessimistic scenario] |

**Notes / Assumptions:**
> [Document key assumptions, data quality, or confidence level in this estimate]

---

## Step 3: Vulnerability Assessment

**Question:** Given a threat event, what percentage of the time does the attacker succeed?

### Threat Capability (TCap) Assessment

| Capability Dimension | Rating (1–10) | Justification |
|:---|:---:|:---|
| Technical sophistication | [X] | [e.g., uses commodity RaaS tools, not custom malware] |
| Resources / funding | [X] | [e.g., well-funded criminal group with support infrastructure] |
| Knowledge of this target | [X] | [e.g., limited reconnaissance; generic targeting] |
| Persistence / determination | [X] | [e.g., will re-attempt if initial access fails] |
| **Average TCap** | **[X]** | |

### Resistance Strength (RS) Assessment

Rate the effectiveness of current controls against this specific threat:

| Control | Effectiveness (1–10) | Notes |
|:---|:---:|:---|
| [e.g., Email filtering / anti-phishing] | [X] | [e.g., Vendor: Proofpoint; blocks ~85% phishing] |
| [e.g., Endpoint Detection and Response] | [X] | [e.g., CrowdStrike deployed on 98% of endpoints] |
| [e.g., Security awareness training] | [X] | [e.g., Annual training only; click rate ~12%] |
| [e.g., Network segmentation] | [X] | [e.g., East-west segmentation partially implemented] |
| [e.g., MFA on privileged accounts] | [X] | [e.g., MFA on VPN and M365 only] |
| **Average RS** | **[X]** | |

### Vulnerability Calculation

```
Vulnerability% = f(TCap, RS)

TCap = [X] / 10
RS   = [X] / 10

If TCap ≈ RS → ~20–30%
If TCap > RS → 40–80%
If TCap < RS → 5–15%
```

| Vulnerability Estimate | % | Basis |
|:---:|:---:|:---|
| Minimum | [X]% | [Controls working at maximum effectiveness] |
| Most Likely | [X]% | [Central estimate based on TCap vs RS] |
| Maximum | [X]% | [Controls degrade or attacker escalates] |

---

## Step 4: Loss Event Frequency (LEF)

```
LEF = TEF × Vulnerability%
```

| | TEF | Vulnerability% | LEF |
|:---:|:---:|:---:|:---:|
| Minimum | [X] | [X]% | [TEF × Vuln%] |
| Most Likely | [X] | [X]% | [TEF × Vuln%] |
| Maximum | [X] | [X]% | [TEF × Vuln%] |

**LEF Summary:** Expected **[LEF likely]** loss events per year, ranging from **[min]** to **[max]**.

---

## Step 5: Loss Magnitude (LM)

Estimate the cost of **one** loss event. Always use ranges.

### Primary Loss Components

| Loss Component | Min | Most Likely | Max | Source / Basis |
|:---|:---:|:---:|:---:|:---|
| **IR & Forensics** | $[X] | $[X] | $[X] | [Vendor quote / Ponemon benchmark] |
| **Legal Counsel** | $[X] | $[X] | $[X] | [Outside counsel hourly × expected hours] |
| **System Restoration** | $[X] | $[X] | $[X] | [IT estimate for rebuild hours × rate] |
| **Productivity Loss** | $[X] | $[X] | $[X] | [Revenue/hr × expected downtime hours] |
| **Data Recreation** | $[X] | $[X] | $[X] | [FTE hours × rate to re-enter/recreate] |
| **Hardware Replacement** | $[X] | $[X] | $[X] | [Asset value / replacement cost] |
| **Primary Loss Subtotal** | **$[X]** | **$[X]** | **$[X]** | |

**Productivity Loss Calculation:**
```
Revenue per hour = Annual Revenue / 2,080 working hours
Downtime = [X] hours (estimated outage duration)
Affected % of business = [X]%
Productivity Loss = Revenue/hr × Downtime × Affected%
```

### Secondary Loss Components

| Loss Component | Min | Most Likely | Max | Source / Basis |
|:---|:---:|:---:|:---:|:---|
| **Regulatory Fines** | $[X] | $[X] | $[X] | [Regulatory penalty schedule / precedent] |
| **Notification Costs** | $[X] | $[X] | $[X] | [$X per record × estimated affected records] |
| **Credit Monitoring** | $[X] | $[X] | $[X] | [$X/person/year × affected individuals] |
| **Litigation / Claims** | $[X] | $[X] | $[X] | [Historical settlement data] |
| **Customer Churn** | $[X] | $[X] | $[X] | [Customer LTV × projected churn %] |
| **Reputational / Brand** | $[X] | $[X] | $[X] | [Marketing/PR cost estimate + impact on pipeline] |
| **Secondary Loss Subtotal** | **$[X]** | **$[X]** | **$[X]** | |

### Total Loss Magnitude

| | Min | Most Likely | Max |
|:---:|:---:|:---:|:---:|
| Primary Loss | $[X] | $[X] | $[X] |
| Secondary Loss | $[X] | $[X] | $[X] |
| **Total LM** | **$[X]** | **$[X]** | **$[X]** |

---

## Step 6: Annual Loss Exposure (ALE)

```
ALE = LEF(likely) × LM(most likely)
```

| Calculation | Value |
|:---|:---:|
| LEF (most likely) | [X] events/year |
| LM (most likely per event) | $[X] |
| **ALE** | **$[X]/year** |

**Range:**
- Conservative ALE (LEF min × LM min): $[X]/year
- **Central ALE (most likely): $[X]/year**
- Pessimistic ALE (LEF max × LM max): $[X]/year

---

## Step 7: Countermeasure Analysis

For each proposed control, estimate the impact on LEF or LM:

### Control 1: [Control Name]

| Field | Value |
|:---|:---|
| **Description** | [What the control does] |
| **Implementation Cost** | $[X] one-time |
| **Annual TCO** | $[X]/year |
| **Effect on LEF** | Reduces from [X] to [X] (via improved Vulnerability% or reduced TCap) |
| **Effect on LM** | Reduces from $[X] to $[X] (via faster recovery, reduced scope, etc.) |
| **New ALE** | $[X]/year |
| **ALE Reduction** | $[X]/year |
| **ROI** | ALE reduction / Annual TCO = [X]x |
| **Recommendation** | Implement / Defer / Reject |

### Control 2: [Control Name]

| Field | Value |
|:---|:---|
| **Description** | [What the control does] |
| **Implementation Cost** | $[X] one-time |
| **Annual TCO** | $[X]/year |
| **Effect on LEF** | [Description] |
| **Effect on LM** | [Description] |
| **New ALE** | $[X]/year |
| **ALE Reduction** | $[X]/year |
| **ROI** | [X]x |
| **Recommendation** | Implement / Defer / Reject |

### Control Portfolio Summary

| Control | Annual TCO | ALE Reduction | ROI | Recommended? |
|:---|:---:|:---:|:---:|:---:|
| [Control 1] | $[X] | $[X] | [X]x | Yes / No |
| [Control 2] | $[X] | $[X] | [X]x | Yes / No |
| [Control 3] | $[X] | $[X] | [X]x | Yes / No |
| **Total** | **$[X]** | **$[X]** | **[X]x** | |

---

## Step 8: Risk Decision

| Field | Value |
|:---|:---|
| **Current ALE** | $[X]/year |
| **ALE After Recommended Controls** | $[X]/year |
| **Annual Control Investment** | $[X]/year |
| **Net Annual Benefit** | $[X]/year |
| **Cumulative ROI (3-year)** | $[X] |
| **Risk Treatment Recommendation** | Mitigate / Transfer / Accept / Avoid |

**Decision Rationale:**
> [Explain the recommended action and key factors driving the decision — ROI, risk appetite, regulatory requirements, feasibility]

---

## Step 9: Assumptions and Limitations

| # | Assumption / Limitation | Impact if Wrong |
|:---:|:---|:---|
| 1 | [e.g., TEF estimate based on DBIR industry average — actual targeting may differ] | [ALE could be 2–3x higher if actively targeted] |
| 2 | [e.g., LM estimate assumes 72-hour maximum outage] | [Extended outage would significantly increase productivity loss] |
| 3 | [e.g., Regulatory fine estimate based on GDPR Article 83 guidance — actual fine uncertain] | [Fine range is extremely wide ($0–$20M)] |

**Confidence Level:** High / Medium / Low

**Recommended Validation:**
> [e.g., "Engage legal counsel to validate regulatory fine estimate before presenting to board"]

---

## Approval

| Role | Name | Date |
|:---|:---|:---|
| Analyst | | |
| Peer Reviewer | | |
| CISO / Risk Owner | | |

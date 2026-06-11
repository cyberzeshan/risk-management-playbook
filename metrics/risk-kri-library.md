# Risk Key Risk Indicator (KRI) Library

**50+ KRIs with thresholds, measurement guidance, and ownership**

---

## What is a KRI?

A Key Risk Indicator (KRI) is a forward-looking metric that signals when risk exposure is increasing — before a loss event occurs. KRIs differ from Key Performance Indicators (KPIs):

| Dimension | KPI | KRI |
|:---|:---|:---|
| Focus | Measuring performance against goals | Signaling increasing risk exposure |
| Direction | Backward-looking (how did we do?) | Forward-looking (what might happen?) |
| Purpose | Optimize operations | Prevent risk events |
| Example | "95% uptime achieved" | "Unpatched critical CVEs > 5 — breach risk rising" |

---

## KRI Threshold Model

Each KRI has three zones:

| Zone | Meaning | Action |
|:---:|:---|:---|
| 🟢 Green | Within tolerance — monitor | No immediate action required |
| 🟡 Yellow | Approaching threshold — elevated attention | Risk owner notified; remediation plan initiated |
| 🔴 Red | Threshold breached — action required | Executive escalation; immediate remediation |

---

## Category 1: Vulnerability Management KRIs

| KRI # | KRI Name | Description | Green | Yellow | Red | Measurement | Owner | Frequency |
|:---|:---|:---|:---:|:---:|:---:|:---|:---|:---:|
| KRI-VM-01 | Critical CVE Mean Time to Patch | Average days to remediate CVSS 9.0+ vulnerabilities | ≤7 days | 8–14 days | >14 days | Vuln scanner (Tenable/Rapid7) | SecOps | Weekly |
| KRI-VM-02 | High CVE Mean Time to Patch | Average days to remediate CVSS 7.0–8.9 vulnerabilities | ≤30 days | 31–45 days | >45 days | Vuln scanner | SecOps | Monthly |
| KRI-VM-03 | Open Critical Vulnerabilities Count | Number of unmitigated CVSS 9.0+ findings | ≤5 | 6–15 | >15 | Vuln scanner | SecOps | Weekly |
| KRI-VM-04 | Internet-Facing Assets Unpatched >30 Days | Count of public-facing assets with unpatched critical/high | 0 | 1–3 | >3 | EASM tool | SecOps | Weekly |
| KRI-VM-05 | Vulnerability Scan Coverage | % of in-scope assets scanned in last 30 days | ≥98% | 90–97% | <90% | Vuln scanner / CMDB | SecOps | Monthly |
| KRI-VM-06 | Pentest Findings Past Due | % of pentest findings not remediated by agreed date | 0% | 1–10% | >10% | Pentest tracker | CISO | Quarterly |

---

## Category 2: Identity and Access Management KRIs

| KRI # | KRI Name | Description | Green | Yellow | Red | Measurement | Owner | Frequency |
|:---|:---|:---|:---:|:---:|:---:|:---|:---|:---:|
| KRI-IAM-01 | MFA Enrollment Rate | % of users enrolled in MFA | ≥99% | 95–98% | <95% | IdP / SSO dashboard | IT Security | Monthly |
| KRI-IAM-02 | Privileged Account Count (Non-PAM) | Number of admin accounts outside PAM controls | 0 | 1–5 | >5 | PAM + AD audit | IAM Team | Monthly |
| KRI-IAM-03 | Orphaned Account Age | Count of accounts not used in >30 days | ≤10 | 11–25 | >25 | IAM / HR integration | IAM Team | Monthly |
| KRI-IAM-04 | Access Review Completion Rate | % of quarterly access reviews completed on time | 100% | 90–99% | <90% | IGA platform | IAM Team | Quarterly |
| KRI-IAM-05 | Elevated Privilege Duration | % of privileged sessions lasting >8 hours | ≤2% | 3–10% | >10% | PAM session logs | IAM Team | Monthly |
| KRI-IAM-06 | Terminated Employee Account Deprovisioning | % of accounts disabled within 24hrs of termination | 100% | 95–99% | <95% | HR/IAM integration | IAM Team | Monthly |
| KRI-IAM-07 | Shared Account Usage | Number of active shared/generic accounts | 0 | 1–3 | >3 | AD / LDAP audit | IAM Team | Monthly |

---

## Category 3: Endpoint Security KRIs

| KRI # | KRI Name | Description | Green | Yellow | Red | Measurement | Owner | Frequency |
|:---|:---|:---|:---:|:---:|:---:|:---|:---|:---:|
| KRI-EP-01 | EDR Coverage Rate | % of managed endpoints with active EDR agent | ≥99% | 95–98% | <95% | EDR console | SecOps | Weekly |
| KRI-EP-02 | Endpoints with Outdated OS | % of endpoints running unsupported OS versions | 0% | 1–3% | >3% | SCCM / MDM | IT Ops | Monthly |
| KRI-EP-03 | EDR Alerts — High Severity Unacknowledged | Count of high severity EDR alerts unacknowledged >4hrs | 0 | 1–3 | >3 | EDR console / SIEM | SOC | Daily |
| KRI-EP-04 | Unmanaged Device Detection | Devices on network not enrolled in MDM | 0 | 1–5 | >5 | NAC / network scan | IT Security | Weekly |
| KRI-EP-05 | Malware Detection Rate | # of malware incidents detected per month | Baseline | +25% above | +50% above | EDR / AV console | SOC | Monthly |

---

## Category 4: Network Security KRIs

| KRI # | KRI Name | Description | Green | Yellow | Red | Measurement | Owner | Frequency |
|:---|:---|:---|:---:|:---:|:---:|:---|:---|:---:|
| KRI-NET-01 | Firewall Rule Review Currency | % of firewall rules reviewed in past 12 months | 100% | 80–99% | <80% | FW management platform | NetSec | Quarterly |
| KRI-NET-02 | Unauthorized Outbound Connections | # of outbound connections to known malicious IPs | 0 | 1–5 | >5 | SIEM / threat intel | SOC | Daily |
| KRI-NET-03 | Network Segmentation Coverage | % of sensitive environments with verified segmentation | 100% | 85–99% | <85% | Micro-segmentation tool | NetSec | Quarterly |
| KRI-NET-04 | IDS/IPS Alert Volume Spike | % increase in IDS alerts vs. 30-day baseline | ≤20% | 21–50% | >50% | IDS console / SIEM | SOC | Daily |
| KRI-NET-05 | Mean Time to Detect (MTTD) | Avg time from incident start to SOC detection | ≤1hr | 1–4hrs | >4hrs | SIEM / SOAR | SOC | Monthly |
| KRI-NET-06 | Mean Time to Respond (MTTR) | Avg time from detection to initial containment | ≤4hrs | 4–12hrs | >12hrs | IR ticketing | SOC | Monthly |

---

## Category 5: Cloud Security KRIs

| KRI # | KRI Name | Description | Green | Yellow | Red | Measurement | Owner | Frequency |
|:---|:---|:---|:---:|:---:|:---:|:---|:---|:---:|
| KRI-CS-01 | Cloud Misconfigurations (Critical) | Count of critical CSPM findings unresolved | 0 | 1–5 | >5 | CSPM tool | Cloud SecEng | Daily |
| KRI-CS-02 | Publicly Accessible Storage Buckets | # of storage buckets/blobs with public read access | 0 | 1 | >1 | CSPM / cloud console | Cloud SecEng | Daily |
| KRI-CS-03 | Overprivileged IAM Roles | # of cloud IAM roles with admin/wildcard permissions not in PAM | ≤5 | 6–20 | >20 | Cloud IAM analyzer | Cloud SecEng | Weekly |
| KRI-CS-04 | Cloud Root Account MFA | # of cloud root/owner accounts without MFA | 0 | — | ≥1 | Cloud console | Cloud SecEng | Daily |
| KRI-CS-05 | Unencrypted Cloud Data Stores | # of databases / S3 buckets without encryption at rest | 0 | 1–3 | >3 | CSPM tool | Cloud SecEng | Weekly |
| KRI-CS-06 | Cloud Log Coverage | % of cloud accounts with audit logging enabled | 100% | 90–99% | <90% | CSPM / cloud console | Cloud SecEng | Weekly |

---

## Category 6: Third-Party and Supply Chain KRIs

| KRI # | KRI Name | Description | Green | Yellow | Red | Measurement | Owner | Frequency |
|:---|:---|:---:|:---:|:---:|:---:|:---|:---|:---:|
| KRI-TP-01 | Tier 1 Vendors Without Current Assessment | # of critical vendors without assessment in past 12 months | 0 | 1–2 | >2 | TPRM platform | VP Risk | Quarterly |
| KRI-TP-02 | Vendor High/Critical Findings Open | # of high/critical findings from vendor assessments not remediated | ≤3 | 4–10 | >10 | TPRM platform | VP Risk | Monthly |
| KRI-TP-03 | Vendors with Critical System Access Without MFA | # of vendors accessing critical systems without MFA | 0 | — | ≥1 | IAM / VPN logs | IAM Team | Monthly |
| KRI-TP-04 | New High-Risk Vendor Onboardings Without Review | # of new critical vendors approved without security review | 0 | — | ≥1 | Procurement / TPRM | VP Risk | Monthly |
| KRI-TP-05 | Sub-Processor Inventory Currency | % of sub-processor list reviewed/updated in last 6 months | 100% | 80–99% | <80% | TPRM platform | DPO | Quarterly |

---

## Category 7: Compliance and Regulatory KRIs

| KRI # | KRI Name | Description | Green | Yellow | Red | Measurement | Owner | Frequency |
|:---|:---|:---:|:---:|:---:|:---:|:---|:---|:---:|
| KRI-CP-01 | Compliance Control Gaps | # of in-scope compliance controls rated as failing or non-compliant | 0 | 1–5 | >5 | GRC platform | Compliance | Monthly |
| KRI-CP-02 | Policy Review Currency | # of security policies not reviewed in past 12 months | 0 | 1–3 | >3 | GRC / policy management | Compliance | Monthly |
| KRI-CP-03 | Privacy DSARs Past Due | # of data subject access requests not fulfilled within regulatory SLA | 0 | 1 | >1 | DSAR tracker | DPO | Monthly |
| KRI-CP-04 | Regulatory Finding Remediation Rate | % of regulatory audit findings remediated by agreed date | 100% | 85–99% | <85% | GRC platform | Compliance | Quarterly |
| KRI-CP-05 | Mandatory Training Completion Rate | % of employees completing annual security awareness training | ≥98% | 90–97% | <90% | LMS | HR / SecAware | Quarterly |

---

## Category 8: Incident Response KRIs

| KRI # | KRI Name | Description | Green | Yellow | Red | Measurement | Owner | Frequency |
|:---|:---|:---:|:---:|:---:|:---:|:---|:---|:---:|
| KRI-IR-01 | Security Incidents (High/Critical) | # of confirmed high or critical severity incidents per month | ≤2 | 3–5 | >5 | SIEM / IR platform | SOC | Monthly |
| KRI-IR-02 | Incident Response Plan Test Currency | Months since last IRP tabletop or simulation | ≤12 months | 13–18 months | >18 months | IR records | CISO | Annual |
| KRI-IR-03 | Open Critical Incidents Past SLA | # of critical incidents open past 24-hour SLA | 0 | 1 | >1 | IR ticketing | SOC | Daily |
| KRI-IR-04 | Repeat Incidents (Same Root Cause) | # of incidents with same root cause within 6 months | 0 | 1 | >1 | IR post-mortems | SOC | Monthly |
| KRI-IR-05 | IR Escalation Rate | % of incidents requiring executive notification | ≤5% | 6–15% | >15% | IR platform | CISO | Monthly |

---

## Category 9: Data Protection KRIs

| KRI # | KRI Name | Description | Green | Yellow | Red | Measurement | Owner | Frequency |
|:---|:---|:---:|:---:|:---:|:---:|:---|:---|:---:|
| KRI-DP-01 | DLP Policy Violation Rate | # of critical DLP alerts (confirmed exfiltration attempt) per month | 0 | 1–3 | >3 | DLP platform | SecOps | Monthly |
| KRI-DP-02 | Data Classification Coverage | % of data stores with accurate classification tags | ≥95% | 80–94% | <80% | Data catalog / DSPM | Data Gov | Quarterly |
| KRI-DP-03 | Encryption Coverage — Data at Rest | % of sensitive data stores with encryption at rest | 100% | 95–99% | <95% | DSPM / CSPM | Cloud SecEng | Monthly |
| KRI-DP-04 | Backup Test Success Rate | % of backup restoration tests completed successfully | 100% | 90–99% | <90% | Backup platform | IT Ops | Monthly |
| KRI-DP-05 | Data Retention Policy Compliance | % of data stores compliant with retention schedules | ≥95% | 80–94% | <80% | Data catalog | DPO | Quarterly |

---

## Category 10: Human Risk KRIs

| KRI # | KRI Name | Description | Green | Yellow | Red | Measurement | Owner | Frequency |
|:---|:---|:---:|:---:|:---:|:---:|:---|:---|:---:|
| KRI-HR-01 | Phishing Simulation Click Rate | % of employees who click on simulated phishing emails | ≤5% | 6–15% | >15% | Phishing platform | SecAware | Monthly |
| KRI-HR-02 | Phishing Simulation Reporting Rate | % of employees who report simulated phishing | ≥50% | 25–49% | <25% | Phishing platform | SecAware | Monthly |
| KRI-HR-03 | High-Risk Security Training Completion | % of employees in high-risk roles with current specialized training | 100% | 90–99% | <90% | LMS | HR / SecAware | Quarterly |
| KRI-HR-04 | Insider Threat UEBA Alerts (High) | # of high severity insider threat alerts unreviewed >48hrs | 0 | 1–3 | >3 | UEBA platform | SOC | Weekly |
| KRI-HR-05 | New Hire Security Onboarding Completion | % of new hires completing security onboarding within 5 days | 100% | 90–99% | <90% | LMS / HRIS | HR | Monthly |

---

## KRI Governance

### Ownership Model

| KRI Owner | Scope |
|:---|:---|
| CISO | Strategic KRIs; escalation thresholds; board reporting |
| SecOps / SOC | Operational security KRIs; daily/weekly tracking |
| IAM Team | Identity and access KRIs |
| Cloud SecEng | Cloud security KRIs |
| Compliance / DPO | Compliance and data protection KRIs |
| IT Ops | Endpoint, backup, and infrastructure KRIs |
| VP Risk | Third-party and supply chain KRIs |

### KRI Review Process

1. **Daily:** SOC reviews security operations KRIs in SIEM/SOAR dashboard
2. **Weekly:** SecOps team reviews all red/yellow status KRIs
3. **Monthly:** Risk Committee reviews full KRI dashboard; trends reported to CISO
4. **Quarterly:** Board Risk Committee receives aggregated KRI summary
5. **Annually:** All KRI thresholds reviewed against risk appetite statement

### Threshold Calibration

Thresholds should be calibrated based on:
- Organizational risk appetite statement
- Industry benchmarking data (DBIR, ISACs)
- Historical baseline from prior 12 months
- Regulatory requirements (specific KRIs may have regulatory mandates)

---

*Reference: ISACA Risk IT Framework, NIST SP 800-137 (ISCM), CIS Controls v8 Metrics*

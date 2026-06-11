# Third-Party Risk Assessment Questionnaire

**Vendor / Supplier Name:** [Vendor Name]
**Assessment Date:** [Date]
**Assessment Version:** 1.0
**Assessor:** [Name / Role]
**Vendor Contact:** [Name, Title, Email]
**Contract / Engagement Type:** [SaaS / Managed Service / Professional Services / Hardware / etc.]

---

## Instructions

This questionnaire must be completed by an authorized representative of the vendor. All responses should be supported by documentation (policies, audit reports, certifications) where indicated. Responses will be validated during the assessment process.

**Response Guide:**
- **Yes** — Control is fully implemented and documented
- **Partial** — Control is partially implemented; describe gaps
- **No** — Control is not implemented; describe compensating controls if any
- **N/A** — Not applicable; provide justification

---

## Section 1: Organizational Security Governance (10 Controls)

| # | Control | Response | Evidence Required | Notes |
|:---|:---|:---:|:---|:---|
| 1.1 | Does your organization have a documented Information Security Policy? | Yes / Partial / No / N/A | Copy of policy or executive summary | |
| 1.2 | Is the security policy reviewed and approved by executive leadership annually? | Yes / Partial / No / N/A | Review record / version history | |
| 1.3 | Do you maintain a dedicated security function (CISO, security team, or equivalent)? | Yes / Partial / No / N/A | Org chart / role descriptions | |
| 1.4 | Are security roles and responsibilities formally documented and assigned? | Yes / Partial / No / N/A | RACI or role definitions | |
| 1.5 | Do you conduct an annual risk assessment of your organization? | Yes / Partial / No / N/A | Risk assessment report / summary | |
| 1.6 | Do you maintain a risk register with tracked remediation? | Yes / Partial / No / N/A | Sample register (redacted) | |
| 1.7 | Have you achieved or are you pursuing a security certification (ISO 27001, SOC 2, FedRAMP)? | Yes / Partial / No / N/A | Certification / audit report | |
| 1.8 | Do you have cyber liability insurance? | Yes / Partial / No / N/A | Certificate of insurance | |
| 1.9 | Do you have a formal security awareness training program for all staff? | Yes / Partial / No / N/A | Training records / completion rates | |
| 1.10 | Do you perform background checks on employees with access to client data? | Yes / Partial / No / N/A | Background check policy | |

---

## Section 2: Access Control and Identity Management (12 Controls)

| # | Control | Response | Evidence Required | Notes |
|:---|:---|:---:|:---|:---|
| 2.1 | Do you enforce multi-factor authentication (MFA) for all systems accessing client data? | Yes / Partial / No / N/A | MFA policy / screenshot | |
| 2.2 | Do you follow the principle of least privilege for access provisioning? | Yes / Partial / No / N/A | Access control policy | |
| 2.3 | Do you conduct quarterly access reviews? | Yes / Partial / No / N/A | Access review records | |
| 2.4 | Are privileged accounts (admin, root) managed via a Privileged Access Management (PAM) solution? | Yes / Partial / No / N/A | PAM tool evidence | |
| 2.5 | Are shared or generic accounts prohibited or tightly controlled? | Yes / Partial / No / N/A | Account management policy | |
| 2.6 | Is access to client data logged and monitored? | Yes / Partial / No / N/A | Log management policy | |
| 2.7 | Do you use a centralized Identity Provider (IdP) with SSO capabilities? | Yes / Partial / No / N/A | IdP documentation | |
| 2.8 | Are user accounts automatically deprovisioned upon termination? | Yes / Partial / No / N/A | Offboarding process / SLA | |
| 2.9 | Do you have a formal access request and approval workflow? | Yes / Partial / No / N/A | Workflow documentation | |
| 2.10 | Are remote access sessions encrypted (VPN, Zero Trust, etc.)? | Yes / Partial / No / N/A | Remote access policy | |
| 2.11 | Is physical access to facilities housing client data controlled and logged? | Yes / Partial / No / N/A | Physical access logs | |
| 2.12 | Do you segregate duties for financial and administrative functions? | Yes / Partial / No / N/A | Segregation policy | |

---

## Section 3: Data Protection and Privacy (10 Controls)

| # | Control | Response | Evidence Required | Notes |
|:---|:---|:---:|:---|:---|
| 3.1 | Do you maintain a data inventory / data map for all client data processed? | Yes / Partial / No / N/A | Data inventory (redacted) | |
| 3.2 | Is data classified by sensitivity level (e.g., Public, Internal, Confidential, Restricted)? | Yes / Partial / No / N/A | Classification policy | |
| 3.3 | Is data encrypted at rest using AES-256 or equivalent? | Yes / Partial / No / N/A | Encryption standard documentation | |
| 3.4 | Is data encrypted in transit using TLS 1.2+ or equivalent? | Yes / Partial / No / N/A | TLS configuration evidence | |
| 3.5 | Do you have a formal Data Retention and Disposal Policy? | Yes / Partial / No / N/A | Copy of policy | |
| 3.6 | Is customer data securely deleted / overwritten upon contract termination? | Yes / Partial / No / N/A | Disposal procedure | |
| 3.7 | Do you comply with applicable privacy regulations (GDPR, CCPA, HIPAA, etc.)? | Yes / Partial / No / N/A | Compliance attestation / DPA | |
| 3.8 | Do you have a Data Processing Agreement (DPA) template available? | Yes / Partial / No / N/A | DPA document | |
| 3.9 | Do you have a process for handling Data Subject Access Requests (DSARs)? | Yes / Partial / No / N/A | DSAR procedure | |
| 3.10 | Is client data logically segregated from other client environments? | Yes / Partial / No / N/A | Architecture diagram | |

---

## Section 4: Network and Infrastructure Security (10 Controls)

| # | Control | Response | Evidence Required | Notes |
|:---|:---|:---:|:---|:---|
| 4.1 | Do you employ network segmentation to isolate sensitive systems? | Yes / Partial / No / N/A | Network diagram | |
| 4.2 | Is a next-generation firewall (NGFW) deployed and managed? | Yes / Partial / No / N/A | Firewall policy | |
| 4.3 | Do you deploy intrusion detection / prevention systems (IDS/IPS)? | Yes / Partial / No / N/A | IDS/IPS documentation | |
| 4.4 | Do you perform quarterly vulnerability scans on internet-facing systems? | Yes / Partial / No / N/A | Scan report (redacted) | |
| 4.5 | Do you conduct annual penetration testing by a qualified third party? | Yes / Partial / No / N/A | Pentest report summary | |
| 4.6 | Is a Security Information and Event Management (SIEM) solution deployed? | Yes / Partial / No / N/A | SIEM documentation | |
| 4.7 | Do you have a formal patch management process with defined SLAs? | Yes / Partial / No / N/A | Patch management policy | |
| 4.8 | Are production environments separated from development and testing? | Yes / Partial / No / N/A | Environment separation evidence | |
| 4.9 | Do you perform network penetration testing annually? | Yes / Partial / No / N/A | Pentest scope / report | |
| 4.10 | Is DNS security (DNSSEC, DNS filtering) implemented? | Yes / Partial / No / N/A | DNS security documentation | |

---

## Section 5: Endpoint and Application Security (8 Controls)

| # | Control | Response | Evidence Required | Notes |
|:---|:---|:---:|:---|:---|
| 5.1 | Is Endpoint Detection and Response (EDR) deployed on all endpoints? | Yes / Partial / No / N/A | EDR policy / coverage metrics | |
| 5.2 | Are all endpoints managed via Mobile Device Management (MDM) or equivalent? | Yes / Partial / No / N/A | MDM policy | |
| 5.3 | Is a secure software development lifecycle (SSDLC) followed? | Yes / Partial / No / N/A | SSDLC policy | |
| 5.4 | Is static application security testing (SAST) performed in the CI/CD pipeline? | Yes / Partial / No / N/A | SAST tool evidence | |
| 5.5 | Is dynamic application security testing (DAST) performed before production releases? | Yes / Partial / No / N/A | DAST results | |
| 5.6 | Are third-party libraries and dependencies scanned for known vulnerabilities (SCA)? | Yes / Partial / No / N/A | SCA tool documentation | |
| 5.7 | Do you conduct web application penetration testing annually? | Yes / Partial / No / N/A | Pentest report summary | |
| 5.8 | Is a Web Application Firewall (WAF) deployed for internet-facing applications? | Yes / Partial / No / N/A | WAF configuration evidence | |

---

## Section 6: Incident Response and Business Continuity (10 Controls)

| # | Control | Response | Evidence Required | Notes |
|:---|:---|:---:|:---|:---|
| 6.1 | Do you have a documented Incident Response Plan (IRP)? | Yes / Partial / No / N/A | IRP document / summary | |
| 6.2 | Is the IRP tested at least annually (tabletop or simulation)? | Yes / Partial / No / N/A | Test record / AAR | |
| 6.3 | Do you have a 24/7 security incident response capability? | Yes / Partial / No / N/A | IR capability description | |
| 6.4 | What is your contractual SLA for notifying clients of a security incident affecting their data? | [Time period] | SLA documentation | |
| 6.5 | Have you experienced a data breach or security incident in the past 3 years? | Yes / No | If yes, provide summary | |
| 6.6 | Do you have a Business Continuity Plan (BCP) covering critical services? | Yes / Partial / No / N/A | BCP document / summary | |
| 6.7 | Do you have a Disaster Recovery Plan (DRP) with defined RTO/RPO? | Yes / Partial / No / N/A | DRP summary with RTO/RPO | |
| 6.8 | Is the DRP tested at least annually? | Yes / Partial / No / N/A | Test record | |
| 6.9 | Are data backups performed at a frequency consistent with your RPO? | Yes / Partial / No / N/A | Backup schedule / policy | |
| 6.10 | Are backup restoration procedures tested quarterly? | Yes / Partial / No / N/A | Restore test records | |

---

## Section 7: Cloud Security (8 Controls)

| # | Control | Response | Evidence Required | Notes |
|:---|:---|:---:|:---|:---|
| 7.1 | Which cloud service providers (CSPs) do you use? | [List CSPs] | | |
| 7.2 | Are cloud environments protected by a Cloud Security Posture Management (CSPM) tool? | Yes / Partial / No / N/A | CSPM tool name / coverage | |
| 7.3 | Is Infrastructure-as-Code (IaC) used with security scanning in the pipeline? | Yes / Partial / No / N/A | IaC scanning tool | |
| 7.4 | Is cloud access managed through IAM roles with least privilege? | Yes / Partial / No / N/A | IAM policy documentation | |
| 7.5 | Are all cloud storage buckets and databases private by default? | Yes / Partial / No / N/A | Configuration documentation | |
| 7.6 | Do you maintain a cloud asset inventory? | Yes / Partial / No / N/A | Inventory sample | |
| 7.7 | Is cloud-native logging (CloudTrail, Azure Monitor, GCP Audit) enabled? | Yes / Partial / No / N/A | Logging configuration | |
| 7.8 | Are cloud workloads protected with workload protection (CWPP) tools? | Yes / Partial / No / N/A | CWPP tool evidence | |

---

## Section 8: Sub-Processor and Fourth-Party Management (6 Controls)

| # | Control | Response | Evidence Required | Notes |
|:---|:---|:---:|:---|:---|
| 8.1 | Do you use sub-processors (third parties) who may access client data? | Yes / No | List of sub-processors | |
| 8.2 | Are all sub-processors assessed for security before engagement? | Yes / Partial / No / N/A | Assessment process | |
| 8.3 | Do sub-processors have contractual security requirements? | Yes / Partial / No / N/A | Contract clause examples | |
| 8.4 | Are clients notified before adding new sub-processors? | Yes / Partial / No / N/A | Notification process | |
| 8.5 | Are sub-processors reviewed annually? | Yes / Partial / No / N/A | Review records | |
| 8.6 | Are sub-processors included in your business continuity planning? | Yes / Partial / No / N/A | BCP documentation | |

---

## Section 9: Compliance and Audit (6 Controls)

| # | Control | Response | Evidence Required | Notes |
|:---|:---|:---:|:---|:---|
| 9.1 | Are you subject to any regulatory compliance requirements (PCI DSS, HIPAA, FedRAMP, ISO 27001)? | Yes / No | List applicable frameworks | |
| 9.2 | Have you received a SOC 2 Type II or equivalent audit report in the past 12 months? | Yes / No | Provide audit report or summary | |
| 9.3 | Are internal security audits conducted annually? | Yes / Partial / No / N/A | Audit report summary | |
| 9.4 | Do you permit client-initiated security audits or assessments? | Yes / No / With notice | Audit rights clause | |
| 9.5 | Are any open findings from your most recent audit? | Yes / No | Findings summary / remediation status | |
| 9.6 | Do you maintain compliance documentation available for client review? | Yes / Partial / No / N/A | Compliance evidence package | |

---

## Section 10: Physical Security (5 Controls)

| # | Control | Response | Evidence Required | Notes |
|:---|:---|:---:|:---|:---|
| 10.1 | Are data centers and offices protected with physical access controls (badge, biometric)? | Yes / Partial / No / N/A | Physical security policy | |
| 10.2 | Are physical access logs maintained and reviewed? | Yes / Partial / No / N/A | Log review process | |
| 10.3 | Are visitor access procedures in place for facilities housing client data? | Yes / Partial / No / N/A | Visitor policy | |
| 10.4 | Is CCTV/surveillance deployed in sensitive areas? | Yes / Partial / No / N/A | Surveillance policy | |
| 10.5 | Is media (hard drives, tapes) containing client data securely disposed of? | Yes / Partial / No / N/A | Media disposal policy / certificate | |

---

## Vendor Attestation

By signing below, the vendor representative attests that all responses are accurate and complete to the best of their knowledge. The vendor agrees to notify the requesting organization within 30 days of any material change that would alter the responses provided.

| Field | Detail |
|:---|:---|
| **Authorized Representative Name** | |
| **Title** | |
| **Email Address** | |
| **Phone Number** | |
| **Date** | |
| **Signature** | |

---

## Assessor Scoring Summary

**Internal Use Only — Do Not Share with Vendor**

| Section | Controls | Yes | Partial | No | N/A | Compliance % |
|:---|:---:|:---:|:---:|:---:|:---:|:---:|
| 1. Governance | 10 | | | | | |
| 2. Access Control | 12 | | | | | |
| 3. Data Protection | 10 | | | | | |
| 4. Network Security | 10 | | | | | |
| 5. Endpoint/AppSec | 8 | | | | | |
| 6. IR & BCP | 10 | | | | | |
| 7. Cloud Security | 8 | | | | | |
| 8. Sub-Processors | 6 | | | | | |
| 9. Compliance | 6 | | | | | |
| 10. Physical | 5 | | | | | |
| **TOTAL** | **85** | | | | | |

**Overall Vendor Risk Rating:** 🔴 Critical / 🟠 High / 🟡 Medium / 🔵 Low / ⚪ Minimal

**Assessment Recommendation:** Approve / Conditional Approval / Reject

**Conditions / Required Remediation:**
> [List any conditions that must be met before or after engagement approval]

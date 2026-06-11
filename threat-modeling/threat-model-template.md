# Threat Model

**System / Application:** [System Name]
**Version / Release:** [e.g., v2.3 or Sprint 42]
**Threat Model ID:** TM-[YYYY]-[XXX]
**Created By:** [Name / Team]
**Date:** [Date]
**Last Updated:** [Date]
**Methodology:** STRIDE / PASTA / LINDDUN / Custom

---

## 1. System Overview

**Description:**
> [Describe the system in 2–3 sentences. What does it do? Who uses it? What data does it handle?]

**Technology Stack:**

| Layer | Technology |
|:---|:---|
| Frontend | [e.g., React 18, Next.js] |
| Backend | [e.g., Node.js, Python/FastAPI] |
| Database | [e.g., PostgreSQL, DynamoDB] |
| Infrastructure | [e.g., AWS ECS, Kubernetes] |
| Authentication | [e.g., Auth0, Cognito, internal] |
| External Dependencies | [APIs, SaaS services] |

**Deployment Environment:** Development / Staging / Production
**Data Classification:** Public / Internal / Confidential / Restricted

---

## 2. Scope and Boundaries

**In Scope:**
- [ ] [Component 1]
- [ ] [Component 2]
- [ ] [Data flow from X to Y]

**Out of Scope:**
- [ ] [Component / reason for exclusion]
- [ ] [Third-party system managed by vendor]

**Assumptions:**
> [List assumptions made during this threat model, e.g., "AWS infrastructure is managed by the platform team and separately reviewed"]

---

## 3. Assets

List the assets this system processes, stores, or transmits:

| Asset | Classification | Description | Business Value |
|:---|:---:|:---|:---:|
| [e.g., Customer PII] | Confidential | Names, emails, addresses | High |
| [e.g., Payment tokens] | Restricted | Tokenized card references | Critical |
| [e.g., Session tokens] | Confidential | Authentication session state | High |
| [e.g., Application logs] | Internal | Operational log data | Medium |

---

## 4. Actors

| Actor | Type | Trust Level | Description |
|:---|:---|:---:|:---|
| End User | External | Low | Authenticated customer using the application |
| Anonymous User | External | None | Unauthenticated visitor |
| Admin User | Internal | High | Internal staff with elevated privileges |
| Background Service | Internal | Medium | Automated jobs, cron tasks |
| [Third-party API] | External | Medium | [What trust we place in it] |
| Attacker | External | None | Malicious actor attempting to compromise system |

---

## 5. Data Flow Diagram

> **Attach DFD or describe flows below.** See `data-flow-diagram-guide.md` for DFD creation guidance.

**Key Data Flows:**

| Flow ID | Source | Destination | Data Transferred | Protocol | Encrypted? | Trust Boundary Crossed? |
|:---|:---|:---|:---|:---|:---:|:---:|
| DF-01 | User Browser | Frontend CDN | HTTP request | HTTPS | Yes | Yes — Internet |
| DF-02 | Frontend | Backend API | API requests + JWT | HTTPS | Yes | No |
| DF-03 | Backend API | Database | SQL queries + results | TLS | Yes | No |
| DF-04 | Backend API | Payment Gateway | Payment data | HTTPS | Yes | Yes — External SaaS |
| DF-05 | Payment Gateway | Backend API | Webhook events | HTTPS | Yes | Yes — External SaaS |

---

## 6. Trust Boundaries

| Boundary | Location | Significance |
|:---|:---|:---|
| TB-01 | Internet ↔ Load Balancer | All external traffic enters here |
| TB-02 | Application ↔ Database | DB access requires service account credentials |
| TB-03 | Application ↔ External API | Third-party trust; webhook validation required |
| TB-04 | User ↔ Admin Roles | Different permission levels, separate auth flows |

---

## 7. Threat Identification

For each system element, identify applicable threats:

### 7.1 Threats by Component

| Threat ID | Component | Threat Category | Threat Description | Affected Asset | Attack Vector |
|:---|:---|:---|:---|:---|:---|
| T-001 | Login API | Spoofing | Credential stuffing via automated login attempts | User accounts | External — Internet |
| T-002 | Session Store | Tampering | Session token manipulation if store accessible | Session tokens | Internal |
| T-003 | Admin Panel | Spoofing | Phished admin credentials bypass MFA | Admin access | External — Email |
| T-004 | API Response | Info Disclosure | Verbose error messages reveal internal paths | Application logic | External — Internet |
| T-005 | File Upload | DoS | Large file floods storage / exhausts processing | Application availability | External — Internet |
| T-006 | Backend API | Elevation of Privilege | IDOR allows user to access another user's data | Customer PII | External — Internet |
| T-007 | [Component] | [Category] | [Description] | [Asset] | [Vector] |

---

## 8. Threat Rating

Rate each threat using DREAD or CVSS:

### DREAD Scoring

| Factor | 1 (Low) | 2 (Medium) | 3 (High) |
|:---|:---|:---|:---|
| Damage | Minimal impact | Moderate impact | Severe/critical impact |
| Reproducibility | Requires special circumstances | Reproducible with effort | Always reproducible |
| Exploitability | Expert required | Some skill required | No skill required |
| Affected Users | Few users | Some users | All users |
| Discoverability | Requires source access | Documented behavior | Obvious to any user |

| Threat ID | D | R | E | A | D | Total | Priority |
|:---|:---:|:---:|:---:|:---:|:---:|:---:|:---|
| T-001 | 3 | 3 | 3 | 3 | 3 | 27 | Critical |
| T-002 | 3 | 1 | 2 | 3 | 1 | 20 | High |
| T-003 | 3 | 2 | 2 | 3 | 2 | 24 | Critical |
| T-004 | 2 | 3 | 3 | 2 | 3 | 26 | Critical |
| T-005 | 2 | 3 | 3 | 3 | 3 | 28 | Critical |
| T-006 | 3 | 2 | 2 | 2 | 2 | 22 | High |

---

## 9. Mitigations

| Threat ID | Mitigation | Type | Implementation Notes | Owner | Priority | Status |
|:---|:---|:---|:---|:---|:---:|:---|
| T-001 | Implement MFA + account lockout after 5 failed attempts | Preventive | Use TOTP or SMS MFA; exponential backoff lockout | Auth Team | Critical | Open |
| T-002 | Redis ACL + network segmentation; no public exposure | Preventive | Session store must not be accessible outside backend | Platform | High | In Progress |
| T-003 | Phishing-resistant MFA (WebAuthn) for admin accounts | Preventive | Hardware key or passkey enrollment | IT Security | Critical | Open |
| T-004 | Implement generic error handler; suppress stack traces | Preventive | Return error code only; log detail server-side | Dev Team | Critical | Open |
| T-005 | File size limit (10MB max) + async queue for processing | Preventive | Return 413 for oversized uploads | Platform | Critical | Open |
| T-006 | Add authorization check on every resource-by-ID endpoint | Preventive | Verify resource owner == requesting user | Dev Team | High | Open |

---

## 10. Residual Risk

After mitigations are applied, document accepted residual risk:

| Threat ID | Residual Threat | Residual Risk Level | Acceptance Rationale | Accepted By |
|:---|:---|:---:|:---|:---|
| T-001 | Sophisticated targeted account takeover | Low | MFA significantly reduces feasibility | CISO |
| T-003 | Nation-state spearphish against exec admin | Medium | Accepted; WebAuthn mitigates most scenarios | Risk Committee |

---

## 11. Open Issues and Follow-Up

| Issue | Owner | Due Date | Notes |
|:---|:---|:---|:---|
| [Pending pentest to validate T-004 mitigation] | Security Team | [Date] | |
| [DFD needs update after new payment flow addition] | Architect | [Date] | |

---

## 12. Approval

| Role | Name | Signature | Date |
|:---|:---|:---|:---|
| Threat Model Author | | | |
| Security Architect | | | |
| Product Owner | | | |
| CISO / Security Lead | | | |

---

## Appendix: Threat History

| Date | Version | Author | Change |
|:---|:---|:---|:---|
| [Date] | 1.0 | [Author] | Initial threat model |

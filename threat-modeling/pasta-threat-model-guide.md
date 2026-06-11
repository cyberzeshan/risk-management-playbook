# PASTA Threat Modeling Guide

**Framework:** PASTA — Process for Attack Simulation and Threat Analysis
**Origin:** Tony UcedaVélez and Marco Morana (2012)
**Focus:** Risk-centric, attacker-centric; aligns threat modeling to business risk
**Best For:** Enterprise systems with complex business logic and regulatory requirements

---

## Why PASTA?

PASTA differs from STRIDE in that it is **risk-centric and attacker-centric**. Rather than enumerating all theoretical threats, PASTA simulates attacker behavior and ties findings directly to business impact. It is better suited to:

- Systems with high business risk and regulatory exposure
- Applications handling PII, financial data, or critical infrastructure
- Organizations that need threat model outputs in business language for executives

---

## PASTA's 7 Stages

```
Stage I   → Define Objectives
Stage II  → Define Technical Scope
Stage III → Application Decomposition
Stage IV  → Threat Analysis
Stage V   → Vulnerability and Weakness Analysis
Stage VI  → Attack Modeling
Stage VII → Risk and Impact Analysis
```

---

## Stage I: Define Business Objectives

**Goal:** Anchor the threat model in business risk, not just technical vulnerabilities.

### Key Activities

1. Identify the business use case for the application/system
2. Define what data is processed, stored, or transmitted
3. Identify regulatory and compliance requirements
4. Identify top business risks and feared outcomes
5. Define the threat model's scope and boundaries

### Output Template

| Field | Detail |
|:---|:---|
| **Application / System Name** | [Name] |
| **Business Purpose** | [What business function does this serve?] |
| **Data Classification** | [Public / Internal / Confidential / Restricted] |
| **Regulatory Requirements** | [PCI DSS / HIPAA / GDPR / SOC 2 / etc.] |
| **Top 3 Business Risks** | 1. [Risk] 2. [Risk] 3. [Risk] |
| **Key Stakeholders** | [CISO, Product, Legal, Compliance] |
| **Threat Model Owner** | [Name / Role] |
| **Scope Boundaries** | [What is in and out of scope] |

---

## Stage II: Define Technical Scope

**Goal:** Inventory all technical components within scope.

### Key Activities

1. Enumerate all infrastructure components (servers, cloud services, network)
2. Map all data flows and integration points
3. Identify external dependencies (APIs, third-party services)
4. Document authentication and authorization mechanisms
5. Identify deployment and runtime environment

### Technical Inventory Template

| Component | Type | Technology | Version | Hosting | Exposure |
|:---|:---|:---|:---|:---|:---|
| Web Frontend | Application | React 18 | 18.2 | AWS CloudFront | Internet |
| Backend API | Application | Node.js | 20.x | AWS ECS | Internet |
| Orders Database | Data Store | PostgreSQL | 15 | AWS RDS | Internal |
| Cache Layer | Infrastructure | Redis | 7.x | AWS ElastiCache | Internal |
| Payment Gateway | External API | Stripe | v3 | SaaS | Internet |
| Identity Provider | External API | Auth0 | — | SaaS | Internet |

---

## Stage III: Application Decomposition

**Goal:** Understand how the application works so we can model how attackers would interact with it.

### Key Activities

1. Create a Data Flow Diagram (DFD) — see `data-flow-diagram-guide.md`
2. Identify entry and exit points
3. Identify privilege boundaries and trust levels
4. Map authentication and session management
5. Map data flows and transformations

### Entry Point Inventory

| Entry Point | Protocol | Authentication Required | Trust Level | Notes |
|:---|:---|:---|:---|:---|
| `/api/login` | HTTPS POST | None | Untrusted (pre-auth) | Rate limit critical |
| `/api/checkout` | HTTPS POST | JWT Bearer | Authenticated user | Validate cart server-side |
| `/api/admin/*` | HTTPS | MFA + JWT | Admin role | Separate admin subdomain |
| Payment webhook | HTTPS POST | HMAC signature | Stripe (trusted) | Verify sig before processing |
| S3 Upload endpoint | HTTPS | Presigned URL | Authenticated user | Validate file type/size |

### Trust Levels

| Trust Level | Description | Examples |
|:---:|:---|:---|
| 0 | Anonymous / Internet | Unauthenticated users, web crawlers |
| 1 | Authenticated User | Logged-in customer |
| 2 | Trusted External System | Payment gateway webhooks |
| 3 | Internal Service | Microservice-to-microservice (internal) |
| 4 | Privileged Internal | Admin users, DevOps engineers |
| 5 | Root / Super Admin | Database admins, infrastructure owners |

---

## Stage IV: Threat Analysis

**Goal:** Identify realistic threats based on threat intelligence and attacker profiles.

### Attacker Profiles

| Attacker Type | Motivation | Skill Level | Resources | Likely Attack Vectors |
|:---|:---|:---|:---|:---|
| Organized Cybercriminal | Financial — data theft, fraud, ransomware | High | High | Phishing, exploit kits, credential stuffing |
| Opportunistic Attacker | Financial — low-effort, automated | Low | Low | Automated scanners, known CVEs |
| Malicious Insider | Revenge, financial gain | Medium | Internal access | Data exfiltration, sabotage |
| Nation-State Actor | Espionage, disruption | Very High | Unlimited | Supply chain, zero-days, APT campaigns |
| Competitor | IP theft, competitive advantage | Medium | Medium | Targeted spearphishing, social engineering |

### Threat Intelligence Inputs

Incorporate threat intelligence relevant to the industry and technology stack:

- **MITRE ATT&CK:** Identify relevant TTPs for the threat actors above
- **CVE/NVD:** Known vulnerabilities in components identified in Stage II
- **OSINT:** Publicly known attacks on similar organizations or technologies
- **ISACs:** Industry-specific threat intelligence (FS-ISAC, H-ISAC, etc.)

### Threat Library (by Stage II Asset)

| Asset | Threat Actor | Threat | MITRE ATT&CK TTP | Business Impact |
|:---|:---|:---|:---|:---|
| Login endpoint | Organized criminal | Credential stuffing attack | T1110.004 | Account takeover → fraud |
| Orders database | Insider | Exfiltrate order/PII data | T1048 | Regulatory fine + reputational |
| Backend API | Opportunistic | SQL injection via search param | T1190 | Data exposure |
| Admin panel | Nation-state | Spearphish admin credentials | T1566.001 | Full system compromise |
| Payment flow | Criminal | CSRF to initiate fraudulent payment | T1185 | Financial fraud |

---

## Stage V: Vulnerability and Weakness Analysis

**Goal:** Map known vulnerabilities and weaknesses to the threats identified in Stage IV.

### Key Activities

1. Run automated scanners (SAST, DAST, SCA, infrastructure scanning)
2. Map CVEs to components inventoried in Stage II
3. Map CWEs to application logic weaknesses
4. Conduct manual code review for high-risk paths
5. Review configuration and hardening

### Vulnerability Mapping Template

| Threat ID | Asset | Vulnerability | CVE/CWE | Severity | Scanner Finding or Manual | Confirmed? |
|:---|:---|:---|:---|:---:|:---|:---:|
| T-001 | Login endpoint | Missing account lockout | CWE-307 | High | Manual review | Yes |
| T-002 | Orders DB | SQLi in search parameter | CWE-89 | Critical | DAST finding | Yes |
| T-003 | Backend API | JWT `alg: none` accepted | CVE-2022-21449 | Critical | SAST finding | Yes |
| T-004 | File upload | Missing file type validation | CWE-434 | High | Manual review | Yes |

---

## Stage VI: Attack Modeling

**Goal:** Simulate realistic attack paths using Attack Trees.

### Attack Tree Example: Account Takeover

```
[Root Goal: Attacker takes over customer account]
│
├── Path A: Steal Credentials
│   ├── A1: Phishing email with fake login page
│   ├── A2: Credential stuffing from breach dataset
│   └── A3: Session token theft via XSS
│
├── Path B: Bypass Authentication
│   ├── B1: JWT algorithm confusion (alg: none)
│   ├── B2: Password reset token prediction
│   └── B3: OAuth state parameter CSRF
│
└── Path C: Social Engineering
    ├── C1: Impersonate user to support → trigger password reset
    └── C2: SIM swapping to bypass SMS MFA
```

### Attack Path Analysis

For each viable attack path, document:

| Attack Path | Feasibility | Impact | Prerequisites | Mitigations |
|:---|:---:|:---:|:---|:---|
| Credential stuffing (A2) | High | High | Breach dataset (freely available) | MFA, login throttling, anomaly detection |
| JWT alg:none bypass (B1) | High | Critical | Basic JWT knowledge | Fix: enforce alg on server side |
| XSS session theft (A3) | Medium | High | Stored XSS vulnerability | CSP, HttpOnly cookies, XSS filtering |
| Support social engineering (C1) | Medium | Medium | Target's name, email | Identity verification for account actions |

---

## Stage VII: Risk and Impact Analysis

**Goal:** Translate attack paths into business risk and prioritize remediation.

### Risk Quantification

For each attack path that reaches a successful compromise, estimate:

| Attack Path | Probability (annual) | Impact ($) | Expected Loss | Priority |
|:---|:---:|:---:|:---:|:---:|
| Credential stuffing → account takeover | 40% | $500K (fraud + remediation) | $200K/yr | Critical |
| JWT bypass → admin compromise | 5% | $5M (full breach) | $250K/yr | Critical |
| XSS → session theft | 15% | $200K | $30K/yr | High |

### Countermeasure ROI Analysis

| Countermeasure | Cost | Risk Reduction | Annual Loss Reduction | ROI |
|:---|:---:|:---:|:---:|:---:|
| MFA enforcement | $15K/yr | 70% on credential stuffing | $140K/yr | 9.3x |
| JWT alg enforcement (code fix) | $2K (one-time) | 100% on JWT bypass | $250K/yr | 125x |
| CSP + HttpOnly cookies | $5K (one-time) | 80% on XSS | $24K/yr | 4.8x |

### Final Risk Register

| Risk | Inherent Score | Residual Score (post-controls) | Treatment | Owner |
|:---|:---:|:---:|:---|:---|
| Account takeover via cred stuffing | 20 | 8 | MFA enforcement + login throttling | Auth Team |
| Admin compromise via JWT bypass | 25 | 4 | Fix JWT library + enforce alg server-side | Backend Team |
| XSS session theft | 15 | 6 | CSP headers + cookie hardening | Platform Team |

---

## PASTA vs. STRIDE Comparison

| Dimension | PASTA | STRIDE |
|:---|:---|:---|
| Focus | Risk-centric, attacker-centric | Threat enumeration per component |
| Effort | High (16–40+ hours) | Moderate (4–16 hours) |
| Output | Business risk statement + attack paths | Threat list per DFD element |
| Best for | High-value systems, regulated industries | Development team threat reviews |
| Stakeholder appeal | Executive-friendly risk language | Engineering-friendly technical detail |
| Ties to | Business objectives, threat intelligence | Security properties (CIA) |

---

*Reference: UcedaVélez & Morana, "Risk Centric Threat Modeling" (2015); OWASP PASTA Guide*

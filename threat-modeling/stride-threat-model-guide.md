# STRIDE Threat Modeling Guide

**Framework:** STRIDE (Microsoft)
**Applicable To:** Application, service, and system threat modeling
**Effort:** 4–16 hours depending on scope complexity

---

## What is STRIDE?

STRIDE is a threat categorization framework developed by Microsoft that helps teams systematically identify threats to a system by examining each component against six threat categories. Each letter maps to a specific type of threat and the security property it violates.

| Threat | Security Property Violated | Core Question |
|:---|:---|:---|
| **S**poofing | Authentication | Can an attacker impersonate a user, system, or component? |
| **T**ampering | Integrity | Can an attacker modify data, code, or system state? |
| **R**epudiation | Non-repudiation | Can an actor deny having performed an action? |
| **I**nformation Disclosure | Confidentiality | Can unauthorized parties access sensitive data? |
| **D**enial of Service | Availability | Can an attacker disrupt or degrade service? |
| **E**levation of Privilege | Authorization | Can an attacker gain more access than intended? |

---

## STRIDE Process Overview

```
Step 1: Define Scope
       ↓
Step 2: Create Data Flow Diagram (DFD)
       ↓
Step 3: Identify Trust Boundaries
       ↓
Step 4: Apply STRIDE to Each Element
       ↓
Step 5: Rate Each Threat (DREAD or CVSS)
       ↓
Step 6: Identify Mitigations
       ↓
Step 7: Document and Track
```

---

## Step 1: Define Scope

Before starting, answer these questions:

- **What system are we modeling?** (single service, entire application, specific feature)
- **What is the entry/exit boundary?** (internet, internal API, user browser)
- **What are we protecting?** (PII, credentials, financial data, availability)
- **Who are the threat actors?** (external attacker, malicious insider, nation-state)
- **What are the top 3 feared outcomes?** (data breach, RCE, denial of service)

---

## Step 2: Data Flow Diagram Elements

| DFD Symbol | Represents | Threats Applicable |
|:---|:---|:---|
| Rectangle | External Entity (user, external system) | Spoofing, Repudiation |
| Rounded Rectangle / Process Circle | Process (application, service, function) | All 6 STRIDE categories |
| Parallel Lines / Arrow | Data Flow (API call, message, DB query) | Tampering, Info Disclosure |
| Open-ended Rectangle | Data Store (database, file, cache, queue) | Tampering, Info Disclosure, DoS |
| Dashed Line | Trust Boundary (network zone, privilege boundary) | All — boundary crossings are highest risk |

---

## Step 3: Trust Boundaries

Mark where trust changes in your DFD. Common boundaries:

- Internet → DMZ
- DMZ → Internal network
- User (low-trust) → Application (high-trust)
- Application → Database
- Microservice A → Microservice B (different trust levels)
- External API → Internal API

**Rule:** Every data flow crossing a trust boundary is a potential attack vector.

---

## Step 4: STRIDE Threat Categories — Deep Reference

### S — Spoofing

**Definition:** An attacker pretends to be someone or something they are not.

**Applies to:** External entities, processes, data flows

| Example Threats | Common Mitigations |
|:---|:---|
| Attacker steals session token and impersonates user | Secure session tokens (HttpOnly, Secure flag, short TTL) |
| Attacker forges API key or JWT | Strong signing (RS256/ES256), key rotation, short token expiry |
| DNS spoofing redirects traffic | DNSSEC, certificate pinning |
| BGP hijacking redirects traffic | RPKI, BGPSEC |
| ARP spoofing on internal network | Dynamic ARP inspection, 802.1X |

**Relevant NIST Controls:** IA-2, IA-3, IA-8, SC-23

---

### T — Tampering

**Definition:** An attacker modifies data, code, or system state without authorization.

**Applies to:** Data flows, data stores, processes

| Example Threats | Common Mitigations |
|:---|:---|
| Attacker modifies HTTP parameters (price, quantity) | Server-side validation, signed request parameters |
| MITM attack modifies data in transit | TLS 1.2+, HSTS, certificate pinning |
| Attacker modifies database records directly | DB access controls, least privilege, audit logging |
| Log tampering to hide attack evidence | Write-once log storage, centralized SIEM, integrity hashing |
| Code injection (SQLi, XSS, command injection) | Input validation, parameterized queries, CSP headers |

**Relevant NIST Controls:** SI-7, SC-8, AC-3, AU-9

---

### R — Repudiation

**Definition:** An actor denies having performed an action, and there is no way to prove otherwise.

**Applies to:** External entities, processes

| Example Threats | Common Mitigations |
|:---|:---|
| User denies placing fraudulent order | Tamper-proof audit logs, digital signatures on transactions |
| Admin denies deleting records | Immutable audit trail, privileged session recording |
| Attacker performs attack and evidence is lost | Centralized logging, log retention policy, SIEM correlation |

**Relevant NIST Controls:** AU-2, AU-9, AU-10, AU-12

---

### I — Information Disclosure

**Definition:** Data is exposed to unauthorized parties.

**Applies to:** Data flows, data stores, processes

| Example Threats | Common Mitigations |
|:---|:---|
| Unencrypted PII in database | AES-256 encryption at rest, key management |
| API exposes sensitive fields (SSN, PII) in response | Response filtering, field-level access control |
| Verbose error messages reveal stack traces | Generic error responses, structured logging only |
| Insecure direct object reference (IDOR) | Authorization checks on every resource request |
| Unencrypted data in transit | TLS 1.2+, encrypted messaging protocols |
| Hardcoded secrets in source code | Secrets management (Vault, AWS Secrets Manager), SAST scanning |

**Relevant NIST Controls:** SC-28, AC-4, SC-8, IA-5

---

### D — Denial of Service

**Definition:** An attacker degrades or disrupts the availability of a service.

**Applies to:** Data flows, processes, data stores

| Example Threats | Common Mitigations |
|:---|:---|
| HTTP flood overwhelms API | Rate limiting, WAF, DDoS protection (Cloudflare, AWS Shield) |
| Attacker exhausts database connection pool | Connection pooling limits, query timeouts |
| Large file upload crashes application server | File size limits, async processing, resource quotas |
| Recursive query kills CPU | Query complexity limits, query depth restrictions |
| Memory exhaustion via unbounded input | Input length validation, streaming parsers |

**Relevant NIST Controls:** SC-5, SC-6, CP-10, SI-17

---

### E — Elevation of Privilege

**Definition:** An attacker gains more access or capabilities than authorized.

**Applies to:** Processes, data flows

| Example Threats | Common Mitigations |
|:---|:---|
| SSRF allows access to internal metadata endpoints | Block internal IP ranges, require allowlist for outbound HTTP |
| Insecure deserialization leads to RCE | Avoid untrusted deserialization, integrity checks on serialized data |
| Privilege escalation via sudo misconfiguration | Principle of least privilege, sudo policy review |
| JWT `alg: none` bypass | Explicitly enforce expected algorithm on server side |
| Path traversal reads system files | Canonicalize paths, restrict to allowed directories |
| CSRF forces admin action | CSRF tokens, SameSite cookies, re-authentication for sensitive actions |

**Relevant NIST Controls:** AC-6, CM-7, SI-10, SC-23

---

## Step 5: Threat Rating — DREAD Model

Rate each identified threat:

| Factor | Description | Score 1–3 |
|:---|:---|:---:|
| **D**amage | How severe is the impact if exploited? | 1=Low, 2=Med, 3=High |
| **R**eproducibility | How easy is it to reproduce? | 1=Hard, 2=Med, 3=Easy |
| **E**xploitability | How much skill/effort to exploit? | 1=Hard, 2=Med, 3=Easy |
| **A**ffected Users | How many users are impacted? | 1=Few, 2=Some, 3=All |
| **D**iscoverability | How easy is it to find this threat? | 1=Hard, 2=Med, 3=Easy |

**DREAD Score = Average of 5 factors × 10**

| Score | Priority |
|:---:|:---|
| 24–30 | Critical — fix before launch |
| 18–23 | High — fix in this sprint |
| 12–17 | Medium — fix in next sprint |
| 0–11 | Low — backlog |

---

## Step 6: Threat Register Template

| ID | Element | Threat Category | Threat Description | DREAD Score | Priority | Mitigation | Owner | Status |
|:---|:---|:---|:---|:---:|:---:|:---|:---|:---|
| T-001 | Login API | Spoofing | Attacker brute-forces credentials | 22 | High | Implement account lockout + MFA | Auth Team | Open |
| T-002 | Payment DB | Tampering | Insider modifies transaction records | 18 | High | DB audit logging + access controls | DB Admin | In Progress |
| T-003 | API Gateway | Info Disclosure | Verbose error exposes stack trace | 14 | Medium | Generic error responses | Dev Team | Open |
| T-004 | File Upload | DoS | Large file upload crashes processor | 16 | Medium | 10MB limit + async processing | Platform | Planned |

---

## Worked Example: E-Commerce Checkout Flow

**System:** Online checkout — user enters payment, order is processed, confirmation sent.

**DFD Elements:**
- External Entity: User Browser
- Process 1: Checkout API
- Process 2: Payment Gateway Integration
- Data Store: Orders Database
- Data Store: Session Store
- External Entity: Email Service

**Threat Analysis:**

| Threat | Category | Description | Mitigation |
|:---|:---|:---|:---|
| Session token theft | Spoofing | Attacker steals cookie and impersonates buyer | Secure/HttpOnly cookie, short TTL, re-auth for checkout |
| Price tampering | Tampering | User modifies cart item price in POST request | Server-side price validation only; never trust client-sent price |
| Order denial | Repudiation | User claims order was not placed by them | Signed order receipts, full audit log with IP/UA |
| Card data exposure | Info Disclosure | PAN stored or logged in plaintext | Never store PAN; use tokenization (Stripe, Braintree) |
| Checkout API flood | DoS | Bot farm sends thousands of checkout requests | Rate limit per IP/account, CAPTCHA on abuse detection |
| Admin price override CSRF | Elevation of Privilege | Attacker tricks admin into applying discount | CSRF token + admin re-authentication for discount flows |

---

## STRIDE Quick Reference Card

| Category | Ask This | Common Example | Default Mitigation |
|:---|:---|:---|:---|
| Spoofing | Who else could claim to be this entity? | Forged JWT, stolen session | MFA, strong auth, short-lived tokens |
| Tampering | What data could an attacker change? | SQLi, parameter manipulation | Input validation, signing, integrity checks |
| Repudiation | What actions can't be proven? | Admin denies deleting records | Immutable audit logs, digital signatures |
| Info Disclosure | What data could leak? | Verbose errors, over-fetching API | Encryption, access control, minimal exposure |
| DoS | How could availability be disrupted? | API flood, resource exhaustion | Rate limiting, quotas, graceful degradation |
| Elevation of Privilege | How could permissions be bypassed? | SSRF, IDOR, deserialization RCE | Least privilege, input validation, authorization checks |

---

*Reference: Microsoft Threat Modeling Tool, NIST SP 800-154, OWASP Threat Modeling Cheat Sheet*

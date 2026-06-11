# Data Flow Diagram (DFD) Guide for Threat Modeling

**Purpose:** Create DFDs that accurately scope threat models and drive threat identification
**Audience:** Security engineers, architects, developers participating in threat modeling

---

## What is a DFD?

A Data Flow Diagram (DFD) is a visual representation of how data moves through a system. In threat modeling, DFDs are not architecture diagrams — they focus specifically on **data movement** and **trust boundaries** to identify where threats can manifest.

---

## DFD Notation

### Standard Symbols

| Symbol | Shape | Represents | STRIDE Categories Apply |
|:---|:---|:---|:---|
| **External Entity** | Rectangle | Users, external systems, organizations outside your control | Spoofing, Repudiation |
| **Process** | Circle or Rounded Rectangle | Software components that transform or act on data | All 6 STRIDE categories |
| **Data Store** | Parallel horizontal lines | Databases, files, caches, queues, logs | Tampering, Info Disclosure, DoS |
| **Data Flow** | Arrow | Data moving between elements | Tampering, Info Disclosure |
| **Trust Boundary** | Dashed box or line | Boundary where trust level changes | Marks all high-risk crossing points |

---

## DFD Levels

### Level 0: Context Diagram

Shows the system as a single process with all external entities that interact with it.

```
[User] ──────────────────────→ [  Your System  ] ──────→ [Email Provider]
[Admin] ─────────────────────→ [               ] ──────→ [Payment Gateway]
[Attacker] (external threat) → [               ]
```

**Use for:** Executive briefings, initial scope definition

---

### Level 1: High-Level DFD

Breaks the system into major functional components. Most threat models operate at this level.

```
Example — E-Commerce Application:

[User Browser] ──────→ ┌─────────────────────────────────┐
                        │ TRUST BOUNDARY: Internet → App   │
                        │                                   │
                        │  [Frontend App]                   │
                        │       ↓ HTTPS API calls           │
                        │  [Backend API] ──→ [Orders DB]   │
                        │       ↓                           │
                        │  [Auth Service] ← [User DB]      │
                        │       ↓                           │
                        └───────────────────────────────────┘
                               ↓ TRUST BOUNDARY: App → External
                        [Payment Gateway]
                        [Email Service]
```

**Use for:** Most security design reviews and threat models

---

### Level 2: Detailed DFD

Zooms into a specific process from Level 1 to show internal logic. Use for high-risk processes.

---

## Step-by-Step: Creating a DFD

### Step 1: Identify External Entities

External entities are sources or destinations of data **outside your control**.

Ask:
- Who are the users of this system? (authenticated, anonymous, admin)
- What external services does it call? (payment processors, email, auth providers)
- What external services call into it? (webhooks, monitoring agents, CI/CD pipelines)
- What regulatory bodies or auditors interact with data? (not data flow, but consider for compliance)

**Examples:**
- End User (web browser, mobile app)
- Admin User
- Payment Gateway (Stripe, PayPal)
- Email Provider (SendGrid, SES)
- CI/CD Pipeline (GitHub Actions)
- Monitoring Agent

---

### Step 2: Identify Processes

Processes are software components that **receive, transform, or send** data.

Ask:
- What services or applications handle data in this system?
- Are there microservices, functions, or background workers?
- Are there APIs (REST, GraphQL, gRPC)?
- Are there data transformation or ETL processes?

**Examples:**
- Web Frontend (React app served by CDN)
- Backend API (Node.js/Python service)
- Authentication Service
- Payment Processing Service
- Notification Worker
- Data Export Job

---

### Step 3: Identify Data Stores

Data stores are where data **rests** — at rest, not in motion.

Ask:
- What databases exist? (relational, NoSQL, graph)
- Are there file systems or object stores? (S3, Azure Blob)
- Are there caches? (Redis, Memcached, CDN cache)
- Are there message queues? (SQS, Kafka, RabbitMQ)
- Are there logs? (CloudWatch, Splunk, ELK)

**Examples:**
- User Database (PostgreSQL)
- Session Store (Redis)
- Object Storage (S3)
- Audit Log Store (S3 / SIEM)
- Message Queue (SQS)

---

### Step 4: Draw Data Flows

Data flows are the **arrows** connecting elements.

Rules for data flows:
- Each arrow = one logical data exchange
- Label each arrow with what data is flowing ("user credentials", "JWT token", "order details")
- Note the protocol if relevant (HTTPS, gRPC, SQL, AMQP)
- Direction matters — use arrowheads

**Do not draw:**
- Control flows (how code calls functions internally)
- Power, network topology, or deployment infrastructure
- Error handling flows (unless the error exposes data)

---

### Step 5: Draw Trust Boundaries

Trust boundaries mark where **privilege or trust level changes**.

Where to draw trust boundaries:
- Internet / public network → DMZ or application server
- Web tier → Application tier
- Application tier → Database tier
- Application → External SaaS (even if encrypted)
- Internal service A → Internal service B (if different auth/privilege)
- User process → Kernel / OS process
- Container → Host OS

**Every data flow crossing a trust boundary should be analyzed in your threat model.**

---

## DFD Checklist

### Completeness

- [ ] All external entities that interact with the system are identified
- [ ] All processes (services, functions, jobs) are represented
- [ ] All data stores (databases, caches, files, queues) are included
- [ ] All data flows are labeled with the type of data transferred
- [ ] All trust boundaries are drawn

### Accuracy

- [ ] DFD reflects how the system actually works (not how it was designed to work)
- [ ] DFD has been reviewed by the system architect or developer
- [ ] Data store read/write access is correctly shown (bidirectional where needed)
- [ ] External entity trust assumptions are documented

### Threat Modeling Readiness

- [ ] Every trust boundary crossing is enumerated for threat analysis
- [ ] Every data flow into an external entity is reviewed for info disclosure
- [ ] Every process has been evaluated against all 6 STRIDE categories
- [ ] Every data store has been evaluated for tampering and info disclosure

---

## Common DFD Mistakes

| Mistake | Problem | Fix |
|:---|:---|:---|
| Drawing architecture, not data flow | DFD shows servers and containers, not data | Redraw focusing on what data moves where |
| Missing external entities | Threat actors and external systems not shown | Inventory all system integrations and user types |
| Unlabeled data flows | Unclear what data crosses boundaries | Label every arrow with data type and protocol |
| Missing trust boundaries | Risk at boundary crossings is invisible | Draw dashed lines at every privilege change |
| Too much detail at Level 1 | DFD is unreadable | Stay at functional process level; use Level 2 for detail |
| Treating DFD as infrastructure diagram | Network topology shown instead of data flows | DFD shows data, not servers; keep topology separate |
| Missing data stores | Databases or caches omitted | Inventory all persistence layers including caches and queues |

---

## DFD Textual Notation (for documentation)

When embedding DFDs in text documentation:

```
Format: [Source] --(data type)--> [Destination] [boundary?]

Example:
[User Browser] --(login credentials: email+password)--> [Login API] [TRUST BOUNDARY: Internet]
[Login API] --(SQL query: SELECT user WHERE email=?)--> [User DB]
[Login API] --(JWT token)--> [User Browser]
[User Browser] --(JWT + API request)--> [Orders API]
[Orders API] --(read/write orders)--> [Orders DB]
[Orders API] --(payment data)--> [Stripe API] [TRUST BOUNDARY: External SaaS]
[Stripe API] --(payment event webhook + HMAC sig)--> [Orders API] [TRUST BOUNDARY: External SaaS]
```

---

## DFD Element Register Template

Use this table alongside your DFD diagram:

### External Entities

| ID | Name | Type | Trust Level | Notes |
|:---|:---|:---|:---:|:---|
| EE-01 | End User | Human | 0 | Authenticated or anonymous |
| EE-02 | Admin User | Human | 4 | Internal staff, elevated privilege |
| EE-03 | Stripe | External SaaS | 2 | Webhook HMAC validated |

### Processes

| ID | Name | Technology | Hosts | Privilege Level |
|:---|:---|:---|:---|:---:|
| P-01 | Web Frontend | React / Next.js | AWS CloudFront | 0 |
| P-02 | Backend API | Node.js | AWS ECS | 3 |
| P-03 | Auth Service | Node.js | AWS ECS | 3 |

### Data Stores

| ID | Name | Type | Data Stored | Classification | Encrypted? |
|:---|:---|:---|:---|:---:|:---:|
| DS-01 | User DB | PostgreSQL | User profiles, credentials (hashed) | Confidential | Yes (RDS encryption) |
| DS-02 | Session Store | Redis | JWT refresh tokens | Confidential | Yes (ElastiCache TLS) |
| DS-03 | Audit Logs | S3 | Action log events | Internal | Yes (S3 SSE) |

### Data Flows

| ID | Source | Destination | Data | Protocol | Encrypted? | Boundary Crossed |
|:---|:---|:---|:---|:---|:---:|:---|
| DF-01 | EE-01 | P-01 | Page request | HTTPS | Yes | Internet → CDN |
| DF-02 | P-01 | P-02 | API request + JWT | HTTPS | Yes | None |
| DF-03 | P-02 | DS-01 | SQL read/write | TLS | Yes | None |
| DF-04 | P-02 | EE-03 | Payment data | HTTPS | Yes | App → External SaaS |

---

## Tool Recommendations

| Tool | Type | Best For |
|:---|:---|:---|
| Microsoft Threat Modeling Tool | Free desktop app | STRIDE with DFD templates |
| OWASP Threat Dragon | Free web/desktop | Lightweight DFDs |
| draw.io / diagrams.net | Free diagramming | Custom DFDs integrated into docs |
| Miro / Lucidchart | Collaborative | Team threat modeling workshops |
| IriusRisk | Commercial | Enterprise automated threat modeling |

---

*Reference: NIST SP 800-154, Microsoft SDL, OWASP Threat Dragon*

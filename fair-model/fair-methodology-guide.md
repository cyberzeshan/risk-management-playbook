# FAIR Methodology Guide

**Framework:** FAIR — Factor Analysis of Information Risk
**Standard:** Open Group Standard O-RT (Risk Taxonomy) and O-RA (Risk Analysis)
**Purpose:** Quantify information risk in financial terms to support business decision-making

---

## Why FAIR?

Traditional qualitative risk frameworks (High/Medium/Low, Red/Yellow/Green) are limited because:

- They cannot prioritize between two "High" risks
- They cannot answer "How much should we spend to fix this?"
- They cannot be compared to other business risks or insurance premiums
- They don't support cost-benefit analysis of controls

**FAIR translates risk into dollars**, enabling:
- Direct comparison to control investment costs
- Board-level and CFO-level communication
- Prioritization of competing remediation efforts
- Benchmarking against industry loss data

---

## The FAIR Ontology

FAIR defines risk as:

```
Risk = Loss Event Frequency × Loss Magnitude
```

### Full FAIR Taxonomy Tree

```
RISK
├── Loss Event Frequency (LEF)
│   ├── Threat Event Frequency (TEF)
│   │   ├── Contact Frequency
│   │   └── Probability of Action
│   └── Vulnerability (%)
│       ├── Threat Capability (TCap)
│       └── Resistance Strength (RS)
│
└── Loss Magnitude (LM)
    ├── Primary Loss
    │   ├── Productivity Loss
    │   ├── Response Costs (IR, forensics, legal)
    │   ├── Replacement Costs
    │   └── Competitive Advantage Loss
    │
    └── Secondary Loss
        ├── Secondary Loss Event Frequency (SLEF)
        └── Secondary Loss Magnitude (SLM)
            ├── Regulatory Fines
            ├── Litigation Costs
            ├── Reputational Damage
            └── Customer Churn
```

---

## Core FAIR Definitions

### Loss Event Frequency (LEF)

**Definition:** How often a loss event is expected to occur per year (expressed as a range).

This is the product of:
- **Threat Event Frequency (TEF):** How often does a threat actor act against this asset? (industry data, threat intel)
- **Vulnerability (%):** What percentage of those contact events result in a successful compromise?

```
LEF = TEF × Vulnerability%

Example:
TEF = 12 attempts/year (monthly ransomware campaign cycles targeting industry)
Vulnerability = 20% (EDR + patching reduces attacker success rate to 1-in-5)
LEF = 12 × 0.20 = 2.4 events/year
```

---

### Threat Event Frequency (TEF)

**Definition:** How often does a threat actor initiate a threat event against this asset?

Sources for TEF estimates:
- DBIR (Verizon Data Breach Investigations Report)
- Industry ISAC threat intelligence
- FBI IC3 Internet Crime Reports
- Organization's own SOC/SIEM data
- Penetration test findings (attack frequency during active engagement)

---

### Vulnerability (%)

**Definition:** Given a threat event, what is the probability it succeeds?

Vulnerability = f(Threat Capability, Resistance Strength)

- **Threat Capability (TCap):** The attacker's skill, resources, and persistence
- **Resistance Strength (RS):** The effectiveness of your controls against that attacker

```
If TCap > RS → Attacker succeeds more often → Higher vulnerability%
If TCap < RS → Controls are effective → Lower vulnerability%

Example:
TCap = "Organized criminal with ransomware-as-a-service kit" → 7/10
RS = "EDR, email filtering, monthly patching" → 7/10
Vulnerability = ~20% (relatively matched capabilities)
```

---

### Loss Magnitude (LM)

**Definition:** How much does one loss event cost?

Always expressed as a **range** (minimum, most likely, maximum), not a single point.

#### Primary Loss

Costs directly resulting from the event:

| Component | Description | Example (Ransomware) |
|:---|:---|:---|
| **Productivity Loss** | Revenue / output lost during downtime | $200K–$500K for 72-hour ERP outage |
| **Response Costs** | Incident response, forensics, legal | $150K–$400K |
| **Replacement Costs** | Rebuilding systems, re-purchasing data | $100K–$300K |
| **Competitive Advantage Loss** | IP theft, market position | $0–$2M (varies by asset) |

#### Secondary Loss

Costs from third parties reacting to the event:

| Component | Description | Example (Data Breach) |
|:---|:---|:---|
| **Regulatory Fines** | GDPR, HIPAA, PCI, state laws | $0–$20M |
| **Litigation / Legal** | Class action, contract breach claims | $100K–$5M |
| **Reputational Damage** | Brand damage, PR crisis, executive time | $100K–$10M |
| **Customer Churn** | Customers who leave post-breach | $500K–$50M |
| **Notification Costs** | Legal notification to affected individuals | $50K–$500K |

---

### Annualized Loss Expectancy (ALE)

**Definition:** Expected dollar loss per year from a specific risk scenario.

```
ALE = LEF × LM (most likely value)

Or more precisely:
ALE = LEF × Expected Loss Magnitude (average of distribution)
```

---

## FAIR Analysis Approach

### Step 1: Define the Risk Scenario

Be precise. A good FAIR scenario has:
- **A specific threat community** (not "hackers" — "ransomware operators targeting healthcare")
- **A specific asset** (not "data" — "production EHR database")
- **A specific effect** (not "compromise" — "data exfiltration of 500K patient records")

**Bad scenario:** "Risk of a cyber attack"
**Good scenario:** "Ransomware encryption of our production ERP system by a financially-motivated criminal group"

---

### Step 2: Estimate TEF

Use a range: minimum, most likely (mode), maximum

| Rating | Annual Events | Basis |
|:---:|:---|:---|
| Very High | > 12/year | Active targeting, historical incidents |
| High | 6–12/year | Industry frequently targeted |
| Medium | 2–6/year | Periodic targeting, similar org incidents |
| Low | 0.5–2/year | Occasional attempts |
| Very Low | < 0.5/year | Rare, theoretical |

---

### Step 3: Estimate Vulnerability%

| Control Effectiveness | Vulnerability Range |
|:---|:---:|
| Minimal controls, basic awareness | 60–90% |
| Standard controls (AV, basic patching) | 30–60% |
| Mature controls (EDR, MFA, regular patching) | 10–30% |
| Advanced controls (Zero Trust, PAM, threat hunting) | 2–10% |
| Best-in-class (continuous validation, red team) | < 2% |

---

### Step 4: Calculate LEF

```
LEF (min) = TEF(min) × Vulnerability%(min)
LEF (likely) = TEF(likely) × Vulnerability%(likely)
LEF (max) = TEF(max) × Vulnerability%(max)
```

---

### Step 5: Estimate Loss Magnitude

For each loss component, provide a range:

| Loss Form | Min | Most Likely | Max | Source |
|:---|:---:|:---:|:---:|:---|
| Response costs | $[X] | $[X] | $[X] | [DBIR, Ponemon, internal data] |
| Restoration costs | $[X] | $[X] | $[X] | [IT estimates] |
| Productivity loss | $[X] | $[X] | $[X] | [Revenue/hr × outage hours] |
| Regulatory fines | $[X] | $[X] | $[X] | [Regulatory guidance, precedent] |
| Reputational / churn | $[X] | $[X] | $[X] | [Customer LTV × projected churn%] |
| **Total LM** | $[min] | $[mode] | $[max] | |

---

### Step 6: Calculate ALE

```
ALE = LEF(likely) × LM(most likely)
```

For Monte Carlo simulation (recommended for large risks):
- Use @RISK, Crystal Ball, or Python (scipy) to model distributions
- Run 10,000–100,000 simulations
- Report 10th/50th/90th percentile annual loss

---

### Step 7: Countermeasure ROI Analysis

For each proposed control:

1. Estimate new LEF or new LM after control implementation
2. Calculate new ALE
3. ALE reduction = Original ALE − New ALE
4. Control cost = annualized total cost of ownership (TCO)
5. ROI = ALE reduction / Control cost

```
Example:
Original ALE:          $1,800,000/year
Proposed control:      Immutable backup solution — $30,000/year TCO
New ALE (post-control): $900,000/year (50% LM reduction — faster recovery)
ALE reduction:          $900,000/year
ROI:                    $900,000 / $30,000 = 30x
```

---

## FAIR Data Sources

| Source | Type | Best For |
|:---|:---|:---|
| Verizon DBIR | Breach statistics by industry/vector | TEF, breach probability |
| Ponemon Cost of a Data Breach Report | Financial impact data | Loss magnitude |
| IBM X-Force Threat Intelligence Index | Attack frequency, threat actors | TEF |
| FAIR Institute resources | Community benchmarks | All components |
| NIST CVSS scores | Vulnerability severity | Vuln% proxy |
| Your own SIEM/SOC data | Actual attack frequency | Most accurate TEF |
| Insurance actuarial data | Loss distributions | ALE validation |

---

## Common FAIR Mistakes

| Mistake | Correct Approach |
|:---|:---|
| Using a single point estimate instead of ranges | Always use min/likely/max ranges |
| Conflating TEF with LEF | TEF is attempts; LEF = TEF × Vulnerability% |
| Double-counting losses | Primary and secondary losses are separate categories |
| Overprecise estimates (e.g., "$1,234,567") | Use order-of-magnitude precision; false precision erodes credibility |
| Ignoring secondary losses | Regulatory and reputational losses often exceed primary |
| Analyzing "all cyber risk" as one scenario | FAIR requires specific scenarios; one scenario per analysis |

---

## FAIR Output Summary Template

```
┌─────────────────────────────────────────────────────┐
│ FAIR Risk Analysis Summary                          │
│ Scenario: [Specific risk scenario]                  │
├─────────────────────────────────────────────────────┤
│ LEF (annual):      [min]–[max]  /  likely: [X]/yr   │
│ Loss Magnitude:    $[min]–$[max] / likely: $[X]      │
│ ALE (annual):      $[X]                             │
│ 90th percentile:   $[X]                             │
├─────────────────────────────────────────────────────┤
│ Recommended Controls:                               │
│ → [Control 1]: $[cost]/yr → reduces ALE by $[X]     │
│ → [Control 2]: $[cost]/yr → reduces ALE by $[X]     │
│ Total Control Cost:   $[X]/yr                       │
│ New ALE:              $[X]/yr                       │
│ Net Annual Benefit:   $[X]/yr                       │
│ ROI:                  [X]x                          │
└─────────────────────────────────────────────────────┘
```

---

*Reference: Open Group Standard C13G — Risk Analysis (O-RA) and Risk Taxonomy (O-RT); FAIR Institute publications*

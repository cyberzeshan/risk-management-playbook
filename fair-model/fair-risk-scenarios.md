# FAIR Risk Scenarios — Sample Analyses

**10 worked FAIR analyses for common enterprise cyber and operational risks**

---

## How to Use This Document

Each scenario follows the FAIR ontology:
- **LEF** = Loss Event Frequency (events/year)
- **LM** = Loss Magnitude ($ per event)
- **ALE** = Annual Loss Exposure = LEF × LM

Ranges use (min / most likely / max) notation.

---

## Scenario 1: Ransomware Attack on ERP System

**Risk Question:** What is the annualized loss exposure from ransomware encrypting our ERP system?

**Threat Community:** Financially-motivated ransomware operator (e.g., LockBit, Cl0p affiliate)
**Asset:** Production ERP system (SAP, Oracle, Microsoft Dynamics)
**Effect:** 72-hour outage + data encryption requiring restore from backup

```
FAIR Analysis:
─────────────────────────────────────────────────────────────────
TEF:              6/year (manufacturing/finance orgs targeted monthly)
Vulnerability:    25% (EDR + patching + email filtering in place)
LEF:              1.5 events/year

Loss Magnitude (per event):
  Primary:
    IR & forensics:          $150,000–$400,000  /  likely: $250,000
    System restoration:      $100,000–$300,000  /  likely: $175,000
    Productivity (72hr ERP): $200,000–$800,000  /  likely: $400,000
  Secondary:
    Regulatory fine (GDPR):  $0–$500,000        /  likely: $50,000
    Reputational loss:        $50,000–$500,000   /  likely: $150,000

  Total LM Range:             $500,000–$2,500,000
  Most Likely LM:             $1,025,000

ALE = 1.5 × $1,025,000 = $1,537,500/year
─────────────────────────────────────────────────────────────────
Recommended Controls:
  → Immutable offline backups:         $30,000/yr  → LM reduction -60%  → New ALE: $615,000
  → Advanced EDR upgrade:              $80,000/yr  → LEF reduction -40%  → New ALE: $924,000
  Combined new ALE (both controls):    ~$430,000/yr
  Total control cost:                  $110,000/yr
  Net annual benefit:                  $1,107,500/yr
  ROI:                                 ~10x
```

---

## Scenario 2: Customer PII Data Breach via Web Application

**Risk Question:** What is the annual expected loss from a web application breach exposing customer PII?

**Threat Community:** Opportunistic external attacker (SQLi, IDOR, credential stuffing)
**Asset:** Customer database — 500,000 records (name, email, hashed password, address)
**Effect:** Data exfiltration of customer PII; regulatory notification required

```
FAIR Analysis:
─────────────────────────────────────────────────────────────────
TEF:              24/year (automated scanners run continuously)
Vulnerability:    8% (WAF + DAST scanning + bug bounty program)
LEF:              1.9 events/year

Loss Magnitude (per event):
  Primary:
    IR & forensics:            $100,000–$250,000  /  likely: $150,000
    Legal counsel:             $50,000–$200,000   /  likely: $100,000
  Secondary:
    GDPR notification cost:    $50K–$150K (@ $0.10–$0.30/record × 500K)
    GDPR fine:                 $100,000–$2,000,000 / likely: $400,000
    Credit monitoring:         $75,000–$250,000   /  likely: $150,000
    Reputational / churn:      $200,000–$2,000,000 / likely: $500,000

  Total LM Range:              $575,000–$4,850,000
  Most Likely LM:              $1,300,000

ALE = 1.9 × $1,300,000 = $2,470,000/year
─────────────────────────────────────────────────────────────────
Recommended Controls:
  → Annual DAST + manual pentest:     $40,000/yr  → Vuln% -50% → New LEF: 0.95
  → PII field-level encryption:       $25,000/yr  → LM -40% (reduced fine/notification)
  Combined new ALE:                   ~$741,000/yr
  Total control cost:                 $65,000/yr
  Net annual benefit:                 $1,729,000/yr
  ROI:                                ~26.6x
```

---

## Scenario 3: Insider Threat — Employee Data Exfiltration

**Risk Question:** What is the expected annual loss from a malicious insider exfiltrating sensitive data?

**Threat Community:** Malicious employee or departing employee
**Asset:** Intellectual property (source code, product roadmap, customer lists)
**Effect:** IP theft — exfiltrated to competitor or sold

```
FAIR Analysis:
─────────────────────────────────────────────────────────────────
TEF:              2/year (based on employee population and turnover rate)
Vulnerability:    40% (basic DLP, no UEBA, excessive access)
LEF:              0.8 events/year

Loss Magnitude (per event):
  Primary:
    Forensics & investigation:  $50,000–$150,000  /  likely: $80,000
    Legal (trade secret):       $100,000–$500,000 /  likely: $200,000
    IP competitive loss:        $500,000–$5,000,000 / likely: $1,000,000
  Secondary:
    Lost revenue (competitor):  $200,000–$3,000,000 / likely: $500,000
    Regulatory (if PII):        $0–$500,000       /  likely: $50,000

  Total LM Range:              $850,000–$9,150,000
  Most Likely LM:              $1,830,000

ALE = 0.8 × $1,830,000 = $1,464,000/year
─────────────────────────────────────────────────────────────────
Recommended Controls:
  → UEBA deployment:              $60,000/yr  → Vuln% -50% → New LEF: 0.4
  → DLP policy maturation:        $20,000/yr  → Vuln% additional -20%
  → Access review tightening:     $15,000/yr  → Reduces asset scope
  Combined new ALE:               ~$450,000/yr
  Total control cost:             $95,000/yr
  Net annual benefit:             $1,014,000/yr
  ROI:                            ~10.7x
```

---

## Scenario 4: Third-Party Vendor Breach (Supply Chain)

**Risk Question:** What is the expected annual loss from a breach originating via a Tier 1 vendor with access to our environment?

**Threat Community:** Attacker targeting vendor to pivot to customer environments
**Asset:** Customer PII, production systems accessible by vendor
**Effect:** Lateral movement through vendor access → customer data exposed

```
FAIR Analysis:
─────────────────────────────────────────────────────────────────
TEF:              1/year (major vendor breach events of this type are rare but growing)
Vulnerability:    30% (vendor has VPN access; network segmentation partial)
LEF:              0.3 events/year

Loss Magnitude (per event):
  Primary:
    IR (complex — multi-party):  $300,000–$800,000  /  likely: $500,000
    System isolation & rebuild:  $100,000–$400,000  /  likely: $200,000
  Secondary:
    Regulatory fine:             $500,000–$5,000,000 / likely: $1,000,000
    Customer notification:       $100,000–$500,000  /  likely: $200,000
    Litigation (class action):   $500,000–$10,000,000 / likely: $1,500,000

  Total LM Range:              $1,500,000–$16,700,000
  Most Likely LM:              $3,400,000

ALE = 0.3 × $3,400,000 = $1,020,000/year
─────────────────────────────────────────────────────────────────
Recommended Controls:
  → Vendor network segmentation (zero trust):  $50,000/yr → Vuln% -60%
  → Annual vendor security assessments:        $30,000/yr → Detects control gaps
  Combined new ALE:                            ~$300,000/yr
  Total control cost:                          $80,000/yr
  Net annual benefit:                          $720,000/yr
  ROI:                                         ~9x
```

---

## Scenario 5: Cloud Misconfiguration — S3 Public Bucket Exposure

**Risk Question:** What is the expected annual loss from an S3 bucket misconfiguration exposing sensitive data?

**Threat Community:** Automated scanners + opportunistic researcher/actor
**Asset:** S3 buckets containing customer data, credentials, or backups
**Effect:** Sensitive data publicly accessible; discovered and exfiltrated

```
FAIR Analysis:
─────────────────────────────────────────────────────────────────
TEF:              52/year (continuous cloud scanning tools run weekly)
Vulnerability:    3% (CSPM deployed; IaC scanning in pipeline; but manual infra exists)
LEF:              1.6 events/year

Loss Magnitude (per event):
  Primary:
    IR & forensics:           $50,000–$200,000   /  likely: $100,000
  Secondary:
    Regulatory fine:          $0–$2,000,000      /  likely: $200,000
    Reputational damage:      $100,000–$1,000,000 / likely: $300,000
    Customer notification:    $50,000–$300,000   /  likely: $100,000

  Total LM Range:              $200,000–$3,500,000
  Most Likely LM:              $700,000

ALE = 1.6 × $700,000 = $1,120,000/year
─────────────────────────────────────────────────────────────────
Recommended Controls:
  → CSPM with auto-remediation:      $25,000/yr  → Vuln% -80% → New LEF: 0.32
  → S3 Block Public Access default:  $0 (config)  → Eliminates public bucket class
  Combined new ALE:                  ~$224,000/yr
  Total control cost:                $25,000/yr
  Net annual benefit:                $896,000/yr
  ROI:                               ~35.8x
```

---

## Scenario 6: Phishing Attack Leading to Business Email Compromise (BEC)

**Risk Question:** What is the annual expected loss from a BEC attack following a successful phishing attack?

**Threat Community:** Financially-motivated BEC criminal group
**Asset:** Finance team email accounts, wire transfer authority
**Effect:** Fraudulent wire transfer or invoice payment

```
FAIR Analysis:
─────────────────────────────────────────────────────────────────
TEF:              36/year (3 targeted phishing campaigns/month at this scale)
Vulnerability:    8% (email filtering + security awareness + MFA on M365)
LEF:              2.9 events/year

Loss Magnitude (per event):
  Primary:
    Wire fraud loss:           $50,000–$1,000,000 /  likely: $200,000
    IR & investigation:        $20,000–$100,000   /  likely: $50,000
    Legal recovery attempt:    $10,000–$100,000   /  likely: $30,000
  Secondary:
    Reputational / audit:      $0–$200,000        /  likely: $30,000

  Most Likely LM:              $310,000

ALE = 2.9 × $310,000 = $899,000/year
─────────────────────────────────────────────────────────────────
Recommended Controls:
  → Phishing-resistant MFA (FIDO2) for finance:  $15,000/yr → Vuln% -70%
  → Dual-control wire approval workflow:         $10,000/yr → LM -80% (catches BEC)
  Combined new ALE:                              ~$90,000/yr
  Total control cost:                            $25,000/yr
  Net annual benefit:                            $809,000/yr
  ROI:                                           ~32.4x
```

---

## Scenario 7: DDoS Attack on Customer-Facing Web Application

**Risk Question:** What is the annual expected loss from a volumetric DDoS attack taking down the main website?

**Threat Community:** Hacktivists / competitors / extortion actors
**Asset:** Public-facing e-commerce or SaaS web application
**Effect:** 4-hour outage during peak business hours

```
FAIR Analysis:
─────────────────────────────────────────────────────────────────
TEF:              4/year (quarterly DDoS attempts typical for mid-size e-commerce)
Vulnerability:    40% (no dedicated DDoS protection; standard CDN only)
LEF:              1.6 events/year

Loss Magnitude (per event — 4-hour peak outage):
  Primary:
    Lost revenue (4hr × revenue/hr):  $100,000–$500,000  /  likely: $200,000
    SLA penalties / refunds:          $20,000–$100,000   /  likely: $40,000
    IR & mitigation:                  $20,000–$60,000    /  likely: $35,000
  Secondary:
    Customer churn / confidence:      $50,000–$500,000   /  likely: $100,000

  Most Likely LM:              $375,000

ALE = 1.6 × $375,000 = $600,000/year
─────────────────────────────────────────────────────────────────
Recommended Controls:
  → Cloudflare / AWS Shield Advanced:  $30,000/yr → Vuln% -90% → New LEF: 0.16
  Combined new ALE:                    ~$60,000/yr
  Total control cost:                  $30,000/yr
  Net annual benefit:                  $540,000/yr
  ROI:                                 ~18x
```

---

## Scenario 8: Unpatched Critical CVE in Internet-Facing Service

**Risk Question:** What is the expected loss from exploitation of an unpatched critical CVE in a public-facing web service?

**Threat Community:** Opportunistic attacker using public exploit code
**Asset:** Internet-facing API gateway / web application
**Effect:** Remote code execution → initial access → lateral movement

```
FAIR Analysis:
─────────────────────────────────────────────────────────────────
TEF:              30/year (mass scanning within days of CVE publication)
Vulnerability:    15% (30-day patch SLA; but exploit is available day-0)
LEF:              4.5 events/year

[Note: This models the window between CVE publication and patch deployment]

Loss Magnitude (per event):
  Primary:
    IR & containment:           $75,000–$300,000  /  likely: $150,000
    System rebuild:             $50,000–$200,000  /  likely: $100,000
  Secondary:
    Regulatory / notification:  $0–$1,000,000     /  likely: $100,000
    Reputational:               $50,000–$500,000  /  likely: $100,000

  Most Likely LM:               $450,000

ALE = 4.5 × $450,000 = $2,025,000/year (during unpatched window)
─────────────────────────────────────────────────────────────────
Recommended Controls:
  → Emergency patch SLA (critical CVE ≤ 72hr):  $20,000/yr ops cost → TEF window -80%
  → WAF virtual patching:                        $15,000/yr → Bridge gap while patching
  Combined new ALE (patched in 72hr window):     ~$200,000/yr
  Total control cost:                            $35,000/yr
  Net annual benefit:                            $1,825,000/yr
  ROI:                                           ~52x
```

---

## Scenario 9: Laptop Theft with Unencrypted Data

**Risk Question:** What is the annual expected loss from a stolen or lost employee laptop containing sensitive data?

**Threat Community:** Opportunistic thief / lost device
**Asset:** Employee laptops (assume some contain cached PII or credentials)
**Effect:** Unauthorized access to sensitive data; regulatory notification

```
FAIR Analysis:
─────────────────────────────────────────────────────────────────
TEF:              4/year (based on 500 employees; avg laptop loss/theft rate ~0.8%)
Vulnerability:    60% (full disk encryption not universally enforced)
LEF:              2.4 events/year

Loss Magnitude (per event):
  Primary:
    Hardware replacement:       $1,000–$3,000  /  likely: $1,500
    Investigation:              $5,000–$20,000 /  likely: $10,000
  Secondary:
    Regulatory notification:    $0–$500,000    /  likely: $50,000
    Reputational:               $0–$100,000    /  likely: $20,000

  Most Likely LM:               $81,500

ALE = 2.4 × $81,500 = $195,600/year
─────────────────────────────────────────────────────────────────
Recommended Controls:
  → Mandatory full disk encryption (BitLocker/FileVault):  $5,000/yr → Vuln% -90%
  Combined new ALE:                                        ~$20,000/yr
  Total control cost:                                      $5,000/yr
  Net annual benefit:                                      $175,600/yr
  ROI:                                                     ~35x
```

---

## Scenario 10: Credential Stuffing Attack on Customer Accounts

**Risk Question:** What is the annual expected loss from credential stuffing leading to customer account takeover and fraud?

**Threat Community:** Financially-motivated criminal group using breach credential databases
**Asset:** Customer accounts (linked to payment methods or loyalty balances)
**Effect:** Fraudulent transactions, account draining, PII theft

```
FAIR Analysis:
─────────────────────────────────────────────────────────────────
TEF:              2,000/year (automated stuffing botnet hits login ~40/week)
Vulnerability:    1.5% (rate limiting + CAPTCHA; but no MFA enforcement)
LEF:              30 events/year (30 successful account takeovers/yr)

Loss Magnitude (per successful takeover):
  Primary:
    Fraud liability:            $200–$2,000    /  likely: $500
    Support + investigation:    $50–$200       /  likely: $100
  Secondary:
    Customer churn:             $200–$2,000    /  likely: $300

  Most Likely LM per event:     $900
  Total ALE = 30 × $900 = $27,000/year (direct loss)

  [Note: Reputational + regulatory risk of mass breach is the tail risk here]
  Tail risk (if credential stuffing leads to mass breach): add $500K–$2M scenario

ALE (direct fraud):             $27,000/year
ALE (including tail risk):      ~$200,000/year (probability-weighted)
─────────────────────────────────────────────────────────────────
Recommended Controls:
  → MFA enforcement for high-value accounts:    $15,000/yr → Vuln% -80% → New ALE: $5,400
  → Compromised credential detection (HaveIBeenPwned API): $3,000/yr → Early detection
  → Device fingerprinting / step-up auth:       $10,000/yr → Detects new device logins
  Combined new ALE:                             ~$5,000/yr (direct)
  Total control cost:                           $28,000/yr
  Net annual benefit (including tail):          ~$167,000/yr
  ROI:                                          ~6x
  [Risk transfer via cyber insurance also appropriate for tail scenario]
```

---

## Summary Table — All 10 Scenarios

| # | Risk Scenario | ALE (Current) | Recommended Control Cost | New ALE | ROI |
|:---:|:---|:---:|:---:|:---:|:---:|
| 1 | Ransomware — ERP | $1,537,500 | $110,000 | $430,000 | ~10x |
| 2 | Web App PII Breach | $2,470,000 | $65,000 | $741,000 | ~26.6x |
| 3 | Insider Threat | $1,464,000 | $95,000 | $450,000 | ~10.7x |
| 4 | Third-Party Breach | $1,020,000 | $80,000 | $300,000 | ~9x |
| 5 | S3 Misconfiguration | $1,120,000 | $25,000 | $224,000 | ~35.8x |
| 6 | BEC / Phishing | $899,000 | $25,000 | $90,000 | ~32.4x |
| 7 | DDoS | $600,000 | $30,000 | $60,000 | ~18x |
| 8 | Unpatched CVE | $2,025,000 | $35,000 | $200,000 | ~52x |
| 9 | Laptop Theft | $195,600 | $5,000 | $20,000 | ~35x |
| 10 | Credential Stuffing | $200,000 | $28,000 | $5,000 | ~6x |
| | **TOTAL** | **$11,531,100** | **$498,000** | **$2,520,000** | **~18x avg** |

---

*All figures are illustrative estimates for demonstration purposes. Actual FAIR analyses should be calibrated to your organization's specific industry, size, threat landscape, and existing control environment.*

*Reference: FAIR Institute — fairinstitute.org; Open Group Standard O-RT*

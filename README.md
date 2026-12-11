# Prohori Cyber Advisory: TakaSetu Security Assessment

A complete cybersecurity risk assessment of **TakaSetu**, a bank-led mobile financial service with about 4.2 million wallets and 18,000 agents, delivered by **Prohori Cyber Advisory** as a client portal on Google Sites.

> Prohori and TakaSetu are fictional organisations created for **MPMIS 516 Information Systems Security, University of Dhaka**. All data is illustrative.

**Live site:** https://sites.google.com/view/prohori-cyber-advisory/home

![Home page](screenshots/01-home.png)

## Threat model files

The Microsoft Threat Modeling Tool outputs are hosted on Google Drive:

- [Threat model report (PDF)](https://drive.google.com/file/d/1bcPOPjMAoy90HOzVGIfqus_dcijieORt/view): all 160 generated threats
- [Threat model report (HTML)](https://drive.google.com/file/d/1tj54my0qZEU08fp8N2I2xWFgxTSpbFGI/view): the original MTMT export
- [Threat model file (.tm7)](https://drive.google.com/file/d/1qPEPssQuwZdudUhpjTuhmOm8WZthHtaT/view): open it in Microsoft Threat Modeling Tool 7

## What the assessment covers

The work follows one traceable chain: **asset → threat → control → roadmap**. Every recommendation points back to a specific threat or a specific framework gap.

| Part | Deliverable | Key result |
|---|---|---|
| 1 | Organisation profile | Scope agreed with management: 8 information systems and their data flows |
| 2 | Asset register | 10 assets, each with an owner and a CIA rating; 3 crown jewels |
| 3 | Threat model | 19 elements, 23 data flows, 6 trust boundaries; 160 generated threats prioritised to 15 |
| 4 | NIST CSF 2.0 assessment | 6 functions assessed, 16 gaps, target Tier 3 (Repeatable) |
| 5 | Security controls | 22 controls (9 administrative, 8 technical, 5 physical); all 15 threats covered |
| 6 | Roadmap | A 24-month plan in short, medium and long-term phases |
| — | Executive briefing | Top risks and the decisions management needs to take |

### Crown jewels

| Asset | Owner | C · I · A | Why |
|---|---|---|---|
| Core Wallet Ledger | Head of Core Systems | H · H · H | Balances must never leak, change or go offline |
| Customer e-KYC Records | Head of Compliance | H · H · M | NID data is highly sensitive; brief outages only delay onboarding |
| Credential Vault (PINs and keys) | CISO | H · H · H | Leaked keys open every wallet; without it nobody can log in |

![Asset register](screenshots/03-asset-register.png)

### Threat model

The platform was modelled in the **Microsoft Threat Modeling Tool** (SDL TM Knowledge Base template) as a data flow diagram with seven trust zones: User Devices, Telco Network, DMZ, Core Application Zone, Data Zone, Corporate Admin Zone and External Partners.

![MTMT data flow diagram](screenshots/05-data-flow-diagram.png)

The tool generated **160 candidate threats** (140 need investigation, 8 mitigation implemented, 12 not applicable). These were validated and narrowed to **15 priority threats** across all six **STRIDE** categories (Spoofing, Tampering, Repudiation, Information disclosure, Denial of service, Elevation of privilege). Severity is rated as likelihood × impact: 10 high and 5 medium.

![STRIDE threats](screenshots/06-stride-threats.png)

### NIST CSF 2.0, controls and roadmap

![NIST CSF tiers](screenshots/08-nist-csf-tiers.png)
![Roadmap](screenshots/10-roadmap.png)

## Tools and frameworks

Microsoft Threat Modeling Tool · STRIDE · NIST CSF 2.0 · ISO/IEC 27001 · Bangladesh Bank ICT Guideline · Google Sites (custom HTML/CSS/JS embeds)

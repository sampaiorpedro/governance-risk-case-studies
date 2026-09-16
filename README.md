# Governance and Risk Case Studies

Two governance studies from different angles: a critical evaluation of a real Australian data breach, and a strategic governance framework for a fictional multinational.

Part of my [cybersecurity portfolio](https://claude.ai/artifact/T5togCsn9pCVLminBDSSqp).

## Case study 1: The 2022 Optus data breach

A critical evaluation of the governance and control failures behind one of Australia's largest data breaches, which exposed personal data for about 9.5 million current and former customers through an internet facing API left without authentication since around 2018.

### Governance failures identified

- **Board oversight**: cyber risk was never escalated to board level, so a stated risk appetite was never tested against the reality of an unauthenticated API
- **Identity and access management**: a 2018 coding change disabled existing authentication controls, and the endpoint went internet facing in 2020 with nobody catching the gap
- **Data governance**: many compromised records belonged to former customers whose service had ended years earlier, in tension with APP 11's requirement to destroy data no longer needed
- **Incident response**: the initial public position (a "sophisticated attack") did not match what later emerged, damaging trust with customers and regulators
- **Compliance and assurance**: no evidence internal audit had tested the API during the years the vulnerability existed

### Quantifying the risk with FAIR

I applied the Factor Analysis of Information Risk (FAIR) model to show how Optus could have framed this exposure as a financial figure before the breach happened, rather than a technical footnote. FAIR decomposes risk into loss event frequency and loss magnitude, both expressed as ranges rather than single point estimates. Applied to Optus, a realistic frequency estimate against a magnitude range running into the hundreds of millions, once penalties, litigation, and remediation are included, would have produced an annualised expected loss large enough to justify board level intervention well before the breach occurred.

### Governance improvement plan

| Governance gap | Recommended mechanism | Framework | Review cadence |
|---|---|---|---|
| Board oversight | Risk appetite statement, quarterly board reporting | AICD Cyber Security Governance Principles | Quarterly, annual deep dive |
| Identity and access | Mandatory security review and pen testing pre release, access recertification | NIST CSF Protect, ISO 27001 | Pre release, biannual |
| Data governance | Automated retention limits tied to collection purpose | Privacy Act 1988, APP 11 | Quarterly |
| Incident response | Tested response plan, annual simulation exercise | NIST CSF Respond | Annual, plan reviewed every 6 months |
| Compliance and assurance | Board reviewed compliance reporting, independent audit | ACSC Essential Eight, APP 11 | Continuous, annual audit |

## Case study 2: Governance strategy for a multinational tech firm

A strategic report for a fictional multinational technology company (ASX primary listed, NASDAQ secondary listed, EU customer base), answering to the Privacy Act, SEC disclosure rules, GDPR, and the EU AI Act at the same time.

### Governance framework

Built on NIST Cybersecurity Framework 2.0 and ISO/IEC 27001:2022, with accountability split across four roles so no single person carries all of it:

- **CEO**: ultimate board accountability for cybersecurity as an enterprise risk
- **CISO**: owns the technical programme, the ISO 27001 ISMS, and incident response
- **CRO**: folds cyber risk into the enterprise risk register using ISO 31000
- **Audit and Compliance Director**: independent assurance, internal audit, external certification

This mirrors the Institute of Internal Auditors' Three Lines Model: engineering as the first line, the CISO and CRO as the second line setting policy, and the Audit Director's internal audit as the third line providing independent assurance to the board.

### Why the 2024 CrowdStrike outage matters here

The outage crashed roughly 8.5 million Windows devices worldwide, not through a cyberattack but a change management failure: an untested update pushed straight to production. For a company that both relies on third party security tooling and is itself a vendor whose updates reach thousands of customer environments, the lesson translates into two controls: tiered vendor risk assessment with staged deployment requirements, and mandatory phased rollout of the company's own updates.

### Five recommendations

1. Stand up a Board Risk and Technology Committee under CSF 2.0's Govern function, meeting at least quarterly
2. Finish ISO/IEC 27001:2022 certification within twelve months, prioritising the new Annex A controls around cloud security and business continuity
3. Run an EU AI Act Annex III gap assessment immediately, given the deadline for the high risk provisions
4. Adopt a tiered vendor risk framework requiring staged, monitored deployment clauses for any vendor with kernel level or infrastructure access
5. Build one shared incident triage process feeding Australia's 30 day breach assessment, the ASX's immediate disclosure obligation, and the SEC's four day window, from a single materiality decision

## Frameworks and standards referenced

FAIR, NIST CSF 2.0, ISO/IEC 27001:2022, ISO 31000, ACSC Essential Eight, Privacy Act 1988, GDPR, EU AI Act

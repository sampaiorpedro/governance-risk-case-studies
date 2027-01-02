# Governance and Risk Case Studies

Three governance studies from different angles: a critical evaluation of a real Australian data breach, a strategic governance framework for a fictional multinational, and an evaluation of Australia's data breach notification law.

## Case study 1: The 2022 Optus data breach

A critical evaluation of the governance and control failures behind one of Australia's largest data breaches, which exposed personal data for about 9.5 million current and former customers through an internet facing API left without authentication since around 2018.

### Governance failures identified

- **Board oversight**: cyber risk was never escalated to board level, so a stated risk appetite was never tested against the reality of an unauthenticated API
- **Identity and access management**: a 2018 coding change disabled existing authentication controls, and the endpoint went internet facing in 2020 with nobody catching the gap
- **Data governance**: many compromised records belonged to former customers whose service had ended years earlier, in tension with APP 11's requirement to destroy data no longer needed
- **Incident response**: the initial public position (a "sophisticated attack") did not match what later emerged, damaging trust with customers and regulators
- **Compliance and assurance**: no evidence internal audit had tested the API during the years the vulnerability existed

### Quantifying the risk with FAIR

The Factor Analysis of Information Risk (FAIR) model splits risk into how often a loss happens and how much it costs. I used it to show how this exposure could have reached the board as a dollar figure instead of a technical footnote.

**How much: reported costs of comparable Australian breaches**

| Company | Breach | Reported cost | What the figure covers |
|---|---|---|---|
| Latitude | March 2023 | A$76m | Pre-tax costs and provisions, first half of 2023 [7] |
| Medibank | October 2022 | A$125.9m | A$46.4m (FY23) + A$39.8m (FY24) + A$39.7m (FY25) [8][9] |
| Optus | September 2022 | A$140m | Amount set aside in November 2022 [10] |

**How often: a break-even test.** I did not have reliable data on how often a breach like this hits one company, so I did not guess a rate. The table shows the expected loss per year (cost x chance in a year) at different chances.

| Chance of a breach in a year | At the lowest cost (A$76m) | At the highest cost (A$140m) |
|---|---|---|
| 1 in 10 | A$7.6m | A$14.0m |
| 1 in 50 | A$1.5m | A$2.8m |
| 1 in 100 | A$0.8m | A$1.4m |

**What it shows.** Even at a 1 in 100 chance, the expected loss is about A$0.8m to A$1.4m a year. If securing the API costs less than that, the control pays for itself. That is a question a board can answer.

**Limits.** These costs were only known after 2022, so a board could not have used them before the breach. Three large cases are not an average, and the totals are not measured the same way. They also leave out penalties still to be decided, including the regulator's case against Optus, filed in August 2025 [11].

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

## Case study 3: Does Australia's data breach law prevent harm, or just record it?

A policy evaluation of the Notifiable Data Breaches (NDB) scheme, in Part IIIC of the Privacy Act 1988. My conclusion is that the scheme has made breaches visible, but it still works mainly as a disclosure tool. It reacts to harm more than it prevents it.

### Two clocks that are easy to confuse

| Stage | Trigger | What the law requires |
|---|---|---|
| Assessment (s 26WH) | The entity **suspects** an eligible breach | A reasonable and expeditious assessment, taking all reasonable steps to finish within 30 days |
| Notification (ss 26WK, 26WL) | The entity has **reasonable grounds to believe** there was one | Notify the regulator and affected people as soon as practicable |

The 30 days is not a deadline to notify. An entity that reaches that belief on day 3 cannot wait until day 30.

### What the evidence shows

- **Volume**: 1,205 breaches were notified in 2025, up 8% on 2024, and 716 of them came from malicious or criminal activity [1]
- **Scale**: breaches affecting more than one million people rose from 4 to 11 in the first half of 2026, while total notifications barely moved (662 to 667) [2]
- **Speed**: in the second half of 2024, 66% of Australian Government notifications took more than 30 days to reach the regulator [3]
- **Enforcement**: the first civil penalty under the Privacy Act came in October 2025, more than three years after the breach

### The case that tested it: Australian Clinical Labs

A February 2022 attack on its Medlab Pathology business exposed the data of more than 223,000 people. The Federal Court ordered $5.8 million in penalties [4]:

| Failure | Penalty |
|---|---|
| Not taking reasonable steps to protect the data (APP 11.1) | $4.2 million |
| Not carrying out a reasonable and expeditious assessment (s 26WH) | $800,000 |
| Not notifying the regulator as soon as practicable (s 26WK) | $800,000 |

Assessing badly and notifying late were penalised separately. Most of the penalty was still for weak security, which is the part a notification rule does not fix.

### Where the 2026 reform helps, and where it does not

The draft Privacy Amendment (Personal Data Protection) Bill 2026 would require entities to notify the regulator within 72 hours, with incomplete statements allowed at first [5]. That is closer to the GDPR, but two gaps stay open:

1. **The 30 day assessment is kept.** The 72 hours only start once the entity has reasonable grounds to believe a breach occurred, so a slow assessment still delays everything after it.
2. **The general small business exemption is kept** [6]. A small supplier can hold the same customer data as a covered company with no duty to notify.

This was still a draft in December 2026.

### Policy recommendations

| Recommendation | How it would work | Who leads | Cost to small business |
|---|---|---|---|
| Tighten the assessment stage | Early notice to the regulator if an assessment passes 10 days, with a short written reason | Attorney-General's Department, OAIC | None while the exemption applies |
| Phase out the small business exemption | Start with businesses holding identity documents, health or financial data, over 2 to 3 years | Attorney-General's Department | Reduced with OAIC templates, a short form and a transition period |
| Single reporting point | One form that covers privacy, ransomware payment and sector reports | Home Affairs, ASD, OAIC | Lower, because it removes duplicate reports |
| Clearer security baseline under APP 11 | Guidance linked to Essential Eight maturity levels, scaled to the data held | OAIC with ASD | Scaled to risk, not one level for everyone |

The trade-off is over reporting. Short deadlines can flood a regulator with minor incidents, which is why early notices should be brief and updated later.

### What changed after feedback

This started as a university assignment. For this version the main figures were checked against regulator and government sources, the assessment and notification duties were separated more clearly, and implementation and cost detail was added. The first recommendation also changed. I had proposed a 72 hour deadline, but the draft Bill already includes one, so the assessment stage is now the more useful problem to solve.

### Sources

1. OAIC, [Data breach notifications increase to all time high in 2025](https://www.oaic.gov.au/news/media-centre/data-breach-notifications-increase-to-all-time-high-in-2025,-new-ndb-stats-show), 2026
2. OAIC, [Large scale data breaches on the rise](https://www.oaic.gov.au/news/media-centre/large-scale-data-breaches-on-the-rise,-latest-oaic-statistics-reveal), October 2026
3. OAIC, [Notifiable data breaches statistics for July to December 2024](https://www.oaic.gov.au/news/blog/latest-notifiable-data-breaches-statistics-for-july-to-december-2024), 2025
4. OAIC, [Australian Clinical Labs ordered to pay penalties](https://www.oaic.gov.au/news/media-centre/australian-clinical-labs-ordered-to-pay-penalties-in-relation-to-medlab-pathology-data-breach-in-first-for-privacy-act), October 2025. Judgment: [2025] FCA 1224
5. Attorney-General's Department, [Privacy Reform Consultation Paper](https://consultations.ag.gov.au/rights-and-protections/privacy-reform/user_uploads/consultation_paper.pdf), August 2026
6. Gilbert + Tobin, [Tranche 2 of Privacy Act reform](https://www.gtlaw.com.au/insights/one-giant-leap-tranche-2-of-privacy-act-reform), 2026
7. Latitude, [Half year results announcement](https://announcements.asx.com.au/asxpdf/20230818/pdf/05srswqwwd6vs2.pdf), August 2023
8. iTnews, [Medibank's data breach costs anticipated to reach $126m by mid-2025](https://www.itnews.com.au/news/medibanks-data-breach-costs-anticipated-to-reach-126m-by-mid-2025-610905), August 2024
9. Medibank, [FY25 results](https://announcements.asx.com.au/asxpdf/20250828/pdf/06ngcv5wyxy3kp.pdf), August 2025
10. ARN, [Optus facing legal action by OAIC over 2022 data breach](https://www.arnnet.com.au/article/4036247/optus-facing-legal-action-by-aic-over-2022-data-breach.html), August 2025
11. ABC News, [Optus sued by privacy regulator](https://www.abc.net.au/news/2025-08-08/optus-sued-by-privacy-regulator-alleged-failures-22-cyber-attack/105628586), August 2025

## Frameworks and standards referenced

FAIR, NIST CSF 2.0, ISO/IEC 27001:2022, ISO 31000, ACSC Essential Eight, Privacy Act 1988, GDPR, EU AI Act

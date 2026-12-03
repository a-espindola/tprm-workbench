# TPRM Workbench

A third-party risk management (TPRM) application built on NIST SP 800-30r1, 800-37r2 and 800-53Ar5 and aligned to NIST CSF 2.0: vendor tiering, risk and control assessments, approvals, monitoring, regulatory views and executive reporting in one browser-based tool.

**[Live demo →](https://a-espindola.github.io/tprm-workbench/)**

> **Educational practice project.** All vendors, people and data are fictional (the demo staff are characters from *The Office*). It is not a production system and makes no compliance determinations. Nothing is sent anywhere: there are no trackers, analytics, external scripts or fonts, and all data stays in your browser's local storage.

![Dashboard](docs/screenshots/01-dashboard.png)

## Why I built it

I spent eight years in healthcare compliance and security, including managing a vendor relationship (SLA monitoring, defect escalation, steering committee reporting) and gathering HITRUST evidence. This project puts that experience into a working tool and shows how I would run a vendor risk program end to end: from intake and tiering, through NIST-based assessment, to approval, monitoring and offboarding.

## What it does

| Module | What you can do |
|---|---|
| **Dashboard** | Executive view: risk heat map, inherent vs residual risk, risk appetite (9 key risk indicators), program health, risk vs spend, upcoming and overdue work. Every number, bar and cell drills down to the list behind it. One click downloads a PDF executive summary. |
| **My Work** | A personal queue for the selected user: approvals, reassessments, questionnaires to chase or review, findings and evidence coming due, expiring exceptions, grouped by urgency. |
| **Vendor List** | All vendors with contacts, internal owner, tier, inherent and residual risk, vendor rating, status, spend and record completeness. Filter, sort, import from CSV and export to CSV. |
| **Vendor Library** | A page per vendor with an auto-written executive summary and tabs for tiering, risk assessments (SP 800-30), security assessments (SP 800-53A), findings and POA&M, risk exceptions, approvals, questionnaire answers, evidence and SOC 2 report reviews, monitoring events, contracts with a required-clause checklist, offboarding, and an activity log. Exports a PDF authorization package. |
| **Workflow** | The vendor lifecycle as the seven RMF steps (SP 800-37r2): Prepare, Categorize, Select, Implement, Assess, Authorize, Monitor, with each step's tasks and a board of vendors by stage. |
| **NIST CSF 2.0** | Vendor scorecards across the six CSF Functions, target profiles by vendor tier with gap analysis (gaps become POA&M findings), a CSF Tier for each vendor, a self-assessment of the TPRM program itself against GV.SC-01 to GV.SC-10 with an improvement roadmap, and the full CSF 2.0 Core (106 outcomes) searchable. |
| **Services** | Business services with recovery time objectives, a service-by-vendor dependency map, single-vendor flags and fourth-party concentration. |
| **Regulatory** | Coverage checks for the 2023 interagency banking guidance, PCI DSS 12.8 / 12.9, a HIPAA BAA register, NERC CIP-013 and SOC 2 report reviews. |
| **Control Mapping** | 16 SP 800-53r5 controls mapped to NIST CSF 2.0, ISO/IEC 27001:2022, PCI DSS v4.0.1, HIPAA, NERC CIP and the SOC 2 Trust Services Criteria. |
| **Reports** | Portfolio risk trend, findings opened vs closed, findings by age, assessment cycle time, CSV exports and a full audit trail of who changed what. |
| **Methodology** | Every rule the app applies, documented in one place. |

## Methodology

- **Tiering (RMF C-2).** Six factors scored 1 to 4: data sensitivity, IT/OT access, operational impact, safety impact, regulatory exposure and supply chain concentration. The tier (Critical, High, Moderate, Low) is calculated, not chosen, and sets the reassessment cycle (1, 1, 2 or 3 years) and the controls preselected for assessment.
- **Risk (SP 800-30r1).** Each threat scenario rates the likelihood of initiation and of adverse impact; Table G-5 combines them into overall likelihood, and Table I-2 combines likelihood with impact into the risk level. Rating adverse impact before and after the vendor's controls gives inherent and residual risk.
- **Controls (SP 800-53Ar5).** Controls are assessed by examine, interview and test at basic, focused or comprehensive depth. Each gets a determination of satisfied or other than satisfied; every "other than satisfied" becomes a POA&M finding. Vendor rating = share of controls satisfied.
- **Questionnaire.** 76 questions with scope rules (OT, product, PCI, data, access). A No on a mandatory control creates a draft finding and pre-fills the next security assessment.
- **Approvals (RMF R-4).** Critical vendors need the business owner and CISO; High needs the TPRM manager and CISO; Moderate and Low need the TPRM manager.
- **NIST CSF 2.0.** CSF 2.0 sets the outcomes; SP 800-37, 800-30 and 800-53A supply the methods. Questionnaire answers, SP 800-53A results and SOC 2 reviews are mapped to CSF subcategories to score each vendor as achieved, partially achieved or not achieved per outcome. Each vendor tier has an editable target profile, and unmet outcomes are gaps. Vendor CSF Tiers are calculated from target coverage (the app's own heuristic; analysts can override). Our own program is assessed against the C-SCRM outcomes the NIST SP 1305 Quick-Start Guide highlights, with current and target tiers and a roadmap.
- **Monitoring (RMF M-1, M-2).** Incidents, advisories and ownership changes trigger a reassessment within 30 days.

## Try it

1. Open the [live demo](https://a-espindola.github.io/tprm-workbench/).
2. Click any number on the dashboard to drill down.
3. Switch **Acting as** (bottom left) to *Jan Levinson (CISO)* and open **My Work**: an approval for Meridian Health Data Exchange is waiting.
4. Open **NIST CSF 2.0**, then *Program self-assessment* to see current vs target tiers, or open a vendor's **CSF 2.0** tab and choose *Create findings for gaps*.
5. Open a vendor and choose **Export package** to download its PDF authorization package.
6. **Reset demo data** (bottom left) restores the starting data at any time.

## Built with

One self-contained `index.html`: plain HTML, CSS and JavaScript with no frameworks, build step or dependencies. Charts are hand-drawn SVG, and PDFs are generated in the browser by a small built-in PDF writer. It supports light and dark mode and works offline once loaded.

```
tprm-workbench/
├── index.html                        # the entire application
├── docs/
│   ├── screenshots/                  # images used in this README
│   ├── sample-executive-summary.pdf  # example PDF output
│   └── vendor-import-template.csv    # CSV import format
├── .nojekyll
└── LICENSE
```

**Run locally:** download the repository and open `index.html` in a browser. No server is required.

## Screenshots

| | |
|---|---|
| ![My Work](docs/screenshots/02-my-work.png) **My Work** | ![Vendor List](docs/screenshots/03-vendor-list.png) **Vendor List** |
| ![Vendor Library](docs/screenshots/04-vendor-library.png) **Vendor Library** | ![SOC 2 review](docs/screenshots/05-soc2-review.png) **SOC 2 report review** |
| ![Workflow](docs/screenshots/06-workflow.png) **Workflow (RMF)** | ![Services](docs/screenshots/07-services.png) **Services & dependencies** |
| ![Regulatory](docs/screenshots/08-regulatory.png) **Regulatory views** | ![Control Mapping](docs/screenshots/09-control-mapping.png) **Control Mapping** |
| ![CSF portfolio](docs/screenshots/11-csf-portfolio.png) **CSF 2.0 vendor scorecards** | ![CSF program](docs/screenshots/12-csf-program.png) **CSF 2.0 program self-assessment** |

## Limitations

- Data lives in one browser's local storage; there are no user accounts or shared database. "Acting as" simulates users for the demo.
- Framework mappings and regulatory checks are a starting point for practice. Verify references against current framework versions before relying on them.
- Regulatory views are built only from data inside the app and do not replace a compliance review.

## References and notices

- [NIST SP 800-30 Rev. 1](https://csrc.nist.gov/pubs/sp/800/30/r1/final), Guide for Conducting Risk Assessments
- [NIST SP 800-37 Rev. 2](https://csrc.nist.gov/pubs/sp/800/37/r2/final), Risk Management Framework
- [NIST SP 800-53A Rev. 5](https://csrc.nist.gov/pubs/sp/800/53/a/r5/final), Assessing Security and Privacy Controls
- [NIST CSWP 29](https://doi.org/10.6028/NIST.CSWP.29), The NIST Cybersecurity Framework (CSF) 2.0
- [NIST SP 1305](https://csrc.nist.gov/pubs/sp/1305/final), CSF 2.0 Quick-Start Guide for Cybersecurity Supply Chain Risk Management
- [AICPA 2017 Trust Services Criteria (revised points of focus, 2022)](https://www.aicpa-cima.com/resources/download/2017-trust-services-criteria-with-revised-points-of-focus-2022). The app references criteria by ID with its own short descriptions; no AICPA text is reproduced. SOC 2® is a registered trademark of the AICPA. This project is not affiliated with or endorsed by the AICPA, NIST or any other standards body.

## License

[MIT](LICENSE) © 2026 Andres Espindola

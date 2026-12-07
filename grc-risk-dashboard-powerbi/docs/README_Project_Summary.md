# Cyber Risk Management Dashboard: Project Summary

**Status as of:** December 7, 2026 (data snapshot date: October 20, 2026)
**Tools:** Microsoft Excel (data source), Power BI Desktop (model and report), Python (data generation)
**Data:** Fictional, randomly generated data for a cybersecurity risk management company

---

## Goal

Build a Power BI dashboard that reports cybersecurity risk the way a GRC (Governance, Risk and Compliance) team would: security control coverage across assets, control testing and review schedules, policy exceptions, vulnerabilities, financial risk quantification, security operations, and Key Risk Indicators (KRIs) with Red / Amber / Green status.

## Progress

| Date | Milestone |
|---|---|
| October 22, 2026 | Dataset (7 tables), model, Executive Summary and Control Coverage pages |
| October 23, 2026 | Testing & Review Schedule page; 5 quantitative tables added (financial risk, control cost, incidents, phishing, business units) |
| November 16, 2026 | Financial Risk and Security Operations pages |
| December 7, 2026 | Navy and gold restyle with HAL Consulting branding on all five pages; Testing & Review filters and test results chart reworked; documentation updated to the new layouts |

## What was built

### 1. The dataset (`Cyber_Risk_PowerBI_Dataset.xlsx`)

A star-schema dataset rather than one wide spreadsheet, so Power BI can slice, count and trend the data cleanly. 12 tables, about 120,000 rows.

| Table | Rows | Contents |
|---|---|---|
| Dim_Asset | 1,200 | Servers (724) and applications (476) with criticality, data classification, internet-facing flag, business unit, platform, hosting, inherent risk score |
| Dim_Control | 16 | Security controls mapped to control type, NIST CSF 2.0 and NIST SP 800-53 |
| Dim_Business_Unit | 8 | Business units with code, executive and headcount |
| Fact_Asset_Control | 19,200 | One row per asset per control: applicability and implementation status |
| Fact_Control_Test | 47,859 | Control test history, January 2025 to October 2026 |
| Fact_Review_Schedule | 35,566 | Scheduled and overdue control reviews through December 2027 |
| Fact_Exceptions | 1,186 | Policy exceptions / risk acceptances |
| Fact_Vulnerabilities | 6,097 | Vulnerability findings with severity, SLA and remediation dates |
| Fact_Asset_Risk_Quant | 9,600 | Asset value, exposure factor, annual rate of occurrence and control effectiveness at 8 quarterly snapshots |
| Fact_Control_Cost | 32 | Annual license and labor cost per control, FY2025 and FY2026 |
| Fact_Security_Incidents | 674 | Incidents with severity, detection source, detecting control, hours to detect / contain / resolve and financial impact |
| Fact_Phishing_Simulation | 176 | Monthly phishing simulation results per business unit (22 months x 8 units) |

**Asset attributes**
- Criticality: Mission Critical (148), Business Critical (319), Administrative (282), Non-Critical (451)
- Data classification: PCI-DSS, SOX, PII, Administrative, Non-Critical, Other
- Internet-Facing: Yes (156) / No (1,044)

**Controls**
- The 11 requested controls: Data Encryption, ACLs, Firewalls & Network Segmentation, IDS/IPS, EDR, DLP, SIEM, MFA, IAM/PAM, Antivirus / Anti-Malware, VPN
- 5 added controls to cover NIST SP 800-53 families the original list did not touch (CM, IR, RA, CP) and to supply corrective controls: Vulnerability Scanning, Configuration Baseline (Hardening), Patch Management, Backup & Recovery, Incident Response Playbook Coverage. These are flagged `In_Original_Request = "No - added"`.

**Framework mapping decisions**
- **Control type** (Preventive / Detective / Corrective) and **NIST CSF 2.0 Function** (Govern, Identify, Protect, Detect, Respond, Recover) are kept as separate columns. CSF 2.0 does not use the Preventive / Detective / Corrective terms, so the two are related but not the same thing. Example: Patch Management is a Corrective control that CSF 2.0 places under Protect (PR.PS-02).
- **SP 800-53 families:** MFA maps to IA (Identification & Authentication), not AC. IDS/IPS, EDR, antivirus and patching map to SI (System & Information Integrity).

**Linked quantitative data**
- Control effectiveness at the latest risk snapshot is each asset's average implementation score, so the dollar figures move when control coverage moves.
- Each incident's detection source depends on whether that asset's SIEM, EDR or IDS/IPS control is actually implemented.

**Test frequency rule**
- Quarterly: PCI-DSS data or Mission Critical assets
- Semi-Annual: SOX or PII data, or Business Critical assets
- Annual: everything else

### 2. The Power BI model

- 12 tables imported from Excel and cleaned in Power Query (renamed queries, corrected data types, promoted headers on Dim_Control, sort columns for criticality and incident severity).
- A `Dim_Date` calendar table created in DAX (2025 to 2027) and marked as the date table.
- 22 many-to-one, single-direction relationships: dimensions to facts, plus Dim_Business_Unit to Dim_Asset so a business unit selection also filters phishing data, which has no assets. No fact-to-fact relationships.
- A `Risk Max Reduction` what-if parameter (0.5 to 1, default 0.9) driving the financial risk measures.
- A `_Measures` table holding all measures, grouped in display folders.

### 3. Measures and naming convention

- 79 measures (51 value measures plus 14 KRI Status and 14 KRI Color measures) following a **subject-first** naming convention: `Assets ...`, `Controls ...`, `Date ...`, `Exceptions ...`, `Incidents ...`, `Phishing ...`, `Reviews ...`, `Risk ...`, `Tests ...`, `Vulns ...`, with `%` at the end of percentage measures.
- 14 KRIs, each with three measures: the value, a `Status` measure (Green / Amber / Red) and a `Color` measure (hex code for conditional formatting), all Status and Color measures in a `KRIs` display folder.
- Financial quantification using **Annualized Loss Expectancy** (SLE x ARO) and **Return on Security Investment (ROSI)**.

### 4. Report pages

All pages are 1280 x 720. Full positions and settings are in `README_PowerBI_Build_Instructions.md` (section 8) and the Financial Risk and Security Operations build guides.

**Executive Summary**: what is our overall cyber risk posture?

| Visual | Content |
|---|---|
| 6 KRI cards | Control Coverage, Reviews Overdue %, Test Failures (90d), Crit/High Vulns Past SLA, Internet-Facing w/o MFA, Expired Exceptions; each number colored by its KRI status |
| Line chart | Control test pass rate by quarter (69.6% in 2025-Q1 rising to 74.4% in 2026-Q4) |
| Bar chart | Control coverage % by business unit, sorted weakest first |
| Matrix | KRI scorecard: 10 KRIs as rows, values colored by status |
| Donut chart | Assets by criticality |
| Text box | Dashboard title and description |
| 4 slicers | Criticality, Data Classification, Internet Facing, Business Unit (dropdown style) |

**Control Coverage**: where are the gaps? The Executive Summary's 74.4% is an average; this page shows what sits behind it.

| Visual | Content |
|---|---|
| Card | Coverage (74.4%, colored by status) |
| Heatmap matrix | 16 controls x 4 criticality tiers, cells colored by the coverage thresholds, sorted weakest control first |
| Bar chart | Coverage by NIST CSF 2.0 Function, bars colored by status |
| Bar chart | Coverage by NIST SP 800-53 family, bars colored by status |
| Footnote | Govern (GV) functions are not built into the model |
| 4 slicers | Synced with the other pages |

**Testing & Review Schedule**: are we testing on time, what's coming, and what's most overdue?

| Visual | Content |
|---|---|
| 5 cards | Reviews Overdue (2,172), Avg Days Overdue (189), Test Failures 90d (19.7%, Amber), Due Next 30 Days (2,132), Reviews Overdue % (14.5%, Red) |
| Table | Overdue work queue, oldest first |
| Matrix | Upcoming reviews per tester per month, October 2026 to April 2027 |
| Line chart | Test failure rate by quarter, with 10% and 20% threshold lines |
| Bar chart | Overdue review rate by asset criticality, colored by status |

**Financial Risk**: what is our expected annual loss, and do our controls pay for themselves?

| Visual | Content |
|---|---|
| 6 cards | Inherent expected loss, Residual expected loss (KRI, colored), Risk Reduction %, Expected loss avoided, Annual controls cost, ROSI |
| Line chart | Residual expected loss by quarterly snapshot, with the $12M and $18M appetite thresholds |
| Bar chart | Residual expected loss by business unit |
| Table | Top 10 assets by residual expected loss, with control effectiveness |
| Slider | Assumed maximum risk reduction by controls (what-if parameter) |
| 5 slicers | Year / Quarter plus the 4 standard slicers |

**Security Operations**: how fast do we detect incidents, and is phishing resilience improving?

| Visual | Content |
|---|---|
| 5 cards | Incidents, High / Critical, Median hours to detect (KRI), Detected by controls %, Phishing click rate 30 days (KRI) |
| Bar chart | Median hours to detect by detection source |
| Line chart | Phishing click and report rates by month, with a 5% click-rate target |
| Stacked column chart | Incidents by quarter and severity |
| Bar chart | Phishing click rate by business unit, colored by status |
| 5 slicers and a note | Year / Quarter plus the 4 standard slicers; note that phishing filters by business unit and date only |

### 5. Formatting and accessibility

- **Branding:** navy `#051E39` page backgrounds, white visual panels with a 2 px gold `#B39051` border, and the HAL Consulting logo on every page. Page titles in gold on navy.
- **Status colors** (Green `#2E7D32`, Amber `#A15C00`, Red `#C62828`) are applied only through the KRI Color measures, so a status color always comes from a written threshold. Category charts (business unit, criticality, severity, detection source) use a fixed category palette, with each category the same color on every page.
- The palette was tested for readability rather than taste:
  - Amber text changed from `#F9A825` (2.0:1 contrast, below the WCAG minimum of 4.5:1) to `#A15C00` (5.2:1).
  - Heatmap fills changed to `#EE9A92` / `#F5C26B` / `#E6F2E7`, stepped by lightness so they remain distinguishable for viewers with red-green color vision deficiency (about 8% of men). The original red and green fills looked nearly identical under simulated deuteranopia.
  - Standard forest green `#228B22` was rejected for test results: under simulated deuteranopia it looks almost the same as the Fail red.
- Tables and matrices use navy text and navy gridlines; column headers bold.

## Key results in the data (original thresholds)

| KRI | Value | Status |
|---|---|---|
| Controls Coverage % | 74.4% | Red |
| Controls EDR Coverage % (Servers) | 71.1% | Red |
| Reviews Overdue % | 14.5% | Red |
| Tests Failure Rate 90 Days % | 19.7% | Amber |
| Vulns Open Crit/High Past SLA | 67 | Red |
| Vulns SLA Compliance % | 70.2% | Red |
| Assets Internet-Facing Without Full MFA | 25 | Red |
| Assets Unsupported Platform | 48 | Red |
| Assets Crown Jewels With Control Gap % | 83.8% | Red |
| Exceptions Expired Not Remediated | 353 | Red |
| Exceptions Expiring 30 Days | 98 | Red |
| Risk Residual ALE | $14.5M | Amber |
| Phishing Click Rate 30 Days % | 6.1% | Amber |
| Incidents MTTD Median 90 Days (hours) | 7.7 | Green |

**What the pages show**
- **Coverage falls steadily with criticality:** Mission Critical 87.1% (Green), Business Critical 79.5% (Amber), Administrative 74.3% (Red), Non-Critical 64.7% (Red). The crown jewels meet target; the overall average is pulled down by low-tier assets.
- **Weakest control:** Configuration Baseline (Hardening) at 65.7%. Strongest: Backup & Recovery at 79.8%. Preventive controls (73.1%) trail Detective (75.7%) and Corrective (76.4%).
- **Testing is improving but still behind:** the test failure rate fell from 22.7% (2025-Q1) to 18.9% (2026-Q4) and dropped below the 20% Red line in 2026-Q2. The oldest overdue review is 479 days late. Workload is spread evenly across the eight testers, so the issue is team capacity, not individuals.
- **Financial risk is falling:** residual expected loss fell from $20.1M to $14.5M over eight quarters. Controls remove 78.5% of inherent risk for $9.9M a year, a 4.3x return. Payments Processing carries 37% of residual loss, and the 22 Mission Critical, internet-facing assets carry 19%.
- **Controls detect faster than people:** median detection is 2.7 hours for EDR alerts against 179.5 hours for third-party notifications; 62.0% of incidents were detected by a control.
- **Phishing resilience has improved:** click rate fell from 14.1% to 6.1% while the report rate rose from 17.5% to 43.4%.

## Decisions made along the way

1. **Star schema instead of a wide table**, so each control is a row, not a column.
2. **No fact-to-fact relationships**, to avoid ambiguous filter paths.
3. **Fixed snapshot date** (`Date As Of` = October 20, 2026) instead of `TODAY()`, so numbers stay reproducible.
4. **Test failure KRI uses the last 90 days**, because a KRI should reflect current performance, not two years of history.
5. **Coverage % by business unit instead of raw gap counts.** Payments Processing has the most gaps (626) but the best coverage (76.8%), simply because it has the most assets. A raw count would point at the wrong team.
6. **Original data and original thresholds kept.** A regenerated version with a red / amber / green mix and clustered asset compliance was evaluated, and the original data was chosen.
7. **Thresholds live only in the Status measures**, so a change in risk appetite means editing one formula, not every visual.
8. **Sort columns built in Power Query, not DAX** (Criticality_Sort, Severity_Sort). A DAX calculated column that reads Criticality cannot be used to sort Criticality (circular dependency).
9. **Sort and code columns set to "Don't summarize"**, so they can never be accidentally added up in a visual.
10. **Heatmap thresholds match the KRI thresholds** (75% and 85%), so a cell's color means the same thing as a card's color.
11. **SP 800-53 family labels:** the chart now uses the full family names with a wider axis; a short-label column (`SP800_53_Family_Short`) remains available if names are cut off.
12. **Separate business unit dimension**, so one Business Unit slicer filters both asset data and phishing data.
13. **Risk measures read only the latest snapshot** in the current context (semi-additive), because adding eight quarterly snapshots would overstate risk eightfold.
14. **ROSI ignores asset and business unit filters**, because control costs belong to the whole program.
15. **Residual ALE status shown only at program level.** The $12M / $18M appetite applies to total risk, so a filtered slice shows its value without a status color.
16. **The 0.9 maximum risk reduction is a slider**, so viewers can test the assumption. ROSI stays at 2.0x or higher across the whole range.
17. **Median, not average, for detection time**, so a few 180-hour third-party reports do not distort the typical incident.
18. **Date restrictions on individual visuals, not pages.** A page-level date filter on Testing & Review cut the overdue queue from 2,172 reviews to 175 and was removed.
19. **Test results shown as a failure rate trend**, not counts split by result: eight points against two threshold lines read faster than 24 bars.

## Next steps

1. Exceptions page
2. Vulnerabilities page
3. Asset drill-through page
4. Replace the dashboard screenshots in the repository with the restyled pages
5. Consider adding a Govern (GV) control so all six CSF 2.0 Functions are represented
6. Cost scenario: what it would cost to raise control effectiveness, and how much expected loss that would remove (needs a cost-per-point assumption)
7. Open decision: add a three-way `Compliance_Status` column to Dim_Asset (Compliant / Compliant with Exception / Non-Compliant). With the original data this shows 57 (4.8%) / 35 (2.9%) / 1,108 (92.3%).

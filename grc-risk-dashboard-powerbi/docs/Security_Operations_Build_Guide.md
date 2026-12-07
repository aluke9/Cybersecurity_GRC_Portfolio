# Security Operations Page: Build Guide

Methods, procedures and the purpose of each visual. For the business summary, see `Security_Operations_Summary.md`.

**Prerequisites:** the quantitative tables, relationships and Incidents and Phishing measures from `README_PowerBI_Build_Instructions.md` (sections 4, 5.11 and 5.12) are in place. **Incidents Total** shows **674** and **Phishing Click Rate 30 Days %** shows **6.1%** with no filters.

**Canvas:** 1280 x 720, navy `#051E39` page background. Fonts, colors, borders and slicer style follow section 7 of the build instructions.
**Layout last updated:** December 7, 2026

---

## Layout

```
| Title         | Card | Card | Card | Card | Card                             |
| Slicers (5)   | Time to detect by source (bar)  | Phishing click & report trend |
|               |                                 |                               |
| Filter note   | Incidents by quarter and severity | Phishing click rate by BU   |
| HAL logo      |                                 |                               |
```

| Visual | Fields | X | Y | W | H |
|---|---|---|---|---|---|
| Page title text box | "Security Operations" | 3 | 17 | 284 | 57 |
| Card 1 | Incidents Total | 291 | 5 | 155 | 81 |
| Card 2 | Incidents High/Critical ("High / Critical") | 455 | 5 | 162 | 81 |
| Card 3 | Incidents MTTD Median 90 Days (hours) ("Median Hours to Detect") | 626 | 5 | 201 | 81 |
| Card 4 | Incidents Detected by Controls % ("Detected by Controls") | 835 | 5 | 194 | 81 |
| Card 5 | Phishing Click Rate 30 Days % ("Phishing Click Rate 30 Days") | 1038 | 5 | 236 | 81 |
| Slicer | Dim_Date[Year Quarter] ("Year / Quarter") | 14 | 96 | 194 | 71 |
| Slicer | Dim_Business_Unit[Business_Unit] ("Business Unit") | 13 | 175 | 194 | 70 |
| Slicer | Dim_Asset[Criticality] | 13 | 254 | 194 | 71 |
| Slicer | Dim_Asset[Data_Classification] ("Data Classification") | 13 | 333 | 194 | 70 |
| Slicer | Dim_Asset[Internet_Facing] ("Internet Facing") | 13 | 412 | 194 | 70 |
| Filter note (text box) | see Step 7 | 14 | 490 | 194 | 108 |
| HAL logo | Image | 13 | 607 | 194 | 106 |
| Detection source bar chart | see Step 3 | 218 | 96 | 519 | 284 |
| Phishing trend line chart | see Step 4 | 750 | 96 | 525 | 284 |
| Incidents stacked column chart | see Step 5 | 218 | 393 | 519 | 320 |
| Phishing by business unit bar chart | see Step 6 | 749 | 393 | 525 | 320 |

## Step 1: Page, filter, slicers and title

1. Add a page named `Security Operations` and set the navy page background (build instructions, section 7.1).
2. **Filters on this page:** Data pane > ... > View hidden; drag Dim_Date > **Month Sort** into **Filters on this page**; Advanced filtering: greater than or equal to **202501** And less than or equal to **202610**. Turn View hidden off. This limits every visual to the period that has incident and phishing data (January 2025 to October 2026), so no chart shows empty 2027 months.
3. Copy the four standard slicers from another page, paste, and choose **Sync**. Stack them in the left column as in the layout table.
4. Add a **Year / Quarter** dropdown slicer on Dim_Date[Year Quarter] above them. It filters the incident and phishing charts and cards 1, 2 and 4. Cards 3 and 5 do **not** change: they are fixed windows (last 90 and last 30 days to October 20, 2026), and because their DATESINPERIOD filter is on Dim_Date[Date], the column the relationships use, DAX removes the quarter selection for those two measures. Say this when presenting: with 2025-Q1 selected, the KRI cards still show the current values.
5. Title text box: `Security Operations`, Segoe (Bold) 20 pt, gold `#B39051`, text box background navy `#051E39`.

## Step 2: Cards

Copy an existing card for each and swap the measure. Only the two cards with KRI thresholds are colored; the others use navy `#051E39` callout text.

| Card | Measure | Label | Callout color | Expected | Purpose |
|---|---|---|---|---|---|
| 1 | Incidents Total | Incidents Total | Navy | 674 | Volume of security incidents |
| 2 | Incidents High/Critical | High / Critical | Navy | 73 | How many incidents were serious |
| 3 | Incidents MTTD Median 90 Days (hours) | Median Hours to Detect | **Incidents MTTD Median 90 Days (hours) Color** | 7.7 (Green) | KRI: how quickly incidents are found now |
| 4 | Incidents Detected by Controls % | Detected by Controls | Navy | 62.0% | Share of incidents found by SIEM, EDR or IDS/IPS rather than people |
| 5 | Phishing Click Rate 30 Days % | Phishing Click Rate 30 Days | **Phishing Click Rate 30 Days % Color** | 6.1% (Amber) | KRI: employee susceptibility in the latest campaign |

- Category labels in the theme's default text color; 2 px gold border.
- Card 4 needs the measure formatted as **Percentage, 1 decimal** (Measure tools > Format), or it shows 0.62.
- To color cards 3 and 5: Format visual > Callout value > Color > **fx** > Format style: **Field value** > the card's Color measure (in _Measures > KRIs).

## Step 3: Median hours to detect by detection source (bar chart)

**Purpose:** the page's key insight. It shows how much faster incidents are found when a control detects them, which links operational results back to control coverage.

1. **Clustered bar chart.** Y-axis: Fact_Security_Incidents > **Detection_Source**. X-axis: **Incidents MTTD Median (hours)**.
2. ... > Sort axis > Incidents MTTD Median (hours) > **Sort ascending** (fastest on top).
3. Bars in the detection source colors from section 7.2 of the build instructions: EDR Alert `#17BECF`, IDS/IPS Alert `#38A86F`, SIEM Alert `#FFC20A`, User Report `#00668E`, Third-Party Notification `#D46600`.
4. Data labels On (1 decimal, single line, `#252423`). Axis titles `Detection Source` and `Incidents MTTD`; axis labels navy, 9 pt.
5. Title: `Median Hours to Detect, by Detection Source`, 12 pt, navy, centered.

The axis stays linear even though the last bar is far longer than the others: the difference in length is the message.

**Expected:** EDR Alert 2.7, IDS/IPS Alert 4.2, SIEM Alert 5.4, User Report 25.5, Third-Party Notification 179.5.

## Step 4: Phishing click and report rates (line chart)

**Purpose:** shows whether security awareness training is working. Click rate measures susceptibility (lower is better); report rate measures active participation in detection (higher is better).

1. **Line chart.** X-axis: Dim_Date > **Month**. Y-axis: **Phishing Click Rate %** and **Phishing Report Rate %**.
2. The page filter from Step 1 limits the axis to January 2025 to October 2026. Month must be sorted by Month Sort in Dim_Date.
3. Line colors: Click rate gold `#B39051`, Report rate navy `#051E39`; stroke width 2. Neither is a status color, and gold versus navy stays distinct for color-blind viewers.
4. Axis titles: X-axis `Month`, Y-axis `Rate`. Both lines share the Y-axis, so the axis title names neither of them.
5. **Analytics pane > Constant line** (Y-axis): value 0.05, `#2E7D32`, label `Click Rate Target`.
6. Title: `Phishing Simulation: Click and Report Rates`, 12 pt, navy, centered.

**Expected:** click rate 14.1% (January 2025) to 6.1% (October 2026); report rate 17.5% to 43.4%. The report rate is above the click rate throughout, and the gap widens from 3.4 to 37.3 points.

## Step 5: Incidents by quarter and severity (stacked column chart)

**Purpose:** shows incident volume over time and whether the mix is shifting toward more or less severe incidents.

### 5a. Severity sort column (Power Query)

Without this, severity stacks alphabetically (Critical, High, Low, Medium).

1. Home > Transform data > **Fact_Security_Incidents** > Add Column > **Conditional Column**, named `Severity_Sort`:

| | Column | Operator | Value | Output |
|---|---|---|---|---|
| If | Severity | equals | Critical | 1 |
| Else If | Severity | equals | High | 2 |
| Else If | Severity | equals | Medium | 3 |
| Else | | | | 4 |

2. Type: **Whole Number**. Close & Apply.
3. Table view > Fact_Security_Incidents > **Severity** > Column tools > **Sort by column > Severity_Sort**.
4. **Severity_Sort:** Summarization **Don't summarize**; **Hide in report view**.

As with Criticality_Sort, this column is built in Power Query because a DAX column that reads Severity cannot be used to sort Severity (circular dependency).

### 5b. Chart

1. **Stacked column chart.** X-axis: Dim_Date > **Year Quarter**. Y-axis: **Incidents Total**. Legend: **Severity**.
2. **Filters on this visual:** Month Sort (View hidden), greater than or equal to **202501** And less than or equal to **202609**. This excludes 2026-Q4, which covers only October 1 to 20 and would look like a sudden drop. The page filter (Step 1) stops at 202610, so this visual filter is still needed.
3. Sort ascending by Year Quarter.
4. Colors from section 7.2: Critical `#00668E`, High `#FFC20A`, Medium `#17BECF`, Low `#38A86F`. Data labels Off.
5. Axis titles `Year / Quarter` and `Total Incidents`, navy.
6. Title: `Incidents by Quarter and Severity (Jan 2025 to Sep 2026)`, 12 pt, navy, centered.

**Expected:** 103, 93, 93, 104 (2025-Q1 to Q4); 88, 81, 94 (2026-Q1 to Q3). Over the full period: Low 302, Medium 299, High 62, Critical 11.

## Step 6: Phishing click rate by business unit (bar chart)

**Purpose:** shows which business units need targeted training, judged against the same 5% / 10% thresholds as the KRI card. Unlike dollar amounts, a rate can be judged unit by unit, so status coloring is valid here.

1. **Clustered bar chart.** Y-axis: **Dim_Business_Unit > Business_Unit**. X-axis: **Phishing Click Rate 30 Days %**.
2. Sort descending (highest on top).
3. **Bars > Color > fx > Field value > Phishing Click Rate 30 Days % Color.**
4. Data labels On, inside end. Y-axis title `Business Unit`; axis labels navy.
5. Title: `Phishing Click Rate 30 Days % by Business Unit`, 12 pt, navy, centered.

**Expected:**

| Business unit | Click rate | Color |
|---|---|---|
| Payments Processing | 8.0% | Amber |
| Sales & Marketing | 7.5% | Amber |
| Legal & Compliance | 6.7% | Amber |
| Human Resources | 6.5% | Amber |
| Finance & Accounting | 5.9% | Amber |
| Client Risk Platform | 5.4% | Amber |
| Corporate IT | 3.7% | Green |
| Security Operations | 1.1% | Green |

No business unit is at 10% or above in the latest campaign, so no bar is red.

## Step 7: Filter note

Add a text box below the slicers: bold, 12 pt, text navy `#051E39` on a gold `#B39051` background (5.6:1 contrast), 2 px gold border:

> *Phishing results filter by Business Unit and Date only; they have no asset data.*

**Purpose:** phishing simulations are run per business unit, not per asset, so the Criticality, Data Classification and Internet-Facing slicers do not affect them. Without the note, viewers may think those visuals are broken.

## Step 8: Tests

| Test | Expected |
|---|---|
| No filters | Cards: 674, 73, 7.7 (Green), 62.0%, 6.1% (Amber) |
| Business Unit = Payments Processing | Every visual changes, including both phishing visuals; the BU bar chart shows only Payments Processing at 8.0% |
| Criticality = Mission Critical | Cards 1 to 4, the detection chart and the incident chart change; the phishing visuals and card 5 do **not** |
| Year / Quarter = 2025-Q1 | Card 1 and the incident chart show 2025-Q1 only (103 incidents); cards 3 and 5 stay at 7.7 and 6.1% |

## KRI measures used on this page

```DAX
Incidents MTTD Median 90 Days (hours) Status = VAR v = [Incidents MTTD Median 90 Days (hours)] RETURN IF ( ISBLANK ( v ), BLANK (), SWITCH ( TRUE (), v <= 8, "Green", v <= 24, "Amber", "Red" ) )
```
```DAX
Incidents MTTD Median 90 Days (hours) Color = SWITCH ( [Incidents MTTD Median 90 Days (hours) Status], "Green", "#2E7D32", "Amber", "#A15C00", "Red", "#C62828" )
```
```DAX
Phishing Click Rate 30 Days % Status = VAR v = [Phishing Click Rate 30 Days %] RETURN IF ( ISBLANK ( v ), BLANK (), SWITCH ( TRUE (), v <= 0.05, "Green", v < 0.10, "Amber", "Red" ) )
```
```DAX
Phishing Click Rate 30 Days % Color = SWITCH ( [Phishing Click Rate 30 Days % Status], "Green", "#2E7D32", "Amber", "#A15C00", "Red", "#C62828" )
```

Display folder for all four: **KRIs**.

Phishing thresholds: Green 5% or lower; Amber above 5% and below 10%; Red 10% or higher.

**How SWITCH bands work:** conditions are checked in order, so each line only needs an upper limit. A value that reaches `v < 0.10` is already known to be above 0.05. The final value with no condition ("Red") catches everything else, so no value is ever left without a status.

## Issues encountered and fixes

| Symptom | Cause | Fix |
|---|---|---|
| Syntax error in the phishing Status measure | `v = <= .15` used two operators in a row | One operator per condition, with a leading zero (`0.15`) |
| Highest click rates would get no color | A third condition with no final "else" value returns blank for anything above it | End SWITCH with a value that has no condition ("Red") |
| Rates between bands would get no color | Bands written as 0 to 5%, 6 to 9%, 10% and up left gaps (5.4% and 5.9% matched nothing) | Contiguous bands: `v <= 0.05`, then `v < 0.10`, then "Red" |
| Only green bars changed color | Color measure did not return valid colors for every status | Replaced the Color measure with all three status-to-color pairs |
| Detected by Controls card showed 0.62 | Measure left in General number format | Measure tools > Format > Percentage, 1 decimal |

**DAX reminders:** percentages are decimals (10% = 0.10, not 1.0); `<>` means "not equal," not "between"; for "between," write `v > 0.05 && v < 0.10`.

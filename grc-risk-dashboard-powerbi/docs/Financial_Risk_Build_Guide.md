# Financial Risk Page: Build Guide

Methods, procedures and the purpose of each visual. For the business summary, see `Financial_Risk_Summary.md`.

**Prerequisites:** the quantitative tables, relationships and Risk measures from `README_PowerBI_Build_Instructions.md` (sections 4 and 5.10) are in place, and **Risk Residual ALE** shows **$14,472,800** on a card with no filters.

**Canvas:** 1280 x 720, navy `#051E39` page background. Fonts, colors, borders and slicer style follow section 7 of the build instructions.
**Layout last updated:** December 7, 2026

---

## Layout

```
| (title)  Slicer | Slicer | Slicer | Slicer | Slicer |          HAL logo        |
| Card    | Card   | Card   | Card   | Card   | Card (ROSI)                     |
| Residual ALE by quarter (line)   | Residual ALE by business unit (bar)       |
| Top 10 risk assets (table)                 | Assumption slider + note (group) |
```

| Visual | Fields | X | Y | W | H |
|---|---|---|---|---|---|
| Page title text box | "Financial Risk" | 498 | 4 | 240 | 55 |
| Slicer | Dim_Date[Year Quarter] ("Year / Quarter") | 10 | 63 | 195 | 71 |
| Slicer | Dim_Business_Unit[Business_Unit] ("Business Unit") | 212 | 63 | 195 | 70 |
| Slicer | Dim_Asset[Criticality] | 413 | 63 | 195 | 71 |
| Slicer | Dim_Asset[Data_Classification] ("Data Classification") | 615 | 63 | 195 | 70 |
| Slicer | Dim_Asset[Internet_Facing] ("Internet Facing") | 816 | 63 | 195 | 70 |
| HAL logo | Image | 1018 | 63 | 233 | 71 |
| Card 1 | Risk Inherent ALE | 10 | 143 | 195 | 80 |
| Card 2 | Risk Residual ALE (colored) | 212 | 143 | 195 | 79 |
| Card 3 | Risk Reduction % | 413 | 143 | 195 | 79 |
| Card 4 | Risk Reduction ALE | 615 | 143 | 195 | 80 |
| Card 5 | Controls Cost FY2026 | 817 | 143 | 195 | 80 |
| Card 6 | Risk ROSI | 1017 | 143 | 234 | 80 |
| Line chart | X: Dim_Date[Year Quarter]; Y: Risk Residual ALE | 10 | 232 | 598 | 242 |
| Business unit bar chart | Y: Dim_Business_Unit[Business_Unit]; X: Risk Residual ALE | 615 | 232 | 636 | 242 |
| Top 10 table | see Step 7 | 10 | 483 | 711 | 236 |
| Assumption slider (group) | Risk Max Reduction slider plus note | 727 | 484 | 524 | 236 |
| Slider note (text box, inside the group) | | 737 | 611 | 503 | 97 |

## Step 1: Page, slicers and title

1. Add a page named `Financial Risk` and set the navy page background (build instructions, section 7.1).
2. Copy the Business Unit, Criticality, Data Classification and Internet Facing slicers from another page, paste, and choose **Sync**. Arrange them in one row as in the layout table.
3. Add a **Year / Quarter** dropdown slicer on Dim_Date[Year Quarter] at the left of the row. Because every risk measure uses the latest snapshot in the current filter context, picking a quarter shows that quarter's snapshot on the cards, the business unit chart and the table. Controls Cost FY2026 stays at FY2026 whichever quarter is picked.
4. Add the title text box: `Financial Risk`, Segoe (Bold) 20 pt, gold `#B39051`, text box background navy `#051E39`.
5. Add the HAL logo image at the right of the slicer row.

## Step 2: New measure

```DAX
Risk Control Effectiveness % =
VAR s = [Risk Snapshot Date]
RETURN
    CALCULATE ( AVERAGE ( Fact_Asset_Risk_Quant[Control_Effectiveness] ), Fact_Asset_Risk_Quant[Snapshot_Date] = s )
```

**Purpose:** each asset's control effectiveness at the latest snapshot, for the top-risk table. Format: %, 1 decimal. Display folder: Risk.

## Step 3: Updated measure (program-level status)

Replace the existing **Risk Residual ALE Status** formula:

```DAX
Risk Residual ALE Status =
VAR v = [Risk Residual ALE]
VAR sliced = ISCROSSFILTERED ( Dim_Asset )
RETURN
    IF ( ISBLANK ( v ) || sliced, BLANK (), SWITCH ( TRUE (), v <= 12000000, "Green", v <= 18000000, "Amber", "Red" ) )
```

**Why:** the $12M / $18M risk appetite applies to the whole program. Without this change, any filtered slice (for example, Mission Critical at $7.8M) would show Green, wrongly suggesting that slice is "within appetite." `ISCROSSFILTERED ( Dim_Asset )` detects any asset filter, including one applied through the Business Unit slicer. When it is true, the Status and Color measures return blank and the card shows its default text color.

## Step 4: Cards

Copy an existing card for each, swap the measure, and rename the field for the visual.

| Card | Measure | Label | Format | Callout color | Purpose |
|---|---|---|---|---|---|
| 1 | Risk Inherent ALE | Inherent Expected Loss | Millions, 1 decimal | Navy `#051E39` | Baseline: what expected loss would be with no controls |
| 2 | Risk Residual ALE | Residual Expected Loss | Millions, 1 decimal | **Risk Residual ALE Color** | The KRI: expected loss with current controls, against risk appetite |
| 3 | Risk Reduction % | Risk Reduction % | % | Navy | How much of the inherent risk the controls remove |
| 4 | Risk Reduction ALE | Expected Loss Avoided | Millions, 1 decimal | Navy | The same reduction in dollars |
| 5 | Controls Cost FY2026 | Annual Controls Cost | Millions, 1 decimal | Navy | What the controls cost each year |
| 6 | Risk ROSI | Return on Security Investment | `0.0"x"` | Navy | Whether the controls pay for themselves |

- Callout values Segoe UI Semibold (card 1: 24 pt); category labels in the theme's default text color; 2 px gold border, square corners.
- **Risk Reduction ALE** must be formatted as **Currency** (Measure tools > Format). If it is left as a percentage, the card shows a meaningless figure such as 5,296,093,800.0%.
- **To color card 2:** Format visual > Callout value > Color > **fx** > Format style: **Field value** > field: **Risk Residual ALE Color**. Use the Color measure, not the value or Status measure.

Display units are set to Millions because full dollar values (for example $67,433,738) do not fit a 195-pixel card.

## Step 5: Residual expected loss by quarter (line chart)

**Purpose:** shows whether risk is falling over time and when it crossed the risk appetite thresholds.

1. **Line chart.** X-axis: Dim_Date > **Year Quarter**. Y-axis: **Risk Residual ALE**.
2. Sort ascending by Year Quarter.
3. **Y-axis > Range > Minimum: 0.** Starting the axis near $14M would make a 28% decline look like a collapse.
4. Axis titles: X-axis `Year / Quarter`, Y-axis `Residual Risk ALE` (Segoe UI Semibold, navy). Axis labels in the theme's default text color.
5. Line color gold `#B39051`.
6. **Analytics pane > Constant line,** two lines. Enter the **Value** for each; a constant line without a value sits at $0 and is hidden on the axis.
   - Value 12000000, `#2E7D32`, label "Green threshold"
   - Value 18000000, `#C62828`, label "Red threshold", data label On
7. Title: `Residual Expected Loss by Quarter`, 12 pt, navy, centered.

**How it works:** in each quarter, `Risk Snapshot Date` finds that quarter's snapshot, so each point is calculated from one snapshot only. Quarters in 2027 have no snapshot and are hidden automatically. The 2026-Q4 point is the October 20, 2026 as-of snapshot, not a quarter end.

**Expected:** $20.1M, $19.1M, $18.4M, $17.6M, $16.8M, $16.1M, $15.2M, $14.5M.

## Step 6: Residual expected loss by business unit (bar chart)

**Purpose:** shows who owns the financial risk, so remediation and budget can be targeted.

1. **Clustered bar chart.** Y-axis: **Dim_Business_Unit > Business_Unit**. X-axis: **Risk Residual ALE**.
2. Sort descending (largest on top).
3. Bars in the business unit colors from section 7.2 of the build instructions (Format > Bars > Colors > set each unit), including Security Operations `#50C2E5`, so each unit has the same color here as on the Executive Summary.
4. **No status color:** the appetite thresholds are program-wide and cannot be applied to a single business unit.
5. Data labels On; axis titles `Business Unit` and `Residual Risk ALE`, 9 pt.
6. Title: `Residual Expected Loss by Business Unit`, 12 pt, navy, centered.

**Expected:** Payments Processing $5.3M, Client Risk Platform $3.0M, Finance & Accounting $2.0M, Human Resources $1.6M, Legal & Compliance $1.2M, Sales & Marketing $1.1M, Corporate IT $0.2M, Security Operations $0.2M.

## Step 7: Top 10 assets by residual expected loss (table)

**Purpose:** turns the totals into an action list: the specific assets where remediation, or risk transfer, would remove the most expected loss.

1. **Table** with: Dim_Asset > Asset_Name ("Asset Name"), Criticality, Data_Classification ("Data Classification"), Internet_Facing ("Internet Facing"); **Risk Control Effectiveness %** ("Control Effectiveness").
2. **Filters on this visual:** Asset_Name > Filter type **Top N** > Show items **Top 10** > By value **Risk Residual ALE** > Apply filter.
3. Formatting: navy text and gridlines, bold navy column headers, bold total (build instructions, section 7.4).

**Expected top three** (ranked by Risk Residual ALE, which drives the Top N filter):

| Asset | Criticality | Data | Internet-Facing | Effectiveness | Residual ALE |
|---|---|---|---|---|---|
| mkt-mq-prd-005 | Business Critical | PII | Yes | 53.3% | $326,569 |
| Finance Onboarding API (0501) | Mission Critical | SOX | Yes | 76.9% | $319,462 |
| Payments Data Hub Plus (0245) | Mission Critical | PCI-DSS | Yes | 80.8% | $250,782 |

The Control Effectiveness column is what makes the table useful: a low value (mkt-mq-prd-005 at 53.3%) points to remediation; a high value with high residual loss (Payments Gateway Core at 96.2%) points to risk transfer. Adding **Risk Residual ALE** ("Residual ALE") as a sixth column, sorted descending, shows the ranking itself.

## Step 8: Assumption slider

**Purpose:** lets viewers test the model's main assumption, the maximum share of risk that perfect controls could remove, and see which conclusions change.

**What the slider does and does not do:** it changes the **assumed** effect of controls. It does **not** change control cost, control effectiveness or inherent risk, and it does not model the cost of reducing risk further.

1. **Modeling > New parameter > Numeric range.**
   - Name: `Risk Max Reduction`
   - Data type: Decimal number
   - Minimum 0.5, Maximum 1, Increment 0.05, Default 0.9
   - Tick **Add slicer to this page**
   - **Create.** Power BI creates the table **Risk Max Reduction**, its column, the measure **Risk Max Reduction Value**, and a slider.
2. Connect it to the model by changing the existing measure:

```DAX
Risk Max Control Reduction = [Risk Max Reduction Value]
```

   Every risk measure already reads Risk Max Control Reduction, so nothing else changes.
3. Slider formatting: title `Assumed Maximum Risk Reduction` (12 pt, navy, centered), header text off, numeric input 12 pt, 2 px gold border.
4. **View > Sync slicers:** keep this slider on the Financial Risk page only.
5. Add a text box inside the slider area, below the track (16 pt, navy):
   > *Controls are assumed to remove at most this share of risk. Drag to test the assumption: even at 0.5, controls return about 2x their cost.*
6. **Keep the text visible:**
   - View > **Selection** pane: drag the text box **above** the slider (top of the list is the front).
   - Slider: Format visual > General > Properties > Advanced options > **Maintain layer order: On**.
   - Ctrl+click both > right-click > **Group > Group**; rename the group `Assumption slider`. Group background On, transparency 0%.
   - Place the text box **below** the slider's track, not over it, or it can block dragging.

**Expected results:**

| Slider | Residual ALE | Card color | ROSI |
|---|---|---|---|
| 0.50 to 0.80 | $38.0M to $20.4M | Red | 2.0x to 3.8x |
| 0.85 | $17.4M | Amber | 4.1x |
| 0.90 | $14.5M | Amber | 4.3x |
| 0.95 | $11.5M | Green | 4.6x |
| 1.00 | $8.6M | Green | 4.9x |

Leave the slider at **0.90** before saving or taking screenshots. The slider position is saved with the file, and every expected value in these documents assumes 0.90.

## Step 9: Tests

| Test | Expected |
|---|---|
| No filters | Residual $14.5M (Amber), Inherent $67.4M, 78.5%, $52.96M avoided, $9.9M, 4.3x |
| Criticality = Mission Critical | Residual $7.8M (no status color), Inherent $41.1M, 81.1%, ROSI 4.3x |
| Mission Critical + Internet-Facing Yes | Residual $2.7M (no status color), Inherent $15.0M, 81.9%, ROSI 4.3x |
| Slider at 0.80, 0.90, 0.95 | Red, Amber, Green |
| Year / Quarter = 2025-Q1 | Residual $20.1M (Red), matching the first point of the line chart |

ROSI must stay at 4.3x under every asset and business unit filter: it is a program-level measure that deliberately ignores those filters. It does respond to the Year / Quarter slicer, because each quarter's risk reduction is compared with the FY2026 control cost.

## Issues encountered and fixes

| Symptom | Cause | Fix |
|---|---|---|
| Card color did not change with the slider | Card color rule was not set to the Color measure | Removed the existing rule (fx > Remove condition), then fx > Field value > **Risk Residual ALE Color** |
| Residual card showed Green for filtered slices | Status compared a slice with the program-wide appetite | Added `ISCROSSFILTERED ( Dim_Asset )` to the Status measure (Step 3) |
| Text box disappeared when the slider was used | Clicking the slider brought it to the front | Layer order, Maintain layer order and grouping (Step 8.6) |
| Slider described as "cost to reduce risk" | Misreading of what the parameter changes | Slider renamed; note added stating what it does. Keep the cost question (below) off this page until the cost scenario is built |
| Risk Reduction ALE card showed a huge percentage | Measure formatted as % instead of currency | Measure tools > Format > Currency (Step 4) |

## Future enhancement (not built)

**Cost scenario slider:** "What would it cost to raise control effectiveness from X% to Y%, and how much expected loss would that remove?" This needs an additional assumption, the cost per point of effectiveness, which in real programs comes from project estimates. Kept open for a future dashboard.

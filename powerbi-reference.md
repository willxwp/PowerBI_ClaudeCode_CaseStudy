# Power BI PBIR / TMDL Reference

Living reference of confirmed-working patterns, visual types, and DAX conventions discovered through building the CTC Case Study project. Updated as new patterns are verified.

---

## 1. Confirmed PBIR Visual Type Strings

These `"visualType"` values are verified working in PBIR `visual.json` files. **Never guess a visual type name — use only values from this list or verify new ones first.**

### Charts
| Visual Type String | Description | Used On |
|---|---|---|
| `areaChart` | Area chart | Territory Analysis, Product & Category |
| `clusteredBarChart` | Horizontal bar chart | Territory Analysis |
| `clusteredColumnChart` | Vertical bar chart (clustered) | Product & Category |
| `columnChart` | Vertical bar chart (single series) | Product & Category |
| `lineChart` | Line chart | Executive Summary |
| `lineClusteredColumnComboChart` | Combo chart (line + column) | Executive Summary |
| `pieChart` | Pie chart | Executive Summary |
| `ribbonChart` | Ribbon chart (ranked over time) | Territory Analysis |
| `treemap` | Treemap | Product & Category |
| `waterfallChart` | Waterfall chart | Executive Summary |

### Tables & Matrices
| Visual Type String | Description | Used On |
|---|---|---|
| `pivotTable` | Matrix / pivot table | Territory Analysis, Product & Category |
| `tableEx` | Enhanced table (new format) | Sales Detail |

### Controls & Other
| Visual Type String | Description | Used On |
|---|---|---|
| `actionButton` | Button (Back, navigation, etc.) | Sales Detail |
| `card` | KPI / metric card | Executive Summary |
| `decompositionTreeVisual` | Decomposition tree (AI visual) | Product & Category |
| `filledMap` | Filled/choropleth map | Executive Summary |
| `slicer` | Filter slicer | All pages except Sales Detail |
| `textbox` | Text label / title | Pages 1–3 |

### Known Invalid / Problematic Types
| Type String | Issue |
|---|---|
| `stackedBarChart` | **CustomVisualNotFound error** — use `clusteredBarChart` instead |

### Not Yet Tested (common PBI types)
- `donutChart`, `scatterChart`, `gaugeChart`, `kpi`, `multiRowCard`, `shapeMap`, `ArcGISMap`, `funnel`, `table` (old format)

---

## 2. TMDL Syntax Constraints

### Indentation Rules
- **Properties** (formatString, displayFolder, lineageTag): always **2 tabs** indent
- **DAX body** (multiline): **3 tabs** indent
- Mixing these up causes parse errors or silent data loss

### Single-Line DAX
For simple expressions, keep everything on one line:
```
	measure Total Sales = SUM(Sales[SalesAmount])
		formatString: $ #,0
		displayFolder: Sales
```

### Multiline DAX
For complex expressions, DAX body at 3 tabs, properties back at 2 tabs:
```
	measure Sales YoY % =
			IF(
				HASONEVALUE(Calendar[CalendarYear]),
				DIVIDE([Total Sales] - [Sales PY], [Sales PY], 0)
			)
		formatString: 0.0%
		displayFolder: Time Intelligence
```

### VAR/RETURN — UNRELIABLE at Top Level
The TMDL parser strips line breaks from top-level VAR/RETURN blocks, causing syntax errors on reload. **Prefer inline expressions instead.**

- **Don't do this:**
  ```
  measure Foo =
      VAR x = [Total Sales]
      VAR y = [Sales PY]
      RETURN DIVIDE(x - y, y)
  ```
- **Do this instead:**
  ```
  measure Foo = DIVIDE([Total Sales] - [Sales PY], [Sales PY], 0)
  ```

If VAR/RETURN is absolutely necessary, test in Power BI Desktop immediately after saving.

### File Locking
Power BI Desktop **must be closed** before editing TMDL files externally. Desktop detects changes and overwrites them on save.

---

## 3. DAX Patterns — What Worked vs. What Failed

### Worked: HASONEVALUE Guards on Time Intelligence
Prevents nonsensical values when no specific period is selected (e.g., in totals row or unfiltered state).

```dax
// MoM pattern — guard on month
IF(HASONEVALUE(Calendar[MonthNumberOfYear]),
    DIVIDE([Total Sales] - [Sales PM], [Sales PM], 0)
)

// YoY pattern — guard on year
IF(HASONEVALUE(Calendar[CalendarYear]),
    DIVIDE([Total Sales] - [Sales PY], [Sales PY], 0)
)
```
Applied to all 8 MoM/YoY measures (4 MoM + 4 YoY).

### Worked: ISINSCOPE for Blanking Total Rows
Prevents ranking measures from showing a meaningless value in the grand total.

```dax
// Rank that blanks in total row
IF(ISINSCOPE(Territory[Country]),
    RANKX(ALL(Territory[Country]), [Total Sales], , DESC, Dense)
)
```

### Worked: New Customer Sales — First Transaction Only
Only counts sales where the order date equals the customer's first purchase date.

```dax
// Correct: only the first transaction
CALCULATE([Total Sales],
    FILTER(Sales, Sales[OrderDate] = Sales[DateFirstPurchase])
)

// Wrong (previous version): counted ALL sales from customers whose first purchase was in the period
// This overcounted because it included repeat purchases from those customers
```

### Worked: Repeat Customer Sales — Derived
```dax
[Total Sales] - [New Customer Sales]
```

### Worked: RANKX for Top-N Scenarios
Use RANKX to rank items, not TOPN for filtering in measures.

```dax
// Top 5 Product Sales — rank then filter
CALCULATE([Total Sales],
    TOPN(5, ALL(Products[EnglishProductName]), [Total Sales])
)
```

### Worked: Percentage of Parent
```dax
// Category's share of total
DIVIDE([Total Sales],
    CALCULATE([Total Sales], ALL(dimProductCategory[EnglishProductCategoryName]))
)
```

### Calendar Column Names (Easy to Get Wrong)
- Year: `Calendar[CalendarYear]` (NOT `Calendar[Year]`)
- Month number: `Calendar[MonthNumberOfYear]` (NOT `Calendar[MonthNumber]`)

---

## 4. PBIR Report Config Patterns

### Drillthrough — Verified Working Setup
1. **page.json**: `"type": "Drillthrough"`
2. **filterConfig**: filters with `"howCreated": "Drillthrough"` and `"type": "Categorical"`
3. **pageBinding**: `"type": "Drillthrough"` with parameters containing `name`, `boundFilter`, and `fieldExpr` (Column expression)
4. After JSON setup, drag fields into drillthrough well in PBI Desktop for full UI integration

**Key detail:** `howCreated: "Drillthrough"` on filters is the property that makes filter values flow through.

**Known invalid:** `isDrillthrough` is NOT a valid property on visual-level filterConfig filters (causes schema error).

### Conditional Formatting
- **Static ThemeDataColor** in `columnFormatting` entries: **works**
- **FillRule with linearGradient3** for dynamic font color: **causes visuals to vanish** — the nesting `fontColor.solid.color.expr.FillRule` is incorrect for PBIR. Do not use until correct structure is researched.
- **Data bars**: working (configured via PBI Desktop)

### Synced Slicers
Configured via PBI Desktop UI, generates `syncSlicers.json` in `Report/definition/`. Not feasible to set up purely via JSON editing.

---

*Last updated: 2026-03-20*

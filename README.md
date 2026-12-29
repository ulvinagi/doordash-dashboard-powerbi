# DoorDash Quarterly Performance Dashboard - Power BI

An interactive five-page Power BI report on DoorDash's quarterly results from **Q1 2023 to Q3 2026** (15 quarters): orders, order value, revenue, growth and profit.

> Personal portfolio project. It is not affiliated with or endorsed by DoorDash. The figures were compiled from DoorDash's quarterly earnings press releases.

![Executive Overview](images/overview.jpg)

## Key findings

- **Revenue more than doubled:** from $2.04bn in Q1 2023 to $4.62bn in Q3 2026 (+127%), an average of 6.0% per quarter.
- **Strongest growth:** Q4 2025, with revenue up 14.8% and orders up 16.4% on the previous quarter.
- **Slowest growth:** Q3 2023, with revenue up 1.5% on the previous quarter.
- **Order volume leads growth:** in Q3 2026, orders were up 28% year over year, while average order value was up 6.0%.
- **Profitability improved:** Adjusted EBITDA rose from 1.3% to 3.1% of Marketplace GOV.
- **One profit dip:** in Q1 2026, Contribution Profit fell 1.8% and Adjusted EBITDA fell 3.3% on the previous quarter, even though revenue grew.

## Pages

### 1. Executive Overview
The page shown above. It has six KPI cards, revenue and orders by quarter, year-over-year growth, and a list of key insights that updates with the filters.

### 2. Growth & Trends
Quarter-over-quarter and year-over-year growth, the same quarter compared across years, growth by metric, and revenue by calendar year.

![Growth and Trends](images/growth.jpg)

### 3. Profitability
Gross profit, Contribution Profit and Adjusted EBITDA in dollars, as a share of Marketplace GOV, and per order. It also shows net revenue margin and average order value.

![Profitability](images/profitability.jpg)

### 4. Quarter Analysis
Choose one of six metrics to see its strongest and weakest quarters, a growth heatmap, and all quarters ranked by growth.

![Quarter Analysis](images/quarter-analysis.jpg)

### 5. Data & Definitions
The full source table, how each figure is defined, what the data cannot show, and two data checks.

![Data and Definitions](images/data-definitions.jpg)

## Actual, calculated and estimated figures

| Type | Figures |
|---|---|
| **Actual** (as reported) | Orders, Marketplace GOV, revenue, GAAP gross profit, Contribution Profit, Adjusted EBITDA, and year-over-year growth of orders, GOV and revenue |
| **Calculated** (DAX) | Average order value, per-order figures, margins, quarter-over-quarter growth, average quarterly growth, volatility, and year-over-year growth of Adjusted EBITDA and order value |
| **Estimated** | Only the "Opportunity" line on the overview page |

**Marketplace GOV** (gross order value) is the total value of orders on the marketplace. **Net revenue margin** is revenue divided by GOV; it is not market share.

## Limits of the data

- There are no competitor, location, category or monthly figures, so the report does not show market share or those breakdowns.
- 2026 covers three quarters, so its total is not comparable with a full year.
- The data shows what changed, not why.

## How it is built

- **Power Query:** reads the `Data_Set` sheet, turns the quarter columns into rows, and sets data types.
- **Data model:** a star schema with a `Results` fact table and `Quarter` and `Metric` dimensions, plus a small helper table for the insights.
- **DAX:** 72 measures for totals, growth, margins, per-order figures, dynamic titles, insight texts and conditional colours.
- **Report:** five pages with sidebar navigation and Year, Quarter of year and Quarter filters synced across all pages.
- **Data check:** calculated margins match the reported ones to within rounding (0.05 percentage points).

## Files

| File | Contents |
|---|---|
| `Doordash_Dashboard.pbix` | The Power BI report, with the data included |
| `DoorDash_Quarterly.xlsx` | The source data |
| `images/` | Page screenshots |

## How to open it

1. Download `Doordash_Dashboard.pbix` and open it in [Power BI Desktop](https://www.microsoft.com/power-platform/products/power-bi/desktop) (free, Windows). The data is already in the file.
2. To refresh the data, also download `DoorDash_Quarterly.xlsx`. Then go to **Transform data > Edit parameters** and set `WorkbookPath` to its location on your computer.

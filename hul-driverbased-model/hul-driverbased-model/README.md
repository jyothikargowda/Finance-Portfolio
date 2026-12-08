# HUL Driver-Based Operating Model and Scenario Analysis

A driver-based FY27E forecast for Hindustan Unilever Limited (HUL), built in Excel and Power BI. Revenue and EBITDA are built up from volume growth, price/mix, gross margin and EBITDA margin, and tested under Base, Upside and Downside scenarios with a live scenario toggle.

## What this project does
- Anchors the model in HUL's real FY25 and FY26 results (revenue, USG, UVG, gross margin, EBITDA margin, PBT, PAT)
- Forecasts FY27E revenue, gross profit and EBITDA under three scenarios, each input with a written rationale
- Lets you switch scenarios with a dropdown, which updates a single "Selected Scenario" column that feeds the dashboard
- Tests how sensitive EBITDA is to volume growth and gross margin across a 5x5 grid
- Shows the scenarios in a Power BI dashboard with a scenario slicer

All figures are in Rs. crores unless stated.

## Data sources
- HUL MQ'26 and FY'26 results presentation and press release, filed 30 April 2026: FY26 revenue, USG, UVG, mid-term outlook and EBITDA margin guidance (22-23%)
- Ventura Securities, "HUL Q4 FY26 Results", May 2026: revenue, PBT, tax, PAT, depreciation
- ICICI Direct Research, HUL result update, 3 May 2026: gross margin and EBITDA margin movements

Source documents are cited, not uploaded.

## Method
1. **Revenue driver:** Volume growth (UVG) + price/mix realization, consistent with HUL's Underlying Sales Growth (USG). USG excludes acquisitions, so it will not match total reported growth, which in FY26 included the Minimalist and Oziva acquisitions. This gap is documented in the model.
2. **Margin drivers:** Gross margin % and EBITDA margin % are driven directly, because HUL guides on EBITDA margin as a range and does not disclose every cost line.
3. **Scenarios:** Base, Upside and Downside assumptions sit side by side. INDEX-MATCH on the scenario label pulls the selected set live.
4. **Sensitivity grid:** EBITDA is recalculated for 5 volume growth values and 5 gross margin changes, holding price/mix and the operating cost ratio at Base Case.
5. **Check:** the grid's Base Case cell was cross-checked against the Base Case EBITDA in the forecast sheet. This caught a sign error in the first version, which had roughly doubled every EBITDA figure in the grid.
6. **Power BI:** a scenario slicer drives a clustered column chart comparing EBITDA across the three cases and a metric-by-scenario table.

## Scenario assumptions (FY27E)
| Driver | Base | Upside | Downside |
|---|---|---|---|
| Volume growth (UVG) | 4% | 6% | 2% |
| Price/mix realization | 1% | 2% | 0% |
| Gross margin change vs FY26 | flat (50.9%) | +100 bps | -100 bps |
| EBITDA margin | 23.5% | 24.5% | 22.0% |

Base volume growth equals FY26's actual UVG. The Downside gross margin reflects the same input cost pressure (palm oil, crude derivatives) that HUL cited for its FY26 margin decline. The rationale for each input is on the Scenario Assumptions sheet.

## Main results
| Metric | FY26 actual | Base | Upside | Downside |
|---|---|---|---|---|
| Revenue | 63,763 | 66,951 | 68,864 | 65,038 |
| Gross margin | 50.9% | 50.9% | 51.9% | 49.9% |
| EBITDA | 14,921 | 15,734 | 16,872 | 14,308 |
| EBITDA vs FY26 | n/a | +5.4% | +13.1% | -4.1% |

- Under Base Case, FY27E EBITDA is about Rs. 15,700 crore, up 5.4% on FY26.
- The Downside case is a genuine decline of 4.1% in EBITDA, not just slower growth. That is a different planning conversation.
- In the sensitivity grid, FY27E EBITDA ranges from about Rs. 13,846 crore (0% volume growth, -2 pts gross margin) to about Rs. 17,723 crore (8% volume growth, +2 pts gross margin).

## Files
- `HUL_Driver_Based_Model.xlsx`: the full model (README, Historical Actuals, Scenario Assumptions, FY27 Forecast Model, Margin Sensitivity)
- `HUL_Driver_Model.pbix`: Power BI dashboard
- `CaseStudy_Driver_Based_Model.pdf`: case study explaining the build

## Tools
Microsoft Excel (INDEX-MATCH, data validation dropdown, conditional formatting), Power BI (scenario slicer)

## Limitations
- The forecast covers one year (FY27E) only, off two years of actuals.
- The scenario assumptions are planning judgments, not disclosed HUL guidance.
- Revenue is built from USG, so it excludes the effect of acquisitions and will not tie to reported revenue growth.
- The sensitivity grid is formula-driven. A native Excel Data Table (What-If Analysis) would be the standard tool, and is a possible extension.

## Author
Jyothika R

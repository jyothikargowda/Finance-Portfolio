# HUL Budget vs. Actual (BvA) Variance Dashboard

A quarterly budget-vs-actual variance analysis of Hindustan Unilever Limited (HUL) by business segment, built in Excel and Power BI. It uses real segment revenue from HUL's own filings and flags which variances are material and which are normal noise.

## What this project does
- Collects 8 quarters of HUL segment revenue (Q1 FY25 to Q4 FY26) across Home Care, Beauty & Wellbeing, Personal Care and Foods
- Builds a documented "budget" for FY26, because HUL does not publish its internal budget
- Calculates variance in Rs. and % for every segment and quarter, and flags any variance above 5% (either direction) as material
- Presents the results in a Power BI dashboard with filters by segment and quarter

All figures are in Rs. crores unless stated.

## Data sources
- HUL quarterly results filings and presentations (SEBI Reg. 33), Q1 FY25 to Q4 FY26, from the investor page at hul.co.in/investors. The full filing list by quarter is on the README sheet of the workbook.
- ICICI Direct Research, HUL Result Update (Q3 FY26): FY26 estimates for Home Care and Beauty & Wellbeing
- HUL MQ'26 and FY'26 results presentation, 30 April 2026: mid-term outlook (mid-single-digit growth priority)

Source documents are cited, not uploaded.

## Method
1. **Raw data:** each quarter's figure is taken as originally reported in its own release, not from later restated comparatives, so a revision in one period doesn't distort the trend in another. Stored as an Excel Table so a PivotTable can be built directly from it.
2. **Budget:** HUL's internal budget is not public, so the model uses an external proxy.
   - Home Care and Beauty & Wellbeing: ICICI Direct's FY26 estimate
   - Personal Care and Foods: 5% growth on FY25, in line with management's stated mid-single-digit growth priority
3. **Quarterly phasing:** each segment's annual budget is split into quarters using that segment's actual FY25 seasonality, with live formulas.
4. **Variance analysis:** INDEX-MATCH formulas pull Actual and Budget using a single combined key (`Segment|Quarter`). Variance is flagged "Material" if it exceeds 5% either way.
5. **Power BI:** the same data feeds a dashboard with a segment and quarter slicer. Total actual revenue and variance % are built as DAX measures, not calculated columns, so they stay correct under any filter.

## Budget assumptions (FY26)
| Segment | FY25 actual | Method | FY26 budget |
|---|---|---|---|
| Home Care | 22,305 | Analyst estimate | 23,376 |
| Beauty & Wellbeing | 13,120 | Analyst estimate | 14,917 |
| Personal Care | 9,287 | 5% growth assumption | 9,751 |
| Foods | 15,243 | 5% growth assumption | 16,005 |

## Main results
| Segment | Q1 FY26 | Q2 FY26 | Q3 FY26 | Q4 FY26 | FY26 variance |
|---|---|---|---|---|---|
| Home Care | +1.7% | -5.7% (Material) | +3.2% | +6.0% (Material) | +1.3% |
| Beauty & Wellbeing | +0.7% | -4.0% | -0.3% | +6.2% (Material) | +0.5% |
| Personal Care | -3.2% | -4.2% | -2.5% | +2.9% | -1.9% |
| Foods | +0.7% | -3.1% | -5.9% (Material) | -13.1% (Material) | -5.4% |

- 5 of the 16 segment-quarters are flagged material.
- **Foods** missed budget in Q3 and Q4 FY26, with Q4 about 13% below budget, while **Home Care** beat budget by about 6% in the same quarter. This is a real divergence between two segments, the kind of pattern a flash report should surface.
- Across all segments, FY26 actual revenue was Rs. 682 crore (about 1.1%) below the combined budget.

## Files
- `HUL_BvA_Variance_Dashboard-new.xlsx`: the full model (README, Raw Data, Budget Assumptions, Budget Quarterised, Variance Analysis, Variance Summary)
- `HUL_BvA_Dashboard.pbix`: Power BI dashboard
- `CaseStudy_BvA_Variance.pdf`: case study explaining the build

## Tools
Microsoft Excel (Tables, INDEX-MATCH, SUMIFS, conditional formatting), Power BI (DAX measures, slicers)

## Limitations
- The budget is a proxy built from analyst estimates and a growth assumption, not HUL's real internal target.
- Price, volume and mix (USG/UVG) is only available for Q3 and Q4 FY26. Earlier quarters are marked "not disclosed" rather than estimated.
- The 5% materiality threshold is a judgment call and can be changed.

## Author
Jyothika R

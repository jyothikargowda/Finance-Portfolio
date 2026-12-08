# HUL Integrated 3-Statement Forecast Model

A fully linked income statement, balance sheet and cash flow model for Hindustan Unilever Limited (HUL), built in Excel. It uses two years of reported actuals (FY25, FY26) to forecast three years (FY27E to FY29E). The balance sheet balances in every year because the statements are linked correctly, not because a plug figure is forced in.

## What this project does
- Rebuilds HUL's FY25 and FY26 consolidated P&L and balance sheet from public sources
- Forecasts FY27E to FY29E from stated, editable assumptions
- Derives cash from the cash flow statement (operating, investing, financing), then checks it against the balance sheet
- Calculates ROCE and free cash flow conversion from the model's own outputs

All figures are in Rs. crores unless stated.

## Data sources
- HUL Q4 and FY26 results presentation and press release, filed 30 April 2026
- Ventura Securities, "HUL Q4 FY26 Results", May 2026 (PBT, tax, PAT, D&A)
- ICICI Direct Research, HUL result update, 3 May 2026 (gross and EBITDA margins)
- stockanalysis.com (data via S&P Global Market Intelligence): FY25 and FY26 consolidated balance sheet

Source documents are cited, not uploaded.

## Method
1. **Historicals:** FY25 and FY26 statements, converted from Rs. millions to Rs. crores. Both years tie to disclosed totals.
2. **Working capital:** receivables, inventory and payables are driven by DSO, DIO and DPO, calculated from FY26 actuals and held constant, so they scale with revenue.
3. **PP&E:** rolls forward with capex and depreciation. HUL does not disclose capex at this granularity, so it is derived as Closing PP&E - Opening PP&E + Depreciation (assuming no disposals), giving about Rs. 761 crore (1.2% of FY26 revenue).
4. **Equity:** retained earnings roll forward with PAT less dividends.
5. **Cash:** calculated bottom-up from the cash flow statement. It is not a plug.
6. **Check:** a balance check row (Assets - Liabilities - Equity) is zero in every year, actual and forecast.

## Key assumptions
| Driver | FY27E | FY28E | FY29E | Basis |
|---|---|---|---|---|
| Revenue growth | 5.0% | 6.0% | 7.0% | Gradual acceleration, still below management's double-digit ambition |
| Gross margin | 50.9% | 50.9% | 50.9% | Held at FY26 actual |
| EBITDA margin | 23.5% | 23.8% | 24.0% | FY27E near FY26 actual, modest operating leverage after |
| D&A (% of revenue) | 2.09% | 2.09% | 2.09% | Held at FY26 actual |
| Effective tax rate | 22.9% | 22.9% | 22.9% | Held at FY26 actual |
| Capex (% of revenue) | 1.2% | 1.2% | 1.2% | Derived from FY26 PP&E movement |
| DSO / DIO / DPO (days) | 20.5 / 55.8 / 155.4 | same | same | Held at FY26 actual |
| Dividend payout | 85% | 85% | 85% | Planning assumption, not a disclosed target |
| Other income, net | Rs. 224 Cr | Rs. 224 Cr | Rs. 224 Cr | Held at FY26 actual |

Goodwill, intangibles, debt and other minor balance sheet items are held flat, since no new M&A or borrowing is assumed.

## Main results
| Metric | FY25A | FY26A | FY27E | FY28E | FY29E |
|---|---|---|---|---|---|
| Revenue | 60,573 | 63,763 | 66,951 | 70,968 | 75,936 |
| EBITDA | 14,556 | 14,921 | 15,734 | 16,890 | 18,225 |
| PAT | 10,680 | 10,652 | 11,227 | 12,055 | 13,004 |
| Closing cash and ST investments | 11,053 | 7,495 | 10,034 | 12,786 | 15,799 |
| ROCE | 21.0% | 21.2% | 21.8% | 22.8% | 23.9% |
| FCF conversion (FCF / PAT) | n/a | 130% | 108% | 108% | 108% |

- The balance sheet balances (check = 0) in all five years.
- ROCE rises from about 21.0% to 23.9% by FY29E, consistent with an asset-light FMCG business.
- FCF conversion stays above 100% of PAT in every forecast year. FY26's 130% reflects a real working capital release, not a modelling artifact.

## Data issues found and fixed
The first balance check was off by 991 (FY25) and 85 (FY26). I isolated the cause by checking assets, liabilities and equity separately against disclosed totals:
- **Unit error:** Short-term debt was entered in Rs. millions instead of Rs. crores.
- **Typing error:** Accrued expenses lost a digit when retyped (understated by exactly 1,000).
- **Balancing line:** "Other non-current assets" could not be built from disclosed sub-items (about Rs. 85-87 Cr short), so it is defined as disclosed total assets minus all other lines. This is stated openly in the model.

## Files
- `HUL_3Statement_Model.xlsx`: the full model (README, Historical Financials, Assumptions, 3-Statement Model, Ratios)
- `HUL_3Statement_Model.pbix`: Power BI report built on the model
- `Model_Explained__3_statement.pdf`: case study explaining the build

## Tools
Microsoft Excel, Power BI

## Limitations
- FY25 free cash flow is blank because it needs a prior-year balance sheet. Adding FY24 would fix this.
- Other income is held flat at the FY26 level, while FY25 was Rs. 1,125 Cr, so it is a simplification.
- Capex (1.2% of revenue) is below D&A (2.09%), so PP&E declines every forecast year. D&A also includes amortisation, so this is a simplification.
- The forecast is for learning and demonstration, not investment advice.

## Author
Jyothika R

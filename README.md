# Vodafone Idea: FY25 Decision Dashboard (Power BI)

An interactive Power BI report that answers one question: **is Vodafone Idea's turnaround real, and what would it take to close the loss?**
It covers FY23 to FY25 (12 quarters) from the company's quarterly reports and adds a 4-quarter trend forecast with a what-if scenario panel.

> **Disclaimer:** This is a personal analytics project built from public company reports. It is not investment advice and not company guidance.

## Key findings (FY25 vs FY24)

| Metric | FY24 | FY25 | Change |
|---|---|---|---|
| Revenue (₹ bn) | 426.5 | 435.7 | +2.2% |
| EBITDA (₹ bn) | 171.3 | 181.3 | +5.8% (margin 40.2% to 41.6%) |
| Net loss, PAT (₹ bn) | 312.4 | 273.8 | loss down 12.3% |
| Interest cost ÷ EBITDA | 1.50x | 1.30x | improving, still above 1 |
| Subscribers, end of period (mn) | 212.6 | 198.2 | down 14.4 mn |
| Blended ARPU (₹) | 146 | 164 | up, helped by tariff hikes |

1. **Operations are improving, but financing absorbs it.** Interest (₹235 bn) and D&A (₹220 bn) are each bigger than EBITDA (₹181 bn). EBITDA would need to be about 2.5x higher to break even.
2. **Growth is price-led, not volume-led.** ARPU rose while the subscriber base shrank.
3. **Funding is the constraint.** FY25 capex (₹95.6 bn) was about equal to cash EBITDA (₹91.9 bn); cash and bank balances fell from ₹181.5 bn to ₹99.3 bn over the year.
4. **On trend, the loss persists.** The base trend gives a FY26 net loss of about ₹252 bn, and no single scenario lever closes the gap.

## Report pages

| Page | Question it answers |
|---|---|
| Executive Summary | Is it getting better? |
| Growth | What is driving revenue (price vs volume)? |
| Loss Anatomy | Why is there a loss? (EBITDA to PAT bridge) |
| Customers | Is the franchise healthy? (subscribers, churn, network) |
| Funding | Can it pay for the plan? (capex, cash, government dues, equity) |
| Forecast | What would it take? (trend forecast + scenario sliders) |
| Sources & About | Data sources, definitions, caveats |

![Executive Summary](images/01-executive-summary.png)
![Loss Anatomy](images/03-loss-anatomy.png)
![Forecast](images/06-forecast.png)

## What I built

- **Data cleaning:** the starting files had quarter labels shifted by a year and mostly empty KPI columns. I rebuilt the dataset from the 8 quarterly reports (P&L, KPIs, debt and capex, balance sheet) and cross-checked overlapping quarters between reports. Every P&L subtotal matches the reported figures, and annual revenue matches the reported totals.
- **Data model:** a fiscal-year date table (April to March) related to the quarterly fact tables, with a measures table.
- **DAX:** YoY comparisons, period-end snapshot measures, price vs volume effect, cash runway, an EBITDA-to-PAT bridge, and a scenario engine driven by four what-if slicers. See [`docs/DAX_measures.md`](scripts/DAX_measures.md).
- **Forecast:** straight-line trends fitted on 8 quarters (Q1 FY24 to Q4 FY25). PAT is built from its components (EBITDA − D&A − interest), with a second direct-trend line and an 80% band for comparison.
- **Design:** conclusion-style titles, reference labels with YoY changes, consistent colour language (red for loss/risk, navy for operating metrics, green for improvement), and Base/Bear/Bull bookmarks.

## Limitations

- The forecast is a statistical extrapolation of 8 quarters of data, so it is indicative only.
- It does not model the April 2025 conversion of ₹369.5 bn of spectrum dues into equity (which should lower future interest) or the FY25 capex ramp (which should raise D&A and interest).
- The forecast period (Q1 to Q4 FY26) comes after the data cut-off (March 2025) and has not been compared with reported results.
- Government dues for Q3 and Q4 FY25 were not stated in the report text used, so they are blank.
- Price vs volume is an approximation (ARPU × period-end subscribers × 3 months).

## Repository structure

```
dashboard/   Vodafone-Idea.pbix          Power BI report (open in Power BI Desktop)
data/        Vodafone_Idea_Master_Dataset.xlsx   Cleaned data used by the report
docs/        DAX_measures.md             Reference copy of the key measures
images/      Dashboard screenshots
```

## How to open

1. Install [Power BI Desktop](https://powerbi.microsoft.com/desktop/) (free, Windows).
2. Open `dashboard/Vodafone-Idea.pbix`.
3. If Power BI says it cannot find the data source: **Home → Transform data → Data source settings → Change Source**, and point it to `data/Vodafone_Idea_Master_Dataset.xlsx`.

## Data sources

Vodafone Idea Limited quarterly reports, Q1 FY24 to Q4 FY25 (public investor documents, available from the company's investor relations website). All figures are in ₹ million unless a measure is labelled ₹ bn.

## Tools

Power BI, DAX, Power Query, Excel.

## Author

Tanvi, [GitHub: TanviVP](https://github.com/TanviVP)

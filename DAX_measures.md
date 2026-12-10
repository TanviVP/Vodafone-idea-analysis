# DAX measures (reference copy)

Reference copy of the main measures in the report. Table names follow the model: `Quarterly_PnL`, `Quarterly_KPIs`, `Quarterly_Financing`, `tblBalance`, `Forecast`, `DimDate`. Measure names may differ slightly from the `.pbix`, which is the source of truth.

## Date table (fiscal year, April to March)

```DAX
DimDate =
ADDCOLUMNS(
    CALENDAR(DATE(2022,4,1), DATE(2027,3,31)),
    "FY Num", YEAR([Date]) + IF(MONTH([Date]) >= 4, 1, 0),
    "FY", "FY" & RIGHT(YEAR([Date]) + IF(MONTH([Date]) >= 4, 1, 0), 2),
    "Fiscal Qtr Num", INT(MOD(MONTH([Date]) - 4 + 12, 12) / 3) + 1,
    "Quarter", "Q" & (INT(MOD(MONTH([Date]) - 4 + 12, 12) / 3) + 1) & " FY" & RIGHT(YEAR([Date]) + IF(MONTH([Date]) >= 4, 1, 0), 2)
)
```

`Quarter Sort = DimDate[FY Num] * 10 + DimDate[Fiscal Qtr Num]` (calculated column; sort `Quarter` by it).

## Core and ratios

```DAX
Revenue = SUM(Quarterly_PnL[Revenue])
EBITDA = SUM(Quarterly_PnL[EBITDA])
DA = SUM(Quarterly_PnL[Depreciation_Amortisation])
Interest = SUM(Quarterly_PnL[Interest_Financing_Cost])
PAT = SUM(Quarterly_PnL[PAT])
Net Loss = -[PAT]

EBITDA Margin % = DIVIDE([EBITDA], [Revenue])
Interest to EBITDA (x) = DIVIDE([Interest], [EBITDA])
Interest Cover (x) = DIVIDE([EBITDA], [Interest])
EBITDA Needed Multiple (x) = DIVIDE([Interest] + [DA], [EBITDA])
Breakeven EBITDA Gap = [Interest] + [DA] - [EBITDA]
```

## Year on year

```DAX
Revenue PY = CALCULATE([Revenue], SAMEPERIODLASTYEAR(DimDate[Date]))
Revenue YoY % = DIVIDE([Revenue] - [Revenue PY], [Revenue PY])
PAT PY = CALCULATE([PAT], SAMEPERIODLASTYEAR(DimDate[Date]))
Loss Improvement % = DIVIDE([PAT] - [PAT PY], ABS([PAT PY]))
```

## Period-end (snapshot) measures

KPIs such as subscribers are period-end values, so they must not be summed across quarters.

```DAX
Subscribers EoP (mn) =
VAR d = MAX(Quarterly_KPIs[Quarter_End])
RETURN CALCULATE(SUM(Quarterly_KPIs[Subscribers_Total_mn]), Quarterly_KPIs[Quarter_End] = d)

Subscribers PY (mn) =
VAR d = MAX(Quarterly_KPIs[Quarter_End])
VAR pd = EOMONTH(d, -12)
RETURN CALCULATE(SUM(Quarterly_KPIs[Subscribers_Total_mn]), ALL(DimDate), Quarterly_KPIs[Quarter_End] = pd)

Net Adds YoY (mn) =
VAR py = [Subscribers PY (mn)]
RETURN IF(ISBLANK(py), BLANK(), [Subscribers EoP (mn)] - py)
```

## Price vs volume (indicative)

```DAX
Volume Effect (₹ mn) = ([Subscribers EoP (mn)] - [Subscribers PY (mn)]) * [ARPU PY] * 3
Price Effect (₹ mn)  = ([ARPU EoP] - [ARPU PY]) * [Subscribers EoP (mn)] * 3
```

## Funding

```DAX
Capex to Cash EBITDA (x) = DIVIDE(SUM(Quarterly_Financing[Capex_bn]), SUM(Quarterly_Financing[Cash_EBITDA_preIndAS116_bn]))

Cash and Bank EoP (₹ bn) =
VAR d = MAX(Quarterly_Financing[Quarter_End])
RETURN CALCULATE(SUM(Quarterly_Financing[Cash_Bank_Balance_bn]), Quarterly_Financing[Quarter_End] = d)

Cash and Bank 3Q Ago (₹ bn) =
VAR d = MAX(Quarterly_Financing[Quarter_End])
VAR pd = EOMONTH(d, -9)
RETURN CALCULATE(SUM(Quarterly_Financing[Cash_Bank_Balance_bn]), ALL(DimDate), Quarterly_Financing[Quarter_End] = pd)

Cash Burn per Qtr (₹ bn) =
VAR prev = [Cash and Bank 3Q Ago (₹ bn)]
RETURN IF(ISBLANK(prev), BLANK(), DIVIDE(prev - [Cash and Bank EoP (₹ bn)], 3))

Cash Runway (Qtrs) =
VAR burn = [Cash Burn per Qtr (₹ bn)]
RETURN IF(burn > 0, DIVIDE([Cash and Bank EoP (₹ bn)], burn))
```

Runway is indicative: it assumes the same burn continues and no new funding.

## EBITDA to PAT bridge (waterfall)

```DAX
Bridge = DATATABLE("Step", STRING, "Order", INTEGER,
    {{"EBITDA",1},{"D&A",2},{"Interest",3},{"JV, Exceptional & Tax",4}})

Bridge Value (₹ bn) =
DIVIDE(SWITCH(SELECTEDVALUE(Bridge[Step]),
    "EBITDA", [EBITDA],
    "D&A", -[DA],
    "Interest", -[Interest],
    "JV, Exceptional & Tax", SUM(Quarterly_PnL[JV_Associates_Share]) + SUM(Quarterly_PnL[Exceptional_Items]) - SUM(Quarterly_PnL[Tax_Expense])), 1000)
```

## Forecast and scenarios

The `Forecast` table holds 8 actual quarters and 4 forecast quarters (Index 1 to 12).

```DAX
Base FY26 PAT (₹ bn) =
DIVIDE(CALCULATE(SUM(Forecast[PAT_Component_Method]), Forecast[Type] = "Forecast"), 1000)

RevAdj    = GENERATESERIES(-10, 10, 0.5)
MarginAdj = GENERATESERIES(-3, 5, 0.25)
IntAdj    = GENERATESERIES(-60, 10, 5)
DAAdj     = GENERATESERIES(-10, 25, 1)

Rev Adj %  = SELECTEDVALUE(RevAdj[Value], 0) / 100
Margin Adj = SELECTEDVALUE(MarginAdj[Value], 0) / 100
Int Adj %  = SELECTEDVALUE(IntAdj[Value], 0) / 100
DA Adj %   = SELECTEDVALUE(DAAdj[Value], 0) / 100

Scenario PAT =
SUMX(Forecast,
    IF(Forecast[Type] = "Actual", Forecast[PAT_Component_Method],
        VAR rev = Forecast[Revenue] * (1 + [Rev Adj %])
        VAR mar = DIVIDE(Forecast[EBITDA], Forecast[Revenue]) + [Margin Adj]
        RETURN rev * mar
               - Forecast[Depreciation_Amortisation] * (1 + [DA Adj %])
               - Forecast[Interest_Financing_Cost] * (1 + [Int Adj %])))

Scenario FY26 PAT (₹ bn) = DIVIDE(CALCULATE([Scenario PAT], Forecast[Type] = "Forecast"), 1000)
Scenario Impact (₹ bn) = [Scenario FY26 PAT (₹ bn)] - [Base FY26 PAT (₹ bn)]
```

The four what-if tables are intentionally not related to any other table, so their slicers act as inputs.

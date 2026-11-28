# Spend Analysis: UK Cabinet Office Procurement (FY 2025-26)

A self-directed procurement spend analysis built from open UK government transparency data, taking a raw £2 billion payment ledger and turning it into an addressable spend base, a supplier and category breakdown, and a category strategy.

**Tools:** Microsoft Excel (Power Query, PivotTables), command-line data merging, Kraljic category positioning.

![Kraljic matrix: Cabinet Office addressable spend by category](kraljic-matrix.png)

---

## Objective

UK government departments publish every payment over £25,000. I took the Cabinet Office's complete financial year and analysed it the way an in-house procurement team would: to separate the spend a buyer can actually influence from the spend they cannot, understand supplier and category concentration, and set out where value could be created.

## Data and method

- **Source:** Cabinet Office "spend over £25,000" transparency data, April 2025 to March 2026 (one full UK financial year).
- **Scale:** 12 monthly files combined into a single dataset of 7,383 transactions worth £2.07 billion.
- **Preparation:** merged the twelve files into one, then cleaned in Power Query (converted text-formatted amounts to numbers, standardised supplier names to avoid double counting, typed the dates).
- **Analysis:** built a spend cube in PivotTables to view spend by classification, supplier, category and month, and positioned the main categories on a Kraljic matrix.

## Key findings

**1. Only 17% of reported spend is addressable.**
Of the £2.07bn, just **£349m** is third-party procurement that a buyer can influence. The remainder is grants (**£428m, 21%**) and non-addressable costs such as rent, business rates, PFI commitments and capital (**£1.30bn, 62%**). Separating these is the first step to focusing effort where savings are possible.

**2. Truly contestable spend is lower still, around £294m.**
Roughly **£55m** of the "addressable" total is payments to other government bodies (HMRC, the Government Legal Department, the Government Property Agency). These are cross-government services rather than openly tendered contracts, so the genuinely contestable base is nearer **£294m**.

**3. Spend is highly concentrated.**
The **top 10 suppliers account for 65%** of addressable spend. The single largest, CGI (IT and digital, £54.7m), is a strategic dependency. Pensions administration splits roughly **£66m across two providers** (MyCSP and Capita), a clear benchmarking and consolidation opportunity.

**4. A pronounced year-end spending surge.**
About **33% of addressable spend falls in the final quarter** (January to March), peaking in February (£42.9m) and March (£43.4m) at roughly 48% above the monthly average. This is the classic public-sector budget flush, and spending that rushes out before the deadline tends to be bought under weaker competitive tension.

## Category strategy (Kraljic)

Positioning the main categories by value and supply risk, the spend divides into:

- **Strategic core (~£130m):** IT and digital (CGI) and pensions administration. High value, hard to switch. Manage for risk, continuity and relationship, not price alone.
- **Routine / tactical (~£50m):** travel, consultancy, media and procurement services. Lower value and mostly low risk. Drive efficiency through competitive tendering, framework agreements and consolidation, with lighter management effort.

## Recommendations

1. **Pensions administration:** benchmark MyCSP and Capita against each other and build a consolidation case at renewal.
2. **IT (CGI):** treat as a strategic relationship with active supplier management and continuity planning rather than a price negotiation.
3. **Routine categories:** competitively re-tender travel, consultancy and media, and consolidate the fragmented long tail of smaller suppliers.
4. **Year-end surge:** smooth the spend profile through better forward planning to recover competitive tension lost to deadline buying.
5. **Cross-government spend:** review the ~£55m paid to other public bodies to confirm it is delivering value for money.

## Tools and skills demonstrated

- Data preparation and cleansing (Power Query, command-line file merging)
- Spend classification (addressable vs non-addressable)
- Supplier concentration and category analysis (PivotTables)
- Kraljic category positioning and sourcing strategy
- Translating raw data into commercial recommendations

## Repository contents

- `README.md` - this case study
- `CO Spend Analysis FY2526.xlsx` - the full working model (cleaned data, pivots, Kraljic chart)
- `kraljic-matrix.png` - the category strategy matrix

## Data source

UK Cabinet Office, "spend over £25,000" transparency data, FY 2025-26, published on gov.uk. All figures derived from the public dataset; supplier names are as published.

*This is an independent analysis for portfolio purposes and is not affiliated with or endorsed by the Cabinet Office.*

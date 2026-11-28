# Cabinet Office Spend Analysis (2025/26)

![Built with Excel](https://img.shields.io/badge/Built_with-Excel-217346)
![Power Query](https://img.shields.io/badge/Data_prep-Power_Query-F2C811)
![Source gov.uk](https://img.shields.io/badge/Source-gov.uk-005EA5)
![Procurement](https://img.shields.io/badge/Topic-Procurement-6E4B9E)

A weekend project. Every UK government department has to publish the payments it makes over £25,000, so I took a full year of the Cabinet Office's and went through it the way a procurement team would.

![Kraljic matrix of Cabinet Office addressable spend](kraljic-matrix.png)

## The data

7,383 payments, £2.07 billion, from April 2025 to March 2026. It arrived as twelve monthly files. I merged them into one and cleaned it in Excel with Power Query: the amounts were stored as text, so I made them numbers, I standardised the supplier names so one company was not counted twice, and I fixed the dates. Then I pivoted it by type, supplier, category and month.

## The headline numbers

| | |
|---|---|
| Total spend | £2.07bn |
| Addressable (a buyer can influence) | £349m (17%) |
| Genuinely contestable | about £294m |
| Held by the top 10 suppliers | 65% |
| Spent in the final quarter | about 33% |

## What stood out

Most of the £2 billion is not really procurement. 62 percent is rent, business rates, PFI and capital, and another 21 percent is grants. Only 17 percent, about £349 million, is spend a buyer can actually influence.

And even that overstates it. About £55 million of the addressable total is money paid to other parts of government, like HMRC and the Government Legal Department, which is not openly tendered. Take that out and the genuinely contestable spend is closer to £294 million.

The suppliers are concentrated. Ten of them hold 65 percent of the addressable spend. CGI, an IT supplier, is nearly £55 million on its own. Pensions administration runs to about £66 million split between MyCSP and Capita, which looks like it could be consolidated, or at least benchmarked one against the other.

Spending is also lumpy. Nearly a third of it goes out in the last quarter, peaking in February and March at about 48 percent above a normal month. That is the usual scramble to use up budgets before the year closes, and buying in a hurry costs money.

## The category strategy

I put the main categories on a Kraljic matrix, value against supply risk. IT and pensions land in the strategic corner: large, and hard to move away from, so you manage the relationship and the risk. Travel, consultancy and media are smaller and lower risk, so the answer there is competition and cleaning up the long tail of small suppliers.

## If I were advising them

Benchmark the two pensions providers before the next renewal. Treat CGI as a strategic relationship with a proper plan for continuity. Put the smaller routine categories out to competitive tender. Plan earlier so the spend does not pile up at the end of the year. And check what the money going to other government bodies is actually buying.

## What is in here

- This write up
- `CO Spend Analysis FY2526.xlsx`, the Excel model with the cleaned data, pivots and chart
- `kraljic-matrix.png`, the category matrix

## Source

Cabinet Office "spending over £25,000" data on gov.uk, 2025/26. The figures and names come straight from the public file. A personal project, not connected to the Cabinet Office.

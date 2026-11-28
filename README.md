# Cabinet Office Spend Analysis (2025/26)

![Excel](https://img.shields.io/badge/Excel-217346?logo=microsoft-excel&logoColor=white)
![Power Query](https://img.shields.io/badge/Power%20Query-F2C811?logoColor=black)
![Data: gov.uk](https://img.shields.io/badge/data-gov.uk-005EA5)
![Procurement](https://img.shields.io/badge/Procurement-6E4B9E)

A two-part procurement project built from the UK Cabinet Office's public "spending over £25,000" data. Part 1 reads the spend. Part 2 turns the biggest finding into a category strategy.

![Kraljic matrix of Cabinet Office addressable spend](kraljic-matrix.png)

## Part 1: Spend analysis

| Metric | Value |
| :-- | :-- |
| Payments analysed | 7,383 |
| Total spend | £2.07bn |
| Addressable spend | about £349m (17%) |
| Genuinely contestable | about £294m |
| Top 10 suppliers | 65% of addressable spend |

### The data
The Cabinet Office publishes every payment over £25,000. I pulled the twelve monthly files for April 2025 to March 2026, then merged and cleaned them in Excel with Power Query: 7,383 payments worth £2.07 billion.

### What stood out
- About £349 million (17%) is addressable, the spend a buyer can actually influence. Around £55 million of that goes to other government bodies, which leaves roughly £294 million genuinely contestable.
- The top 10 suppliers hold 65% of addressable spend. CGI alone is nearly £55 million. Pensions administration totals about £66 million across MyCSP and Capita.
- About a third of spend lands in the final quarter, peaking in February and March.

### If I were advising them
Benchmark the pensions providers before renewal, plan a continuity strategy for the CGI relationship, tender the routine categories competitively, plan procurement earlier in the year, and review what the payments to other government bodies actually buy.

## Part 2: Category strategy (pensions administration)

I took the biggest addressable category, pension scheme administration at about £66 million, and wrote a one-page category strategy for it.

The headline is a data-reading point. The two suppliers in the data, MyCSP and Capita, are not two providers to put against each other. They are the outgoing and incoming administrator of the same contract. MyCSP ran the Civil Service Pension Scheme from 2012; the Cabinet Office awarded the contract to Capita in 2023, and Capita took over in December 2025. So 2025/26 is a transition year, and the real job is managing one strategic contract safely through a handover, not consolidating two suppliers.

The one-pager covers scope, supply market, Kraljic position and risks, sourcing strategy and a recommendation.

Read it: [Cabinet Office Pensions Category Strategy (PDF)](Cabinet-Office-Pensions-Category-Strategy.pdf)

## What is in here
- `README.md`: this file
- The Excel workbook: the cleaned data, pivots and the Kraljic chart
- `kraljic-matrix.png`: the category matrix
- `Cabinet-Office-Pensions-Category-Strategy.pdf`: the Part 2 one-pager

## Source
Cabinet Office "spending over £25,000" transparency data on gov.uk, financial year 2025/26. Figures reflect payments over £25,000 and are not full contract values.

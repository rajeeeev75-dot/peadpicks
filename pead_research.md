# PEAD research (17645 results, 2020-11-13 to 2026-11-30; filters tested: 38)

Search period (TRAIN): up to 2025-12-15 (9715 results). Unseen period (TEST): after it (7930 results).
Returns are from the close of the first session after the result. Excess = minus the Nifty over the same days. Alpha = minus the average of all results in the same month.

## 1. The starting point: every result

| Period | Results | 20d excess avg | 20d median | Up vs Nifty | 60d excess avg |
|---|---|---|---|---|---|
| All | 16168 | -1.14% | -2.55% | 39.0% | -2.12% |
| TRAIN | 9715 | -1.72% | -3.12% | 36.7% | -4.93% |
| TEST | 6453 | -0.27% | -1.68% | 42.4% | +2.91% |

A negative start means that buying any result lost to the Nifty, so a filter has to rescue it, not just add to it.

| Year | Results | 20d excess avg | median |
|---|---|---|---|
| 2021 | 57 | +9.40% | +2.19% |
| 2022 | 87 | +0.14% | -1.84% |
| 2023 | 102 | +3.31% | +0.78% |
| 2024 | 2143 | +4.15% | +1.57% |
| 2025 | 7458 | -3.62% | -4.50% |
| 2026 | 7795 | -0.21% | -1.65% |

## 2. One filter at a time (which numbers carry information?)

Rank correlation (IC) of each filter with the 20-day alpha, and the average alpha of the lowest-to-highest fifth of results. 'Years same sign' counts calendar years in which the filter pointed the same way.

| Filter | IC | z | Years same sign | Lowest fifth ... highest fifth (avg 20d alpha %) |
|---|---|---|---|---|
| daily turnover Rs crore | +0.107 | +13.6 | 2/5 | -0.8 / -0.5 / -0.3 / +0.3 / +1.1 |
| price | +0.106 | +13.5 | 2/5 | -1.0 / -0.7 / +0.5 / +0.6 / +0.6 |
| positive growth items (of 6) | +0.097 | +12.3 | 4/5 | -1.1 / -0.3 / -0.2 / +1.0 / +1.8 |
| distance from 52-week high % | +0.091 | +11.5 | 4/5 | -1.1 / -0.7 / -0.5 / +0.5 / +1.6 |
| quarters of profit growth in a row | +0.087 | +11.1 | 4/5 | -0.5 / +0.8 / +1.1 |
| quarters of sales growth in a row | +0.080 | +10.2 | 3/5 | -0.7 / +0.8 / +0.6 / +0.6 |
| net margin % | +0.080 | +10.1 | 3/5 | -1.1 / -0.5 / +0.1 / +0.7 / +0.7 |
| daily volatility % | -0.079 | -10.0 | 3/5 | +0.1 / +0.1 / +0.3 / +0.1 / -0.7 |
| worst profit YoY, last 4 qtrs | +0.078 | +9.9 | 4/5 | -0.9 / +0.0 / +0.6 / +1.1 |
| PEAD score | +0.078 | +9.9 | 3/5 | -1.2 / -0.8 / -0.1 / +0.1 / +1.9 |
| profit YoY % | +0.076 | +9.7 | 5/5 | -1.6 / -0.7 / +0.2 / +1.0 / +0.9 |
| average YoY growth % | +0.075 | +9.5 | 5/5 | -1.5 / -0.6 / +0.0 / +1.0 / +1.0 |
| operating margin % | +0.071 | +9.0 | 3/5 | -0.7 / -0.5 / -0.1 / +0.7 / +0.6 |
| 12-month return before result | +0.071 | +8.7 | 3/4 | -1.3 / -0.7 / -0.0 / +0.6 / +1.4 |
| sales YoY % | +0.069 | +8.7 | 5/5 | -1.3 / -0.4 / -0.1 / +0.7 / +1.1 |
| acceleration | +0.065 | +8.3 | 2/5 | -0.5 / -0.8 / +0.3 / +0.2 / +0.8 |
| growth-to-PE | +0.063 | +7.5 | 3/4 | -1.0 / +0.2 / +1.0 / +1.2 |
| first-day reaction % | -0.053 | -6.7 | 2/5 | -0.3 / +0.3 / +0.2 / -0.2 / -0.0 |
| avg profit YoY, last 4 qtrs | +0.051 | +6.5 | 4/5 | -1.4 / -0.6 / +0.6 / +0.7 / +0.6 |
| % above 200-day average | +0.052 | +6.5 | 4/4 | -0.8 / -0.6 / -0.4 / +0.1 / +1.4 |

## 3. Best combinations found on TRAIN, judged on unseen TEST

| Rule (all must be true) | TRAIN n | TRAIN 20d excess | TEST n | TEST 20d excess | TEST alpha | TEST up vs Nifty | TEST median | Years positive |
|---|---|---|---|---|---|---|---|---|
| quarters of sales growth in a row at least 2 AND 12-month return before result at least -28.72 AND daily turnover Rs crore at least 10.82 AND daily volatility % at most 2.797 | 1161 | -1.0% | 1105 | +0.8% | +1.1% | 50% | -0.1% | 3/4 |
| quarters of sales growth in a row at least 2 AND avg profit YoY, last 4 qtrs at most 85.98 AND run-up in the 20 days before at least -9.883 AND daily turnover Rs crore at least 33.09 | 748 | +0.1% | 716 | +0.4% | +0.8% | 50% | -0.1% | 1/3 |
| P/E vs own history at least 0.743 AND daily turnover Rs crore at least 33.09 AND daily volatility % at most 2.123 | 415 | -0.8% | 445 | +0.4% | +0.8% | 50% | -0.0% | 1/2 |
| 12-month return before result at most 14.09 AND daily turnover Rs crore at least 33.09 AND daily volatility % at most 2.123 | 585 | -0.7% | 371 | -0.1% | +0.8% | 46% | -0.8% | 1/3 |
| quarters of sales growth in a row at least 3 AND daily turnover Rs crore at least 33.09 | 710 | -0.0% | 903 | +0.6% | +1.1% | 50% | -0.0% | 1/3 |
| daily turnover Rs crore at least 10.82 AND Nifty % above 200-day average at most 2.252 | 1157 | -1.3% | 2042 | +0.8% | +1.0% | 48% | -0.5% | 2/3 |
| price at least 139.4 AND positive growth items (of 6) at least 5 | 2085 | -0.0% | 1539 | +1.9% | +2.2% | 51% | +0.2% | 3/5 |
| quarters of profit growth in a row at least 2 AND daily turnover Rs crore at least 33.09 | 798 | -1.4% | 713 | +1.2% | +1.6% | 52% | +0.4% | 2/3 |
| P/E vs own history at least 0.955 AND daily turnover Rs crore at least 33.09 | 356 | -0.7% | 501 | +0.2% | +0.3% | 49% | -0.5% | 1/3 |
| P/E vs own history at most 1.062 AND daily turnover Rs crore at least 33.09 | 426 | -1.3% | 743 | +0.6% | +1.1% | 48% | -0.5% | 1/2 |
| distance from 52-week high % at least -13.11 | 1943 | +0.5% | 1480 | +1.7% | +1.8% | 50% | +0.1% | 5/6 |
| PEAD score at least 50 | 1959 | -0.4% | 1862 | +1.3% | +1.7% | 48% | -0.6% | 5/6 |
| net margin % at least 10.25 | 3349 | -0.9% | 2306 | +0.3% | +0.5% | 46% | -1.0% | 4/6 |
| operating margin % at least 16.05 | 3400 | -1.1% | 2371 | +0.5% | +0.7% | 45% | -1.0% | 5/6 |

Shrinkage check: these 14 rules averaged +2.14% alpha on TRAIN and +1.11% on TEST. The second number is what to expect going forward; the gap is luck the search picked up.

## 4. Ideas you asked about, tested as written (fixed thresholds, nothing tuned)

| Idea | All n | 20d excess | Alpha | Up vs Nifty | Median | TEST n | TEST 20d excess | NSE-dated n | NSE-dated 20d excess |
|---|---|---|---|---|---|---|---|---|---|
| Your original combo: Excellent + volume 2x + positive reaction | 473 | +1.8% | +2.9% | 43% | -1.9% | 271 | +3.9% | 48 | +1.2% |
| Score 55+ and first-day reaction 5%+ | 1579 | +2.0% | +2.9% | 47% | -1.1% | 860 | +3.0% | 178 | +4.0% |
| Score 55+ and low volume surge (under 2x) | 341 | +1.3% | +1.8% | 45% | -2.4% | 20 | +5.9% | 315 | +1.1% |
| Growth at a fair price: score 55+, forward P/E 20 or less | 1990 | +0.9% | +1.8% | 44% | -1.6% | 1052 | +1.7% | 353 | +1.8% |
| Cheap and growing: score 55+, growth-to-PE 1.2+ | 2703 | +0.6% | +1.7% | 44% | -1.8% | 1363 | +1.7% | 507 | +1.2% |
| Momentum: score 55+, 6-month return 20%+, within 15% of 52-week high | 625 | +3.3% | +3.9% | 53% | +1.6% | 316 | +4.3% | 130 | +5.9% |
| Durable: score 55+, profit grew 4+ quarters in a row, 5+ of 6 items positive | 588 | +1.1% | +2.7% | 48% | -1.0% | 399 | +2.2% | 7 | - |
| Beaten-down turnaround: score 55+, 6-month return under 0 | 1427 | -0.3% | +1.0% | 41% | -2.1% | 751 | +0.8% | 220 | -3.2% |
| Liquid only: score 55+, reaction 3%+, turnover Rs 2 crore a day or more | 1124 | +2.6% | +3.6% | 50% | +0.0% | 599 | +3.6% | 148 | +3.2% |

## 5. How the best rule behaves as a trade

Rule: **quarters of sales growth in a row at least 2 AND avg profit YoY, last 4 qtrs at most 85.98 AND run-up in the 20 days before at least -9.883 AND daily turnover Rs crore at least 33.09**

| Hold for | Trades | Avg return | Avg vs Nifty | Median vs Nifty | Up vs Nifty |
|---|---|---|---|---|---|
| 5 days | 1589 | -0.47% | -0.62% | -0.64% | 43% |
| 10 days | 1542 | -0.30% | -0.38% | -0.77% | 44% |
| 20 days | 1464 | -0.12% | +0.22% | -0.65% | 46% |
| 40 days | 1414 | -0.17% | +0.59% | -0.37% | 49% |
| 60 days | 1344 | +0.80% | +0.46% | -1.15% | 46% |

| Exit rule (close-based stop) | Trades | Avg return | Median | Winners |
|---|---|---|---|---|
| stop 8% / 20 days | 1464 | -0.48% | -1.75% | 42% |
| stop 12% / 20 days | 1464 | -0.34% | -1.10% | 45% |
| stop 8% / 60 days | 1347 | -0.76% | -8.12% | 35% |
| stop 12% / 60 days | 1347 | -0.49% | -3.14% | 43% |

Typical worst dip inside the first 20 days: median -4.8%, 1 trade in 4 dipped -8.5% or worse.

Frequency: about 271 qualifying results a year across the whole universe. Median daily turnover of these stocks: Rs 103.7 crore.

## How to read this honestly

* A rule is only interesting if its TEST numbers are positive, its TEST count is at least 30, and it is positive in most years.
* Averages here are pulled up by a few big winners. Look at the median and the share of winners as well as the average.
* Results are before brokerage, taxes and slippage. Small, thinly traded stocks can cost 1-3% to enter and exit, which can erase an edge of that size.
* Announcement dates marked 'spike' were inferred from a volume jump, not taken from the exchange, so some entries are a day off.
* Past results only. General information, not advice.

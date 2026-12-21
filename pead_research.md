# PEAD research (18499 results, 2020-11-13 to 2026-12-04; filters tested: 38)

Search period (TRAIN): up to 2025-12-16 (10201 results). Unseen period (TEST): after it (8298 results).
Returns are from the close of the first session after the result. Excess = minus the Nifty over the same days. Alpha = minus the average of all results in the same month.

## 1. The starting point: every result

| Period | Results | 20d excess avg | 20d median | Up vs Nifty | 60d excess avg |
|---|---|---|---|---|---|
| All | 16977 | -1.16% | -2.54% | 39.1% | -2.09% |
| TRAIN | 10201 | -1.73% | -3.10% | 36.7% | -4.90% |
| TEST | 6776 | -0.30% | -1.67% | 42.5% | +2.96% |

A negative start means that buying any result lost to the Nifty, so a filter has to rescue it, not just add to it.

| Year | Results | 20d excess avg | median |
|---|---|---|---|
| 2021 | 57 | +9.40% | +2.19% |
| 2022 | 91 | +0.27% | -1.84% |
| 2023 | 110 | +2.94% | +0.57% |
| 2024 | 2234 | +4.22% | +1.58% |
| 2025 | 7813 | -3.61% | -4.48% |
| 2026 | 8191 | -0.27% | -1.65% |

## 2. One filter at a time (which numbers carry information?)

Rank correlation (IC) of each filter with the 20-day alpha, and the average alpha of the lowest-to-highest fifth of results. 'Years same sign' counts calendar years in which the filter pointed the same way.

| Filter | IC | z | Years same sign | Lowest fifth ... highest fifth (avg 20d alpha %) |
|---|---|---|---|---|
| daily turnover Rs crore | +0.108 | +14.0 | 3/5 | -0.7 / -0.5 / -0.2 / +0.3 / +1.1 |
| price | +0.107 | +13.9 | 3/5 | -1.0 / -0.7 / +0.5 / +0.5 / +0.6 |
| positive growth items (of 6) | +0.098 | +12.7 | 5/5 | -1.1 / -0.3 / -0.3 / +1.0 / +1.9 |
| distance from 52-week high % | +0.091 | +11.9 | 4/5 | -1.0 / -0.7 / -0.4 / +0.4 / +1.6 |
| quarters of profit growth in a row | +0.086 | +11.2 | 4/5 | -0.5 / +0.7 / +1.1 |
| net margin % | +0.082 | +10.6 | 3/5 | -1.1 / -0.4 / +0.1 / +0.6 / +0.7 |
| quarters of sales growth in a row | +0.081 | +10.5 | 4/5 | -0.7 / +0.7 / +0.6 / +0.6 |
| daily volatility % | -0.081 | -10.5 | 3/5 | +0.1 / +0.1 / +0.3 / +0.1 / -0.7 |
| worst profit YoY, last 4 qtrs | +0.079 | +10.3 | 4/5 | -0.9 / -0.0 / +0.7 / +1.1 |
| PEAD score | +0.077 | +10.0 | 4/5 | -1.2 / -0.7 / -0.1 / +0.2 / +1.7 |
| profit YoY % | +0.074 | +9.6 | 5/5 | -1.5 / -0.7 / +0.2 / +1.0 / +0.9 |
| average YoY growth % | +0.073 | +9.5 | 5/5 | -1.4 / -0.6 / +0.0 / +1.0 / +1.0 |
| operating margin % | +0.073 | +9.5 | 3/5 | -0.7 / -0.5 / -0.1 / +0.6 / +0.6 |
| 12-month return before result | +0.070 | +8.8 | 4/4 | -1.2 / -0.7 / -0.0 / +0.5 / +1.4 |
| sales YoY % | +0.068 | +8.8 | 4/5 | -1.3 / -0.4 / -0.1 / +0.7 / +1.0 |
| acceleration | +0.065 | +8.4 | 3/5 | -0.5 / -0.8 / +0.3 / +0.1 / +0.8 |
| growth-to-PE | +0.060 | +7.4 | 4/4 | -1.0 / +0.3 / +1.0 / +1.1 |
| first-day reaction % | -0.053 | -6.9 | 3/5 | -0.2 / +0.3 / +0.2 / -0.2 / -0.0 |
| EBITDA margin change QoQ | +0.051 | +6.6 | 5/5 | -1.0 / -0.7 / +0.3 / +0.6 / +0.7 |
| avg profit YoY, last 4 qtrs | +0.050 | +6.5 | 4/5 | -1.2 / -0.7 / +0.6 / +0.7 / +0.6 |

## 3. Best combinations found on TRAIN, judged on unseen TEST

| Rule (all must be true) | TRAIN n | TRAIN 20d excess | TEST n | TEST 20d excess | TEST alpha | TEST up vs Nifty | TEST median | Years positive |
|---|---|---|---|---|---|---|---|---|
| quarters of sales growth in a row at least 2 AND 12-month return before result at least -28.66 AND daily turnover Rs crore at least 10.81 AND daily volatility % at most 2.791 | 1225 | -1.0% | 1175 | +0.6% | +1.1% | 50% | -0.1% | 3/4 |
| quarters of sales growth in a row at least 2 AND avg profit YoY, last 4 qtrs at most 86.74 AND 1-month return before result at least -10.14 AND daily turnover Rs crore at least 33.33 | 783 | +0.0% | 764 | +0.4% | +0.9% | 50% | +0.0% | 2/3 |
| P/E vs own history at least 0.743 AND daily turnover Rs crore at least 33.33 AND daily volatility % at most 2.118 | 441 | -0.8% | 481 | +0.2% | +0.8% | 50% | +0.0% | 1/2 |
| quarters of sales growth in a row at least 3 AND daily turnover Rs crore at least 33.33 | 754 | -0.1% | 958 | +0.6% | +1.2% | 50% | +0.0% | 1/3 |
| 12-month return before result at most 14.26 AND daily turnover Rs crore at least 33.33 | 987 | -1.0% | 698 | +0.1% | +0.8% | 45% | -1.0% | 2/3 |
| daily turnover Rs crore at least 10.81 AND Nifty % above 200-day average at most 2.252 | 1206 | -1.3% | 2160 | +0.7% | +1.1% | 48% | -0.4% | 2/3 |
| price at least 140.2 AND positive growth items (of 6) at least 5 | 2205 | -0.0% | 1618 | +1.7% | +2.2% | 51% | +0.2% | 3/5 |
| P/E vs own history at most 1.059 AND daily turnover Rs crore at least 33.33 | 447 | -1.2% | 784 | +0.6% | +1.2% | 48% | -0.3% | 1/2 |
| quarters of profit growth in a row at least 2 AND daily turnover Rs crore at least 33.33 | 841 | -1.4% | 748 | +1.2% | +1.8% | 53% | +0.5% | 2/3 |
| positive growth items (of 6) at least 4 AND daily turnover Rs crore at least 10.81 | 2047 | -0.4% | 1484 | +1.2% | +1.7% | 51% | +0.2% | 3/4 |
| daily turnover Rs crore at least 33.33 AND daily volatility % at most 1.777 | 689 | -0.9% | 407 | +0.0% | +0.9% | 49% | -0.2% | 0/3 |
| distance from 52-week high % at least -13.07 | 2041 | +0.5% | 1566 | +1.6% | +1.8% | 50% | +0.2% | 5/6 |
| PEAD score at least 50 | 2063 | -0.5% | 1948 | +1.2% | +1.7% | 47% | -0.6% | 5/6 |
| net margin % at least 10.36 | 3516 | -0.9% | 2392 | +0.2% | +0.6% | 46% | -1.0% | 4/6 |
| operating margin % at least 16.11 | 3571 | -1.2% | 2485 | +0.4% | +0.7% | 45% | -1.0% | 5/6 |

Shrinkage check: these 15 rules averaged +1.95% alpha on TRAIN and +1.23% on TEST. The second number is what to expect going forward; the gap is luck the search picked up.

## 4. Ideas you asked about, tested as written (fixed thresholds, nothing tuned)

| Idea | All n | 20d excess | Alpha | Up vs Nifty | Median | TEST n | TEST 20d excess | NSE-dated n | NSE-dated 20d excess |
|---|---|---|---|---|---|---|---|---|---|
| Your original combo: Excellent + volume 2x + positive reaction | 492 | +1.7% | +2.9% | 43% | -1.9% | 283 | +3.8% | 48 | +1.2% |
| Score 55+ and first-day reaction 5%+ | 1663 | +1.9% | +2.8% | 46% | -1.3% | 901 | +2.8% | 189 | +4.0% |
| Score 55+ and low volume surge (under 2x) | 361 | +1.0% | +1.4% | 45% | -2.4% | 21 | +5.4% | 334 | +0.8% |
| Growth at a fair price: score 55+, forward P/E 20 or less | 2095 | +0.8% | +1.7% | 44% | -1.7% | 1108 | +1.6% | 372 | +1.7% |
| Cheap and growing: score 55+, growth-to-PE 1.2+ | 2845 | +0.5% | +1.6% | 44% | -1.8% | 1432 | +1.5% | 538 | +1.1% |
| Momentum: score 55+, 6-month return 20%+, within 15% of 52-week high | 655 | +3.3% | +3.9% | 54% | +1.6% | 331 | +4.2% | 137 | +6.0% |
| Durable: score 55+, profit grew 4+ quarters in a row, 5+ of 6 items positive | 610 | +1.0% | +2.6% | 47% | -1.3% | 415 | +2.0% | 7 | - |
| Beaten-down turnaround: score 55+, 6-month return under 0 | 1503 | -0.3% | +1.0% | 41% | -2.1% | 788 | +0.7% | 235 | -2.9% |
| Liquid only: score 55+, reaction 3%+, turnover Rs 2 crore a day or more | 1178 | +2.5% | +3.5% | 50% | -0.2% | 626 | +3.4% | 158 | +3.3% |

## 5. How the best rule behaves as a trade

Rule: **quarters of sales growth in a row at least 2 AND avg profit YoY, last 4 qtrs at most 86.74 AND 1-month return before result at least -10.14 AND daily turnover Rs crore at least 33.33**

| Hold for | Trades | Avg return | Avg vs Nifty | Median vs Nifty | Up vs Nifty |
|---|---|---|---|---|---|
| 5 days | 1675 | -0.41% | -0.57% | -0.60% | 43% |
| 10 days | 1626 | -0.23% | -0.34% | -0.66% | 44% |
| 20 days | 1547 | -0.10% | +0.21% | -0.56% | 47% |
| 40 days | 1491 | -0.20% | +0.60% | -0.33% | 49% |
| 60 days | 1420 | +0.77% | +0.50% | -1.11% | 46% |

| Exit rule (close-based stop) | Trades | Avg return | Median | Winners |
|---|---|---|---|---|
| stop 8% / 20 days | 1547 | -0.43% | -1.50% | 43% |
| stop 12% / 20 days | 1547 | -0.28% | -0.98% | 45% |
| stop 8% / 60 days | 1423 | -0.82% | -8.12% | 35% |
| stop 12% / 60 days | 1423 | -0.42% | -3.09% | 43% |

Typical worst dip inside the first 20 days: median -4.7%, 1 trade in 4 dipped -8.4% or worse.

Frequency: about 285 qualifying results a year across the whole universe. Median daily turnover of these stocks: Rs 106.8 crore.

## How to read this honestly

* A rule is only interesting if its TEST numbers are positive, its TEST count is at least 30, and it is positive in most years.
* Averages here are pulled up by a few big winners. Look at the median and the share of winners as well as the average.
* Results are before brokerage, taxes and slippage. Small, thinly traded stocks can cost 1-3% to enter and exit, which can erase an edge of that size.
* Announcement dates marked 'spike' were inferred from a volume jump, not taken from the exchange, so some entries are a day off.
* Past results only. General information, not advice.

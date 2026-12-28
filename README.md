# Should a Swiss investor hedge the dollar?

A Swiss investor who buys US assets takes two risks: the asset and the dollar. Large investors usually hedge most of their foreign bonds but only part of their foreign equities [1]. I tested a simple version of that rule, **bonds 100% and equities 50%**, with monthly data from January 2003 to November 2026.

**The rule holds, with one clear exception (2022–2024).** For a portfolio with 60% US equities and 40% US Treasuries, measured in francs:

| | Volatility | Return per year | Cost at November 2026 rates |
|---|---|---|---|
| No hedge | 10.5% | 6.1% | 0 |
| Full hedge | 8.9% | 6.1% | 4.2% a year |
| **The rule: bonds 100%, equities 50%** | **8.3%** | **6.2%** | **3.0% a year** |

All the calculations are in one notebook: [`hedging_the_dollar.ipynb`](hedging_the_dollar.ipynb).

## Why bonds fully and equities half

![Volatility in francs by share of the dollar hedged](figures/risk.png)

- **Bonds:** the dollar moves more (9.5% a year) than the bond fund itself (6.6%). Without a hedge, most of the risk is the dollar. Hedging lowered the risk in 18 of 23 full years.
- **Equities:** they move much more (14.4%) than the dollar, and the dollar tends to rise when US equities fall. The part left unhedged works as a cushion. A full hedge lowered the risk in only 13 of 23 years.

## Where it failed

The rule had less risk than no hedge in 19 of 23 full years. The clear exception is 2022–2024. US interest rates jumped, and when bonds fell the dollar usually rose. The dollar was already a cushion, so hedging added risk: bonds had 9.0% volatility with the hedge and 6.8% without it. In 2025 and 2026 the hedge lowered the risk again (5.3% against 7.7%).

## What the hedge cost

![Result of a full hedge in each year](figures/hedge_by_year.png)

A hedge pays when the dollar falls by more than the gap between US and Swiss interest rates. Since 2003 the two almost cancelled out: the hedge cost 0.2% a year on average. That may not repeat. The gap averaged 1.8% a year and it is 4.2% now.

## What I would do today

- **Bonds:** keep them fully hedged. Without a hedge they carry more dollar risk than bond risk.
- **Equities:** stay at half. Hedging the other half would cost another 1.3% of the portfolio a year and has not lowered the risk.
- **The client:** should know the price, 3.0% of the portfolio a year at November 2026 rates.
- **What would change my mind:** another jump in US rates, like 2022.

## How it works

1. **No hedge** = the asset's return combined with the dollar's move.
2. **Gain of the hedge** = interest rate gap (Swiss minus US) − the dollar's move.
3. **Hedged return** = no hedge + share hedged × gain of the hedge.

The investor sells dollars one month ahead (a forward) and repeats it every month.

## Limits

- The cost is an estimate from interest rates. Real dollar hedges cost Swiss investors about 0.27% a year more in 2007–2018 [1].
- It covers only US assets. The euro behaves differently and needs its own test.
- It is one period, in which the franc rose. Taxes and margin calls are not included.

## Run it

```bash
pip install -r requirements.txt
jupyter lab hedging_the_dollar.ipynb
```

Data: Yahoo Finance (SPY and IEF funds), Federal Reserve and OECD (exchange rate and 3-month rates, via FRED).

[1] Tola, Koomen and Repele (2020), [SNB Working Paper 2020-08](https://www.snb.ch/en/publications/research/working-papers/2020/working_paper_2020_08). It cites typical hedge ratios of 50–100% for foreign bonds and 20–60% for foreign equities.

*A study project, not investment advice.*

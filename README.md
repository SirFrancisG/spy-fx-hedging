[README.md](https://github.com/user-attachments/files/36940810/README.md)
# Should a euro investor hedge the dollar?

Fixed and signal-based FX hedging of an S&P 500 (SPY) position, using rolling 1-month forwards.

**Full notebook:** [fx_hedging.ipynb](fx_hedging.ipynb)

![Hedging strategies](figures/strategies.png)

## Results (February 2020 - November 2026, run of 24 December 2026)

| Strategy | Annual return | Annual volatility | Max drawdown |
|---|---|---|---|
| Unhedged | 14.53% | 15.79% | -19.42% |
| 100% hedged | 12.08% | 16.87% | -25.33% |
| Volatility rule | 13.93% | 16.00% | -24.89% |
| Skewness rule (21 days) | 15.04% | 15.99% | -19.44% |

**Takeaway:** the skewness rule beat a comparable fixed hedge over the full sample, but for most windows the edge did not persist in the second half. It is a hypothesis to test further, not a proven strategy.

## Did hedging pay off? It depends on when you entered

![Heatmap](figures/heatmap.png)

## Run it

```bash
pip install -r requirements.txt
jupyter notebook fx_hedging.ipynb
```

All data are downloaded at run time (Yahoo Finance, FRED for SOFR, ECB Data Portal for EURO STR), so figures may differ slightly from those above.

*Research exercise, not investment advice.*

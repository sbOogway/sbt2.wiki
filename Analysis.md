# Analysis

**How did it do, and why?** Metrics, benchmarks and reports, read from [[Results]]. Analysis never runs backtests and never writes runs.

## Metrics

- Built on **mark-to-market equity** (balance plus unrealized PnL) from the engine's equity sampler. A metric based on realized PnL alone would hide drawdowns in open positions.
- Computed over the **segment's dates only**. Warm-up is excluded.
- **Annualization follows the asset class's calendar** (e.g. 365 days for 24/7 markets, trading days for exchange sessions).

| Group | Metrics |
|---|---|
| Performance | total and annualized return, volatility, Sharpe, Sortino, max drawdown and its duration, Calmar |
| Trades | count, win rate, average win vs average loss, profit factor, expectancy, holding time, turnover |
| Costs | gross PnL → fees → carry (from the carry ledger) → net PnL |
| Exposure | gross and net leverage over time, time in market |
| Per instrument | the same numbers, split by symbol |

Nautilus's statistic classes can be reused as formulas, fed with our mark-to-market returns rather than its defaults (252-day annualization, realized-PnL returns).

## Benchmarks

Optional and **chosen per strategy**. A market-neutral strategy compared against a long-only index would be misleading.
- **Buy and hold** one instrument; the asset class defines how it's held (e.g. spot for crypto perps)
- **Equal-weight basket** of the universe
- **External series** supplied as a file
- **None / cash**

Benchmarks are computed from our own data (via [[Data]]), on the same segment and the same sampling grid.

## Reports

Generated **on demand**, never automatically after every run.
- **Single run:** a QuantStats-style tearsheet, with the benchmark overlaid when one is set.
- **Comparisons:** train vs validation with the degradation stated plainly, and batch tables across parameters, symbols or strategies.

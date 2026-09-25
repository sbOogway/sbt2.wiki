# Analysis

**How did it do, and why?** Three jobs: metrics, storage, and reports. Analysis never runs backtests.

## Metrics

- Built on **mark-to-market equity** (balance plus unrealized PnL), sampled **hourly** by the engine. A metric based on realized PnL alone would hide drawdowns in open positions.
- Computed over the **segment's dates only**. Warm-up is excluded.
- **Annualization follows the asset class's calendar** (e.g. 365 days for 24/7 markets, trading days for exchange sessions).

| Group | Metrics |
|---|---|
| Performance | total and annualized return, volatility, Sharpe, Sortino, max drawdown and its duration, Calmar |
| Trades | count, win rate, average win vs average loss, profit factor, expectancy, holding time, turnover |
| Costs | gross PnL → fees → carry (funding, borrow, …) → net PnL |
| Exposure | gross and net leverage over time, time in market |
| Per instrument | the same numbers, split by symbol |

Nautilus's statistic classes can be reused as formulas, fed with our mark-to-market returns rather than its defaults (252-day annualization, realized-PnL returns).

## Benchmarks

Optional and **chosen per strategy**. A market-neutral strategy compared against a long-only index would be misleading.
- **Buy and hold** one instrument; the asset class defines how it's held (e.g. spot for crypto perps)
- **Equal-weight basket** of the universe
- **External series** supplied as a file
- **None / cash**

Benchmarks are computed from our own data, on the same segment and the same hourly grid.

## Reports

Generated **on demand**, never automatically after every run.
- **Single run:** a QuantStats-style tearsheet, with the benchmark overlaid when one is set.
- **Comparisons:** train vs validation with the degradation stated plainly, and batch tables across parameters, symbols or strategies.

## Results store

A `ResultStore` **interface**, so the backend can be swapped without touching other code.
- **Default backend:** `data/results/runs/{run_id}/` as parquet (equity, fills and positions always; orders optional per run), plus a **DuckDB** index with one row per run.
- The index row holds the run_id, spec hash, strategy, parameters, universe, split and segment, git SHA, data fingerprint, and headline metrics.
- The **parent process writes the index**, because DuckDB allows only one writer.
- **Failed runs are not stored.** Any run can be deleted.
- The **out-of-sample access log** is a query over stored runs: which runs touched validation or test.
- Cross-sectional runs record their universe and carry a **survivorship warning**, when the data source can't provide delisted instruments.

The store covers results only. The catalog uses nautilus's own storage layer, and raw downloads stay local files.

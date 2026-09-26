# Results

**What runs produced, and how they did.** Three parts: `store` (what was produced, stored), `metrics` (pure formulas) and `report` (tearsheets, comparisons, benchmarks). [[Run]] writes; the [[CLI]] and notebooks read. Results never runs backtests.

## RunOutput and the output sink

**RunOutput**: equity series (from the equity sampler), fills, positions, the carry ledger, optionally orders, the run status, the resolved spec and provenance.

The **output sink** is an interface: `append_equity` and `append_carry` during the run, `write_reports` at the end with nautilus's own fills, positions, account and (optionally) orders reports, then `finalize`. `run.execute` writes to it and never knows where the data goes. The fill and position tables keep nautilus's report columns; sbt2 doesn't define its own. The store hands out a sink for each run; the default one writes parquet straight into the run's folder.

## store

A `ResultStore` **interface**, so the backend can be swapped without touching other code. It covers:
- **sinks** for new runs; a sink's `finalize` computes the headline metrics and writes the run's **summary** last;
- **queries** (list, load a run's equity, fills, positions, carry ledger) and **delete**.

**Default backend:**
- `data/results/runs/{run_id}/` as parquet (equity, fills, positions and carry ledger always; orders optional per run), plus a one-row `summary.parquet`.
- A running backtest writes directly into `runs/{run_id}/`. There is no staging area.
- The summary holds the run_id, spec hash, strategy, parameters, universe, split and segment, git SHA, data fingerprint, and headline metrics. It is written **last**, so only a finished run has one.
- The **index** is a DuckDB **view** over `runs/*/summary.parquet`, not a table. Nothing writes to it: there's no single-writer rule, no parent-side index step, and nothing to keep in sync. Deleting a run means removing its folder.

Rules:
- **A failed run crashes the program** (see [[Run]]). It has no summary, so it isn't listed; its partial folder stays until deleted. Any run can be deleted.
- **Result identity** is `(spec hash, git SHA, data fingerprint)`. The spec hash alone says what was asked for, not which code or data ran. `sbt2 runs list` groups by result identity, so reruns of an identical backtest show together and runs that only share a spec hash don't.
- Cross-sectional runs record their universe and carry a **survivorship warning** when the data source can't provide delisted instruments.
- The store covers results only. The catalog uses nautilus's own storage layer, and raw downloads stay local files.

## metrics

**Pure formulas.** Equity, fills, positions and a calendar in; numbers out. No I/O. Used by the sink's `finalize` for the headline metrics in the summary and by `report` for the full set.

- Built on **mark-to-market equity** from the equity sampler, never realized PnL alone.
- Computed over the **segment's dates only**. Warm-up is excluded.
- **Annualization comes from the asset class's calendar.**
- Nautilus's `PortfolioAnalyzer` and its statistic classes are the formulas wherever nautilus has one, fed with our mark-to-market returns (`add_return`) instead of its defaults (252-day annualization, realized-PnL returns). sbt2 writes a formula only where nautilus has none: the cost waterfall, exposure and per-instrument splits.

| Group | Metrics |
|---|---|
| Performance | total and annualized return, volatility, Sharpe, Sortino, max drawdown and its duration, Calmar |
| Trades | count, win rate, average win vs average loss, profit factor, expectancy, holding time, turnover |
| Costs | gross PnL → fees → carry (from the carry ledger) → net PnL |
| Exposure | gross and net leverage over time, time in market |
| Per instrument | the same numbers, split by symbol |

**Headline metrics** (stored in the summary): net return, annualized return, Sharpe, max drawdown, trade count, total fees, total carry.

## report

Generated **on demand**, never automatically after every run.
- **Single run:** a QuantStats-style tearsheet, with the benchmark overlaid when one is set, per-instrument breakdowns and the cost waterfall (gross → fees → carry → net).
- **Comparisons:** train vs validation with the degradation stated plainly, and batch tables across parameters, symbols or strategies.

### Benchmarks

Optional and **chosen per strategy**: the strategy declares a default in its metadata, and `sbt2 report --benchmark` can override it. The benchmark is not part of the run spec, because it doesn't change the backtest. A market-neutral strategy compared against a long-only index would be misleading.
- **Buy and hold** one instrument; the asset class's buy-and-hold convention defines how it's held (e.g. for crypto perps: the perp price series, no funding, entry fee only)
- **Equal-weight basket** of the universe
- **External series** supplied as a file
- **None / cash**

Benchmarks are computed from our own data (via [[Data]]), on the same segment and the same sampling grid.

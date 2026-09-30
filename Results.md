# Results

**What runs produced, and how they did.** Three parts: `store` (what was produced, stored), `metrics` (pure formulas) and `report` (tearsheets, comparisons, benchmarks). [[Run]] writes; `api`, `optimise`, the [[CLI]] and notebooks read. Results never runs backtests.

## RunOutput and the output sink

**RunOutput**: equity series (nautilus's portfolio snapshots), fills, positions, the carry ledger (nautilus's funding adjustments), optionally orders, the run status and the resolved spec. Every table comes from nautilus; sbt2 computes none of them.

The **output sink** is an interface, called once at the end of the run: `write_equity`, `write_carry`, `write_reports` with nautilus's own fills, positions, account and (optionally) orders reports, `write_drawdown_trip` with the time the strategy's drawdown guard tripped (only if it did), then `finalize`. `run.execute` writes to it and never knows where the data goes. The fill and position tables keep nautilus's report columns; sbt2 doesn't define its own. The store hands out a sink for each run; the default one writes parquet straight into the run's folder.

## store

A `ResultStore` **interface**, so the backend can be swapped without touching other code. It covers:
- **sinks** for new runs, under a run_id the caller gives (`batch` picks a uuid7) or a fresh one; a sink's `finalize` computes the headline metrics and writes the run's **summary** last;
- a run's **folder**, known before the run starts, so a failed run's error can name it;
- **queries**: list the finished runs, optionally by strategy (its import path) and part; a run's resolved spec, finished or not; load a run's equity, fills, positions, carry ledger or summary; and **delete**, which removes a failed run's partial folder too.

**Default backend:**
- `results/runs/{run_id}/` under the root as parquet (equity, fills, positions and carry ledger always; orders optional per run), plus a one-row `summary.parquet`. The carry ledger is stored in time order, and payments at the same time in instrument order, so a multi-instrument run stores the same ledger every time.
- A run's folder and its resolved spec are written when it starts; the backtest then writes directly into it. There is no staging area.
- The summary holds the run_id, spec hash, strategy and its lineage, parameters, universe, split (its document as canonical JSON, as hashed) and part, the part's dates, the settlement currency, the known-gap days the run skipped (`known_gaps`, one `"instrument data-type day"` string each), the contamination mark, the headline metrics, and `drawdown_tripped_at`, the UTC time the drawdown guard stopped trading (null when it never tripped). It is written **last**, so only a finished run has one.
- The **index** is a DuckDB **view** over `runs/*/summary.parquet`, not a table, queried in memory and returned as a DataFrame; DuckDB stays out of the store interface. Nothing writes to it: there's no single-writer rule, no parent-side index step, and nothing to keep in sync. Deleting a run means removing its folder. Summaries are read by column name, so one written before a column existed still lists, with that column null, and one written with a column since dropped (such as `alpha` and `beta`) still lists too.
- **Every run is kept**, optimiser candidates included, so any result can be looked up later.

Rules:
- **A failed run crashes the program** (see [[Run]]). It has no summary, so it isn't listed; its partial folder stays until deleted. Any train or validation run can be deleted. **Test runs can't**: the test lock reads them (see [[Run]]), and deleting one would unlock its dates.
- `sbt2 runs list` shows one row per run, oldest first. Reruns of the same spec share a spec hash.
- Cross-sectional runs record their universe and carry a **survivorship warning** when the data source can't provide delisted instruments.
- The store covers results only. The catalog uses nautilus's own storage layer, and raw downloads stay local files.

## metrics

**Pure formulas.** Equity, fills, positions and a calendar in; numbers out. No I/O. Used by the sink's `finalize` for the headline metrics in the summary and by `report` for the full set.

- Built on **mark-to-market equity** from nautilus's portfolio snapshots, forward-filled onto the run's equity grid, never realized PnL alone.
- Computed over the **part's dates only**. Warm-up is excluded.
- **Annualization comes from the asset class's calendar**, passed explicitly as `period` to every nautilus statistic and the tearsheet: nautilus defaults to 252 days (`TRADING_DAYS_PER_YEAR = 252` in its tearsheet).
- Nautilus's `PortfolioAnalyzer` and its statistic classes are the formulas wherever nautilus has one, fed with our mark-to-market returns (`add_return`) instead of its defaults (252-day annualization, realized-PnL returns). sbt2 writes a formula only where nautilus has none: the cost waterfall, exposure and per-instrument splits.

| Group | Metrics |
|---|---|
| Performance | total and annualized return, volatility, Sharpe, Sortino, max drawdown and its duration, Calmar |
| Trades | count, win rate, average win vs average loss, profit factor, expectancy, holding time, turnover |
| Costs | gross PnL → fees → carry (from the carry ledger) → net PnL |
| Exposure | gross and net leverage over time, time in market |
| Per instrument | the same numbers, split by symbol |
| Overfitting | probabilistic Sharpe ratio of a run; for an optimisation, the deflated Sharpe ratio of the best candidate and the probability of backtest overfitting (below) |

### Overfitting statistics

An optimiser picks the best of many candidates, so the winner's Sharpe is inflated by the search itself. Three formulas from the literature measure that; sbt2 writes them itself (see [[Decisions]]).

- **Probabilistic Sharpe ratio (PSR):** the probability that a run's true Sharpe is above a threshold (0 by default), given its length and the skew and kurtosis of its returns ([Bailey & López de Prado 2012](https://papers.ssrn.com/abstract=1821643)).
- **Deflated Sharpe ratio (DSR):** the PSR of the best candidate against the Sharpe the best of N trials would reach by luck alone ([Bailey & López de Prado 2014](https://papers.ssrn.com/abstract=2460551)). N and the variance of the trials' Sharpe ratios come from **every validation run of the lineage** in the results store, not only the current search, so earlier searches count too. A test run reports the DSR with its lineage's trial count at the time it ran.
- **Probability of backtest overfitting (PBO):** estimated by combinatorially symmetric cross-validation (CSCV) over the candidates' returns on train and validation, split into an even number of blocks: the share of in-sample/out-of-sample combinations in which the in-sample winner ranks below the out-of-sample median ([Bailey, Borwein, López de Prado & Zhu 2017](https://papers.ssrn.com/abstract=2326253)). Test is never used.

They are pure formulas like the rest: returns and trial Sharpe ratios in, numbers out. The optimisation's `Report` and the `sbt2 run` summary table show the DSR and PBO next to `best_params`.

**Headline metrics** (stored in the summary): net return, annualized return, Sharpe, max drawdown, trade count, total fees, total carry.

## report

- **`Report`:** what `sbt2.backtest` returns: headline and full metrics, equity, fills and positions as DataFrames, and for an optimisation every candidate and `best_params`. It is built from the stored runs.
- **Summary table:** `sbt2 run` prints the headline metrics per part when it ends.

Tearsheets and comparisons are generated **on demand**, never automatically after every run.

- **Single run:** nautilus's own tearsheet, built offline from the stored run with `create_tearsheet_from_stats` (plotly HTML): equity, drawdown, monthly returns heatmap, returns distribution, rolling Sharpe, yearly returns and the stats table, with the benchmark overlaid when one is set. It is QuantStats-like, so no QuantStats dependency. sbt2 adds only its own panels through `register_chart`: the cost waterfall (gross → fees → carry → net) and per-instrument breakdowns.
- **Comparisons:** train vs validation vs test with the degradation stated plainly, and batch tables across parameters, symbols or strategies.
- **Walk-forward heatmap:** candidates or parameter sets against windows, each cell the out-of-sample score, so a result that holds in one window only stands out ([nieledran/backtesting-engine](https://github.com/nieledran/backtesting-engine)'s `wfo-batch` verdict heatmap). Arrives with walk-forward in M10 (see [[Deferred]]).

### Benchmarks

Optional and **chosen per strategy**: the strategy declares a default in its metadata (`benchmark = BuyAndHold()`, see [[Strategy]]), and `sbt2 report --benchmark` can override it. The benchmark is not part of the run spec, because it doesn't change the backtest. A market-neutral strategy compared against a long-only index would be misleading.

A benchmark is a `Benchmark`, an abstract base class whose `returns(run, catalog, known_gaps)` builds its value on the run's equity grid and returns one return per grid step, like the run's own. The variants:
- **`BuyAndHold(instrument=None)`**: one instrument, the run's first when none is named, held by the asset class's **buy-and-hold convention** (see [[Asset classes]]). For crypto perps: the mark-price series, no funding, the taker rate of the run's venue fee model paid once on entry.
- **`EqualWeight()`**: equal notional in each of the run's instruments at the part start, each paying the entry fee, then held without rebalancing, so the weights drift.
- **`External(path)`**: a CSV or parquet file with a UTC `timestamp` column and a `price` column, forward-filled onto the grid, with no fees. It must cover the part: a price at or before the start, and one at or after the last grid time minus one equity interval.
- **None**: no benchmark, so no series and no benchmark-relative statistics.

`build_benchmark(name, argument)` builds one by name from an explicit registry: `buy-and-hold` (optionally an instrument id), `equal-weight`, `external` (a file) and `none`. An unknown name lists the known ones; `external` without a file, or an argument to `equal-weight` or `none`, fails.

Benchmarks are computed from our own data (via [[Data]]), on the same part and the same sampling grid. Prices come from the asset class's **valuation price** series in the catalog (mark price for perps), since bars aren't stored. Each price is the last one at or before a grid time; entry is at the first valuation price of the part. The run's **known gaps** are not missing: the last price is carried across them, as the run itself skips them. A benchmark that can't cover the part fails with an error naming what is missing: an instrument without valuation prices on days that aren't known gaps names the instrument and the days; an external file that starts after the part start names the file and the first time it can't price, and one that ends early names the file and its last time.

sbt2 only builds the benchmark's **return series**. Benchmark-relative statistics come from nautilus: `benchmark_statistics(returns, benchmark, days_per_year)` feeds both series, compounded to daily returns (nautilus pairs them only on identical timestamps), to `PortfolioAnalyzer.get_performance_stats_returns_vs_benchmark` and returns alpha, beta, information ratio, tracking error and the up and down capture ratios under nautilus's own names (e.g. `Alpha (365 days)`, `Beta`). They are computed when a report is made, never stored in the summary. The tearsheet overlays the series through `benchmark_returns`.

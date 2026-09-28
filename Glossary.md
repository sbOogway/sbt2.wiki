# Glossary

Terms used across this wiki, grouped by topic.

## Validation and out-of-sample

| Term | Meaning |
|---|---|
| **Split** | A named set of fixed calendar dates that divides history into segments, e.g. `main_v1`. Global. See [[Spec]]. |
| **Segment** | One part of a split: **train** (develop and tune), **validation** (check what you tuned), **test** (final, untouched check). Each is run separately with fresh capital. |
| **In-sample / out-of-sample (IS / OOS)** | In-sample is data you developed or tuned on (train). Out-of-sample is data you didn't (validation, test). Only out-of-sample results say anything about the future. |
| **Embargo** | A gap of unused time between train and validation. Nothing is traded or measured in it, so validation doesn't start on days that are nearly copies of train's last days (same regime, same volatility, positions still open). In sbt2 it's a minimum gap that [[Spec]] checks. |
| **Warm-up** | Data streamed before a segment starts so indicators have history. Orders are blocked during warm-up and nothing in it is measured. Declared by the strategy from its parameters. |
| **Leakage / look-ahead** | Any way information from the future, or from data you shouldn't see, reaches a decision. It makes results look better than they can be. |
| **Walk-forward** | Repeating train → validation over rolling windows through history instead of one fixed split. Planned for M10, see [[Library]]. |
| **Holdout** | A split into one in-sample and one out-of-sample part. The first `Splitter`. See [[Library]]. |
| **Splitter** | The interface that divides a backtest's period into parts (holdout, walk-forward, …). See [[Library]]. |
| **OOS lock** | sbt2 runs a strategy's out-of-sample part once; a later version of the same lineage is refused on it without an explicit override. See [[Library]]. |
| **Lineage** | All versions of one strategy class, keyed by its qualified name. |
| **Package hash** | Hash of every module in the strategy's top-level package, plus its `Params`. Identifies a strategy version for the OOS lock. |
| **Contaminated** | Marks an out-of-sample result produced after an earlier version of the lineage had already seen that period. |
| **Survivorship bias** | Testing only on instruments that still exist today, silently skipping the ones that died or were delisted. It inflates cross-sectional results. |
| **Point-in-time universe** | The set of instruments that actually existed at each moment in history. Removes survivorship bias. [[Deferred]]. |

## Runs and results

| Term | Meaning |
|---|---|
| **Run spec** | One backtest as written: strategy, parameters, instruments, split and segment, venue profile, capital, seed. See [[Spec]]. |
| **Spec file** | A TOML file of run specs. Lists inside it expand into one run spec per combination (a **batch**). |
| **Resolved run spec** | A run spec with every name replaced by its contents: instrument ids, asset profile, split dates, venue profile values, parameter defaults, warm-up. It is a nautilus `BacktestRunConfig` plus split, segment and strategy path. |
| **Spec hash** | Hash of the resolved run spec. Same hash = same backtest request. |
| **Result identity** | `(spec hash, git SHA, data fingerprint)`. Two runs are the same result only if all three match. |
| **Output sink** | The interface `run.execute` hands its output to once, at the end of the run: equity, carry and nautilus's reports. The results store hands one out per run, writing straight into the run's folder. See [[Results]]. |
| **run_id** | A UUIDv7 (a unique id that sorts by creation time), new for every execution. Re-running a spec gives the same spec hash and a new run_id. |
| **RunOutput** | The raw facts a run produced: equity, fills, positions, carry ledger, status, provenance. No metrics. |
| **Summary / index** | A run's `summary.parquet` (headline metrics, identity, provenance), written last, so only finished runs have one. The index is a DuckDB view over all summaries. See [[Results]]. |
| **Provenance** | What's needed to reproduce a run: spec hash, git SHA with a dirty flag, data fingerprint, seed, universe. |
| **Dirty tree** | A git working tree with uncommitted changes, so the SHA doesn't describe the code that actually ran. |
| **Data fingerprint** | A hash of the names and sizes of the catalog files in a run's window, plus its instruments. Identifies exactly which data was used. |
| **Golden run** | A fixed spec whose results are stored; tests check it keeps producing the same numbers. See [[Quality]]. |
| **Characterization test** | A test that records how existing code (here: nautilus) behaves today, right or wrong, so a change to that behavior fails loudly. See [[Quality]]. |

## Data

| Term | Meaning |
|---|---|
| **Data source / source adapter** | A plug-in that knows how to fetch and parse one provider's raw data. See [[Data sources]]. |
| **Catalog** | nautilus's `ParquetDataCatalog`: nautilus data types stored as parquet files. Written only by ingest, in [[Data]]. |
| **Instrument spec** | An exchange's definition of an instrument: tick size, precision, lot size, margin. Kept as dated **snapshots**. Fees are set on the venue profile, not the spec. |
| **Tick size / price precision** | The smallest price step, and the number of decimals prices are written with. |
| **L1 / L2 / L3** | Order-book depth. L1 is best bid/ask only; **L2** is every price level with its total size; L3 is every individual order. |
| **Snapshot / delta** | A snapshot is the full book at one moment; a delta is one change to a level after that. |
| **`F_SNAPSHOT` / `F_LAST`** | nautilus flags on book deltas: part of a snapshot, and last delta of a batch (the book is consistent after it). |
| **`ts_event` / `ts_init`** | nautilus timestamps: when the event happened at the exchange, and when it was received/published. |
| **Streaming / chunks** | Reading the catalog piece by piece during a run instead of loading it all into memory. |
| **Bar** | Open/high/low/close/volume over a fixed interval, built from trades by nautilus during the run (an `INTERNAL` bar type), never stored. |
| **Known gaps** | Per-source list of days confirmed missing at the source. The coverage check allows them and records them in provenance. See [[Data sources]]. |
| **RPI trades** | Bybit's Retail Price Improvement trades, marked in its dumps. [[Deferred]]. |

## Strategy

| Term | Meaning |
|---|---|
| **Search space** | The values the optimiser may try for each parameter, declared on the `Params` fields with `Range`. See [[Library]]. |
| **Objective** | What the optimiser ranks candidates by: a named metric or a function of a run's result. |
| **Strategy base** | `sbt2.strategy.Strategy`: a thin subclass of nautilus's `Strategy` that every strategy extends. It adds parameters, warm-up and inputs readable without running, bar subscriptions and the warm-up gate. See [[Strategy]]. |
| **Warm-up gate** | The base drops orders submitted before the segment start, so a strategy's logic and indicators warm up without trading. |
| **Engine** | `run.execute`: runs one backtest in the current process. A function in [[Run]], not a module. |
| **Risk guard** | A reusable, per-run drawdown limit or exposure cap that switches nautilus's trading state when it trips. Order limits and the kill switch are nautilus's `RiskEngine` and trading state. |
| **Trading state** | Nautilus's risk-engine switch: `ACTIVE`, `REDUCING` (only orders that shrink positions) or `HALTED` (no orders). |
| **Bracket** | A nautilus order list: an entry plus linked stop-loss and take-profit orders; when one exit fills, the other is cancelled. |
| **Market making** | Earning the spread by keeping buy and sell quotes in the book. |
| **Market-neutral** | A strategy whose returns don't depend on the market's overall direction, e.g. long one asset and short another. |
| **Cross-sectional** | A strategy that compares many instruments at once, e.g. buy the strongest, sell the weakest. |

## Venue and costs

| Term | Meaning |
|---|---|
| **Venue / venue profile** | The simulated exchange, and a named set of its settings (fees, fills, latency, margin, account). See [[Spec]]. |
| **Maker / taker** | Maker orders rest in the book and add liquidity; taker orders fill immediately against it. Usually charged different fees. |
| **Slippage** | The difference between the price you expected and the price you got. Comes from the fill model, never folded into fees. |
| **Fill model** | nautilus's rule for when and at what price simulated orders fill. |
| **Latency model** | Simulated delay between sending an order and the venue receiving it. |
| **Netting (one-way mode)** | One position per instrument; a buy reduces a short. The opposite is hedging mode. |
| **Settlement currency** | The currency the account and PnL are kept in (e.g. USDT). |
| **Margin / leverage / liquidation** | Collateral held against a position; position size relative to it; forced closing when collateral runs out. |
| **Carry** | Costs or income from holding a position rather than trading: funding on perps, rollover on FX, borrow fees and dividends on equities. |
| **Carry module** | A custom nautilus `SimulationModule` that charges carry nautilus doesn't cover itself (perp funding needs none). |
| **Carry ledger** | Every carry payment of a run. For funding it's read from nautilus's `PositionAdjusted` (`Funding`) events. |
| **Perpetual (perp)** | A futures contract with no expiry, kept close to the spot price by funding. |
| **Funding** | Periodic payment between longs and shorts on a perp, `position size × mark price × funding rate`. |
| **Mark price** | The exchange's fair-value price, used for funding, margin and liquidation instead of the last trade. |
| **Spot** | Owning the asset itself, with no leverage or funding. |

## Metrics and analysis

| Term | Meaning |
|---|---|
| **Mark-to-market equity** | Balance plus unrealized PnL of open positions, valued at the asset class's valuation price (mark price for perps). |
| **Equity snapshots** | Nautilus's own mark-to-market equity records: daily, plus every equity interval (1h by default) while a position is open. sbt2 reads them after the run. |
| **Annualization** | Scaling returns and volatility to a yearly figure. The number of periods per year comes from the asset class's calendar (365 days for 24/7 markets) and is passed as `period` to nautilus's statistics, which default to 252. |
| **Sharpe / Sortino / Calmar** | Return per unit of volatility; per unit of downside volatility only; per unit of max drawdown. |
| **Max drawdown** | The largest fall from a peak in equity before a new peak. |
| **Profit factor / expectancy** | Gross profit ÷ gross loss; average PnL per trade. |
| **Turnover** | How much is traded relative to capital. |
| **Benchmark** | What a strategy is compared against: buy-and-hold, equal-weight basket, external series, or none. Strategy metadata, not part of the run spec. |
| **Tearsheet** | A one-page report of a run's performance: nautilus's QuantStats-like tearsheet plus sbt2's own panels. |

## nautilus and infrastructure

| Term | Meaning |
|---|---|
| **nautilus_trader** | The event-driven trading engine sbt2 is built on: v2, a Rust core with Python bindings (PyO3), pinned to an exact release (see [[Quality]]). |
| **`BacktestNode`** | nautilus's high-level, config-driven backtest runner, which streams data from the catalog. |
| **Actor** | A nautilus component that receives events but doesn't trade. |
| **`SimulationModule`** | nautilus's hook for adding custom behaviour to a simulated venue. |
| **Asset class / asset profile** | A plug-in (`AssetProfile`) for one nautilus `AssetClass` + `InstrumentClass` pair, e.g. `CRYPTOCURRENCY` / `SWAP`: instrument type, calendar, annualization, carry, margin defaults, valuation price and buy-and-hold convention. See [[Asset classes]]. |
| **Root (`SBT2_HOME`)** | The one directory holding an installed sbt2's data and results; overridable per project or call. See [[Library]]. |
| **Pre-flight** | [[Run]]'s checks before a run starts: data coverage and instrument types. No memory estimate; the per-run cap is the guard. |
| **cgroup `MemoryMax`** | A Linux kernel limit on a process's memory. The per-run memory cap; a run over it is killed and the batch crashes with the error. |

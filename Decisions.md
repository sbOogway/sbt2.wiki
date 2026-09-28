# Decisions

Each decision with its reason. Newest decisions go at the bottom of their section.

## Structure

| Decision | Why |
|---|---|
| Six modules, one per thing owned: data, spec, strategy, run, results, cli | The earlier 13-module layout split by step, which needed a `core` module and a separate `metrics` module just to break dependency cycles, and scattered "what is a run" across spec, runner and engine. A module is a package of small files; no class does more than one step, which is what prevents v1's god object. |
| No shared-types module; each type lives with its owner | `RunSpec` in spec, `RunOutput` and the output sink in results, the strategy base in strategy, plug-in interfaces in `sources/base.py` and `assets/base.py`. With fewer modules the graph stays one-way without a leaf module for types. |

## Data

| Decision | Why |
|---|---|
| Pluggable source adapters; Bybit is the first | The core must not depend on any one exchange. Source-specific decisions live on the source's page, e.g. [[Source Bybit]]. |
| Separate `download` and `ingest` parts of `data`, which never import each other | Network and parsing fail differently. Raw files make ingestion offline and repeatable. |
| Streaming L2 conversion, never whole-day loads | Memory safety; nautilus's own loaders load whole days into pandas. |
| Instrument specs are real, fail loudly on mismatch | v1 guessed specs. |
| Bars are built by the engine from trades (nautilus `INTERNAL` bar types), not stored in the catalog | Nautilus's own aggregation at run time: no ingest step, no bar files, no resampling code, and bars can never disagree with the trades they came from. v2 doesn't expose its bar aggregators to Python, so ingest-time aggregation would mean hand-written resampling. |
| Instrument specs from nautilus's adapter for the source where one exists | No hand-written mapping to nautilus instruments. The Bybit client needs no keys, but its margin is a placeholder, so the source overwrites it. Fees aren't on v2 instruments; they come from the venue profile's fee model. |
| Nautilus's public catalog writers (`write_trade_ticks`, `write_order_book_deltas`, `write_mark_price_updates`, …) with explicit day bounds | In v2 the catalog is Rust and its writers take `start` / `end`, so whole-day file names need no private internals. Replaces v1's direct-Arrow writer. |
| Funding rates are the one hand-written catalog file | v2 has no Python writer for `FundingRateUpdate`. Ingest writes the file in nautilus's own schema, guarded by a round-trip test; it switches to a public writer when one appears. |
| No manifest: coverage, instrument types and fingerprints come from nautilus's catalog | Less code and no second record to keep in sync. Nautilus derives coverage from file names without reading data. |
| Catalog files named with whole-day bounds | Nautilus's coverage query then shows a missing day as an exact gap, instead of tiny gaps between each day's last and first timestamp. |
| `data` module is the only catalog reader | Engine, runner, research and the CLI stopped reading the catalog each in their own way. |
| Dated instrument-spec snapshots, pinned by ingest | Re-downloading a spec must not silently change old runs. |
| Carry data in the catalog, streamed with the run | Stays inside the run's window like all other data; nautilus's simulated venue settles it from the stream. |
| Per-source known-gaps list, versioned | A day missing at the source shouldn't block every run over it, but gaps are accepted deliberately and recorded, never silently. |

## Backtesting

| Decision | Why |
|---|---|
| nautilus_trader **v2**, pinned to **`2.0.0rc6.dev20260927`**, a prebuilt `nightly` wheel from Nautech's package index | v2 is the Rust core with PyO3 bindings; v1 (Cython) only gets security fixes. v2 removes sbt2's custom funding module, equity sampler, direct-Arrow writer and QuantStats. rc5 (the latest on PyPI) can't stream funding rates from the catalog; this wheel can, verified end to end. The API still changes between release candidates, so the pin is exact. Move to 2.0.0rc6 from PyPI once it's released. A nightly, not a `develop` (`+run`) wheel: the index keeps only the latest develop build, which is how the first v2 pin (`dev20260927+18861`) disappeared, while nightlies stay for 30 publication dates. Replaces the earlier 1.231.0 pin. |
| Three segments (train / validation / test), each run separately | Comparable metrics, and no leakage through carried-over positions or equity. **Under review**: the segments must be re-mapped onto in-sample / out-of-sample, see [[Library#open-questions]]. |
| Segments are fixed dates in versioned config | v1's fractional split moved whenever more data was downloaded. **Under review** for the `Splitter` design, see [[Library#open-questions]]. |
| The engine is a function, `run.execute`, not a module; `run.batch` orchestrates | `execute` stays testable in-process without a module boundary; pre-flight and processes sit next to it in one module. |
| Hash the resolved spec, not names | Editing a split or venue profile must change the hash. |
| Splits: explicit UTC dates, half-open, embargo as a checked minimum gap | No off-by-one at boundaries; the embargo can't be silently broken. |
| Splits are global | Comparable across universes. Editing a split changes the resolved-spec hash, so old results stay distinguishable. **Under review**, see [[Library#open-questions]]. |
| Warm-up declared by the strategy from its params | Warm-up follows the parameters; it can't be forgotten in the spec. |
| Stop-loss / take-profit are nautilus brackets | Real resting orders, where v1 emulated stops at the bar close. Nautilus links entry and exits (OTO/OCO) and cancels the other exit; no order linking in sbt2. |
| Risk: nautilus `RiskEngine` and trading state, plus drawdown and exposure guards | Order limits and the kill switch already exist in nautilus. Only what it lacks is custom, and it acts through the trading state. |
| Declared inputs drive fills | Bar strategies never load L2; L2 strategies fill against the book. |
| Strategies referenced by import path | No registry to maintain or silently collide. |
| Venue = nautilus built-ins only | v2's simulated venue covers fees, fills, latency, margin, liquidation **and perp funding** (settled at mark price). A custom carry module is written only for an asset class whose carry nautilus lacks. |
| Asset classes and data sources are plug-ins | The core stays general; the first use case (crypto perps) lives on its own pages. |
| High-level `BacktestNode` with streaming | Config-driven, and streams natively, which is essential for L2 memory safety. |
| One isolated process per run, parallel batches | A crash or out-of-memory kills one run, not the program. |
| run_id is a UUIDv7, plus spec hash, git SHA (with a dirty flag) and data fingerprint | Unique, time-sortable ids; framework and strategies share one repo, so one SHA covers all the code. **Under review** once strategies leave the repo, see [[Library#open-questions]]. |
| Seed in the run spec with a fixed default | Random fill models stay reproducible. |
| One strategy per run | Keeps things simple. Multi-strategy accounts are deferred. |
| Venue profile names the venue and its nautilus asset and instrument class; spec files name instruments by full nautilus `InstrumentId` | One place decides the asset profile; mismatched instruments fail the pre-flight instrument check. Nautilus can't build venue-specific ids (e.g. Bybit's `-LINEAR`) from a bare symbol, so sbt2 doesn't either. |
| Resolving lives in spec; spec imports strategies for metadata only | Parse, expand, resolve and hash were split between spec and runner. Parameter validation and warm-up need the metadata; strategy code only runs in the child process. |
| `run.execute` writes through an output sink interface, straight into the run's folder; no staging | Streaming output without the engine knowing about storage. Staging and commit were more work than they're worth. |
| Fresh process per run, never a reused worker | The cgroup memory cap applies per process, and no nautilus global state leaks between runs. |
| No memory estimate in pre-flight; the per-run cgroup cap is the only memory guard | The row-count estimate was a guess on top of the real guarantee. A run over the cap crashes the program like any other failure. Concurrency = budget ÷ per-run cap; chunk size is fixed per data type. |
| Result identity = spec hash + git SHA + data fingerprint | The spec hash says what was asked; the rest says what actually ran. |
| Equity valued at the asset class's valuation price | Mark-to-market needs one defined price; for perps that's the mark price. |
| Valuation done by nautilus's portfolio (`use_mark_prices`) | No valuation code in sbt2. |
| Resolved run spec maps 1:1 onto nautilus's `BacktestRunConfig` | No second config model to translate; `run.execute` builds the config straight from it. Hashed as canonical JSON of the resolved spec minus machine-only fields, because v2 configs have no JSON form and their `id` is random. |
| Venue profiles are `BacktestVenueConfig`'s own arguments in TOML, plus nautilus's `asset_class` and `instrument_class` | Nautilus's constructor validates them and rejects unknown fields; no venue schema in sbt2. |
| Fills, positions and account come from nautilus's reports | Nautilus already builds these tables; the sink stores them as they are. |
| Equity comes from nautilus's portfolio snapshots; the equity sampler is dropped | v2 records mark-to-market snapshots natively (`PortfolioConfig.equity_curve` daily, plus `snapshot_interval_ms` while a position is open). |
| Carry ledger comes from nautilus's position adjustments | v2 records each funding payment as a `PositionAdjusted` (type `Funding`) on the position, so sbt2 reads the ledger instead of writing one. |
| All run output is taken from nautilus at the end of the run | Nothing streams during the run any more; the sink receives equity, carry and reports once, then finalizes. |
| Strategies are nautilus `Strategy` subclasses on a thin sbt2 base, and submit their own orders | sbt2 only targets nautilus. The earlier plain-Python pipeline (`decide(state)` → intents → sizing → risk → reconciler → adapter) mirrored what nautilus already provides, and every nautilus feature (brackets, timers, modify) would have needed a new intent type and adapter code. The base adds only metadata, bar subscriptions and the warm-up gate; logic stays out of the god object by keeping signal and sizing maths in small pure functions. Replaces plain-Python strategies, decoupling level A, intents, the reconciler and the adapter. |
| Declared inputs are nautilus `BarSpecification`s | No sbt2 wrapper type; the base builds the `INTERNAL` `BarType` for each instrument. |
| Asset profiles are keyed by nautilus's `AssetClass` + `InstrumentClass` | Every nautilus instrument already carries both (a `CryptoPerpetual` is `CRYPTOCURRENCY` / `SWAP`), so there are no made-up names, and the sbt2 record (`AssetProfile`) doesn't shadow nautilus's `AssetClass` enum. |

## Library

Target design, built from M8 on. Details in [[Library]].

| Decision | Why |
|---|---|
| sbt2 becomes a package published on PyPI; the user writes only a strategy | sbt2 is a helper for backtesting your own strategies, not a repo you clone and edit. Replaces "strategies live in this repo" from M8 on. |
| Python API and CLI + spec files on equal footing, over one core | Notebooks and scripts want a function; batches and reproducible runs want files. Neither is a thin afterthought. |
| Strategies keep the full nautilus API; no sbt2 facade | Same reason as "Strategies are nautilus `Strategy` subclasses" above: a facade rebuilds what nautilus provides. |
| Splits are `Splitter` objects; `Holdout` first, walk-forward later | One interface lets new schemes (walk-forward, cross-validation) arrive without changing the backtest API. |
| Pluggable optimiser, grid search built in | Grid covers the common case; Optuna and others plug in without sbt2 depending on them. Replaces "Optimizer" in [[Deferred]]. |
| Search space on the `Params` fields with `Annotated[..., Range(...)]` | The strategy file stays self-contained: defaults and ranges sit side by side. |
| Objective is a named metric or a callable | Built-in names keep results comparable; a callable covers custom scores. |
| Out-of-sample is locked, run once | Re-running OOS after every tweak turns it into in-sample without anyone noticing. |
| A strategy version is the hash of the user's whole top-level package plus `Params`; lineage by class qualified name | Catches edits in helper modules, which a hash of the strategy's own file would miss. |
| A new version is refused on an OOS its lineage already saw, unless explicitly overridden; the result is then marked contaminated | Deliberate reuse stays possible, but never silent. |
| Data is fetched automatically on run | The user shouldn't manage downloads and ingests to run a backtest. |
| One configurable root, `SBT2_HOME` (default `~/.local/share/sbt2`); built-in config ships in the package | Paths relative to the working directory break once sbt2 is installed elsewhere; data downloaded once serves every project. |
| Sources and venue profiles are entry-point plug-ins; Bybit built in | Other packages can add venues and sources without a release of sbt2. |
| Output: `Report` object, HTML tearsheet, CLI summary table | For notebooks, for judging a strategy, and for the terminal. |
| Published against a stable `nautilus-trader` from PyPI | A published package can't carry the Nautech index pin to its users. |

## Analysis

| Decision | Why |
|---|---|
| Mark-to-market equity at 1h by default, configurable, from nautilus's portfolio snapshots | Realized-PnL-only metrics hide drawdowns; L2 strategies need a finer grid. |
| Annualization from the asset class's calendar, passed as `period` to every nautilus statistic | v1 hard-coded 252 days for a 24/7 market. Nautilus's statistics default to 252 and its tearsheet has a `TRADING_DAYS_PER_YEAR = 252` constant, so the value must be set explicitly everywhere. |
| Tearsheets from nautilus's `create_tearsheet_from_stats`, on demand | QuantStats-like panels (equity, drawdown, monthly heatmap, distribution, rolling Sharpe, stats) with a benchmark overlay, built from stored results. sbt2 adds only its own panels through `register_chart`. Replaces the QuantStats dependency. On demand avoids piles of HTML from batches. |
| Metrics use nautilus's `PortfolioAnalyzer` statistics where they exist | Fewer formulas to write and test; fed mark-to-market returns and the asset class's annualization. |
| Store, metrics and reports are one `results` module | Metrics were a separate module only so the runner could avoid depending on analysis. Inside one module the problem disappears; metrics stay pure functions. |
| Benchmark is strategy metadata, not in the run spec | It doesn't change the backtest, so it mustn't change the hash. |
| Optional, per-strategy benchmarks | A single forced benchmark misleads for market-neutral strategies. |
| `results` owns RunOutput and the output sink interface | `run` already depends on `results` for sinks, so no shared-types module is needed. |
| `ResultStore` interface; parquet + DuckDB by default | The backend can be swapped later; DuckDB queries the parquet directly. |
| Index is a DuckDB view over per-run `summary.parquet` files, written last by the sink | No single writer, no parent-side index step, nothing to keep in sync on delete. A run without a summary didn't finish. |
| A failed run crashes the program; no retries or cleanup | Simple, and failures are never hidden. The failed run has no summary, so it isn't listed; any run can be deleted. |
| Asset classes run separately, one settlement currency per account | Avoids FX conversion and mixed trading calendars. |
| Benchmarks priced from the valuation price series in the catalog (mark price for perps) | There are no stored bars any more, and the valuation price is already downloaded for every instrument. |
| Benchmark-relative statistics from nautilus | `PortfolioAnalyzer.get_performance_stats_returns_vs_benchmark` (alpha, beta, information ratio, tracking error, capture ratios) and the tearsheet's `benchmark_returns` overlay take a benchmark return series; sbt2 only builds that series. |

## Project

| Decision | Why |
|---|---|
| Docs in this wiki, not in the repo | Docs kept in the repo drifted from the code in v1. |
| Woodpecker CI with the GitHub forge | Preference; not GitHub Actions. |
| Lint, type checking, golden-run tests from day one | v1 had none of them. |
| Characterization tests for nautilus | The design leans on nautilus behaviors that are undocumented or still changing between release candidates (funding boundaries, snapshot cadence, disposal). Pinning them makes a wheel upgrade fail on the exact assumption it breaks. See [[Quality]]. |

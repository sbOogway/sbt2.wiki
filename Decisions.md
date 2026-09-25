# Decisions

Each decision with its reason. Newest decisions go at the bottom of their section.

## Data

| Decision | Why |
|---|---|
| Pluggable source adapters; Bybit is the first | The core must not depend on any one exchange. Source-specific decisions live on the source's page, e.g. [[Source Bybit]]. |
| Separate `download` and `ingest` modules | Network and parsing fail differently. Raw files make ingestion offline and repeatable. |
| Streaming L2 conversion, never whole-day loads | Memory safety; nautilus's own loaders load whole days into pandas. |
| Instrument specs are real, fail loudly on mismatch | v1 guessed specs. |
| Bars built from trades at ingest | Consistent with the tick data; no second source. |
| Direct-Arrow catalog writer | ~3× faster ingest. Safe thanks to the version pin and a round-trip test. |
| Ingest manifest per (instrument, type, day) | One source for coverage, pre-flight row counts and a cheap data fingerprint, without scanning the catalog. |
| `data` module is the only catalog reader | Engine, runner, research and the CLI stopped reading the catalog each in their own way. |
| Dated instrument-spec snapshots, pinned by ingest | Re-downloading a spec must not silently change old runs. |
| Carry data in the catalog, read from the nautilus cache | Streams with the run and stays inside its window, like all other data. |
| Per-source known-gaps list, versioned | A day missing at the source shouldn't block every run over it, but gaps are accepted deliberately and recorded, never silently. |

## Backtesting

| Decision | Why |
|---|---|
| nautilus_trader 1.231.0, pinned | Latest stable release; 2.0 was still a release candidate. |
| Three segments (train / validation / test), each run separately | Comparable metrics, and no leakage through carried-over positions or equity. |
| Segments are fixed dates in versioned config | v1's fractional split moved whenever more data was downloaded. |
| Engine runs one backtest; a separate runner orchestrates | Keeps the engine pure and testable; processes, lockbox and storage live in one place. |
| Hash the resolved spec, not names | Editing a split or venue profile must change the hash. |
| Splits: explicit UTC dates, half-open, embargo as a checked minimum gap | No off-by-one at boundaries; the embargo can't be silently broken. |
| Splits are global and frozen once they have runs | Comparable across universes; old results and the access log stay meaningful. |
| Test lockbox: blocked unless `--unlock-test`, clean tree required | Out-of-sample protected by construction. |
| Warm-up declared by the strategy from its params | Warm-up follows the parameters; it can't be forgotten in the spec. |
| `TargetPosition` carries execution style and stop-loss / take-profit | Real resting orders; v1 emulated stops at the bar close. |
| Adapter reconciles by cancel-replace | One explicit rule for in-flight orders. |
| Risk guards live in the adapter, configured per run | Reusable across strategies; strategies stay signal + sizing. |
| Strategy parts: inputs, clock, signal, sizing, risk | Confirmed structure. |
| Declared inputs drive fills | Bar strategies never load L2; L2 strategies fill against the book. |
| Plain-Python strategies, decoupling level A | Testable without the engine, and live-ready. Nautilus data types stay usable, because converting every L2 event would be too slow. |
| Intents (target position / quotes), not orders | Removes shadow position state; market making fits without an escape hatch. |
| Strategies referenced by import path | No registry to maintain or silently collide. |
| Venue = nautilus built-ins + asset-class carry modules | Nautilus covers fees, fills, latency, margin and liquidation. Carry (funding, borrow, …) is the gap, filled per asset class. |
| Asset classes and data sources are plug-ins | The core stays general; the first use case (crypto perps) lives on its own pages. |
| High-level `BacktestNode` with streaming | Config-driven, and streams natively, which is essential for L2 memory safety. |
| One isolated process per run, parallel batches | A crash or out-of-memory kills one run, not the program. |
| run_id is a UUIDv7, plus spec hash, framework and strategy git SHAs (with dirty flags) and data fingerprint | Unique, time-sortable ids; strategies live outside the framework repo, so one SHA isn't enough. |
| Seed in the run spec with a fixed default | Random fill models stay reproducible. |
| One strategy per run | Keeps things simple. Multi-strategy accounts are deferred. |
| `core` leaf module for shared types | Modules exchange RunSpec, RunOutput and intents without depending on each other; the dependency graph stays one-way. |
| Venue profile names the venue and asset class; resolve maps symbols to `InstrumentId` | One place decides the asset class; mismatched instruments fail at resolve. |
| Runner imports strategies for metadata only | Parameter validation and warm-up need it; strategy code only runs in the child process. |
| Engine writes through an output sink; runner commits staging on success | Streaming output without the engine knowing about storage, and failed runs never leave partial results. |
| Fresh process per run, never a reused worker | The cgroup memory cap applies per process, and no nautilus global state leaks between runs. |
| Splits frozen by access-log entries, not by stored runs | Runs can be deleted; the log can't. |
| A new split's test window may not overlap already-seen data | Otherwise a new split could reuse seen data as its "untouched" test. |
| Strategy pipeline: strategy → sizing → risk guards → reconciler → adapter | Only the thin adapter touches nautilus; all trading logic is pure and unit-testable. Avoids v1's god object. |
| Result identity = spec hash + framework SHA + strategy SHA + data fingerprint | The spec hash says what was asked; the rest says what actually ran. |
| Equity valued at the asset class's valuation price | Mark-to-market needs one defined price; for perps that's the mark price. |

## Analysis

| Decision | Why |
|---|---|
| Mark-to-market equity from a separate sampler Actor, 1h by default, configurable | Realized-PnL-only metrics hide drawdowns; L2 strategies need a finer grid. |
| Annualization from the asset class's calendar | v1 hard-coded 252 days for a 24/7 market. |
| QuantStats-style tearsheets, on demand | The preferred report format; avoids piles of HTML from batches. |
| Pure `metrics` module shared by runner and analysis | Headline metrics in the index without the runner depending on analysis. |
| Benchmark is strategy metadata, not in the run spec | It doesn't change the backtest, so it mustn't change the hash. |
| Optional, per-strategy benchmarks | A single forced benchmark misleads for market-neutral strategies. |
| `results` module owns the store and the access log; the RunOutput schema lives in `core` | Runner writes, analysis reads; engine returns RunOutput without depending on results. |
| `ResultStore` interface; parquet + DuckDB by default | The backend can be swapped later; DuckDB queries the parquet directly. |
| Parent process writes the index | DuckDB allows a single writer. |
| Failed runs not stored; any run deletable | Keeps the store simple. |
| Append-only access log, includes failed attempts, survives deletion | Deleting runs must not erase out-of-sample history. |
| Notebook loaders refuse any split's test dates unless unlocked, and log access | The lockbox covers research too, even when no split is given. |
| Asset classes run separately, one settlement currency per account | Avoids FX conversion and mixed trading calendars. |

## Project

| Decision | Why |
|---|---|
| Docs in this wiki, not in the repo | Docs kept in the repo drifted from the code in v1. |
| Woodpecker CI with the GitHub forge | Preference; not GitHub Actions. |
| Lint, type checking, golden-run tests from day one | v1 had none of them. |

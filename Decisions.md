# Decisions

Each decision with its reason. Newest decisions go at the bottom of their section.

## Structure

| Decision | Why |
|---|---|
| Six modules, one per thing owned: data, spec, strategy, run, results, cli | The earlier 13-module layout split by step, which needed a `core` module and a separate `metrics` module just to break dependency cycles, and scattered "what is a run" across spec, runner and engine. A module is a package of small files; no class does more than one step, which is what prevents v1's god object. |
| No shared-types module; each type lives with its owner | `RunSpec` in spec, `RunOutput` and the output sink in results, intents in strategy, plug-in interfaces in `sources/base.py` and `assets/base.py`. With fewer modules the graph stays one-way without a leaf module for types. |

## Data

| Decision | Why |
|---|---|
| Pluggable source adapters; Bybit is the first | The core must not depend on any one exchange. Source-specific decisions live on the source's page, e.g. [[Source Bybit]]. |
| Separate `download` and `ingest` parts of `data`, which never import each other | Network and parsing fail differently. Raw files make ingestion offline and repeatable. |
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
| The engine is a function, `run.execute`, not a module; `run.batch` orchestrates | `execute` stays testable in-process without a module boundary; pre-flight, processes and commit sit next to it in one module. |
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
| Venue profile names the venue and asset class; resolve maps symbols to `InstrumentId` | One place decides the asset class; mismatched instruments fail at resolve. |
| Resolving lives in spec; spec imports strategies for metadata only | Parse, expand, resolve and hash were split between spec and runner. Parameter validation and warm-up need the metadata; strategy code only runs in the child process. |
| `run.execute` writes through an output sink interface; `run.batch` commits staging on success | Streaming output without the engine knowing about storage, and failed runs never leave partial results. |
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
| Store, metrics and reports are one `results` module | Metrics were a separate module only so the runner could avoid depending on analysis. Inside one module the problem disappears; metrics stay pure functions. |
| Benchmark is strategy metadata, not in the run spec | It doesn't change the backtest, so it mustn't change the hash. |
| Optional, per-strategy benchmarks | A single forced benchmark misleads for market-neutral strategies. |
| `results` owns RunOutput and the output sink interface | `run` already depends on `results` to commit, so no shared-types module is needed. |
| `ResultStore` interface; parquet + DuckDB by default | The backend can be swapped later; DuckDB queries the parquet directly. |
| Parent process writes the index | DuckDB allows a single writer. |
| Failed runs not stored; any run deletable | Keeps the store simple. |
| Append-only access log, includes failed attempts, survives deletion | Deleting runs must not erase out-of-sample history. |
| Access log owned by `spec`, in its own append-only file | It sits with the splits and lockbox rules it enforces, avoids a data ↔ results cycle (loaders log reads, benchmarks read data), doesn't depend on the store's backend, and lets a notebook and a batch append at the same time. |
| Notebook loaders refuse any split's test dates unless unlocked, and log access | The lockbox covers research too, even when no split is given. |
| Asset classes run separately, one settlement currency per account | Avoids FX conversion and mixed trading calendars. |

## Project

| Decision | Why |
|---|---|
| Docs in this wiki, not in the repo | Docs kept in the repo drifted from the code in v1. |
| Woodpecker CI with the GitHub forge | Preference; not GitHub Actions. |
| Lint, type checking, golden-run tests from day one | v1 had none of them. |

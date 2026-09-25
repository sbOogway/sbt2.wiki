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

## Backtesting

| Decision | Why |
|---|---|
| nautilus_trader 1.231.0, pinned | Latest stable release; 2.0 was still a release candidate. |
| Three segments (train / validation / test), each run separately | Comparable metrics, and no leakage through carried-over positions or equity. |
| Segments are fixed dates in versioned config | v1's fractional split moved whenever more data was downloaded. |
| Segment handling lives in the engine | Only the engine needs it. A separate module was overkill. |
| Plain-Python strategies, decoupling level A | Testable without the engine, and live-ready. Nautilus data types stay usable, because converting every L2 event would be too slow. |
| Intents (target position / quotes), not orders | Removes shadow position state; market making fits without an escape hatch. |
| Strategies referenced by import path | No registry to maintain or silently collide. |
| Venue = nautilus built-ins + asset-class carry modules | Nautilus covers fees, fills, latency, margin and liquidation. Carry (funding, borrow, …) is the gap, filled per asset class. |
| Asset classes and data sources are plug-ins | The core stays general; the first use case (crypto perps) lives on its own pages. |
| High-level `BacktestNode` with streaming | Config-driven, and streams natively, which is essential for L2 memory safety. |
| One isolated process per run, parallel batches | A crash or out-of-memory kills one run, not the program. |
| run_id is a UUIDv7, plus spec hash, git SHA and data fingerprint | Unique, time-sortable ids, and every result is reproducible. |
| Seed in the run spec with a fixed default | Random fill models stay reproducible. |
| One strategy per run | Keeps things simple. Multi-strategy accounts are deferred. |

## Analysis

| Decision | Why |
|---|---|
| Hourly mark-to-market equity | Realized-PnL-only metrics hide drawdowns. |
| Annualization from the asset class's calendar | v1 hard-coded 252 days for a 24/7 market. |
| QuantStats-style tearsheets, on demand | The preferred report format; avoids piles of HTML from batches. |
| Optional, per-strategy benchmarks | A single forced benchmark misleads for market-neutral strategies. |
| `ResultStore` interface; parquet + DuckDB by default | The backend can be swapped later; DuckDB queries the parquet directly. |
| Parent process writes the index | DuckDB allows a single writer. |
| Failed runs not stored; any run deletable | Keeps the store simple. |
| Asset classes run separately, one settlement currency per account | Avoids FX conversion and mixed trading calendars. |

## Project

| Decision | Why |
|---|---|
| Docs in this wiki, not in the repo | Docs kept in the repo drifted from the code in v1. |
| Woodpecker CI with the GitHub forge | Preference; not GitHub Actions. |
| Lint, type checking, golden-run tests from day one | v1 had none of them. |

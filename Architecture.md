# Architecture

Diagrams of everything on this page: [[C4 model]].

## Modules

**One module per thing it owns**: a piece of state or a set of files on disk, not one module per step. A module is a package of small files, and no class in it does more than one step. That, not the number of modules, is what keeps v1's god object from coming back.

| Module | Owns | Inside |
|---|---|---|
| [[Data]] | raw files, the catalog | `download` (network → raw), `ingest` (raw → catalog, the only catalog writer), `catalog` (coverage and fingerprints from nautilus's catalog, notebook loaders) |
| [[Spec]] | what to run and on which dates | parse and expand spec files, **resolve and hash**, splits, venue profiles |
| [[Strategy]] | the strategy base | the thin base over nautilus's `Strategy` (metadata, bar subscriptions, warm-up gate), strategy loading and parameter resolution, sizing helpers and risk guards |
| [[Run]] | executing backtests | pre-flight checks, `execute` (one backtest in-process: the engine), `batch` (fresh processes, memory caps) |
| [[Results]] | stored runs | `RunOutput` and the output sink, the `ResultStore` interface and backend, metrics, reports and benchmarks |
| [[CLI]] | nothing | thin commands over the above |

The engine is **a function, not a module**: `run.execute(resolved_spec, sink)` runs one backtest in the current process, which is all tests need. `run.batch(...)` wraps it in fresh processes.

## Plug-ins

The core never names a specific exchange or asset class. Two plug-in points carry everything specific:
- **[[Data sources]]** (`sources/*`): how to fetch and parse one source's raw data, and its known data gaps.
- **[[Asset classes]]** (`assets/*`): one profile per nautilus `AssetClass` + `InstrumentClass` pair: instrument type, calendar, annualization, carry (nautilus-native, or a custom module for a gap), margin defaults, valuation price, buy-and-hold convention.

Each plug-in point defines its interface in its own package (`sources/base.py`, `assets/base.py`). Plug-ins depend only on nautilus. Modules that need one look it up from the resolved run spec (a source by name, an asset profile by its nautilus classes), never by importing a specific plug-in.

## Data flow

```
 data sources ──► data: download ──► data/raw ──► ingest ──► data/catalog
                                                                   │
 spec file ──► spec: parse · expand · resolve · hash              │
                          │                                        │
                          ▼                                        ▼
                  run: pre-flight (coverage, types)  ◄──── data: catalog reads
                          │  one fresh process per run
                          ▼
                  run: execute ◄── strategy (nautilus Strategy on the sbt2 base)
                          │   ◄── venue profile (nautilus settles carry)
                          ▼
             results: output sink ──► runs/{run_id}/ ──► summary written last
                                                                        │
                                                                        ▼
                                                     results: metrics, reports, benchmarks
```

## Dependency rules

Dependencies point one way only:

```
sources/*, assets/*, strategy ─► nautilus only
strategies/*  ─► strategy (the strategy base), nautilus
spec    ─► strategy (metadata only), assets
data    ─► sources, assets
results ─► spec, data, assets             (resolved spec type, benchmark prices, annualization)
run     ─► spec, data, strategy, results, assets
cli     ─► everything
```

- Each type lives with the module that owns it: `RunSpec` in [[Spec]], `RunOutput` and the output sink in [[Results]], the strategy base in [[Strategy]]. There is no shared-types module.
- `spec` imports strategies **only for metadata**: parameter schema, defaults, warm-up. Strategies run only inside `run.execute`, in a child process.
- `download` and `ingest` never import each other. They share only each source adapter's conventions: URLs, raw paths and the instrument-id format.
- `ingest` is the only writer to the catalog. Everyone else reads through `data`.
- `run.execute` knows nothing about processes, the CLI or where the sink writes.
- Strategies use nautilus directly, but never reach the engine or the node; they see only what a nautilus `Strategy` sees.
- Concrete strategies live in this repo, in `strategies/`, next to the framework package. The framework reaches them only through the import path in a run spec, never by importing one directly. From M8 they live in the user's own package instead (see [[Library]]).

## Default on-disk layout

```
data/
├── raw/          downloads, one folder per source, the source's own file names kept
├── catalog/      nautilus ParquetDataCatalog
└── results/      default ResultStore backend
    ├── runs/{run_id}/           one folder per run, written by the sink when the run ends: equity, fills, positions, carry ledger, [orders] as parquet + the resolved run spec + summary.parquet (written last)
    └── index                    DuckDB view over runs/*/summary.parquet; nothing writes to it
```

Config that defines backtests (splits, venue profiles, per-source known gaps) is versioned in the repo, as are the run settings (memory budget, per-run cap, chunk sizes). All paths are configurable. `data/` is never committed.

From M8, built-in config ships inside the package, and data and results live under one configurable root (`SBT2_HOME`). See [[Library]].

## Key concepts

Full list of terms: [[Glossary]].

- **Run spec**: one backtest as written: strategy, parameters, instruments, split and segment, venue profile, capital, seed, equity interval. A spec *file* may contain lists and expands into many run specs.
- **Resolved run spec**: the run spec with every name replaced by its contents: instrument ids, asset profile, split dates, venue profile values, parameters with defaults filled in, warm-up. **This is what gets hashed**, so the same hash always means the same backtest *request*.
- **Result identity**: `(spec hash, git SHA, data fingerprint)`. Two runs are the same result only if all three match.
- **RunOutput**: the raw facts a run produced: equity series, fills, positions, carry ledger and status, plus provenance.
- **run_id**: a UUIDv7, unique per execution. Rerunning the same spec gives the same spec hash and a new run_id.
- **Segment**: train, validation or test. See [[Spec]].

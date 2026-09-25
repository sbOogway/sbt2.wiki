# Architecture

## Modules

| Module | Responsibility |
|---|---|
| [[Core]] | Shared types only: run specs, RunOutput, intents, errors. Depends on nothing of ours. |
| [[Download]] | Network in, raw files out. Source adapters fetch trades, L2, instrument specs and any carry or reference data. No parsing. See [[Data sources]]. |
| [[Ingest]] | Raw files in, nautilus catalog + manifest out. No network. The only catalog writer. |
| [[Data]] | The read side of the catalog: coverage, row counts, data fingerprints, notebook loaders. |
| [[Spec]] | Parses and expands spec files into run specs. Pure, no resolving. |
| [[Strategy]] | Plain-Python strategy core, the pure pieces between it and the venue (sizing, risk guards, reconciler), and the one thin nautilus adapter. |
| [[Venue]] | Simulated-exchange profiles over nautilus's models, plus the asset class's carry module. |
| [[Engine]] | Runs **one** backtest in-process: resolved run spec in, RunOutput out, written through an output sink. Knows nothing of processes or storage. |
| [[Runner]] | Orchestration: resolves specs, enforces the lockbox, pre-flight checks, one fresh process per run, commits results. |
| [[Results]] | The `ResultStore` interface and backend, and the out-of-sample access log. |
| [[Metrics]] | Pure metric formulas over equity, fills and positions. No I/O. |
| [[Analysis]] | Benchmarks, comparisons and reports. Reads from results; never runs backtests. |
| [[CLI]] | Thin command layer over everything above. |

A `research` module (optimizer, walk-forward) will be added when those land. See [[Deferred]].

## Plug-ins

The core never names a specific exchange or asset class. Two plug-in points carry everything specific:
- **[[Data sources]]** (`sources/*`): how to fetch and parse one source's raw data, and its known data gaps.
- **[[Asset classes]]** (`assets/*`): instrument type, calendar, annualization, carry module, margin defaults, valuation price, buy-and-hold convention.

Plug-ins depend only on [[Core]] and nautilus. Modules that need one get it by name from the resolved run spec, never by importing a specific plug-in.

## Data flow

```
 data sources ──► download ──► data/raw
                                   │
                                   ▼
                                ingest ──► data/catalog + manifest
                                                 │
                                               data  (coverage, row counts, fingerprint, loaders)
                                                 │
 spec file ──► spec ──► run specs ──► runner ◄───┘
                                        │  resolve · lockbox · pre-flight
                                        │  one fresh process per run
                                        ▼
                                      engine ◄── strategy (plain Python + adapter)
                                        │    ◄── venue profile (+ carry module)
                                        ▼
                             output sink (staging) ──► commit on success ──► results (store + access log)
                                                                                 │
                                                                                 ▼
                                                                analysis + metrics ──► tearsheets / comparisons
```

## Dependency rules

Dependencies point one way only:

```
core                 ─► nothing of ours
sources/*, assets/*  ─► core                               (plug-ins)
spec, data, results, strategy, metrics ─► core
download ─► sources
ingest   ─► sources, assets
venue    ─► assets
engine   ─► strategy, venue, data, core
analysis ─► results, data, assets, metrics
runner   ─► spec, engine, results, data, strategy (metadata only), assets, metrics
cli      ─► runner, analysis, results, data, download, ingest
```

- Shared types live in [[Core]], so no module has to import another just for a type (the engine returns a `RunOutput` without depending on `results`).
- The runner imports strategies **only for metadata**: parameter schema, defaults and warm-up. Strategies run only inside the engine's child process.
- Headline metrics in the results index come from [[Metrics]], so the runner never depends on `analysis`.
- `download` and `ingest` are independent of each other. They share only each source adapter's conventions: URLs, raw paths and the instrument-id format.
- `ingest` is the only writer to the catalog. Everyone else reads through `data`.
- The engine knows nothing about data sources, processes, the CLI or storage.
- Strategy code never imports the engine or the order API.

## Default on-disk layout

```
data/
├── raw/        downloads, one folder per source, the source's own file names kept
├── catalog/    nautilus ParquetDataCatalog + ingest manifest
└── results/
    ├── runs/.staging/{run_id}/  output being written by a running engine
    ├── runs/{run_id}/           committed runs: equity, fills, positions, carry ledger, [orders] as parquet + the resolved run spec
    └── index                    DuckDB: one row per run, plus the append-only access log
```

Config that defines backtests (splits, venue profiles, per-source known gaps) is versioned in the repo. All paths are configurable. `data/` is never committed.

## Key concepts

Full list of terms: [[Glossary]].

- **Run spec**: one backtest as written: strategy, parameters, instruments, split and segment, venue profile, capital, seed, equity interval. A spec *file* may contain lists and expands into many run specs.
- **Resolved run spec**: the run spec with every name replaced by its contents: instrument ids, asset class, split dates, venue profile values, parameters with defaults filled in, warm-up. **This is what gets hashed**, so the same hash always means the same backtest *request*.
- **Result identity**: `(spec hash, framework SHA, strategy SHA, data fingerprint)`. Two runs are the same result only if all four match. The spec hash alone doesn't say which code or data ran.
- **RunOutput**: the raw facts a run produced: equity series, fills, positions, carry ledger and status, plus provenance.
- **run_id**: a UUIDv7, unique per execution. Rerunning the same spec gives the same spec hash and a new run_id.
- **Segment**: train, validation or test. See [[Runner]].
- **Intent**: what a strategy wants (a target position, target quotes, or flatten), as opposed to an order. See [[Strategy]].

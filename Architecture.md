# Architecture

## Modules

| Module | Responsibility |
|---|---|
| [[Download]] | Network in, raw files out. Source adapters fetch trades, L2, instrument specs and any carry or reference data. No parsing. See [[Data sources]]. |
| [[Ingest]] | Raw files in, nautilus catalog + manifest out. No network. The only catalog writer. |
| [[Data]] | The read side of the catalog: coverage, row counts, data fingerprints, notebook loaders. |
| [[Spec]] | Parses and expands spec files into run specs. Pure, no resolving. |
| [[Strategy]] | Plain-Python strategy core, plus the one nautilus adapter that hosts it. |
| [[Venue]] | Simulated-exchange profiles over nautilus's models, plus the asset class's carry module. |
| [[Engine]] | Runs **one** backtest in-process: resolved run spec in, RunOutput out. Knows nothing of processes or storage. |
| [[Runner]] | Orchestration: resolves specs, enforces the lockbox, pre-flight checks, isolated parallel processes, writes results. |
| [[Results]] | The RunOutput schema, the `ResultStore` interface and backend, and the out-of-sample access log. |
| [[Analysis]] | Metrics, benchmarks and reports. Reads from results; never runs backtests. |
| [[Research]] | Research tools. The optimizer and walk-forward will live here later. |
| [[CLI]] | Thin command layer over everything above. |

## Plug-ins

The core never names a specific exchange or asset class. Two plug-in points carry everything specific:
- **[[Data sources]]**: how to fetch and parse one source's raw data.
- **[[Asset classes]]**: instrument type, calendar, annualization, carry module, margin defaults, default benchmark.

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
                                        │  one isolated process per run
                                        ▼
                                      engine ◄── strategy (plain Python + adapter)
                                        │    ◄── venue profile (+ carry module)
                                        ▼
                                    RunOutput ──► results (store + access log)
                                                     │
                                                     ▼
                                                  analysis ──► tearsheets / comparisons
```

## Dependency rules

Dependencies point one way only:

```
cli      ─► runner, analysis, results, data, download, ingest, research
runner   ─► spec, engine, results, data
engine   ─► strategy, venue, data
analysis ─► results, data          (benchmarks need prices)
research ─► data                   (─► runner later, for the optimizer)
strategy, venue, spec, data, results ─► nothing of ours
```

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
    ├── runs/{run_id}/   equity, fills, positions, carry ledger, [orders] as parquet + the resolved run spec
    └── index            DuckDB: one row per run, plus the append-only access log
```

Config that defines backtests (splits, venue profiles) is versioned in the repo. All paths are configurable. `data/` is never committed.

## Key concepts

Full list of terms: [[Glossary]].

- **Run spec**: one backtest as written: strategy, parameters, instruments, split and segment, venue profile, capital, seed. A spec *file* may contain lists and expands into many run specs.
- **Resolved run spec**: the run spec with every name replaced by its contents: split dates, venue profile values, parameters with defaults filled in, warm-up. **This is what gets hashed**, so the same hash always means the same backtest.
- **RunOutput**: the raw facts a run produced: equity series, fills, positions, carry ledger and status, plus provenance.
- **run_id**: a UUIDv7, unique per execution. Rerunning the same spec gives the same spec hash and a new run_id.
- **Segment**: train, validation or test. See [[Runner]].
- **Intent**: what a strategy wants (a target position, target quotes, or flatten), as opposed to an order. See [[Strategy]].

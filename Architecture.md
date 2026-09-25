# Architecture

## Modules

| Module | Responsibility |
|---|---|
| [[Download]] | Network in, raw files out. Source adapters fetch trades, L2, instrument specs and any carry or reference data. No parsing. See [[Data sources]]. |
| [[Ingest]] | Raw files in, nautilus catalog out. No network. |
| [[Spec]] | Reads, validates and expands run spec files into concrete run specs. |
| [[Strategy]] | Plain-Python strategy core, plus the one nautilus adapter that hosts it. |
| [[Venue]] | Simulated-exchange profiles over nautilus's models, plus the asset class's carry module. |
| [[Engine]] | Turns a run spec into a RunOutput: resolves segments, pre-flight checks, isolated parallel execution. |
| [[Analysis]] | Metrics, benchmarks, tearsheets, and the results store. |
| [[Research]] | Notebook helpers. The optimizer and walk-forward will live here later. |
| [[CLI]] | Thin command layer over everything above. |

## Plug-ins

The core never names a specific exchange or asset class. Two plug-in points carry everything specific:
- **[[Data sources]]**: how to fetch and parse one source's raw data.
- **[[Asset classes]]**: instrument type, calendar, annualization, carry module, margin defaults, default benchmark.

## Data flow

```
 data sources     ──► download ──► data/raw
                                        │
                                        ▼
                                     ingest ──► data/catalog (nautilus ParquetDataCatalog)
                                                     │  streamed in chunks
 spec file ──► spec ──► run specs                    ▼
                           └──────────────────►  engine ◄── strategy (plain Python + adapter)
                                                   │    ◄── venue profile (+ carry module)
                                                   ▼
                                               RunOutput ──► analysis ──► data/results
                                                                  └──► tearsheets / comparisons
```

## Dependency rules

Dependencies point one way only:

```
cli      ─► spec, engine, analysis, research, download, ingest
engine   ─► spec, strategy, venue        (reads the catalog)
analysis ─► RunOutput / results store
strategy, venue, spec ─► nothing of ours
```

- `download` and `ingest` are independent of each other. They share only each source adapter's conventions: URLs, raw paths and the instrument-id format.
- `ingest` is the only writer to the catalog, and `engine` only reads it.
- The engine knows nothing about data sources or raw files, the CLI or storage.
- Strategy code never imports the engine or the order API.

## Default on-disk layout

```
data/
├── raw/        downloads, one folder per source, the source's own file names kept
├── catalog/    nautilus ParquetDataCatalog
└── results/
    ├── runs/{run_id}/   equity, fills, positions, [orders] as parquet + the run spec
    └── index            DuckDB index, one row per run
```

All paths are configurable. `data/` is never committed.

## Key concepts

- **Run spec**: the complete, results-free description of one backtest: strategy, parameters, instruments, split and segment, venue profile, capital, seed. The same run spec always means the same backtest, so it has a hash. A spec *file* may contain lists and expands into many run specs.
- **RunOutput**: the raw facts a run produced: equity series, fills, positions and status, plus provenance.
- **run_id**: a UUIDv7, unique per execution. Rerunning the same spec gives the same spec hash and a new run_id.
- **Segment**: train, validation or test. See [[Engine]].
- **Intent**: what a strategy wants (a target position, target quotes, or flatten), as opposed to an order. See [[Strategy]].

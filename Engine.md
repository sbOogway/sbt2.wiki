# Engine

**The one place that runs a backtest.** Run spec in, RunOutput out. It's the only module that assembles nautilus.

## Steps

1. **Resolve the segment.** The segment becomes `[start − warm-up, end]` (see below).
2. **Check data coverage.** Every instrument must have every declared data type on every trading day of the asset class's calendar in that window. If not, the run fails *before* starting, with a clear message.
3. **Memory pre-flight.** Estimate peak memory from catalog row counts, refuse the run if it's over budget, and choose the streaming chunk size.
4. **Build the nautilus config.** Nautilus's high-level `BacktestNode`: venue profile + the asset class's carry module, catalog data configs for the declared data only, and the adapter wrapping the strategy.
5. **Run in an isolated process** with a hard memory cap (a cgroup `MemoryMax`) and data streamed in chunks.
6. **Collect raw output** (equity snapshots, fills, positions, optionally orders) and write it to disk. No metrics are computed here.

## Segments (in-sample / out-of-sample)

Splits are **fixed calendar dates**, never fractions of the loaded data, and are defined in versioned config:

```toml
[split.main_v1]
train      = ["2024-01-01", "2025-06-30"]
embargo    = "7d"                          # gap: nothing trades, nothing fits
validation = ["2025-07-08", "2025-12-31"]
test       = ["2026-01-01", "2026-06-30"]  # lockbox
```

- **Three segments, each run separately.** Each starts flat with fresh capital.
- **Data outside the segment is never streamed**, so leakage is impossible by construction.
- **Warm-up** is a duration. Data is streamed from before the segment start, and orders are blocked until the start.
- Metrics cover only the segment's own dates.

## Memory safety

L2 data is **never** bulk-loaded; it's always streamed from the catalog. Bounds, from outermost to innermost:
- the pre-flight budget refuses runs that won't fit;
- a per-run process cap contains any overrun: only that run dies, and it's reported as out of memory;
- streaming bounds the input;
- strategy state is bounded, and results are written to disk rather than held in memory.

## Parallel batches

A batch is any list of run specs: segments, parameters, symbols or strategies. Runs execute in parallel, one isolated process each, with **concurrency bounded by the memory budget**. Each run writes only its own folder; the parent process writes the results index.

## Provenance

Every run records:
- **run_id**: a UUIDv7, unique per execution and time-sortable
- **spec hash**: identifies what was run
- **git SHA** of the code, and a **data fingerprint** of the catalog data used
- the base currency, the seed and the universe of instruments

## Errors

Typed errors: missing data, over budget, out of memory, strategy error. The engine never returns half-filled results and never prints; it logs.

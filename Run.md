# Run

**Executing backtests.** Takes resolved run specs from [[Spec]], checks them, runs each one in a fresh process and records it in [[Results]]. The only module that assembles nautilus.

Three parts:

| Part | Job |
|---|---|
| `preflight` | Coverage and instrument checks, before anything starts. |
| `execute` | **One backtest, in the current process** (the engine). Resolved spec + output sink in. Knows nothing of processes, batches or storage. |
| `batch` | Fresh processes, memory caps, parallelism. |

Tests call `execute` directly with a temp-folder sink; the CLI calls `batch`.

## preflight

1. **Coverage check** via [[Data]], answered by nautilus's catalog from its file names: every instrument must have every declared data type on every trading day of the asset class's calendar in `[start − warm-up, end)`. Days on the source's **known-gaps list** (see [[Data sources]]) are allowed and recorded in provenance. Any other missing day fails the run *before* it starts, with a clear message.
2. **Instrument check:** every instrument's type must match the run's asset class.

There is no memory estimate. The per-run cap in `batch` is the only memory guard; see *Memory safety* below.

## execute

1. **Take the `BacktestRunConfig`** from the resolved spec (see [[Spec]]). It already holds the venue, the asset class's carry module, data configs for the strategy's **declared inputs only** over `[segment start − warm-up, segment end)`, the adapter hosting the strategy pipeline (see [[Strategy]]), the equity sampler and the risk engine config. `execute` adds only the machine settings: catalog path and `chunk_size`.
2. **Run** it with nautilus's high-level `BacktestNode`, streaming data from the catalog in chunks.
3. **Write the output through the sink.** Equity samples and carry-ledger rows go to the sink as they're produced. At the end, nautilus's own reports (`generate_fills_report`, `generate_positions_report`, `generate_account_report`, and optionally `generate_orders_report`) go to the sink, then finalize. No metrics are computed here. The sink interface lives in [[Results]]; `execute` never knows where it writes.

### Rules

- **Declared inputs drive fills.** The venue's book type follows what the strategy declared: a bar-only strategy fills on bars, a strategy that declares L2 fills against the book. L2 is never loaded for a strategy that didn't ask for it.
- **Warm-up:** data is streamed from before the segment start and orders are blocked until the start. The duration comes from the strategy.
- **Data outside the resolved window is never streamed.**

### Equity sampler

A small nautilus Actor, separate from the strategy adapter, that reads **mark-to-market equity** (balance plus unrealized PnL) from the nautilus portfolio at a fixed interval. The interval is part of the run spec: **1h by default**, finer for strategies like L2 market making.

- Open positions are valued by **nautilus's portfolio** at the asset class's **valuation price**. For mark price (perps) the asset class sets `PortfolioConfig(use_mark_prices=True)`, so the sampler does no valuation itself (see [[Asset classes]]).
- Nautilus's `PortfolioConfig.snapshot_interval_ms` emits these snapshots natively, but in 1.231 only the Rust runtime honours it; the Python `BacktestEngine` ignores it. Once it works in Python, the sampler is dropped.
- The grid is aligned to the segment start. Nothing is sampled during warm-up.

### Memory safety

L2 data is **never** bulk-loaded; it's always streamed from the catalog. Streaming bounds the input, strategy state is bounded, and equity and carry go to the sink as they're produced. Fills, positions and orders are held by nautilus's cache anyway and are taken from its reports at the end. The outer bound is `batch`'s per-process cap: a run that exceeds it is killed, and the program crashes like on any other failure.

The streaming **chunk size** is fixed per data type in the run settings (see below), not estimated per run.

## batch

1. **preflight** for every run.
2. **Execute** each run in a **fresh process** (never a reused pool worker) with a hard memory cap (a cgroup `MemoryMax`, e.g. via `systemd-run --user --scope`). A fresh process is needed for the cap to apply, and it guarantees no nautilus global state (such as its logging setup) leaks between runs. The child writes through a sink from the `ResultStore` straight into `runs/{run_id}/`.
3. **Finish.** The child's sink computes the headline metrics and writes the run's summary last (see [[Results]]); the run then shows in `sbt2 runs list`. The parent writes nothing to the store.
4. **On any failure, the program crashes.** If a run fails for any reason (strategy error, data error, out of memory), `batch` stops the other runs and exits with the error, naming the failed run and its folder. No retries, no cleanup. A failed run has no summary, so it doesn't show up in `sbt2 runs list`; its partial folder stays on disk for inspection until you delete it.

A batch is any list of run specs: segments, parameters, symbols or strategies. Runs execute in parallel, one fresh process each, at most **`memory.budget ÷ memory.per_run`** at a time. Each child writes only its own run folder.

### Run settings

Machine settings that never change results, so they're not in the run spec: `memory.budget` (total for a batch), `memory.per_run` (the cgroup cap of each child) and the chunk size per data type. They live in versioned config with sensible defaults.

## Provenance

Every run records:
- **run_id**: a UUIDv7, unique per execution and time-sortable
- **spec hash** of the resolved spec
- the **git SHA** of the repo (framework and strategies live in it together), with a dirty-tree flag
- a **data fingerprint** from the catalog files in the run's window and its instruments (see [[Data]]), plus any known-gap days it skipped
- the settlement currency, the seed and the universe of instruments

The **result identity** is `(spec hash, git SHA, data fingerprint)`. See [[Results]].

## Errors

Typed errors: missing data, instrument/asset-class mismatch, out of memory, strategy error, data error. On error `execute` stops and raises, and `batch` stops the whole program with that error. Nothing here prints; it logs.

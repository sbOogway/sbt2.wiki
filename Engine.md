# Engine

**Runs one backtest, in-process.** Resolved run spec and an output sink in, RunOutput out. It's the only module that assembles nautilus. It knows nothing about processes, batches, the lockbox or storage; the [[Runner]] handles those.

## Steps

1. **Build the nautilus config.** Nautilus's high-level `BacktestNode`:
   - the venue profile + the asset class's carry module,
   - catalog data configs for the strategy's **declared inputs only**, over `[segment start − warm-up, segment end)`,
   - the adapter hosting the strategy pipeline,
   - the equity sampler.
2. **Run**, with data streamed from the catalog in chunks.
3. **Write the RunOutput through the output sink** as it's produced. No metrics are computed here.

## Output sink

The runner passes in an **output sink** (interface in [[Core]]). The engine appends equity samples, fills, positions and carry-ledger rows to it during the run and finalizes it at the end. The engine never knows where the sink writes. The default sink writes parquet into a staging folder, which the runner commits only if the run succeeds.

## Rules

- **Declared inputs drive fills.** The venue's book type follows what the strategy declared: a bar-only strategy fills on bars, a strategy that declares L2 fills against the book. L2 is never loaded for a strategy that didn't ask for it.
- **Warm-up:** data is streamed from before the segment start and orders are blocked until the start. The duration comes from the strategy (see [[Strategy]]).
- **Data outside the resolved window is never streamed.**

## Equity sampler

A small nautilus Actor, separate from the strategy adapter, that records **mark-to-market equity** (balance plus unrealized PnL) at a fixed interval. The interval is part of the run spec: **1h by default**, finer for strategies like L2 market making.

- Open positions are valued at the asset class's **valuation price** (e.g. mark price for perps; see [[Asset classes]]).
- The grid is aligned to the segment start. Nothing is sampled during warm-up.

## Memory safety

L2 data is **never** bulk-loaded; it's always streamed from the catalog. Inside the engine:
- streaming bounds the input;
- strategy state is bounded;
- output goes to the sink as it's produced rather than being held for the whole run.

The outer bounds (pre-flight budget, per-process memory cap) are the [[Runner]]'s job.

## Errors

Typed errors: strategy error, data error. On error the engine stops and raises; the runner discards the staging output. The engine never prints; it logs.

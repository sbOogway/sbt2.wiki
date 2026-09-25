# Research

Tools for exploring ideas **before** writing a full event-driven strategy.

## Now

- **Catalog loaders for notebooks:** load trades, bars or book data for a symbol and date range as pandas DataFrames. Event-driven L2 backtests are slow, so signal ideas are cheaper to explore in pandas first.

## Later

See [[Deferred]].
- **Optimizer:** parameter search built on the engine's parallel batches.
- **Walk-forward:** a generator of rolling train/validation splits, reusing the engine's segment machinery.

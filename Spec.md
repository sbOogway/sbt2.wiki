# Spec

**Parses and expands run spec files.** Pure: it doesn't import strategies or read config. The [[Runner]] then **resolves** each run spec (instrument ids, asset class, split dates, venue profile values, parameter defaults, warm-up) and hashes the resolved form.

## Run spec

A run spec is **the complete description of one backtest: everything needed to run it, and nothing else.**

| Question | Example |
|---|---|
| Which strategy? | `strategies.orb:Orb` (an import path, not a registry name) |
| With which parameters? | `lookback = 20`, `stop_pct = 0.02` |
| On which instruments? | `BTCUSDT` (a symbol; the runner resolves it to a nautilus `InstrumentId` using the venue profile's venue) |
| Over which period? | split `main_v1`, segment `train` |
| On which simulated exchange? | venue profile `bybit_linear` |
| Capital, seed | `capital = 10000`, `seed = 42` |
| Equity sampling | `equity_interval = "1h"` (default) |

- The **resolved** run spec is hashed, so the same hash always means the same backtest, even if someone edits a split or a venue profile.
- It contains no results, output paths, report options or storage locations. Anything that doesn't change the backtest stays out, so it can't change the hash. The **benchmark** is therefore not in the run spec: it's strategy metadata, overridable when generating a report (see [[Analysis]]).
- The equity interval *is* in the run spec, because it changes the output.
- The **seed** has a fixed default, so random fill models stay reproducible.

## Spec files and batches

You write specs as TOML. A file may contain **lists**, and is then expanded into one concrete run spec per combination:

```toml
strategy = "strategies.orb:Orb"
symbols  = ["BTCUSDT", "ETHUSDT"]    # 2
split    = "main_v1"
segment  = "train"
venue    = "bybit_linear"
capital  = 10_000

[params]
lookback = [20, 50]                  # × 2 → 4 run specs
stop_pct = 0.02
```

## Validation

- At resolve time, unknown or mistyped strategy parameters fail **before** anything runs, with a message listing the valid ones.
- Strategies are referenced by import path, so there's no registry to maintain and names can't silently collide. v1 had a duplicate registry key that made one strategy unreachable.

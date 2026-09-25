# Spec

**What to run, and on which dates.** Spec turns a spec file into resolved, hashed run specs, and owns everything about out-of-sample discipline: splits, the lockbox rules and the access log. It never runs anything; [[Run]] does.

`spec.load(path, overrides) → list[ResolvedRunSpec]`: parse → expand → resolve → validate → hash.

## Run spec

A run spec is **the complete description of one backtest: everything needed to run it, and nothing else.**

| Question | Example |
|---|---|
| Which strategy? | `strategies.orb:Orb` (an import path, not a registry name) |
| With which parameters? | `lookback = 20`, `stop_pct = 0.02` |
| On which instruments? | `BTCUSDT` (a symbol; resolved to a nautilus `InstrumentId` using the venue profile's venue) |
| Over which period? | split `main_v1`, segment `train` |
| On which simulated exchange? | venue profile `bybit_linear` |
| Capital, seed | `capital = 10000`, `seed = 42` |
| Equity sampling | `equity_interval = "1h"` (default) |

- It contains no results, output paths, report options or storage locations. Anything that doesn't change the backtest stays out, so it can't change the hash. The **benchmark** is therefore not in the run spec: it's strategy metadata, overridable when generating a report (see [[Results]]).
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

## Resolve and hash

Resolving replaces every name with its contents:
- venue profile → its values, including the **venue** and the **asset class** it names;
- symbol + venue → nautilus `InstrumentId` (e.g. `BTCUSDT` on `BYBIT` → `BTCUSDT-LINEAR.BYBIT`);
- split name → dates;
- parameters → defaults filled in and validated against the strategy;
- warm-up → from the strategy's `warmup(params)`.

Spec imports the strategy here **for metadata only** (parameter schema, defaults, warm-up). The **resolved** run spec is hashed, so the same hash always means the same backtest, even if someone edits a split or a venue profile.

Unknown or mistyped strategy parameters fail **before** anything runs, with a message listing the valid ones. Strategies are referenced by import path, so there's no registry to maintain and names can't silently collide. v1 had a duplicate registry key that made one strategy unreachable.

## Venue profiles

A named venue profile in versioned config names the **venue** (e.g. `BYBIT`) and the **asset class** of the run, and selects nautilus built-ins:

| Concern | Nautilus built-in |
|---|---|
| Fees | `MakerTakerFeeModel` (rates from the instrument) or another fee model |
| Fills | One of nautilus's fill models (`OneTickSlippageFillModel`, `SizeAwareFillModel`, `ProbabilisticFillModel`, …). With L2 data, market orders walk the real book. |
| Latency | `LatencyModel` |
| Margin | `StandardMarginModel` / `LeveragedMarginModel`, or a cash account |
| Liquidation | venue config, where the asset class has it |
| Account | account type, settlement currency, netting or hedging, leverage, starting balance |

Spec resolves the profile into values; [[Run]] builds the nautilus venue from them. The asset class's **carry module** (e.g. funding) is added to the venue; see [[Asset classes]].

Rules carried over from v1's mistakes:
- Slippage is **never** folded into fees.
- Bar strategies fill on the next bar, never the same one.
- Instruments are real specs, never guessed.

## Splits and segments

Splits are **fixed calendar dates**, never fractions of the loaded data, and live in versioned config:

```toml
[split.main_v1]
train      = ["2024-01-01", "2025-07-01"]
validation = ["2025-07-08", "2026-01-01"]
test       = ["2026-01-01", "2026-07-01"]   # lockbox
embargo    = "7d"                           # minimum gap, checked
```

- **UTC, half-open `[start, end)`.**
- Every bound is written out. `embargo` is a **minimum gap** between train and validation; loading fails if the dates are closer than that. In the embargo nothing is traded or measured, so validation doesn't start on data that is nearly a copy of train's last days.
- Splits are **global**: plain dates, usable by any universe. An instrument without data in a split fails [[Run]]'s coverage check. Different needs get a different named split.
- **A split with access-log entries is frozen.** Editing its dates fails; make a new one (`main_v2`) instead. The rule looks at the access log, not at stored runs, because runs can be deleted and the log can't.
- **A new split's test window must be clean.** It may not overlap any date range that already appears in the access log (as validation or test, of any split), nor the train or validation window of any existing split. Otherwise a new split could quietly reuse data you've already seen as its "untouched" test.
- **Three segments, each run separately.** Each starts flat with fresh capital. Metrics cover only the segment's own dates.
- Warm-up may read data from before the segment (e.g. validation's warm-up reads the end of train). That's not leakage: nothing is traded, fitted or measured on it.

## Test lockbox

- A run on the **test** segment is **blocked** unless `--unlock-test` is passed.
- Test runs also require a **clean working tree** (framework and strategy code).
- Every validation or test attempt, **including failed ones**, goes into the access log.

## Out-of-sample access log

- An **append-only** file (`data/access_log`): one row for every attempt on validation or test, from runs and from notebook loaders, including failed attempts.
- It's kept apart from the results store, so it doesn't depend on the store's backend, **deleting a run never deletes its entries**, and a notebook and a running batch can append at the same time.
- Spec reads it to **freeze splits** and to reject new splits whose test window overlaps data already seen.

## Errors

Typed errors: unknown parameter, unknown split or venue profile, embargo too short, frozen split edited, unclean split, lockbox, dirty tree.

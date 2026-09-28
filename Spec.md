# Spec

**What to run, and on which dates.** Spec turns a spec file into resolved, hashed run specs, and owns the splits. It never runs anything; [[Run]] does.

`spec.load(path, overrides) → list[ResolvedRunSpec]`: parse → expand → resolve → validate → hash.

A resolved run spec **maps one-to-one onto a nautilus `BacktestRunConfig`**: nautilus's own constructor arguments kept as plain data, plus the few fields nautilus has no place for (split, segment, strategy import path). sbt2 has no config model of its own, and no dataclass that copies nautilus config fields; one function builds the nautilus configs from the resolved spec, and `run.execute` hands them to nautilus. The plain form exists because nautilus's config objects can't be hashed, compared or serialized (see below).

## Run spec

A run spec is **the complete description of one backtest: everything needed to run it, and nothing else.**

| Question | Example |
|---|---|
| Which strategy? | `strategies.orb:Orb` (an import path, not a registry name) |
| With which parameters? | `lookback = 20`, `stop_pct = 0.02` |
| On which instruments? | `BTCUSDT-LINEAR.BYBIT` (a full nautilus `InstrumentId`) |
| Over which period? | split `main_v1`, segment `train` |
| On which simulated exchange? | venue profile `bybit_linear` |
| Capital, seed | `capital = "10000 USDT"` (nautilus money, becomes the venue's `starting_balances`), `seed = 42` |
| Equity sampling | `equity_interval = "1h"` (default) |

- It contains no results, output paths, report options or storage locations. Anything that doesn't change the backtest stays out, so it can't change the hash. The **benchmark** is therefore not in the run spec: it's strategy metadata, overridable when generating a report (see [[Results]]).
- The equity interval *is* in the run spec, because it changes the output.
- The **seed** has a fixed default, so random fill models stay reproducible. It goes into the fill model's `random_seed`, the only place nautilus takes one; without a fill model it changes nothing, not even the hash.

## Spec files and batches

You write specs as TOML. A file may contain **lists**, and is then expanded into one concrete run spec per combination:

```toml
strategy = "strategies.orb:Orb"
instruments = ["BTCUSDT-LINEAR.BYBIT", "ETHUSDT-LINEAR.BYBIT"]    # 2
split    = "main_v1"
segment  = "train"
venue    = "bybit_linear"
capital  = "10000 USDT"

[params]
lookback = [20, 50]                  # × 2 → 4 run specs
stop_pct = 0.02
```

## Resolve and hash

Resolving replaces every name with its contents, using nautilus's own argument names:
- venue profile → a `BacktestVenueConfig`, plus the **asset profile** for the nautilus `asset_class` and `instrument_class` it names;
- instruments → nautilus `InstrumentId` with `InstrumentId.from_str`; spec files carry full ids because nautilus has no function that builds venue-specific ids from a bare symbol, and an instrument whose venue isn't the venue profile's `name` fails;
- split name → dates, which become the `BacktestRunConfig` `start` / `end`;
- warm-up → from the strategy's `warmup(params)`; the data configs' `start_time` is the segment start minus warm-up;
- declared inputs → one `BacktestDataConfig` per data type (bars → trades; the strategy base subscribes to the `INTERNAL` bar type built from each declared `BarSpecification`);
- equity interval → `PortfolioConfig.snapshot_interval_ms`, with `use_mark_prices` from the asset class (the asset profile's `portfolio_config`);
- parameters → defaults filled in and validated against the strategy by the strategy API's `resolve_params`, then placed in the strategy's `ImportableStrategyConfig`;
- risk guards → a `RiskEngineConfig` (see [[Strategy]]).

Spec imports the strategy here **for metadata only** (parameter schema, defaults, warm-up). The **resolved** run spec is hashed, so the same hash always means the same backtest, even if someone edits a split or a venue profile.

The hash is SHA-256 over the **resolved spec as canonical JSON** (sorted keys, enums by name, decimals as strings). Machine-only fields (catalog path, `chunk_size`) are never part of it. v2's config objects have no JSON form, can't be pickled, and two identical configs don't compare equal; `BacktestRunConfig.id` is a random UUID. So nautilus can't hash it for us.

Unknown or mistyped strategy parameters fail **before** anything runs, with a message listing the valid ones. Strategies are referenced by import path, so there's no registry to maintain and names can't silently collide. v1 had a duplicate registry key that made one strategy unreachable.

## Venue profiles

A named venue profile in versioned config is **`BacktestVenueConfig`'s own keyword arguments written in TOML**, plus two sbt2 keys naming the asset profile with nautilus's own enums: `asset_class` (e.g. `CRYPTOCURRENCY`) and `instrument_class` (e.g. `SWAP`). The keyword arguments go straight to the constructor: it already accepts enum names as strings (`oms_type = "NETTING"`), and it rejects bad values and unknown fields, so sbt2 has no venue schema, enum mapping or validation of its own. Only the two sbt2 keys are converted, with nautilus's `AssetClass.from_str` and `InstrumentClass.from_str`.

Some arguments take Python objects, not plain values: `fee_model`, `fill_model`, `latency_model`, `margin_model` and `modules`. v2 has no importable config for them, so the TOML names each one the way `ImportableStrategyConfig` names a strategy: an import path plus keyword arguments. There is no sbt2 registry of models.

```toml
[venue.bybit_linear]
name              = "BYBIT"
oms_type          = "NETTING"
account_type      = "MARGIN"
asset_class       = "CRYPTOCURRENCY"
instrument_class  = "SWAP"
fee_model         = { path = "nautilus_trader.execution:MakerTakerFeeModel", config = { maker_rate = "0.0002", taker_rate = "0.00055" } }
```

It selects nautilus built-ins:

| Concern | Nautilus built-in |
|---|---|
| Fees | `MakerTakerFeeModel` or another fee model. Required: v2 rejects a venue without an explicit fee model, even a zero-fee one. |
| Fills | One of nautilus's fill models (`OneTickSlippageFillModel`, `SizeAwareFillModel`, `ProbabilisticFillModel`, …). With L2 data, market orders walk the real book. |
| Latency | `LatencyModel` |
| Margin | `StandardMarginModel` / `LeveragedMarginModel`, or a cash account |
| Liquidation | venue config (`liquidation_enabled`, `liquidation_trigger_ratio`, `liquidation_cancel_open_orders`), where the asset class has it |
| Carry | perp funding is settled by the venue itself from streamed `FundingRateUpdate`s; `modules` holds a carry module only for an asset class nautilus doesn't cover |
| Account | account type, settlement currency, netting or hedging, leverage, starting balance |

Spec resolves the profile into the venue config; [[Run]] passes it straight to `BacktestNode`. See [[Asset classes]] for carry.

Rules carried over from v1's mistakes:
- Slippage is **never** folded into fees.
- Bar strategies fill on the trades after the bar closes, never inside the bar that produced the signal.
- Instruments are real specs, never guessed.

## Splits and segments

**Under review:** the [[Library]] design passes a `Splitter` (e.g. `Holdout`) to each backtest instead of naming a split from config. How the rules below carry over is an open question, to settle at the start of M3 (see [[Library#open-questions]]).

Splits are **fixed calendar dates**, never fractions of the loaded data, and live in versioned config:

```toml
[split.main_v1]
train      = ["2024-01-01", "2025-07-01"]
validation = ["2025-07-08", "2026-01-01"]
test       = ["2026-01-01", "2026-07-01"]
embargo    = "7d"                           # minimum gap, checked
```

- **UTC, half-open `[start, end)`.**
- Every bound is written out. `embargo` is a **minimum gap** between train and validation; loading fails if the dates are closer than that. In the embargo nothing is traded or measured, so validation doesn't start on data that is nearly a copy of train's last days.
- Splits are **global**: plain dates, usable by any universe. An instrument without data in a split fails [[Run]]'s coverage check. Different needs get a different named split.
- **Three segments, each run separately.** Each starts flat with fresh capital. Metrics cover only the segment's own dates.
- Warm-up may read data from before the segment (e.g. validation's warm-up reads the end of train). That's not leakage: nothing is traded, fitted or measured on it.

## Errors

Typed errors: unknown spec key (listing the valid ones), unknown parameter (the strategy API's `UnknownParameterError`), unknown split or venue profile, instrument on another venue, embargo too short.

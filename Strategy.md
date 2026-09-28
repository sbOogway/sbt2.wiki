# Strategy

## Core idea: a nautilus strategy on a thin sbt2 base

A strategy is a **nautilus `Strategy`**. It subclasses `sbt2.strategy.Strategy`, a thin base over nautilus's own class, and uses nautilus directly:
- `on_bar` and the other handlers;
- `order_factory` and `submit_order`, including brackets;
- `self.cache` and `self.portfolio` for real positions and equity;
- nautilus indicators and timers.

sbt2 only targets nautilus, so there is no plain-Python layer, intent type, reconciler or adapter between the strategy and the engine. An earlier design had one; it added a parallel vocabulary for what nautilus already provides (see [[Decisions]]).

The base adds only what the rest of sbt2 needs:

| Base provides | Why |
|---|---|
| `Params`: a dataclass whose fields are the parameter schema and defaults (default: `NoParams`) | [[Spec]] validates parameters and hashes them without running the strategy |
| `warmup(params)`: a classmethod returning a `timedelta` (default 0) | [[Spec]] streams data from `part start − warm-up` |
| `inputs(params)`: a classmethod returning nautilus `BarSpecification`s, e.g. `1-MINUTE-LAST` | [[Spec]] loads only the declared data |
| Subscriptions: `on_start` subscribes to `BarType(instrument, spec, INTERNAL)` for every instrument × declared spec, or on a candle run to its composite form `…-INTERNAL@1-MINUTE-EXTERNAL`. Nautilus delivers either under the standard type, which `bar_types()` returns | bars are aggregated at run time from trades or 1-minute candles, and the strategy's code is the same for both |
| `self.params`, `self.instrument_ids` | built from the run's config |
| **Warm-up gate**: `submit_order` and `submit_order_list` drop orders while `self.warming_up`, i.e. before the part's start | nothing is traded before the part; the strategy's logic and indicators still run during warm-up |

```python
class Crossover(Strategy[CrossoverParams]):
    Params = CrossoverParams

    @classmethod
    def warmup(cls, params): return timedelta(minutes=params.slow)

    @classmethod
    def inputs(cls, params): return (BarSpecification.from_str("1-MINUTE-LAST"),)

    def on_bar(self, bar): ...   # plain nautilus from here on
```

A subclass that overrides `on_start` calls `super().on_start()`. `close_position` and `market_exit` bypass the gate, but nothing can be open during warm-up.

## Configuration

nautilus builds the strategy from its import path. [[Spec]] and [[Run]] call `importable_config(StrategyRun(strategy, instruments, params, trade_start, aggregated_from))`, which returns an `ImportableStrategyConfig`. `aggregated_from` is `"1-MINUTE-EXTERNAL"` on a candle run and `None` on a trades run.

Nautilus v2 passes that config through JSON primitives: a `Decimal` or `datetime` arrives as a string. So:
- the strategy receives a primitive `RunConfig`, with `trade_start` as an ISO string;
- `resolve_params` converts decimals from strings or numbers, and floats from ints.

Nautilus's own `StrategyConfig` can't carry the extra fields: it silently drops unknown fields, and a subclass that adds fields fails when nautilus builds it.

`import_strategy("pkg.mod:Class")` and `resolve_params(strategy, values)` are what [[Spec]] uses to read and validate a strategy. Unknown parameters raise `UnknownParameterError`, listing the valid ones. Wrong types raise `InvalidParameterError`.

## Sizing and risk

- **Sizing:** the strategy sizes its own orders. It can use nautilus's `FixedRiskSizer`, or small sbt2 helpers where nautilus has none (equal weight, vol scaling, caps).
- **Risk** is mostly nautilus's `RiskEngine`, configured per run: maximum notional per order and order submit/modify rate limits.
  - Its **trading state** is the kill switch: `REDUCING` allows only orders that shrink positions, and `HALTED` blocks all orders.
  - Only what nautilus lacks is custom: a **drawdown limit** and **exposure caps**. When they trip, they switch the trading state instead of keeping state of their own.
- **Per-trade stops** are real resting nautilus brackets (`OrderFactory.bracket`), never emulated at the bar close.

## Metadata

What [[Spec]] reads from a strategy **without running it**:
- the parameter schema and defaults (`Params`);
- `warmup(params)`;
- the declared inputs (`inputs(params)`);
- an optional **default benchmark**, used by [[Results]] reports (not built yet);
- the optimiser's **search space**, declared on the `Params` fields as `Annotated[..., Range(...)]` (see [[Library]]).

## Rules

- **Any number of instruments:** a single-instrument strategy is just one symbol, not a separate base class.
- **Bounded state only:** fixed-size buffers or nautilus indicators, never lists that grow for the whole run.
- **One strategy per run.** Multi-strategy accounts are [[Deferred]].
- **Strategies live in the user's own installed package**, never in sbt2 (see [[Library]]).
  - sbt2 never imports a specific strategy except through the class passed to `backtest` or the import path in a spec file.
  - Port only v1 strategies that have proven themselves.
- **Keep logic out of the handlers.** Signal maths and sizing go in small pure functions or nautilus indicators that `on_bar` calls, so a strategy class doesn't grow into v1's god object.

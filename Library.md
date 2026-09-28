# Library

**sbt2 is a published package.** A user installs it from PyPI, writes only a strategy in their own package, and sbt2 handles the rest: data, venue config, splits, optimisation, the test lock, running and reporting. This page is the user's view; the module pages hold the details.

## What the user writes

A nautilus strategy on the sbt2 base, and nothing else:

```python
from dataclasses import dataclass
from typing import Annotated

from sbt2 import Grid, Range, Split, Strategy, backtest


@dataclass(frozen=True)
class TrendParams:
    fast: Annotated[int, Range(5, 50, step=5)] = 10
    slow: Annotated[int, Range(20, 200, step=10)] = 30


class Trend(Strategy[TrendParams]):
    Params = TrendParams
    ...  # plain nautilus from here on


tuned = backtest(
    Trend,
    instruments=["BTCUSDT-LINEAR.BYBIT"],
    period=("2020-01-01", "2025-01-01"),
    split=Split(validation=0.2, test=0.2),
    optimise=Grid(objective="sharpe"),
)
final = backtest(
    Trend,
    instruments=["BTCUSDT-LINEAR.BYBIT"],
    period=("2020-01-01", "2025-01-01"),
    split=Split(validation=0.2, test=0.2),
    params=tuned.best_params,
    part="test",
)
```

`sbt2 run spec.toml` does the same from a spec file (see [[Spec]]).

## Front-ends

The Python API (`sbt2.backtest`) and the [[CLI]] with spec files are **two front-ends on equal footing** over one core, the `api` module (see [[Architecture]]). Every feature exists in both. Where Python passes an object (the strategy class, a custom objective, a third-party optimiser), a spec file names it by import path.

## Strategies

Full nautilus, as described on [[Strategy]]; sbt2 puts no facade over the trading API. Strategies live in the user's own installed package, and sbt2 reaches them only through the class passed to `backtest` or the import path in a spec file.

## Splits

A split divides a backtest's `period` into three **parts**, in time order:

| Part | Used for | Runs |
|---|---|---|
| **train** | fitting: the optimiser tunes parameters here | as often as you like |
| **validation** | checking what was fitted on data it wasn't fitted on: the optimiser ranks candidates here | as often as you like |
| **test** | the final answer | once per strategy: locked |

Splits are `Splitter` objects; `Split` is the first:
- `Split(validation=0.2, test=0.2)`: the last 20% of the period is test and the 20% before it validation;
- `Split(validation_start="2023-01-01", test_start="2024-01-01")`: the same by date.

Either way the split resolves to dates, and the dates are hashed. There is no embargo: each part starts where the one before it ends. A call without `part` runs train and validation; test is only run when asked for. See [[Spec]].

## Optimisation

- The **search space** is declared on the `Params` fields with `Annotated[..., Range(...)]`, so the strategy file is self-contained. Lists in a spec file override it.
- The **optimiser** is pluggable. Grid search is built in; others (e.g. Optuna) plug in through the same interface.
- The **objective** is a named sbt2 metric (`"sharpe"`) or any `Callable[[RunResult], float]`.
- The optimiser **tunes on train and ranks on validation**: every candidate runs on both, the objective is scored on validation, and train scores are shown next to it to expose overfitting. Every candidate is a stored run. The optimiser never touches test.

## The test lock

The test part is judged **once per strategy**, so it can't quietly turn into a second validation set. Validation isn't locked: it's the check you're meant to repeat.
- **Lineage:** all versions of a strategy class, keyed by its qualified name (`my_strats.trend:Trend`).
- **Version:** a hash of every module in the user's top-level package, recorded with each run (see *code identity* in [[Run]]).
- A test run is refused when its dates overlap a test period its lineage already ran on, whichever version or parameters did it. Moving the boundary therefore doesn't escape the lock.
- `reuse_test=True` (`--reuse-test`) overrides the refusal. The result is then marked **contaminated** for good, naming the earlier runs.
- The lock reads the results store: a test run counts from the moment it starts, and it can't be deleted (see [[Results]]).
- **Renaming or moving the class starts a new lineage** and escapes the lock. That is accepted: the lock guards against honest mistakes, not deliberate cheating.

## Data

Fetched automatically. Before a run starts, missing days are downloaded and ingested from the source its venue profile names; the user never calls `download` or `ingest`. The commands stay for filling the catalog ahead of time. See [[Run]].

## Storage and config

- One **root** holds everything a user's runs produce: `SBT2_HOME`, default `~/.local/share/sbt2`, overridable per project (`--root`) or per call (`root=`). Data downloaded once serves every project. Layout on [[Architecture]].
- Venue profiles, source config and known gaps **ship inside the package** that provides them: sbt2 itself for Bybit, or a plug-in package.
- Run settings (memory budget, per-run cap, chunk sizes) have built-in defaults, overridable in `settings.toml` under the root.

## Plug-ins

Sources and venue profiles are discovered through **entry points** (`sbt2.sources`, `sbt2.venues`). Bybit is registered the same way from inside sbt2, and other packages add more without a release of sbt2. See [[Data sources]].

## Output

- A **`Report`** object from `backtest`: metrics, equity, trades and fills as DataFrames, and for an optimisation the candidates and `best_params`.
- An **HTML tearsheet** on demand (see [[Results]]).
- A **summary table** printed by `sbt2 run`: headline metrics per part.
- Every run is also kept in the results store, where `sbt2 runs` lists it.

## Publishing

sbt2 is published on **PyPI** and depends on a **stable** `nautilus-trader` release from PyPI. A published package can't carry the Nautech index pin: `[tool.uv.sources]` doesn't reach the projects that depend on sbt2. Releases are cut from tags by a Woodpecker pipeline (see [[Quality]]).

## Milestones

The engine milestones (M2–M7) come first; the library ones follow.

| Milestone | Delivers |
|---|---|
| M8: Installable library | the root and packaged config, no top-level `strategies` package in the wheel, the `backtest()` API with `Report`, automatic data |
| M9: Optimisation and the test lock | `Range` on `Params`, the optimiser interface with grid search, objectives, the lock |
| M10: Walk-forward and plug-ins | walk-forward (its design is [[Deferred]] until then), entry-point plug-ins for sources and venue profiles |
| M11: PyPI release | stable nautilus from PyPI, the tag-driven release pipeline |

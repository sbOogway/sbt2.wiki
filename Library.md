# Library

**Target design: sbt2 as a published package.** A user installs sbt2 from PyPI, writes only a strategy, and sbt2 handles the rest: data, venue config, splits, optimisation, the out-of-sample lock, running and reporting.

**Status:** planned for after the engine milestones (M8 onwards, see *Milestones* below). Until then strategies live in this repo and the rest of this wiki describes the engine as it is built. Where this page replaces an earlier decision, [[Decisions]] says so.

## What the user writes

A nautilus strategy on the sbt2 base, in their own package, and nothing else:

```python
from dataclasses import dataclass
from typing import Annotated

from sbt2 import Grid, Holdout, Range, Strategy, backtest


@dataclass(frozen=True)
class TrendParams:
    fast: Annotated[int, Range(5, 50, step=5)] = 10
    slow: Annotated[int, Range(20, 200, step=10)] = 30


class Trend(Strategy[TrendParams]):
    Params = TrendParams
    ...  # plain nautilus from here on


report = backtest(
    Trend,
    instruments=["BTCUSDT-LINEAR.BYBIT"],
    period=("2021-01-01", "2025-01-01"),
    split=Holdout(oos=0.3),
    optimise=Grid(objective="sharpe"),
)
```

The names above show the shape, not a final API.

## Design

| Area | Design |
|---|---|
| **Front-ends** | A Python API (`backtest(...)`) and the CLI with spec files, **on equal footing**: two front-ends over one core, and every feature exists in both. In a spec file, anything that plugs in (strategy, optimiser, custom objective) is an import path, as strategies are today. |
| **Strategies** | Full nautilus, as today (see [[Strategy]]): no sbt2 facade over the trading API. They live in the user's own installed package; sbt2 reaches them only through the class or its import path. |
| **Splits** | A `Splitter` interface passed to a backtest. `Holdout` (one in-sample and one out-of-sample part) comes first; `WalkForward(train, test, step)` and others are later implementations of the same interface. |
| **Optimisation** | A pluggable optimiser interface; grid search is built in, others (e.g. Optuna) plug in. The **search space** is declared on the `Params` fields with `Annotated[..., Range(...)]`, so the strategy file is self-contained. The **objective** is a named sbt2 metric (`"sharpe"`) or any `Callable[[RunResult], float]`. The optimiser searches only in-sample. |
| **OOS lock** | Out-of-sample runs **once**. A strategy version is identified by a hash of the user's **whole top-level package** plus its `Params`; versions of one class form a **lineage** keyed by the class's qualified name. If an earlier version in the lineage already saw an OOS period, a new version is refused on it unless the user passes an explicit override, and that result is permanently marked **contaminated**. |
| **Data** | Fetched automatically on run: missing days are downloaded and ingested before the backtest starts. The user never calls `ingest`. |
| **Storage** | One configurable **root** (`SBT2_HOME`, default `~/.local/share/sbt2`) holds data and results; a project or a single call can override it. Built-in venue and source config ships inside the package. |
| **Plug-ins** | Sources and venue profiles are discovered through **entry points**. Bybit ships built in; other packages register more. Extends [[Data sources]] and [[Asset classes]]. |
| **Output** | A `Report` object in Python (metrics, equity, trades as DataFrames, per split), an HTML tearsheet (see [[Results]]) and a CLI summary table per split. |
| **Publishing** | PyPI, against a **stable** `nautilus-trader` release on PyPI. The Nautech index and its dev pins can't be carried by a published package: `[tool.uv.sources]` doesn't reach the projects that depend on sbt2. |

## Open questions

To settle when the milestone that needs them starts, not before.

| Question | Why it's open | Settle by |
|---|---|---|
| **Is there a persisted run store?** | The OOS lock needs a durable record of every OOS run (package hash, lineage, period) under the root, and arguably the result that used it up. A persisted run store wasn't chosen as an output, and whether today's parquet `ResultStore` stays is undecided. | M9 |
| **How do walk-forward and the lock combine?** | Every walk-forward test window is out-of-sample too; locking all of them would block tuning. One option: `Holdout` outside, walk-forward inside the in-sample part, and only the final holdout locked. That would make a `Splitter` return folds with **roles** (train, test, locked holdout) rather than date pairs. | M3 (the interface), M10 |
| **Fixed dates or a fraction of the period?** | [[Spec]] splits are fixed dates in versioned config, because v1's fraction of the *loaded data* moved when more data arrived. `Holdout(oos=0.3)` is a fraction of an explicit `period`, which doesn't move, but splits would no longer be named, global and versioned. Train / validation / test and the embargo need re-mapping onto in-sample / out-of-sample. | M3 |
| **What is a result's code identity?** | Provenance uses one git SHA because framework and strategies share this repo. Outside it, a result needs the sbt2 version plus the user package's hash, and the dirty-tree flag has no equivalent. | M8 |
| **Does renaming a class escape the lock?** | Lineage follows the qualified name, so renaming or moving the class starts a new lineage. Leaning towards accepting and documenting it: the lock guards against honest mistakes, not deliberate cheating. | M9 |

## Milestones

| Milestone | Delivers |
|---|---|
| M8: Installable library | the configurable root and packaged config, no top-level `strategies` package in the wheel, the `backtest()` API with `Report`, automatic data |
| M9: Optimisation and the OOS lock | `Range` on `Params`, the optimiser interface with grid search, objectives, the lock |
| M10: Walk-forward and plug-ins | `WalkForward`, entry-point plug-ins for sources and venue profiles |
| M11: PyPI release | stable nautilus from PyPI, a tag-driven release pipeline in Woodpecker |

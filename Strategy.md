# Strategy

## Core idea: a plain-Python pipeline, one thin adapter

A strategy is a **plain Python object**: it doesn't subclass nautilus `Strategy`, and it never touches the engine, the clock or the order API. It **receives state and returns intents**.

Between the strategy and nautilus sit a few **pure, reusable pieces**, each a plain function testable without the engine. The nautilus adapter only feeds data in and sends orders out. This keeps logic out of the one class that touches nautilus, which is how v1's god object started.

```
                ┌──────────────────────────── nautilus ───────────────────────────┐
 market data ──►│  ADAPTER (the only nautilus Strategy subclass)                  │
 fills, rejects │   subscriptions · timers · warm-up gate                         │
                │   builds State ─┐                      ┌─► order actions → orders│
                └─────────────────┼──────────────────────┼────────────────────────┘
                                  ▼                      │
                ┌──────────────────────── plain Python ──┴────────────────────────┐
                │  STRATEGY  decide(state) → intents      on_fill(fill) optional  │
                │     ▼                                                           │
                │  SIZING    intents → sized targets        (reusable, per run)   │
                │     ▼                                                           │
                │  RISK      drawdown / exposure guards     (reusable, per run)   │
                │     ▼                                                           │
                │  RECONCILER (targets, real position, working orders)            │
                │             → order actions: place / modify / cancel            │
                └─────────────────────────────────────────────────────────────────┘
```

- **State**: time, prices or book view, the **real** positions and equity (read from nautilus, never a copy the strategy keeps itself), working orders and recent fills.
- **Intents**: `TargetPosition` (taker or directional), `TargetQuotes` (market making), `Flatten`. They describe desired state, never orders.
  - `TargetPosition` carries an **execution style** (market, or limit at a price) and optional **`stop_loss` / `take_profit`**. They're submitted as a nautilus **bracket** (`OrderFactory.bracket`): real resting contingent orders (OTO/OCO) on the simulated venue, never emulated at the bar close. Nautilus links the orders and cancels the other side when one fills.
- **Sizing** turns a view into sized targets (equal weight, vol scaling, risk per trade, caps). Risk per trade uses nautilus's `FixedRiskSizer`; the others are small helpers. A strategy may also size itself and skip it.
- **Risk** is mostly nautilus's `RiskEngine`, configured per run: maximum notional per order and order submit/modify rate limits. Its **trading state** is the kill switch: `REDUCING` allows only orders that shrink positions, `HALTED` blocks all orders.
  - Only what nautilus lacks is custom: a **drawdown limit** and **exposure caps**. These are pure guards over targets, and when they trip they switch the trading state rather than keeping state of their own.
- **Reconciler**: a pure function `(targets, real position, working orders) → order actions`. When a new target arrives while orders are still working, it **modifies** an order when only its price or quantity changes (nautilus `modify_order`), and otherwise **cancels what no longer fits and places the rest**. New orders are sized from the real position plus the quantity still working. One explicit rule, no shadow state, and fully unit-testable.
- **Adapter**: subscriptions, timers (the clock), the warm-up gate (no order actions before segment start), building State, and turning order actions into nautilus orders. No trading logic.
- **Warm-up:** the strategy declares its warm-up as a function of its parameters (e.g. `warmup(params) → 3d`). It's resolved into the run spec and hashed.

### Decoupling level: A

Strategies **may import nautilus data types**: `OrderBook`, `Bar`, the indicators. These are fast, Rust-backed value objects that work without an engine. Strategies **may not** import the engine, the clock or the order API. Converting every L2 event into our own types would cost too much, so this is the chosen trade-off.

## Parts

| Part | Where | Job |
|---|---|---|
| Inputs | strategy (declared) | The data it needs (bars, L2, trades, carry data). The engine loads only that. |
| Clock | strategy (declared), run by the adapter | **When** to decide: every event, a fixed grid (e.g. 500 ms or bar close), or a calendar schedule. Explicit, not buried in `on_bar`. |
| Signal | strategy | The strategy's own logic: data → a view per instrument. Uses nautilus indicators. |
| Sizing | pipeline, reusable | View → sized targets. |
| Risk | nautilus `RiskEngine` + small guards | Order limits and trading state from nautilus; drawdown and exposure guards on top. Per-trade stops come from `TargetPosition` brackets. |
| Reconciler | pipeline, shared | Targets → order actions. |
| Adapter | nautilus | Wiring, clock, warm-up gate, order actions → orders. |

## Metadata

What [[Spec]] reads from a strategy **without running it**: parameter schema and defaults, `warmup(params)`, declared inputs, and an optional **default benchmark** used by [[Results]] reports.

## Rules

- **Any number of instruments:** a single-instrument strategy is just one symbol, not a separate base class.
- **Bounded state only.** Fixed-size buffers or nautilus indicators, never lists that grow for the whole run.
- **One strategy per run.** Multi-strategy accounts are [[Deferred]].
- Strategies live **in this repo**, in their own `strategies/` package next to the framework package. They're decoupled: strategies import only the strategy API and nautilus data types, and the framework never imports a specific strategy except through the import path in a run spec. Port only strategies that have proven themselves.

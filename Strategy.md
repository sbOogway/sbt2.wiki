# Strategy

## Core idea: a plain-Python strategy

A strategy is a **plain Python object**: it doesn't subclass nautilus `Strategy`, and it never touches the engine, the clock or the order API. It **receives state and returns intents**.

```
                ┌───────────────────── nautilus ─────────────────────┐
 market data ──►│  ADAPTER (the only nautilus Strategy subclass)     │
 fills, rejects │   subscriptions · timers · warm-up gate            │
                │   builds State · turns Intents into orders         │
                └──────────────┬──────────────────────▲──────────────┘
                               │ State                │ Intents
                ┌─────────── plain Python ─────────────┴─────────────┐
                │  STRATEGY   decide(state) → intents                │
                │             on_fill(fill)   (optional)             │
                └────────────────────────────────────────────────────┘
```

- **State**: time, prices or book view, the **real** positions and equity (read from nautilus, never a copy the strategy keeps itself), and recent fills.
- **Intents**: `TargetPosition` (taker or directional), `TargetQuotes` (market making), `Flatten`. They describe desired state, never orders. The adapter works out the orders needed to get there.
  - `TargetPosition` carries an **execution style** (market, or limit at a price) and optional **`stop_loss` / `take_profit`**. The adapter places them as real resting orders on the venue, never emulated at the bar close.
- **Reconciliation:** when a new target arrives while orders are still working, the adapter **cancels what no longer fits and replaces it**, sizing new orders from the real position plus the quantity still working. One explicit rule, no shadow state.
- **Warm-up:** the strategy declares its warm-up as a function of its parameters (e.g. `warmup(params) → 3d`). It's resolved into the run spec and hashed.

### Decoupling level: A

Strategies **may import nautilus data types**: `OrderBook`, `Bar`, the indicators. These are fast, Rust-backed value objects that work without an engine. Strategies **may not** import the engine, the clock or the order API. Converting every L2 event into our own types would cost too much, so this is the chosen trade-off.

## Parts

Confirmed structure:

| Part | Job |
|---|---|
| Inputs | The strategy **declares** the data it needs (bars, L2, trades, carry data). The engine loads only that. |
| Clock | **When** to decide: every event, a fixed grid (e.g. 500 ms or bar close), or a calendar schedule. Explicit, not buried in `on_bar`. |
| Signal | The strategy's own logic: data → a view per instrument. Uses nautilus indicators. |
| Sizing | View → target positions (equal weight, vol scaling, risk per trade, caps). Reusable. |
| Risk | **Reusable guards applied by the adapter**, configured per run: drawdown, exposure caps, kill switch. They can veto or flatten any strategy. Per-trade stops come from `TargetPosition`. |
| Adapter | Wires the parts together, gates orders during warm-up, and turns intents into orders (market, limit or stop). |

- **Any number of instruments:** a single-instrument strategy is just one symbol, not a separate base class.
- **Bounded state only.** Fixed-size buffers or nautilus indicators, never lists that grow for the whole run.
- **One strategy per run.** Multi-strategy accounts are [[Deferred]].
- Strategies live **outside** the framework package. Port only strategies that have proven themselves.

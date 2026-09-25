# Ingest

**Raw files in, nautilus catalog out. No network.** Ingest is the only module that writes to the catalog.

## What it produces

| Output | From | Notes |
|---|---|---|
| Instruments | saved instrument spec | The nautilus instrument type matching the asset (e.g. `CryptoPerpetual`). **Fails loudly** if the data doesn't fit the spec. |
| `OrderBookDelta` | L2 files | Streamed, never loaded whole. |
| `TradeTick` | trade files | Sorted, with exact nanosecond timestamps. |
| Bars | trades | Aggregated at ingest (e.g. 1m), used for bar strategies and benchmarks. |

Each source adapter supplies the **parsers** that turn its raw format into these types. Format-specific rules (timestamps, snapshot handling, quirks) live on the source's page under [[Data sources]].

## L2 conversion rules (all sources)

- a snapshot → `CLEAR` + `ADD`s, flagged `F_SNAPSHOT`
- level size `0` → `DELETE`, otherwise `UPDATE`
- last delta of every source message → `F_LAST`, so nautilus knows the batch is complete
- `ts_event` = the exchange's matching-engine time, `ts_init` = the time the update was published
- trimmed to the UTC day

## Writing

- **Direct to Arrow.** This is about 3× faster than the public `write_data` path (~0.3M deltas/s), at the cost of relying on nautilus internals. Safeguards: the nautilus version is pinned, and a test writes the same data both ways and checks that reading back through the catalog gives identical results.
- **Day-atomic.** A day's chunks are written to a staging area and moved in only when the day is complete. A crash never leaves a partial day, and re-runs skip complete days.
- Chunk boundaries never split a timestamp. Catalog files are closed intervals and must not overlap.

## Verification

A built-in check replays a day's deltas through a nautilus `OrderBook` and compares the result with the next snapshot.

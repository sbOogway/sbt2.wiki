# Ingest

**Raw files in, nautilus catalog out. No network.** Ingest is the only module that writes to the catalog.

## What it produces

| Output | From | Notes |
|---|---|---|
| Instruments (`CryptoPerpetual`) | saved instrument spec | Price precision comes from `priceScale`, not `tickSize`. **Fails loudly** if the data doesn't fit the spec. |
| `OrderBookDelta` | L2 dump | Streamed, never loaded whole. |
| `TradeTick` | trades dump | Sorted, with exact nanosecond timestamps parsed from the string. |
| Bars | trades | Aggregated at ingest (e.g. 1m), used for bar strategies and benchmarks. |

## L2 conversion rules

The format is newline-delimited JSON: one `snapshot`, then `delta` messages.

- `snapshot` → `CLEAR` + `ADD`s, flagged `F_SNAPSHOT`
- level size `0` → `DELETE`, otherwise `UPDATE`
- last delta of every message → `F_LAST`, so nautilus knows the batch is complete
- `ts_event` = `cts` (matching-engine time), `ts_init` = `ts` (push time)
- trimmed to the UTC day: each file ends with the next day's opening snapshot

Nautilus's own `BybitOrderBookDeltaDataLoader` is not used. It loads a whole day into pandas (tens of GB for BTC), uses `ts` instead of `cts`, and never sets `F_LAST`.

## Writing

- **Direct to Arrow.** This is about 3× faster than the public `write_data` path (~0.3M deltas/s), at the cost of relying on nautilus internals. Safeguards: the nautilus version is pinned, and a test writes the same data both ways and checks that reading back through the catalog gives identical results.
- **Day-atomic.** A day's chunks are written to a staging area and moved in only when the day is complete. A crash never leaves a partial day, and re-runs skip complete days.
- Chunk boundaries never split a timestamp. Catalog files are closed intervals and must not overlap.

## Verification

A built-in check replays a day's deltas through a nautilus `OrderBook` and compares the result with the next snapshot.

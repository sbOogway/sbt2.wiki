# Data

**Raw files, the catalog and the manifest.** Three parts, one pipeline: `download` (network → raw files), `ingest` (raw files → catalog + manifest) and `catalog` (the read side). `download` and `ingest` never import each other.

## download

**Network in, raw files out. No parsing.**

Each data source (an exchange, a vendor, a public dump) is a **source adapter** that knows where its files live and how to fetch them. `download` itself is source-agnostic: it schedules the fetches and guarantees the behaviour below. Source adapters are listed on [[Data sources]].

A source can provide any of:

| Data | Needed for |
|---|---|
| Trades | trade-driven strategies, bars |
| L2 order book | book strategies, realistic fills |
| Instrument specs | real tick size, precision, margin. Saved as **dated snapshots**, never overwritten. |
| Carry data (e.g. funding rates) | the asset class's carry module |
| Reference prices (e.g. mark price) | carry and margin |

- Files keep the source's own names under `data/raw/{source}/…`.
- **Atomic and idempotent.** Each file is written to `.part` and renamed on completion, with the size checked against `content-length`. Re-runs skip files that are already complete.
- A day the source has no file for (404) is reported as **missing**, never treated as fatal.
- Downloads run concurrently, with retries and backoff.

## ingest

**Raw files in, nautilus catalog + manifest out. No network.** The only module that writes to the catalog.

| Output | From | Notes |
|---|---|---|
| Instruments | a pinned, dated instrument-spec snapshot | The asset class's nautilus instrument type (e.g. `CryptoPerpetual`). **Fails loudly** if the data doesn't fit the spec. |
| `OrderBookDelta` | L2 files | Streamed, never loaded whole. |
| `TradeTick` | trade files | Sorted, with exact nanosecond timestamps. |
| Bars | trades | Aggregated at ingest (e.g. 1m), used for bar strategies and benchmarks. |
| Carry and reference data | carry files | e.g. `FundingRateUpdate`, `MarkPriceUpdate`. Streamed with the run like any other data; the carry module reads the latest values from the nautilus cache. |
| **Manifest** | everything above | One entry per (instrument, data type, day): raw checksum, row count, ingest version, spec snapshot. |

Each source adapter supplies the **parsers** that turn its raw format into these types. Format-specific rules (timestamps, snapshot handling, quirks) live on the source's page under [[Data sources]].

### L2 conversion rules (all sources)

- a snapshot → `CLEAR` + `ADD`s, flagged `F_SNAPSHOT`
- level size `0` → `DELETE`, otherwise `UPDATE`
- last delta of every source message → `F_LAST`, so nautilus knows the batch is complete
- `ts_event` = the exchange's matching-engine time, `ts_init` = the time the update was published
- trimmed to the UTC day

### Instrument-spec snapshots

Every spec fetch is kept with its date. Ingest records which snapshot it used in the manifest. If a newer snapshot differs from the one the catalog was built with, ingest **fails loudly** unless a re-ingest is requested, so old runs stay reproducible.

### Writing

- **Direct to Arrow.** This is about 3× faster than the public `write_data` path (~0.3M deltas/s), at the cost of relying on nautilus internals. Safeguards: the nautilus version is pinned, and a test writes the same data both ways and checks that reading back through the catalog gives identical results.
- **Day-atomic.** A day's chunks are written to a staging area and moved in only when the day is complete. A crash never leaves a partial day, and re-runs skip complete days.
- Chunk boundaries never split a timestamp. Catalog files are closed intervals and must not overlap.

### Verification

A built-in check replays a day's deltas through a nautilus `OrderBook` and compares the result with the next snapshot.

## catalog

**The read side.** Everyone except `ingest` reads the catalog through here.

The manifest answers, without scanning the catalog:

| Question | Used by |
|---|---|
| Is the data there for every trading day of a window? | [[Run]] coverage check, `sbt2 data status` |
| Does each instrument's type match the run's asset class? | [[Run]] pre-flight |
| How many rows will a run stream? | [[Run]] memory pre-flight |
| Exactly which data did a run read? | the **data fingerprint** in provenance |

### Notebook loaders

Load trades, bars or book data for an instrument and date range as pandas DataFrames. Event-driven L2 backtests are slow, so ideas are cheaper to explore in pandas first.

Loaders respect the lockbox **always**, not only when given a split: since splits are global, a loader refuses any date inside **any split's test window** unless called with `unlock_test=True`. Every read that touches a validation or test window is written to the access log in [[Spec]].

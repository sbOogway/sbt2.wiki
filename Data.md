# Data

**Raw files and the catalog.** Three parts, one pipeline: `download` (network → raw files), `ingest` (raw files → catalog) and `catalog` (the read side). `download` and `ingest` never import each other.

## download

**Network in, raw files out. No parsing.**

Each data source (an exchange, a vendor, a public dump) is a **source adapter** that knows where its files live and how to fetch them. `download` itself is source-agnostic: it schedules the fetches and guarantees the behaviour below. Source adapters are listed on [[Data sources]].

A source can provide any of:

| Data | Needed for |
|---|---|
| Trades | trade-driven strategies, bars |
| L2 order book | book strategies, realistic fills |
| Instrument specs | real tick size, precision, margin. Fetched with nautilus's instrument provider for the source where one exists. Saved as **dated snapshots**, never overwritten. |
| Carry data (e.g. funding rates) | the asset class's carry module |
| Reference prices (e.g. mark price) | carry and margin |

- Files keep the source's own names under `data/raw/{source}/…`.
- **Atomic and idempotent.** Each file is written to `.part` and renamed on completion, with the size checked against `content-length`. Re-runs skip files that are already complete.
- A day the source has no file for (404) is reported as **missing**, never treated as fatal.
- Downloads run concurrently, with retries and backoff.

## ingest

**Raw files in, nautilus catalog out. No network.** The only module that writes to the catalog.

| Output | From | Notes |
|---|---|---|
| Instruments | a pinned, dated instrument-spec snapshot | Already a nautilus instrument of the asset class's type (e.g. `CryptoPerpetual`) when the source has a nautilus instrument provider. **Fails loudly** if the data doesn't fit the spec. |
| `OrderBookDelta` | L2 files | Streamed, never loaded whole. |
| `TradeTick` | trade files | Sorted, with exact nanosecond timestamps. |
| Bars | trades | Aggregated at ingest (e.g. 1m) by feeding trades to **nautilus's own bar aggregators**, so interval edges and close timestamps follow nautilus's rules exactly. Used for bar strategies and benchmarks. |
| Carry and reference data | carry files | e.g. `FundingRateUpdate`, `MarkPriceUpdate`. Streamed with the run like any other data; the carry module reads the latest values from the nautilus cache. |

Each source adapter supplies the **parsers** that turn its raw format into these types. Format-specific rules (timestamps, snapshot handling, quirks) live on the source's page under [[Data sources]].

### L2 conversion rules (all sources)

- a snapshot → `CLEAR` + `ADD`s, flagged `F_SNAPSHOT`
- level size `0` → `DELETE`, otherwise `UPDATE`
- last delta of every source message → `F_LAST`, so nautilus knows the batch is complete
- `ts_event` = the exchange's matching-engine time, `ts_init` = the time the update was published
- trimmed to the UTC day

### Instrument-spec snapshots

Every spec fetch is kept with its date. Ingest writes the snapshot it used into the catalog as the nautilus instrument, with `ts_init` set to the snapshot date, so **the catalog's instrument is the record** of which snapshot was used. If a newer snapshot differs from the instrument in the catalog, ingest **fails loudly** unless a re-ingest is requested, so old runs stay reproducible.

### Writing

- **Direct to Arrow.** This is about 3× faster than the public `write_data` path (~0.3M deltas/s), at the cost of relying on nautilus internals. Safeguards: the nautilus version is pinned, and a test writes the same data both ways and checks that reading back through the catalog gives identical results.
- **One file per (instrument, data type, UTC day), named with the whole day's bounds** (`[day start, day end − 1 ns]`), not the first and last timestamps in it. Nautilus reads a catalog's coverage from file names, so the days then join into one continuous interval and a missing day shows up as an exact gap (see *catalog* below).
- **Day-atomic.** A day's chunks are written to a staging area and moved in only when the day is complete. A crash never leaves a partial day, and re-runs skip days whose file already exists.
- Chunk boundaries never split a timestamp. Catalog files are closed intervals and must not overlap.

### Verification

A built-in check replays a day's deltas through a nautilus `OrderBook` and compares the result with the next snapshot.

## catalog

**The read side.** Everyone except `ingest` reads the catalog through here.

There is no manifest. Nautilus's catalog answers everything from its file names and stored instruments, without reading any data:

| Question | Answered by | Used by |
|---|---|---|
| Is the data there for every trading day of a window? | `catalog.get_missing_intervals_for_request(start, end, data_cls, instrument_id)`, minus the source's known-gap days | [[Run]] coverage check, `sbt2 data status` |
| Does each instrument's type match the run's asset class? | `catalog.instruments(instrument_ids=…)` | [[Run]] pre-flight |
| Which instrument-spec snapshot was used? | the instrument stored in the catalog (`ts_init` = snapshot date) | ingest, provenance |
| Exactly which data did a run read? | the **data fingerprint**: a hash of the names and sizes of the catalog files in the run's window, plus the instruments | provenance |

### Notebook loaders

Load trades, bars or book data for an instrument and date range as pandas DataFrames. Event-driven L2 backtests are slow, so ideas are cheaper to explore in pandas first.

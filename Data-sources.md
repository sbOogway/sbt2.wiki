# Data sources

The framework is source-agnostic, just as it is asset-class-agnostic (see [[Asset classes]]). A **source adapter** plugs into [[Data]]: `download` (where files live, how to fetch them) and `ingest` (how to parse them). Everything downstream of the catalog only sees nautilus types and never knows which source the data came from.

## The adapter interface

Each adapter implements the `Source` protocol in `data/sources/base.py`. Other modules get one with `sbt2.data.sources.source(name, config)` and never import an adapter.

| Member | What it gives |
|---|---|
| `data_types` | the nautilus types served as one raw file per UTC day (e.g. `TradeTick`, `FundingRateUpdate`, `MarkPriceUpdate`) |
| `day_file(symbol, data_type, day)` | a `RawFile` for that day |
| `instrument_snapshot(symbol, taken_on)` | a `RawFile` for today's instrument spec, named with the date it's taken on |
| `instrument_id(symbol)` | the source's nautilus `InstrumentId` format |
| `symbol(instrument_id)` | the inverse of `instrument_id`, so [[Run]] can fetch a spec's instruments by symbol |
| `known_gaps` | the gaps below, as (instrument id, data type, day) |
| `parse(path, data_type, instrument)` | a raw day file's records as nautilus types, in time order, for ingest; the instrument gives precisions and anything else the parser needs |
| `parse_instrument(path)` | the instrument of a snapshot, with `ts_init` at the start of the day it was taken on |

A `RawFile` is a path under the raw root plus its **origin**: either a URL that download fetches itself (a 404 means missing), or a coroutine returning the file's bytes, for data the source fetches from an API; it raises `MissingAtSourceError` when the source has nothing. Download stays source-agnostic either way: it owns scheduling, retries, `.part` files and the missing-days summary.

A source ships its config inside the package that provides it (sbt2 itself for Bybit) and registers under the `sbt2.sources` **entry point**, so another package can add a source without a release of sbt2.

## Known gaps

Sources sometimes lack a day (e.g. a missing dump file). Each source keeps a **known-gaps list** in its shipped config (`known_gaps`, e.g. `{ symbol = "BTCUSDT", data = "trades", day = 2020-03-25 }`): (instrument, data type, day) entries confirmed as unavailable at the source. [[Run]]'s coverage check allows these days and records them in the run's provenance; any other missing day still fails the run. A gap is added to the list deliberately, never automatically. A day the source serves with no rows is not a gap: ingest writes it as a zero-row file (see [[Data]]).

| Source | Status | Page |
|---|---|---|
| Bybit (linear perps: L2, trades, funding, mark price) | first adapter | [[Source Bybit]] |

# Source: Bybit

A data source adapter (see [[Data sources]]) for Bybit linear perpetuals.

## Why the public dumps

CCXT cannot provide historical L2 or trades. It only wraps Bybit's live APIs, which serve the current book and roughly the last 1000 trades. History comes from Bybit's public dumps.

## Files

| Data | Source | Notes |
|---|---|---|
| Trades | `public.bybit.com/trading/{SYM}/{SYM}{YYYY-MM-DD}.csv.gz` | Daily, available from 2020. Older files are sorted newest-first. |
| L2 order book | `quote-saver.bycsi.com/orderbook/linear/{SYM}/{date}_{SYM}_ob{depth}.data.zip` | Daily. `ob500` through 2025-08-20, `ob200` from 2025-08-21. Same format for both. |
| Instrument spec | nautilus `BybitHttpClient.request_instruments` (REST `instruments-info`) + REST `risk-limit` | Today's spec only; delisted symbols aren't served. |
| Funding rates | nautilus `BybitHttpClient.request_funding_rates` (REST funding history) | Returns `FundingRateUpdate`s with `ts_event` = settlement time; the first record of a request can lack `interval`. |
| Mark price | REST mark-price klines, fetched by sbt2 | Bybit charges funding on mark price. Nautilus's client only fetches last-price klines. |

Raw files go under `data/raw/bybit/linear/{SYM}/` with Bybit's own names.

Days Bybit doesn't serve (download reports them as missing) can be added to the source's known-gaps list; see [[Data sources]].

## Parsing quirks

- Instruments come from nautilus's Bybit HTTP client, which returns a ready `CryptoPerpetual` and needs **no API keys** (checked on 2.0.0rc5). Its **fees and margin are placeholders** (0.1% maker and taker, 10% initial and maintenance margin), so the source overwrites them before saving the snapshot: margin from the public `risk-limit` endpoint, fees from the fee tier set in the source's config (Bybit's fee endpoint needs keys).
- A funding record without `interval` is completed from the instrument's funding interval at ingest; nautilus only settles funding on records that carry one.
- Ingest checks that every funding `ts_event` is an exact multiple of its `interval` since the Unix epoch and fails loudly otherwise: nautilus silently skips a record off that grid (see [[Crypto perpetuals]]).
- Trade timestamps are parsed from the string to keep exact nanoseconds.
- L2 is newline-delimited JSON: one `snapshot`, then `delta` messages. `ts_event` = `cts` (matching-engine time), `ts_init` = `ts` (push time).
- Each L2 file ends with the next day's opening snapshot, which is trimmed off.
- Nautilus's own `BybitOrderBookDeltaDataLoader` is not used. It loads a whole day into pandas (tens of GB for BTC), uses `ts` instead of `cts`, and never sets `F_LAST`.

## Decisions

| Decision | Why |
|---|---|
| Public dumps for L2 and trades | CCXT only reaches live APIs. |
| Custom streaming L2 parser | See above. |
| Nautilus's Bybit HTTP client for instrument specs and funding history | No hand-written mapping from Bybit's JSON to `CryptoPerpetual` or `FundingRateUpdate`; only fees and margin are overwritten, and a missing funding `interval` is filled from the spec. |
| Today's instrument spec, fail loudly on mismatch | History isn't served. A loud failure beats v1's guessed specs. |
| Funding uses mark price | That's what Bybit charges on. |

## Deferred and open

Asset-class items (funding, liquidation) are on [[Crypto perpetuals]].


- **RPI trades:** Retail Price Improvement trades are marked in the dump. Currently absent on perps, but present on spot.
- **Depth-10 snapshots:** sampled top-of-book data for cheaper strategies. Add when a strategy needs it.

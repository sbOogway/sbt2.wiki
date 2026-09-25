# Download

**Network in, raw files out. No parsing.**

## Sources

CCXT cannot provide historical L2 or trades. It only wraps Bybit's live APIs, which serve the current book and roughly the last 1000 trades. History comes from Bybit's public dumps.

| Data | Source | Notes |
|---|---|---|
| Trades | `public.bybit.com/trading/{SYM}/{SYM}{YYYY-MM-DD}.csv.gz` | Daily, available from 2020. Older files are sorted newest-first. |
| L2 order book | `quote-saver.bycsi.com/orderbook/linear/{SYM}/{date}_{SYM}_ob{depth}.data.zip` | Daily. `ob500` through 2025-08-20, `ob200` from 2025-08-21. Same format for both. |
| Instrument spec | REST `instruments-info` + `risk-limit` | Today's spec only; delisted symbols aren't served. |
| Funding rates | REST funding history | Needed by the funding module. |
| Mark price | REST mark-price klines | Funding is charged on mark price. |

## Behaviour

- Files keep Bybit's own names under `data/raw/bybit/linear/{SYM}/`.
- **Atomic and idempotent.** Each file is written to `.part` and renamed on completion, with the size checked against `content-length`. Re-runs skip files that are already complete.
- A day Bybit has no file for (404) is reported as **missing**, never treated as fatal.
- Downloads run concurrently, with retries and backoff.

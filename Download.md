# Download

**Network in, raw files out. No parsing.**

## Sources

Each data source (an exchange, a vendor, a public dump) is a **source adapter** that knows where its files live and how to fetch them. Download itself is source-agnostic: it schedules the fetches and guarantees the behaviour below. Source adapters are listed on [[Data sources]].

A source can provide any of:

| Data | Needed for |
|---|---|
| Trades | trade-driven strategies, bars |
| L2 order book | book strategies, realistic fills |
| Instrument specs | real tick size, precision, margin. Saved as **dated snapshots**, never overwritten. |
| Carry data (e.g. funding rates) | the asset class's carry module |
| Reference prices (e.g. mark price) | carry and margin |

## Behaviour

- Files keep the source's own names under `data/raw/{source}/…`.
- **Atomic and idempotent.** Each file is written to `.part` and renamed on completion, with the size checked against `content-length`. Re-runs skip files that are already complete.
- A day the source has no file for (404) is reported as **missing**, never treated as fatal.
- Downloads run concurrently, with retries and backoff.

# Data

**The read side of the catalog.** [[Ingest]] writes; everyone else reads through here.

## Manifest

Ingest writes one manifest entry per (instrument, data type, day): raw file checksum, row count, ingest version, and the instrument-spec snapshot used. The manifest answers, without scanning the catalog:

| Question | Used by |
|---|---|
| Is the data there for every trading day of a window? | [[Runner]] coverage check, `sbt2 data status` |
| How many rows will a run stream? | [[Runner]] memory pre-flight |
| Exactly which data did a run read? | the **data fingerprint** in provenance |

## Notebook loaders

Load trades, bars or book data for an instrument and date range as pandas DataFrames. Event-driven L2 backtests are slow, so ideas are cheaper to explore in pandas first.

Loaders respect the lockbox **always**, not only when given a split: since splits are global, a loader refuses any date inside **any split's test window** unless called with `unlock_test=True`. Every read that touches a validation or test window is written to the access log in [[Results]].

# Data sources

The framework is source-agnostic, just as it is asset-class-agnostic (see [[Asset classes]]). A **source adapter** plugs into [[Download]] (where files live, how to fetch them) and [[Ingest]] (how to parse them). Everything downstream of the catalog only sees nautilus types and never knows which source the data came from.

## Known gaps

Sources sometimes lack a day (e.g. a missing dump file). Each source keeps a **known-gaps list** in versioned config: (instrument, data type, day) entries confirmed as unavailable at the source. The [[Runner]]'s coverage check allows these days and records them in the run's provenance; any other missing day still fails the run. A gap is added to the list deliberately, never automatically.

| Source | Status | Page |
|---|---|---|
| Bybit (linear perps: L2, trades, funding, mark price) | first adapter | [[Source Bybit]] |

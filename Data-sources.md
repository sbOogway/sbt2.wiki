# Data sources

The framework is source-agnostic, just as it is asset-class-agnostic (see [[Asset classes]]). A **source adapter** plugs into [[Download]] (where files live, how to fetch them) and [[Ingest]] (how to parse them). Everything downstream of the catalog only sees nautilus types and never knows which source the data came from.

| Source | Status | Page |
|---|---|---|
| Bybit (linear perps: L2, trades, funding, mark price) | first adapter | [[Source Bybit]] |

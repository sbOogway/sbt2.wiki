# Results

**What runs produced, stored.** Owns the RunOutput schema, the `ResultStore` interface and the out-of-sample access log. The [[Runner]] writes; [[Analysis]] and the [[CLI]] read.

## RunOutput

Equity series (from the equity sampler), fills, positions, the carry ledger, optionally orders, the run status, the resolved spec and provenance.

## Store

A `ResultStore` **interface**, so the backend can be swapped without touching other code.
- **Default backend:** `data/results/runs/{run_id}/` as parquet (equity, fills, positions and carry ledger always; orders optional per run), plus a **DuckDB** index with one row per run.
- The index row holds the run_id, spec hash, strategy, parameters, universe, split and segment, git SHAs, data fingerprint, and headline metrics.
- The **parent process writes the index**, because DuckDB allows only one writer.
- **Failed runs are not stored** as results. Any run can be deleted.
- Cross-sectional runs record their universe and carry a **survivorship warning** when the data source can't provide delisted instruments.

## Out-of-sample access log

- An **append-only** table, separate from runs: one row for every attempt on validation or test (runs and loader reads), including failed attempts.
- **Deleting a run never deletes its access-log entries.**

The store covers results only. The catalog uses nautilus's own storage layer, and raw downloads stay local files.

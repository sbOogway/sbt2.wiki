# Runner

**Orchestration.** Takes run specs from [[Spec]], turns them into isolated [[Engine]] runs, and commits the results to [[Results]].

## Steps, per run

1. **Resolve** the run spec:
   - venue profile → its values, including the **venue** and the **asset class** it names;
   - symbol + venue → nautilus `InstrumentId` (e.g. `BTCUSDT` on `BYBIT` → `BTCUSDT-LINEAR.BYBIT`). Fails if an instrument's type doesn't match the asset class;
   - split name → dates;
   - parameters → defaults filled in and validated against the strategy;
   - warm-up → from the strategy.

   The runner imports the strategy here **for metadata only** (parameter schema, defaults, warm-up). Then it hashes the resolved spec.
2. **Lockbox check** (see below).
3. **Coverage check** via [[Data]]: every instrument must have every declared data type on every trading day of the asset class's calendar in `[start − warm-up, end)`. Days on the source's **known-gaps list** (see [[Data sources]]) are allowed and recorded in provenance. Any other missing day fails the run *before* it starts, with a clear message.
4. **Memory pre-flight:** estimate peak memory from the manifest's row counts, refuse the run if it's over budget, and choose the streaming chunk size.
5. **Execute** the engine in a **fresh process** (never a reused pool worker) with a hard memory cap (a cgroup `MemoryMax`, e.g. via `systemd-run --user --scope`). A fresh process is needed for the cap to apply, and it guarantees no nautilus global state (such as its logging setup) leaks between runs. If it goes over the cap, only that run dies, reported as out of memory.
6. **Commit.** The engine writes through an **output sink** into `runs/.staging/{run_id}/`. On success the runner moves the folder to `runs/{run_id}/`, computes headline metrics with [[Metrics]], and writes the index row. On failure the staging folder is deleted, so failed runs are never stored.

## Splits and segments

Splits are **fixed calendar dates**, never fractions of the loaded data, and live in versioned config:

```toml
[split.main_v1]
train      = ["2024-01-01", "2025-07-01"]
validation = ["2025-07-08", "2026-01-01"]
test       = ["2026-01-01", "2026-07-01"]   # lockbox
embargo    = "7d"                           # minimum gap, checked
```

- **UTC, half-open `[start, end)`.**
- Every bound is written out. `embargo` is a **minimum gap** between train and validation; the runner fails if the dates are closer than that. In the embargo nothing is traded or measured, so validation doesn't start on data that is nearly a copy of train's last days.
- Splits are **global**: plain dates, usable by any universe. An instrument without data in a split fails the coverage check. Different needs get a different named split.
- **A split with access-log entries is frozen.** Editing its dates fails; make a new one (`main_v2`) instead. The rule looks at the access log, not at stored runs, because runs can be deleted and the log can't.
- **A new split's test window must be clean.** It may not overlap any date range that already appears in the access log (as validation or test, of any split), nor the train or validation window of any existing split. Otherwise a new split could quietly reuse data you've already seen as its "untouched" test.
- **Three segments, each run separately.** Each starts flat with fresh capital. Metrics cover only the segment's own dates.
- Warm-up may read data from before the segment (e.g. validation's warm-up reads the end of train). That's not leakage: nothing is traded, fitted or measured on it.

## Test lockbox

- A run on the **test** segment is **blocked** unless `--unlock-test` is passed.
- Test runs also require a **clean working tree** (framework and strategy code).
- Every validation or test attempt, **including failed ones**, goes into the append-only access log in [[Results]].

## Parallel batches

A batch is any list of run specs: segments, parameters, symbols or strategies. Runs execute in parallel, one fresh process each, with **concurrency bounded by the memory budget**. Each child writes only its own staging folder; the parent commits, and writes the index and the access log.

## Provenance

Every run records:
- **run_id**: a UUIDv7, unique per execution and time-sortable
- **spec hash** of the resolved spec
- **git SHA of the framework and of the strategy code** (or a source hash of the strategy module), each with a dirty-tree flag
- a **data fingerprint** from the manifest entries the run read, plus any known-gap days it skipped
- the settlement currency, the seed and the universe of instruments

The **result identity** is `(spec hash, framework SHA, strategy SHA, data fingerprint)`. See [[Results]].

## Errors

Typed errors: missing data, over budget, out of memory, lockbox, dirty tree, unclean split, instrument/asset-class mismatch, strategy error.

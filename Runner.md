# Runner

**Orchestration.** Takes run specs from [[Spec]], turns them into isolated [[Engine]] runs, and writes the results to [[Results]].

## Steps, per run

1. **Resolve** the run spec: split name → dates, venue profile → values, parameters → defaults filled in and validated against the strategy, warm-up → from the strategy. Hash the resolved spec.
2. **Lockbox check** (see below).
3. **Coverage check** via [[Data]]: every instrument must have every declared data type on every trading day of the asset class's calendar in `[start − warm-up, end)`. If not, the run fails *before* starting, with a clear message.
4. **Memory pre-flight:** estimate peak memory from the manifest's row counts, refuse the run if it's over budget, and choose the streaming chunk size.
5. **Execute** the engine in an **isolated process** with a hard memory cap (a cgroup `MemoryMax`). If it goes over, only that run dies, reported as out of memory.
6. **Store** the RunOutput and provenance.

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
- **A split with logged runs is frozen.** Editing its dates fails; make a new one (`main_v2`) instead.
- **Three segments, each run separately.** Each starts flat with fresh capital. Metrics cover only the segment's own dates.
- Warm-up may read data from before the segment (e.g. validation's warm-up reads the end of train). That's not leakage: nothing is traded, fitted or measured on it.

## Test lockbox

- A run on the **test** segment is **blocked** unless `--unlock-test` is passed.
- Test runs also require a **clean working tree** (framework and strategy code).
- Every validation or test attempt, **including failed ones**, goes into the append-only access log in [[Results]].

## Parallel batches

A batch is any list of run specs: segments, parameters, symbols or strategies. Runs execute in parallel, one isolated process each, with **concurrency bounded by the memory budget**. Each child writes only its own run folder; the parent writes the index and the access log.

## Provenance

Every run records:
- **run_id**: a UUIDv7, unique per execution and time-sortable
- **spec hash** of the resolved spec
- **git SHA of the framework and of the strategy code** (or a source hash of the strategy module), each with a dirty-tree flag
- a **data fingerprint** from the manifest entries the run read
- the settlement currency, the seed and the universe of instruments

## Errors

Typed errors: missing data, over budget, out of memory, lockbox, dirty tree, strategy error.

# Architecture

Diagrams of everything on this page: [[C4 model]]. The user's view of the package: [[Library]].

Everything on this page but the *Protocol* section is `sbt2.core`, in the `sbt2-core` distribution; module names below are relative to it. The other distributions of the workspace are listed on [[Library]].

## Modules

**One module per thing it owns**: a piece of state or a set of files on disk, not one module per step. A module is a package of small files, and no class in it does more than one step. That, not the number of modules, is what keeps v1's god object from coming back.

| Module | Owns | Inside |
|---|---|---|
| [[Data]] | raw files, the catalog | `sources` (the source adapters), `download` (network → raw), `ingest` (raw → catalog, the only catalog writer), `catalog` (the reader: coverage from nautilus's catalog, notebook loaders; the writer ingest uses) |
| [[Spec]] | what to run and on which dates | parse and expand spec files, **resolve and hash**, splits, venue profiles |
| [[Strategy]] | the strategy base | the thin base over nautilus's `Strategy` (metadata, search space, bar subscriptions, warm-up gate), strategy loading and parameter resolution, the drawdown guard |
| [[Run]] | executing backtests | pre-flight (fetching missing data, checks, the test lock), `execute` (one backtest in-process: the engine), `batch` (fresh processes, the launcher, parallelism) |
| [[Results]] | stored runs | `store` (`RunOutput` and the output sink, the `ResultStore` interface and its parquet backend), `metrics`, `pricing` (priced runs and benchmarks), `costs` (costs and exposure), `comparisons`, `report` (the `Report` and tearsheets) |
| `optimise` | nothing | the optimiser interface, grid search, objectives; runs its candidates through `run.batch` |
| `api` | nothing | `sbt2.core.backtest`: the one core both front-ends call |
| [[CLI]] | nothing | thin commands over `api` and `data` |

The engine is **a function, not a module**: `run.execute(resolved_spec, sink)` runs one backtest in the current process, which is all tests need. `run.batch(...)` wraps it in fresh processes.

## Plug-ins

The core never names a specific exchange or asset class. Plug-in points carry everything specific:
- **[[Data sources]]** (`data/sources/*`): how to fetch and parse one source's raw data, and its known data gaps.
- **Venue profiles**: the simulated exchange's settings, and the source that serves its instruments (see [[Spec]]). They are configuration, not code: they live in the config folder (below), never in a package.
- **[[Asset classes]]** (`assets/*`): one profile per nautilus `AssetClass` + `InstrumentClass` pair: instrument type, calendar, annualization, carry (nautilus-native, or a custom module for a gap), margin defaults, valuation price, buy-and-hold convention.

Each plug-in point defines its interface in its own package (`data/sources/base.py`, `assets/base.py`). Plug-ins depend only on nautilus. Sources are discovered through the **entry point** `sbt2.sources`, so other packages can add them; sbt2 registers its own the same way. Modules that need one look it up from the resolved run spec (a source by name, an asset profile by its nautilus classes), never by importing a specific plug-in.

## Data flow

```
 Python: sbt2.core.backtest(...) ─┐
 CLI: sbt2 run spec.toml ─────────┴─► api ──► spec: parse · expand · resolve · hash
                                                       │
                                                       ▼
      data sources ──► data: download · ingest ◄── run: pre-flight ──► results store
                              │                  (fetch missing days,   (test lock: earlier
                              ▼                   coverage, types, lock)  test runs)
                        root/catalog                   │  one fresh process per run
                              │                        ▼
                              └──────────────► run: execute ◄── user's strategy (nautilus Strategy on the sbt2 base)
                                                       │   ◄── venue profile (nautilus settles carry)
                                                       ▼
                              results: output sink ──► runs/{run_id}/ ──► summary written last
                                                                               │
                                        optimise: rank candidates on validation ◄┤
                                                                               ▼
                                                  results: Report, metrics, tearsheets, benchmarks
```

## Dependency rules

Dependencies point one way only:

```
data/sources/*, assets/*, strategy ─► nautilus only (strategy names results' Benchmark as a type only)
user strategies ─► strategy (the strategy base), nautilus
spec     ─► strategy (metadata only), assets
data     ─► assets
results  ─► spec, data, assets             (resolved spec type, benchmark prices, annualization)
run      ─► spec, data, strategy, results, assets
optimise ─► run, results, spec
api      ─► spec, run, optimise, results
cli      ─► api, data
```

- **Type-only imports may cross layers.** An import under `TYPE_CHECKING` exists only for the type checker, so the import-linter contracts ignore it (`exclude_type_checking_imports`). This is how the strategy base types its `benchmark` as results' `Benchmark` without importing results at run time.
- Each type lives with the module that owns it: `RunSpec` in [[Spec]], `RunOutput`, the output sink and `Report` in [[Results]], the strategy base in [[Strategy]]. There is no shared-types module.
- `spec` imports strategies **only for metadata**: parameter schema, defaults, search space, warm-up. Strategies run only inside `run.execute`, in a child process.
- `download` and `ingest` never import each other. They share only each source adapter's conventions: URLs, raw paths and the instrument-id format.
- `ingest` is the only writer to the catalog. Everyone else reads through `data`.
- `run.execute` knows nothing about processes, the front-ends or where the sink writes.
- Strategies use nautilus directly, but never reach the engine or the node; they see only what a nautilus `Strategy` sees.
- Strategies live in the user's own installed package. sbt2 reaches them only through the class passed to `backtest` or the import path in a spec file, never by importing one directly.

## Root

Everything a user's data and runs produce lives under one **data root**, which every command that reads or writes data needs: `--data PATH`, else the `SBT2_DATA` environment variable; the Python API takes it per call (`root=`). There is no default and no fallback to the working directory: without either, a command exits with a usage error naming both, and creates nothing. A container mounts its data volume at a fixed path and sets `SBT2_DATA`. A different disk per folder is done with symlinks or volume mounts.

```
$SBT2_DATA/
├── settings.toml  run settings (memory budget, per-run cap, chunk sizes); optional, defaults built in
├── known_gaps.toml  days each source confirmed it lacks, one list per source; optional, none when missing
├── raw/           downloads, one folder per source, the source's own file names kept
├── catalog/       nautilus ParquetDataCatalog
└── results/       default ResultStore backend
    ├── runs/{run_id}/           one folder per run: the resolved run spec, written when the run starts; equity, fills, positions, carry ledger, [orders] as parquet and summary.parquet (written last) when it ends
    └── index                    DuckDB view over runs/*/summary.parquet; nothing writes to it
```

Venue profiles are not under the root: they are configuration, in the config folder (below). The known gaps describe the data held, so they live with it. Results hold no absolute paths, so a data root can be moved or mounted elsewhere and its runs still read back.

## Config folder

The configuration a run reads lives in one **config folder**: `sbt2 run --config PATH`, else the `SBT2_CONFIG` environment variable (`ConfigFolder` in `config.py`, like `Root` for data). It is required, with no default and no fallback to the working directory or `$XDG_CONFIG_HOME`: without either, `run` exits with a usage error naming both, and creates nothing.

```
$SBT2_CONFIG/
└── venues.toml    the venue profiles, one table per profile (see [[Spec]])
```

sbt2-core ships no defaults: no venue profile lives in the package. The defaults live in the GUI, which installs them through the server's API when it connects to a server whose config folder is empty; until then the README shows a minimal `venues.toml` to write. A missing `venues.toml` fails the run with `MissingConfigError`, naming the file. The folder is read on every run, never cached, so an edit, from the GUI or by hand, applies to the next run; a run already started is unaffected, since its resolved spec, venue arguments included, is stored in its `spec.json`.

## Protocol

The GUI talks to sbt2 only through the server (`sbt2-server`, see [[Library]]), in **protobuf** messages over a WebSocket. The protocol is the GUI's contract, and its single source of truth is the `.proto` files of its own repo, [sbt2-protocol](https://github.com/sbOogway/sbt2-protocol), in package `sbt2.protocol.v1`. sbt2 pins that repo as the `sbt2-protocol/` submodule.

```
sbt2-protocol (the sbt2-protocol/ submodule here)
├── buf.yaml            buf's lint and breaking rules
├── COPYING, COPYING.LESSER
└── sbt2/protocol/v1/
    ├── envelope.proto  ClientMessage, ServerMessage, the Hello/Welcome handshake
    ├── types.proto     messages shared by every area: Error and its ErrorCode
    └── <area>.proto    one file per area: runs, studies, config, strategies, results
```

- **Its own repo:** the protocol is public and LGPL-3.0-or-later. It formats, lints and checks itself for breaking changes against its own `main`, with prek and its own Woodpecker pipeline. A message for a new area lands there first; sbt2 then moves the submodule to that commit and regenerates.
- **Envelope:** each binary WebSocket frame is one message: a `ClientMessage` from the GUI, a `ServerMessage` from the server, each with a `request_id` and a `oneof body`. The client picks a non-zero `request_id` per request, and every answer carries it back. A server push has `request_id = 0` and the `subscription_id` it belongs to.
- **Errors:** `Error { code, message, details }` is a `ServerMessage` body answering the failed request. It lives in `types.proto`, not `envelope.proto`: the envelope imports every area, so an area that embeds an `Error` (say, per failed item) would otherwise import the file that imports it.
- **Handshake:** a connection starts with the client's `Hello` (its version), answered with `Welcome` (the server's version and its `Capability` list).
- **Field rules:** prices, quantities and money are decimal strings, never `double`; timestamps are `google.protobuf.Timestamp`; a field whose unset value means something other than zero or empty is proto3 `optional`; a removed field's number and name are `reserved` and never reused.
- **Versions:** the package is the protocol's major version. A change that `buf breaking` rejects needs a new package, `sbt2.protocol.v2`, next to `sbt2.protocol.v1`.
- **Code generation, offline with locked tools:** `scripts/generate-protocol.sh` runs `protoc` from `grpcio-tools` with mypy-protobuf's plugin, both pinned in `uv.lock`, and writes the Python modules and their stubs to `packages/sbt2-server/src/sbt2/protocol/v1/`, which is committed and never edited by hand. The GUI pins sbt2-protocol itself and generates its Rust types in its `build.rs`, with `protox` (a pure-Rust `.proto` compiler) and `prost-build`, both pinned in `Cargo.lock`; nothing in sbt2 serves it. Neither side uses Buf's registry or any other online service to generate code.
- **sbt2-core knows nothing of the protocol:** the server translates between the messages and sbt2-core's types.

## Key concepts

Full list of terms: [[Glossary]].

- **Run spec**: one backtest as written: strategy, parameters, instruments, period, split and part, venue profile, capital, seed, equity interval. A spec *file* may contain lists and expands into many run specs.
- **Resolved run spec**: the run spec with every name replaced by its contents: instrument ids, asset profile, the part's dates, venue profile values, parameters with defaults filled in, warm-up. **This is what gets hashed**, so the same hash always means the same backtest *request*.
- **RunOutput**: the raw facts a run produced: equity series, fills, positions, carry ledger and status.
- **run_id**: a UUIDv7, unique per execution. Rerunning the same spec gives the same spec hash and a new run_id.
- **Part**: train, validation or test. See [[Spec]].

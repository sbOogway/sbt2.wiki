# CLI

**A thin command layer.** No logic lives here. The CLI and the Python API (`sbt2.backtest`) are two front-ends on equal footing over `api`: every feature exists in both (see [[Library]]). Built with **typer**; the entry point is `sbt2 = "sbt2.cli:app"`.

| Command | What it does |
|---|---|
| `sbt2 download` | Fetch raw data from a source (e.g. `--source bybit`) into the root's `raw/`. |
| `sbt2 ingest` | Convert raw files from `raw/` into the catalog, for `--source`, `--symbol` (repeatable) and an inclusive `--start` / `--end` range of UTC days. `--type` picks data types (default: all the source serves); `--reingest` accepts a changed instrument spec and rebuilds its days (see [[Data]]). Days without a raw file are logged as missing; a failure exits with status 1. |
| `sbt2 data status` | Show which symbols, data types and days are in the catalog, and flag gaps. |
| `sbt2 run <spec.toml>` | Expand a spec file and execute the runs, in parallel, fetching missing data first; without `part`, runs train and validation. With an `[optimise]` table, tune on train, rank on validation and report the best parameters. Prints a summary table per part. `--part test` runs the locked final check; `--reuse-test` overrides the lock and marks the result contaminated. |
| `sbt2 report` | Generate a tearsheet or comparison for stored runs. `--benchmark` overrides the strategy's default. |
| `sbt2 runs list \| show \| delete` | Query and manage the results store. `list` groups runs by result identity. `delete` refuses test runs. |

## Options

| Option | Scope | What it does |
|---|---|---|
| `--log-level DEBUG\|INFO\|WARNING\|ERROR` | global, before the command | Level of the `sbt2` logger and of nautilus's stdout log. Default `INFO`. |
| `--log-file PATH` | global | Also write the `sbt2` log to a file. |
| `--root PATH` | global | The root: `raw/`, `catalog/`, `results/` and `settings.toml` live under it. Default `$SBT2_HOME`, else `~/.local/share/sbt2`. |

Venue profiles and source config come from sbt2 and installed plug-ins (see [[Data sources]]); nothing is read from the working directory.

Until `batch` exists (see [[Run]]), `sbt2 run` executes its runs **in-process, one after another**: it loads the spec file's runs, pre-flights every one of them, then for each opens a sink from the default [[Results]] store with its provenance and calls `execute`. On failure it logs the traceback and exits with status 1.

## Output

- Standard Python logging (levels, optional log file) plus progress bars for batches, downloads and ingests.
- **No `print` in library code.**
- The CLI configures only the `sbt2` logger (stderr, plus the optional file), never the root logger.

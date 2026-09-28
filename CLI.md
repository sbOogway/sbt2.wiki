# CLI

**A thin command layer.** No logic lives here. Built with **typer**; the entry point is `sbt2 = "sbt2.cli:app"`.

| Command | What it does |
|---|---|
| `sbt2 download` | Fetch raw data from a source (e.g. `--source bybit`) into `data/raw`. |
| `sbt2 ingest` | Convert raw files into the catalog. |
| `sbt2 data status` | Show which symbols, data types and days are in the catalog, and flag gaps. |
| `sbt2 run <spec.toml>` | Expand a spec file and execute the runs, in parallel. A few overrides are allowed, e.g. `--segment`. |
| `sbt2 report` | Generate a tearsheet or comparison for stored runs. `--benchmark` overrides the strategy's default. |
| `sbt2 runs list \| show \| delete` | Query and manage the results store. `list` groups runs by result identity. |

## Options

| Option | Scope | What it does |
|---|---|---|
| `--log-level DEBUG\|INFO\|WARNING\|ERROR` | global, before the command | Level of the `sbt2` logger and of nautilus's stdout log. Default `INFO`. |
| `--log-file PATH` | global | Also write the `sbt2` log to a file. |
| `--data PATH` | `run` | The data root: the catalog is read from `PATH/catalog` and results go to `PATH/results`. Default `data`. |

Venue profiles are read from `config/venues.toml`, relative to the working directory.

Until `batch` exists (see [[Run]]), `sbt2 run` executes its one run **in-process**: it loads the spec, opens a sink from the default [[Results]] store with the repo's provenance and calls `execute`. On failure it logs the traceback and exits with status 1.

## Output

- Standard Python logging (levels, optional log file) plus progress bars for batches and downloads.
- **No `print` in library code.**
- The CLI configures only the `sbt2` logger (stderr, plus the optional file), never the root logger.

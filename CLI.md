# CLI

**A thin command layer.** No logic lives here.

| Command | What it does |
|---|---|
| `sbt2 download` | Fetch Bybit dumps, instrument specs, funding and mark price into `data/raw`. |
| `sbt2 ingest` | Convert raw files into the catalog. |
| `sbt2 data status` | Show which symbols, data types and days are in the catalog, and flag gaps. |
| `sbt2 run <spec.toml>` | Expand a spec file and execute the runs, in parallel. A few overrides are allowed, e.g. `--segment`. |
| `sbt2 report` | Generate a tearsheet or comparison for stored runs. |
| `sbt2 runs list \| show \| delete` | Query and manage the results store. |

## Output

- Standard Python logging (levels, optional log file) plus progress bars for batches and downloads.
- **No `print` in library code.**

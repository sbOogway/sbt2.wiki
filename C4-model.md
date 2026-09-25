# C4 model

The architecture drawn as [C4](https://c4model.com) diagrams. Each level zooms into the one before:

| Level | Shows | Here |
|---|---|---|
| 1. System context | sbt2 as one box, with the people and outside systems around it | [Context](#1-system-context) |
| 2. Containers | the parts that run or store data separately: processes, file stores | [Containers](#2-containers) |
| 3. Components | the modules and parts inside one container | [Parent: data path](#3a-components-parent-process-data-path), [Parent: run path](#3b-components-parent-process-run-path), [Backtest process](#3c-components-backtest-process) |
| Dynamic | the numbered steps of one flow | [`sbt2 run`](#4-dynamic-sbt2-run) |
| Deployment | where everything runs | [Deployment](#5-deployment) |

In C4, a *container* is anything that runs or holds data on its own: a process, a database, a folder of files. It has nothing to do with Docker. The design itself is written on [[Architecture]] and the module pages; these diagrams only draw it. When the two disagree, the text wins, and the diagram gets fixed.

## 1. System context

```mermaid
C4Context
  title System context: sbt2

  Person(researcher, "Researcher", "Writes strategies and spec files, runs backtests, reads reports")

  System(sbt2, "sbt2", "Backtesting framework on nautilus_trader: data pipeline, out-of-sample discipline, isolated runs, stored results")

  System_Ext(source, "Data source", "e.g. Bybit public dumps and REST API: trades, L2, instrument specs, funding, mark price")
  System_Ext(strategies, "Strategy library", "Separate repo of plain-Python strategies, referenced by import path")
  System_Ext(bench, "External benchmark", "Optional series supplied as a file")

  Rel(researcher, sbt2, "Runs CLI commands and notebook loaders")
  Rel(researcher, strategies, "Writes")
  Rel(sbt2, source, "Downloads raw data", "HTTPS")
  Rel(sbt2, strategies, "Imports and runs")
  Rel(sbt2, bench, "Reads for reports")

  UpdateLayoutConfig($c4ShapeInRow="3", $c4BoundaryInRow="1")
```

## 2. Containers

The parent process does everything except run backtests. Each backtest runs in its own fresh child process. See [[Run]].

```mermaid
C4Container
  title Containers: sbt2

  Person(researcher, "Researcher")
  System_Ext(source, "Data source", "e.g. Bybit")
  System_Ext(strategies, "Strategy library", "plain Python")

  System_Boundary(sbt2, "sbt2") {
    Container(parent, "sbt2 CLI (parent process)", "Python", "download, ingest, spec loading, pre-flight, batch orchestration, commit, reports")
    Container(child, "Backtest process", "Python + nautilus_trader", "One fresh process per run, under a cgroup memory cap. Runs run.execute")
    Container(notebook, "Notebook", "Jupyter + pandas", "Research through the data loaders")
    ContainerDb(config, "Versioned config", "TOML in the repo", "Splits, venue profiles, per-source known gaps")

    Boundary(disk, "data/ on local disk", "never committed") {
      ContainerDb(raw, "Raw files", "data/raw", "Downloads with the source's own file names")
      ContainerDb(catalog, "Catalog + manifest", "nautilus ParquetDataCatalog", "Instruments, L2 deltas, trades, bars, carry and reference data; manifest per instrument, type, day")
      ContainerDb(accesslog, "Access log", "append-only file", "Every validation and test access, including failures")
      ContainerDb(results, "Results store", "parquet + DuckDB index", "runs/{run_id}, runs/.staging, index")
    }
  }

  Rel(researcher, parent, "sbt2 commands")
  Rel(researcher, notebook, "Explores ideas")
  Rel(researcher, strategies, "Writes")
  Rel(parent, source, "Fetches", "HTTPS")
  Rel(parent, strategies, "Imports for metadata only")
  Rel(parent, child, "Spawns with a resolved run spec", "systemd-run")
  Rel(parent, config, "Reads")
  Rel(parent, raw, "Writes, then ingests")
  Rel(parent, catalog, "Only writer; reads manifest")
  Rel(parent, accesslog, "Appends, reads")
  Rel(parent, results, "Commits, indexes, queries")
  Rel(child, strategies, "Imports and runs")
  Rel(child, catalog, "Streams the run's window")
  Rel(child, results, "Writes staging via the sink")
  Rel(notebook, catalog, "Reads via loaders")
  Rel(notebook, accesslog, "Appends")

  UpdateLayoutConfig($c4ShapeInRow="3", $c4BoundaryInRow="1")
```

## 3a. Components: parent process, data path

`download`, `ingest` and the plug-ins. `download` and `ingest` never import each other. See [[Data]], [[Data sources]] and [[Asset classes]].

```mermaid
C4Component
  title Components: parent process, data path

  Person(researcher, "Researcher")
  System_Ext(source, "Data source", "e.g. Bybit")

  Container_Boundary(parent, "sbt2 parent process") {
    Component(cli, "cli", "Python", "Thin commands. No logic")
    Boundary(mplug, "plug-ins") {
      Component(sources, "sources/*", "source adapters", "URLs, raw paths, parsers, known gaps")
      Component(assets, "assets/*", "asset classes", "Instrument type, calendar, carry module, valuation price")
    }
    Boundary(mdata, "data", "module") {
      Component(download, "download", "Python", "Network to raw files. Atomic, idempotent, retries")
      Component(ingest, "ingest", "Python", "Raw to catalog + manifest. Streaming, direct Arrow, day-atomic")
      Component(catalogread, "catalog", "Python", "Coverage, row counts, fingerprints, notebook loaders")
    }
  }

  Boundary(disk, "data/ on local disk") {
    ContainerDb(raw, "Raw files", "data/raw")
    ContainerDb(catalog, "Catalog + manifest", "ParquetDataCatalog")
  }

  Rel(researcher, cli, "download, ingest, data status")
  Rel(cli, download, "download")
  Rel(cli, ingest, "ingest")
  Rel(cli, catalogread, "data status")
  Rel(download, sources, "Where and how to fetch")
  Rel(download, source, "Fetches", "HTTPS")
  Rel(download, raw, "Writes")
  Rel(ingest, sources, "Parsers")
  Rel(ingest, assets, "Instrument type")
  Rel(ingest, raw, "Reads")
  Rel(ingest, catalog, "Only writer")
  Rel(catalogread, catalog, "Reads")

  UpdateLayoutConfig($c4ShapeInRow="3", $c4BoundaryInRow="2")
```

## 3b. Components: parent process, run path

Spec, the batch runner and results. See [[Spec]], [[Run]] and [[Results]].

```mermaid
C4Component
  title Components: parent process, run path

  Person(researcher, "Researcher")
  Container(child, "Backtest process", "Python + nautilus", "run.execute, see 3c")

  Container_Boundary(parent, "sbt2 parent process") {
    Component(cli, "cli", "Python", "Thin commands. No logic")
    Boundary(mspec, "spec", "module") {
      Component(spec, "spec", "Python", "Parse, expand, resolve, hash. Splits, lockbox, access log, venue profiles")
    }
    Boundary(mrun, "run", "module") {
      Component(batch, "batch", "Python", "Fresh process per run, memory caps, parallelism, commit")
      Component(preflight, "preflight", "Python", "Coverage, instrument type, memory budget")
    }
    Boundary(mresults, "results", "module") {
      Component(store, "store", "ResultStore interface", "Sinks, commit or discard, queries, delete")
      Component(report, "report", "Python", "Tearsheets, comparisons, benchmarks")
      Component(metrics, "metrics", "pure functions", "Returns, risk, trades, costs, exposure")
    }
    Boundary(mdata, "data", "module") {
      Component(catalogread, "catalog", "Python", "Manifest queries, benchmark prices")
    }
  }

  Boundary(disk, "data/ on local disk") {
    ContainerDb(accesslog, "Access log", "append-only file")
    ContainerDb(results, "Results store", "parquet + DuckDB")
  }

  Rel(researcher, cli, "run, report, runs")
  Rel(cli, spec, "load")
  Rel(cli, batch, "run")
  Rel(cli, report, "report, runs")
  Rel(spec, accesslog, "Appends, freezes splits")
  Rel(batch, spec, "Lockbox checks")
  Rel(batch, preflight, "Checks each run")
  Rel(preflight, catalogread, "Manifest")
  Rel(batch, child, "Spawns")
  Rel(batch, store, "Commit or discard")
  Rel(store, metrics, "Headline metrics")
  Rel(store, results, "Reads, writes")
  Rel(report, store, "Loads runs")
  Rel(report, metrics, "Full metrics")
  Rel(report, catalogread, "Benchmark prices")

  UpdateLayoutConfig($c4ShapeInRow="3", $c4BoundaryInRow="2")
```

## 3c. Components: backtest process

One backtest in one process. Only the adapter, the equity sampler and the carry module touch nautilus; the strategy pipeline is plain Python. See [[Strategy]] and [[Run]].

```mermaid
C4Component
  title Components: backtest process (one run)

  Container_Boundary(child, "Backtest process") {
    Component(execute, "run.execute", "function", "Builds the BacktestNode config from the resolved spec and runs it")
    Component(node, "BacktestNode", "nautilus", "Streams declared inputs in chunks, from segment start minus warm-up to end")
    Component(sink, "Output sink", "interface from results", "append equity, fills, positions, carry; finalize")
    Component(adapter, "Adapter", "the only nautilus Strategy", "Subscriptions, clock, warm-up gate, builds State, order actions to orders")
    Component(sampler, "Equity sampler", "nautilus Actor", "Mark-to-market equity at the valuation price, fixed grid")
    Component(venue, "Simulated venue", "nautilus built-ins", "Fee, fill, latency and margin models, liquidation")
    Component(carry, "Carry module", "SimulationModule from assets/*", "e.g. funding: charges the balance, writes the carry ledger")

    Boundary(pipeline, "Strategy pipeline", "plain Python, no nautilus engine") {
      Component(strategy, "Strategy", "plain Python", "decide(state) to intents, optional on_fill")
      Component(sizing, "Sizing", "pure", "Intents to sized targets")
      Component(reconciler, "Reconciler", "pure", "Targets, real position, working orders to order actions")
      Component(risk, "Risk guards", "pure", "Veto, cap or flatten targets")
    }
  }

  ContainerDb(catalog, "Catalog", "ParquetDataCatalog")
  ContainerDb(staging, "Results staging", "runs/.staging/{run_id}")

  Rel(execute, node, "Configures, runs")
  Rel(node, catalog, "Streams")
  Rel(node, adapter, "Data, fills, rejects")
  Rel(adapter, strategy, "State")
  Rel(strategy, sizing, "Intents")
  Rel(sizing, risk, "Targets")
  Rel(risk, reconciler, "Allowed targets")
  Rel(reconciler, adapter, "Place, cancel, replace")
  Rel(adapter, venue, "Orders")
  Rel(carry, venue, "Adjusts balance")
  Rel(sampler, venue, "Reads account")
  Rel(sampler, sink, "Equity samples")
  Rel(carry, sink, "Carry ledger")
  Rel(execute, sink, "Fills, positions, finalize")
  Rel(sink, staging, "Writes parquet")

  UpdateLayoutConfig($c4ShapeInRow="2", $c4BoundaryInRow="1")
```

## 4. Dynamic: `sbt2 run`

What happens for `sbt2 run spec.toml`, in order.

```mermaid
C4Dynamic
  title Dynamic: sbt2 run spec.toml

  Person(researcher, "Researcher")
  Component(cli, "cli", "Python")
  Component(spec, "spec", "Python")
  Component(batch, "run.batch", "Python")
  ContainerDb(accesslog, "Access log", "append-only file")
  Component(preflight, "run.preflight", "Python")
  ContainerDb(catalog, "Catalog + manifest", "ParquetDataCatalog")
  Container(child, "Backtest process", "one per run, memory cap")
  Component(store, "results.store", "ResultStore")
  ContainerDb(results, "Results store", "parquet + DuckDB")

  Rel(researcher, cli, "sbt2 run spec.toml")
  Rel(cli, spec, "Parse, expand, resolve, hash")
  Rel(cli, batch, "Resolved run specs")
  Rel(batch, spec, "Lockbox and split checks")
  Rel(spec, accesslog, "Append validation and test attempts")
  Rel(batch, preflight, "Check each run")
  Rel(preflight, catalog, "Manifest: coverage, row counts")
  Rel(batch, child, "Spawn, in parallel within the memory budget")
  Rel(child, catalog, "Stream the run's window")
  Rel(child, results, "Write staging through the sink")
  Rel(batch, store, "Commit on success, discard on failure")
  Rel(store, results, "Move into place, headline metrics, index row")

  UpdateLayoutConfig($c4ShapeInRow="4", $c4BoundaryInRow="1")
```

## 5. Deployment

Everything runs on one Fedora workstation. See [[Quality]] for CI.

```mermaid
C4Deployment
  title Deployment: sbt2

  Deployment_Node(ws, "Fedora workstation", "Linux") {
    Deployment_Node(session, "User session", "systemd --user") {
      Container(parent, "sbt2 parent process", "Python", "CLI, orchestration, commit")
      Container(notebook, "Notebook", "Jupyter")
      Deployment_Node(scope, "Transient scope, one per run", "systemd-run --user --scope, cgroup MemoryMax") {
        Container(child, "Backtest process", "Python + nautilus_trader 1.231.0")
      }
    }
    Deployment_Node(disk, "Local disk", "data/, never committed") {
      ContainerDb(raw, "Raw files", "data/raw")
      ContainerDb(catalog, "Catalog + manifest", "data/catalog")
      ContainerDb(accesslog, "Access log", "data/access_log")
      ContainerDb(results, "Results store", "data/results")
    }
    Deployment_Node(podman, "Rootless podman compose", "/opt/woodpecker") {
      Container(wpserver, "Woodpecker server", "v3")
      Container(wpagent, "Woodpecker agent", "user podman socket, label=disable")
    }
  }

  Deployment_Node(bybit, "Bybit", "first data source") {
    Container(dumps, "Public dumps and REST API", "HTTPS")
  }

  Deployment_Node(github, "GitHub", "github.com") {
    Container(repo, "sbOogway/sbt2", "git", "Framework code and this wiki")
  }

  Rel(parent, child, "Spawns")
  Rel(parent, dumps, "Downloads")
  Rel(parent, raw, "Writes")
  Rel(child, catalog, "Streams")
  Rel(child, results, "Staging")
  Rel(repo, wpserver, "Webhooks")
  Rel(wpserver, wpagent, "Pipelines")
  Rel(wpagent, repo, "Clones, reports status")

  UpdateLayoutConfig($c4ShapeInRow="3", $c4BoundaryInRow="2")
```

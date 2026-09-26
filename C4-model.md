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

  System(sbt2, "sbt2", "Backtesting framework on nautilus_trader, with its strategies: data pipeline, splits, isolated runs, stored results")

  System_Ext(source, "Data source", "e.g. Bybit public dumps and REST API: trades, L2, instrument specs, funding, mark price")
  System_Ext(bench, "External benchmark", "Optional series supplied as a file")

  Rel(researcher, sbt2, "Runs CLI commands and notebook loaders")
  Rel(sbt2, source, "Downloads raw data", "HTTPS")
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

  System_Boundary(sbt2, "sbt2") {
    Container(parent, "sbt2 CLI (parent process)", "Python", "download, ingest, spec loading, pre-flight, batch orchestration, reports")
    Container(child, "Backtest process", "Python + nautilus_trader", "One fresh process per run, under a cgroup memory cap. Runs run.execute with a strategy from strategies/")
    Container(notebook, "Notebook", "Jupyter + pandas", "Research through the data loaders")
    ContainerDb(config, "Versioned config", "TOML in the repo", "Splits, venue profiles, per-source known gaps, run settings")

    Boundary(disk, "data/ on local disk", "never committed") {
      ContainerDb(raw, "Raw files", "data/raw", "Downloads with the source's own file names")
      ContainerDb(catalog, "Catalog + manifest", "nautilus ParquetDataCatalog", "Instruments, L2 deltas, trades, bars, carry and reference data; manifest per instrument, type, day")
      ContainerDb(results, "Results store", "parquet + DuckDB view", "runs/{run_id} with a summary each; index = view over summaries")
    }
  }

  Rel(researcher, parent, "sbt2 commands")
  Rel(researcher, notebook, "Explores ideas")
  Rel(parent, source, "Fetches", "HTTPS")
  Rel(parent, child, "Spawns with a resolved run spec", "systemd-run")
  Rel(parent, config, "Reads")
  Rel(parent, raw, "Writes, then ingests")
  Rel(parent, catalog, "Only writer; reads manifest")
  Rel(parent, results, "Queries, deletes")
  Rel(child, catalog, "Streams the run's window")
  Rel(child, results, "Writes its run folder and summary via the sink")
  Rel(notebook, catalog, "Reads via loaders")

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
      Component(spec, "spec", "Python", "Parse, expand, resolve, hash. Splits, venue profiles")
    }
    Boundary(mrun, "run", "module") {
      Component(batch, "batch", "Python", "Fresh process per run, memory caps, parallelism = budget / per-run cap. Crashes on any failure")
      Component(preflight, "preflight", "Python", "Coverage, instrument type")
    }
    Boundary(mresults, "results", "module") {
      Component(store, "store", "ResultStore interface", "Sinks, summaries, index view, queries, delete")
      Component(report, "report", "Python", "Tearsheets, comparisons, benchmarks")
      Component(metrics, "metrics", "pure functions", "Returns, risk, trades, costs, exposure")
    }
    Boundary(mdata, "data", "module") {
      Component(catalogread, "catalog", "Python", "Manifest queries, benchmark prices")
    }
  }

  Boundary(disk, "data/ on local disk") {
    ContainerDb(results, "Results store", "parquet + DuckDB")
  }

  Rel(researcher, cli, "run, report, runs")
  Rel(cli, spec, "load")
  Rel(cli, batch, "run")
  Rel(cli, report, "report, runs")
  Rel(batch, preflight, "Checks each run")
  Rel(preflight, catalogread, "Manifest")
  Rel(batch, child, "Spawns")
  Rel(batch, store, "Sink per run")
  Rel(store, metrics, "Headline metrics at finalize")
  Rel(store, results, "Reads, writes")
  Rel(report, store, "Loads runs")
  Rel(report, metrics, "Full metrics")
  Rel(report, catalogread, "Benchmark prices")

  UpdateLayoutConfig($c4ShapeInRow="3", $c4BoundaryInRow="2")
```

## 3c. Components: backtest process

One backtest in one process. Only the adapter, the equity sampler, the carry module and the risk guards (through the trading state) touch nautilus; the strategy pipeline is plain Python. See [[Strategy]] and [[Run]].

```mermaid
C4Component
  title Components: backtest process (one run)

  Container_Boundary(child, "Backtest process") {
    Component(execute, "run.execute", "function", "Runs the resolved BacktestRunConfig on a BacktestNode")
    Component(node, "BacktestNode", "nautilus", "Streams declared inputs in chunks, from segment start minus warm-up to end")
    Component(sink, "Output sink", "interface from results", "append equity, carry; nautilus reports at the end; finalize writes the summary")
    Component(adapter, "Adapter", "the only nautilus Strategy", "Subscriptions, clock, warm-up gate, builds State, order actions to orders")
    Component(sampler, "Equity sampler", "nautilus Actor", "Reads mark-to-market equity from the nautilus portfolio, fixed grid")
    Component(venue, "Simulated venue", "nautilus built-ins", "Fee, fill, latency and margin models, liquidation, bracket orders")
    Component(riskengine, "RiskEngine", "nautilus", "Order limits, trading state (kill switch)")
    Component(carry, "Carry module", "SimulationModule from assets/*", "e.g. funding: charges the balance, writes the carry ledger")

    Boundary(pipeline, "Strategy pipeline", "plain Python, no nautilus engine") {
      Component(strategy, "Strategy", "plain Python, from strategies/", "decide(state) to intents, optional on_fill")
      Component(sizing, "Sizing", "pure", "Intents to sized targets")
      Component(reconciler, "Reconciler", "pure", "Targets, real position, working orders to order actions")
      Component(risk, "Risk guards", "pure", "Drawdown and exposure caps; trip the trading state")
    }
  }

  ContainerDb(catalog, "Catalog", "ParquetDataCatalog")
  ContainerDb(runfolder, "Run folder", "runs/{run_id}")

  Rel(execute, node, "Configures, runs")
  Rel(node, catalog, "Streams")
  Rel(node, adapter, "Data, fills, rejects")
  Rel(adapter, strategy, "State")
  Rel(strategy, sizing, "Intents")
  Rel(sizing, risk, "Targets")
  Rel(risk, reconciler, "Allowed targets")
  Rel(reconciler, adapter, "Place, modify, cancel")
  Rel(adapter, riskengine, "Orders, brackets")
  Rel(riskengine, venue, "Allowed orders")
  Rel(carry, venue, "Adjusts balance")
  Rel(sampler, venue, "Reads portfolio equity")
  Rel(sampler, sink, "Equity samples")
  Rel(carry, sink, "Carry ledger")
  Rel(execute, sink, "Fills, positions, account reports; finalize")
  Rel(sink, runfolder, "Writes parquet")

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
  ContainerDb(catalog, "Catalog + manifest", "ParquetDataCatalog")
  Component(preflight, "run.preflight", "Python")
  Container(child, "Backtest process", "one per run, memory cap")
  Component(store, "results.store", "ResultStore")
  ContainerDb(results, "Results store", "parquet + DuckDB")

  Rel(researcher, cli, "sbt2 run spec.toml")
  Rel(cli, spec, "Parse, expand, resolve, hash")
  Rel(cli, batch, "Resolved run specs")
  Rel(batch, preflight, "Check each run")
  Rel(preflight, catalog, "Manifest: coverage, types")
  Rel(batch, child, "Spawn, at most budget / per-run cap at once")
  Rel(child, catalog, "Stream the run's window")
  Rel(child, results, "Write the run folder through the sink; summary last")
  Rel(batch, store, "Sink per run; crash on any failure")
  UpdateRelStyle(preflight, catalog, $offsetX="-60", $offsetY="-40")
  UpdateRelStyle(batch, child, $offsetX="-20", $offsetY="130")
  UpdateRelStyle(cli, spec, $offsetX="-150", $offsetY="0")
  UpdateRelStyle(batch, store, $offsetX="10", $offsetY="120")
  UpdateLayoutConfig($c4ShapeInRow="4", $c4BoundaryInRow="1")
```

## 5. Deployment

Everything runs on one local machine. See [[Quality]] for CI.

```mermaid
C4Deployment
  title Deployment: sbt2

  Deployment_Node(ws, "Local machine", "Linux") {
    Deployment_Node(session, "User session", "systemd --user") {
      Container(parent, "sbt2 parent process", "Python", "CLI, orchestration")
      Container(notebook, "Notebook", "Jupyter")
      Deployment_Node(scope, "Transient scope, one per run", "systemd-run --user --scope, cgroup MemoryMax") {
        Container(child, "Backtest process", "Python + nautilus_trader 1.231.0")
      }
    }
    Deployment_Node(disk, "Local disk", "data/, never committed") {
      ContainerDb(raw, "Raw files", "data/raw")
      ContainerDb(catalog, "Catalog + manifest", "data/catalog")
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
    Container(repo, "sbOogway/sbt2", "git", "Framework, strategies and this wiki")
  }

  Rel(parent, child, "Spawns")
  Rel(parent, dumps, "Downloads")
  Rel(parent, raw, "Writes")
  Rel(child, catalog, "Streams")
  Rel(child, results, "Run folder")
  Rel(repo, wpserver, "Webhooks")
  Rel(wpserver, wpagent, "Pipelines")
  Rel(wpagent, repo, "Clones, reports status")

  UpdateLayoutConfig($c4ShapeInRow="3", $c4BoundaryInRow="2")
```

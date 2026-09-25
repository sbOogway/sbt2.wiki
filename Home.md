# sbt2

sbt2 is a backtesting engine built on [nautilus_trader](https://nautilustrader.io). It is a from-scratch rewrite of [sbt](https://github.com/sbOogway/sbt), which grew too messy to maintain. See [[Lessons from v1]].

It is **source- and asset-agnostic**: data sources plug in as adapters (see [[Data sources]]), and the rest of the system only sees nautilus types. It supports full L2 order book and trade data.

## Guiding principles

- **Use nautilus wherever it already does the job.** Write code only for real gaps (e.g. funding payments).
- **Results must be trustworthy before they are convenient.** That means real instrument specs, real costs, funding in PnL and no look-ahead.
- **Out-of-sample data is protected by construction**, not by discipline.
- **Memory safety for L2:** data is streamed and runs are isolated. A single run can never take the machine down.
- **Strategies are plain Python.** They're testable without the engine, and nautilus is touched in exactly one place.
- **Docs live here, at the architecture level.** Code-level detail belongs in docstrings next to the code.

## Pages

- [[Architecture]]: module map, data flow, dependency rules
- [[Data sources]]: pluggable source adapters
- Modules: [[Download]] · [[Ingest]] · [[Spec]] · [[Strategy]] · [[Venue]] · [[Engine]] · [[Analysis]] · [[Research]] · [[CLI]]
- [[Quality]]: testing and CI
- [[Decisions]]: what we chose and why
- [[Deferred]]: parked for later
- [[Lessons from v1]]

## Status

Design phase. No code yet.

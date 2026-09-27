# sbt2

sbt2 is a backtesting engine built on [nautilus_trader](https://nautilustrader.io). It is a from-scratch rewrite of [sbt](https://github.com/sbOogway/sbt), which grew too messy to maintain. See [[Lessons from v1]].

It is **general-purpose**: data sources and asset classes plug in (see [[Data sources]] and [[Asset classes]]), and the core only sees nautilus types. It supports everything from bars to full L2 order book and trade data.

The first use case is crypto perpetuals, documented on its own pages ([[Crypto perpetuals]], [[Source Bybit]]). The framework pages don't depend on it.

## Guiding principles

- **Use nautilus wherever it already does the job.** sbt2 is built on nautilus v2, whose Rust core settles funding, records mark-to-market equity, builds bars and writes the catalog. Write code only for real gaps (e.g. the strategy pipeline, splits, stored results).
- **Results must be trustworthy before they are convenient.** That means real instrument specs, real costs, carry costs (funding, borrow, rollover) in PnL and no look-ahead.
- **Memory safety for L2:** data is streamed and runs are isolated. A single run can never take the machine down.
- **Strategies are plain Python.** They're testable without the engine, and nautilus is touched in exactly one place.
- **Docs live here, at the architecture level.** Code-level detail belongs in docstrings next to the code.

## Pages

- [[Architecture]]: module map, data flow, dependency rules
- [[C4 model]]: the architecture as C4 diagrams (context, containers, components, dynamic, deployment)
- Plug-ins: [[Data sources]] · [[Asset classes]]
- Modules: [[Data]] · [[Spec]] · [[Strategy]] · [[Run]] · [[Results]] · [[CLI]]
- [[Quality]]: testing and CI
- [[Glossary]]: terms used in this wiki
- [[Decisions]]: what we chose and why
- [[Deferred]]: parked for later
- [[Lessons from v1]]

## Status

Design phase. No code yet.

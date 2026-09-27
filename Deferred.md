# Deferred

Parked on purpose. Not forgotten.

| Item | Notes |
|---|---|
| `research` module | Added when the optimizer lands, on top of [[Run]]'s `batch`; notebook loaders stay in [[Data]]. |
| Optimizer | Will live in `research`, built on parallel batches. |
| Walk-forward | Will generate rolling splits, reusing [[Spec]]'s split machinery. |
| Delisted symbols / point-in-time universes | Needed to remove survivorship bias in cross-sectional strategies. Until then, cross-sectional runs carry a warning. |
| Multi-strategy accounts | Several strategies sharing one account. |
| More asset classes and data sources | Added as plug-ins; see [[Asset classes]] and [[Data sources]]. |

## Open verification items

- Does `chunk_size` streaming handle `OrderBookDelta` + `TradeTick` correctly, including `F_LAST` batching across chunk boundaries? Planned as the first spike: stream a week of L2 for one symbol and measure peak memory.
- Source-specific open items live on each source's page, e.g. [[Source Bybit]].
- Does a per-run cgroup `MemoryMax` (e.g. via `systemd-run --user --scope`) work reliably for `run.batch`'s child processes? It applies per fresh process, which is why runs never reuse pool workers. It is the only memory guard (there's no pre-flight estimate). Measure the startup cost of a fresh interpreter + nautilus import per run, and pick default `memory.per_run` and chunk sizes from the L2 spike.
- Does `PortfolioConfig(use_mark_prices=True)` value positions from `MarkPriceUpdate` in a backtest as expected? Check against a hand computation in the first golden run.
- Do brackets and `modify_order` on the simulated venue behave as the reconciler assumes, including partial fills of the entry?
- Can nautilus read a day file with zero rows (e.g. a day without trades) named with the day's bounds? If not, such days go on the known-gaps list.
- **Pick the nautilus pin:** the first v2 release whose Python catalog streams `FundingRateUpdate`. 2.0.0rc5 doesn't: its `BacktestNode` silently streams zero funding updates from the catalog. **Verified on the `develop` wheel `2.0.0rc6.dev20260927`** (from `packages.nautechsystems.io`): a hand-written funding file streamed through `BacktestNode`, all 3 updates reached the strategy and each settled −5.00 USDT on a 1 BTC long at a 50,000 mark. Pin 2.0.0rc6 once it's released, or that dev wheel until then.
- Funding at the same timestamp as a fill: a position opened exactly at a funding time pays that funding (seen on rc6). Pin this in a golden test so a nautilus change in event ordering is caught.
- Is streaming trades fast enough for bar strategies, now that bars are built at run time instead of stored? If not: an ingest step that replays trades through nautilus and stores its `INTERNAL` bars with `write_bars`, so the bar rules stay nautilus's own.
- Does nautilus's tearsheet take custom panels (cost waterfall, per-instrument) through `register_chart` as expected when built offline with `create_tearsheet_from_stats`?

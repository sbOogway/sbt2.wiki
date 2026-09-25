# Deferred

Parked on purpose. Not forgotten.

| Item | Notes |
|---|---|
| Optimizer | Will live in [[Research]], built on parallel batches. |
| Walk-forward | Will generate rolling splits, reusing the engine's segments. |
| Failed attempts in the out-of-sample access log | Failed runs aren't stored, so should failed validation/test attempts still be logged? Decide at implementation. Relatedly, deleting runs also erases access history. |
| Delisted symbols / point-in-time universes | Needed to remove survivorship bias in cross-sectional strategies. Until then, cross-sectional runs carry a warning. |
| Multi-strategy accounts | Several strategies sharing one account. |
| More asset classes and data sources | Added as plug-ins; see [[Asset classes]] and [[Data sources]]. |

## Open verification items

- Does `chunk_size` streaming handle `OrderBookDelta` + `TradeTick` correctly, including `F_LAST` batching across chunk boundaries? Planned as the first spike: stream a week of L2 for one symbol and measure peak memory.
- Source-specific open items live on each source's page, e.g. [[Source Bybit]].
- Is QuantStats compatible with Python 3.14 and current pandas?

# Deferred

Parked on purpose. Not forgotten.

| Item | Notes |
|---|---|
| Optimizer | Will live in [[Research]], built on parallel batches. |
| Walk-forward | Will generate rolling splits, reusing the engine's segments. |
| Failed attempts in the out-of-sample access log | Failed runs aren't stored, so should failed validation/test attempts still be logged? Decide at implementation. Relatedly, deleting runs also erases access history. |
| RPI trades | Retail Price Improvement trades are marked in the dump. Currently absent on perps, but present on spot. |
| Depth-10 snapshots | Sampled top-of-book data for cheaper strategies. Add when a strategy needs it. |
| Delisted symbols / point-in-time universes | Needed to remove survivorship bias in cross-sectional strategies. Until then, cross-sectional runs carry a warning. |
| Multi-strategy accounts | Several strategies sharing one account. |
| Other asset classes | The design keeps this possible; each class runs separately. |

## Open verification items

- Does `chunk_size` streaming handle `OrderBookDelta` + `TradeTick` correctly, including `F_LAST` batching across chunk boundaries? Planned as the first spike: stream a week of XAUT L2 and measure peak memory.
- Does nautilus's Bybit instrument provider work without API keys?
- How does nautilus's liquidation compare with Bybit's rules?
- Is QuantStats compatible with Python 3.14 and current pandas?

# Crypto perpetuals

The first [[asset class|Asset classes]]. First data source: [[Source Bybit]] (linear perps, L2 and trades).

## Definition

| Concern | Choice |
|---|---|
| Instrument | `CryptoPerpetual`, from the exchange's real spec |
| Calendar | 24/7, no sessions |
| Annualization | 365 days |
| Account | margin account in the settlement currency (USDT for linear perps), netting (one-way mode), leverage |
| Liquidation | venue config `liquidation_enabled`, `liquidation_trigger_ratio`, `liquidation_cancel_open_orders` |
| Carry | the funding module (below) |
| Reference prices | mark price |
| Valuation price | mark price, for mark-to-market equity: `PortfolioConfig(use_mark_prices=True)`, fed by `MarkPriceUpdate` from the catalog |
| Buy-and-hold convention | the **perp's own price series** held with no funding, paying only the entry taker fee. Behaves like spot without needing spot data. |

## Funding module

Nautilus 1.231 delivers `FundingRateUpdate` data to strategies, but **nothing charges or credits the account**. Without this module, every backtest that holds a position acts as if funding were zero.

The funding module is the carry module for perps (see [[Asset classes]]). At each funding time it charges or credits `position size × mark price × funding rate` to the account and records the payment in the carry ledger. The funding interval comes from each instrument's spec. It's usually 8h, but some instruments, e.g. XAUT, use 4h.

Funding rates and mark prices are downloaded by the source and ingested into the catalog as `FundingRateUpdate` / `MarkPriceUpdate`. They stream with the run, and the module reads the latest values from the nautilus cache at each funding time.

## Decisions

| Decision | Why |
|---|---|
| Funding module as a `SimulationModule` | Nautilus's fees, fills, latency, margin and liquidation cover everything else. Funding is the only gap. |
| Funding uses mark price | That's what perp exchanges charge on. |
| 365-day annualization | Crypto trades every day. v1 used 252. |
| Benchmark = perp price, no funding, entry fee only | A perp benchmark that pays funding blurs the comparison; spot data isn't downloaded, and the perp price tracks spot closely. |
| Mark-to-market at mark price | The exchange values positions at mark price for margin and liquidation too. |

## Open items

- Delisted symbols aren't served by the first source, so cross-sectional runs carry a **survivorship warning**.
- How does nautilus's liquidation compare with the exchange's rules?

# Venue

**The simulated exchange.** It is mostly **configuration of nautilus built-ins**, plus one custom piece. Strategies know nothing about it.

## Profiles

A named profile (e.g. `bybit_linear`) selects:

| Concern | Nautilus built-in |
|---|---|
| Fees | `MakerTakerFeeModel`: maker/taker rates from the instrument, base tier by default |
| Fills | One of nautilus's fill models (`OneTickSlippageFillModel`, `SizeAwareFillModel`, `ProbabilisticFillModel`, …). With L2 data, market orders walk the real book. |
| Latency | `LatencyModel` |
| Margin | `StandardMarginModel` / `LeveragedMarginModel` |
| Liquidation | venue config `liquidation_enabled`, `liquidation_trigger_ratio`, `liquidation_cancel_open_orders` |
| Account | margin account in the settlement currency (e.g. USDT), netting (one-way mode), leverage, starting balance |

Rules carried over from v1's mistakes:
- Slippage is **never** folded into fees.
- Bar strategies fill on the next bar, never the same one.
- Instruments are real specs, never guessed.

## Funding module (the one real gap)

Nautilus 1.231 delivers `FundingRateUpdate` data to strategies, but **nothing charges or credits the account**. Without this module, every backtest that holds a position acts as if funding were zero.

The funding module is a nautilus `SimulationModule`, the official extension hook nautilus itself uses for FX rollover interest. At each funding time it:

1. looks at open positions,
2. charges or credits `position size × mark price × funding rate` to the account balance,

so funding appears in equity, PnL and every metric. The funding interval comes from each instrument's spec. It's usually 8h, but some instruments, e.g. XAUT, use 4h.

## Multi-asset later

Venue modules are per asset class. Funding applies to perps, rollover to FX, and borrow costs and dividends would apply to equities. Different asset classes run as **separate backtests**, never mixed in one account.

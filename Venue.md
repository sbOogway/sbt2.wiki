# Venue

**The simulated exchange.** It is mostly **configuration of nautilus built-ins**, plus the modules of the run's [[asset class|Asset classes]]. Strategies know nothing about it.

## Profiles

A named venue profile names the **venue** (e.g. `BYBIT`) and the **asset class** of the run, and selects:

| Concern | Nautilus built-in |
|---|---|
| Fees | `MakerTakerFeeModel` (rates from the instrument) or another fee model |
| Fills | One of nautilus's fill models (`OneTickSlippageFillModel`, `SizeAwareFillModel`, `ProbabilisticFillModel`, …). With L2 data, market orders walk the real book. |
| Latency | `LatencyModel` |
| Margin | `StandardMarginModel` / `LeveragedMarginModel`, or a cash account |
| Liquidation | venue config, where the asset class has it |
| Account | account type, settlement currency, netting or hedging, leverage, starting balance |

Rules carried over from v1's mistakes:
- Slippage is **never** folded into fees.
- Bar strategies fill on the next bar, never the same one.
- Instruments are real specs, never guessed.

## Carry modules

Some costs aren't trades: funding on perps, rollover on FX, borrow fees and dividends on equities. Nautilus doesn't charge all of them. An asset class fills that gap with a **carry module**: a nautilus `SimulationModule`, the official extension hook nautilus itself uses for FX rollover interest.

A carry module reads its inputs (e.g. funding rates, mark prices) from the nautilus cache. They come from the catalog and stream with the run like any other data. It:
1. at each charge time, looks at open positions,
2. charges or credits the account balance,
3. records every payment in a **carry ledger**, so reports can break costs down,

so carry appears in equity, PnL and every metric. The asset class's page describes its own module, e.g. funding on [[Crypto perpetuals]].

Different asset classes run as **separate backtests**, never mixed in one account.

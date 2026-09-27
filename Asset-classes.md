# Asset classes

The framework core never assumes a particular asset class. Anything that differs between asset classes is supplied by an **asset-class plug-in**, the same way [[Data sources]] supply raw data.

| An asset class defines | Used by | Example (crypto perps) |
|---|---|---|
| Nautilus instrument type | [[Data]] (ingest), [[Run]] (pre-flight check) | `CryptoPerpetual` |
| Trading calendar | [[Run]] (coverage checks, equity sampling), [[Results]] (annualization) | 24/7 |
| Annualization basis | [[Results]] metrics | 365 days |
| Carry | [[Run]]: nautilus-native settlement, or a custom carry module where nautilus has none | funding, native in nautilus |
| Margin and liquidation defaults | venue profiles ([[Spec]]) | leveraged margin, liquidation on |
| Reference prices needed | [[Data]] (download), carry, valuation, benchmarks | mark price |
| Valuation price | [[Run]]: nautilus portfolio valuation (`PortfolioConfig.use_mark_prices`), recorded in its equity snapshots; [[Results]] benchmarks | mark price |
| Buy-and-hold convention | [[Results]] benchmarks | perp price, no funding, entry fee only |

One run uses one asset class and one settlement currency. The run's asset class is named by its **venue profile** (see [[Spec]]); pre-flight checks every instrument's type against it. Different asset classes run as **separate backtests**, never mixed in one account.

## Carry

Some costs aren't trades: funding on perps, rollover on FX, swaps on CFDs, borrow fees and dividends on equities. They must appear in equity, PnL and every metric.

**Nautilus first.** v2 settles perp funding in its simulated venue, and ships `FXRolloverInterestModule` and `CfdSwapModule` for FX and CFDs. An asset class uses those as they are.

**A custom carry module only for a real gap** (e.g. equity borrow fees): a nautilus `SimulationModule` written in Python, the hook nautilus's own FX and CFD modules use. It reads its inputs from the data streamed with the run and returns the balance adjustments; it also keeps its own payment records for the carry ledger.

The **carry ledger** lists every carry payment so reports can break costs down. For native funding it is read from nautilus's `PositionAdjusted` (`Funding`) events. The asset class's page describes its carry, e.g. [[Crypto perpetuals]].

| Asset class | Status | Page |
|---|---|---|
| Crypto perpetuals | first | [[Crypto perpetuals]] |

# Asset classes

The framework core never assumes a particular asset class. Anything that differs between asset classes is supplied by an **asset-class plug-in**, the same way [[Data sources]] supply raw data.

| An asset class defines | Used by | Example (crypto perps) |
|---|---|---|
| Nautilus instrument type | [[Data]] (ingest), [[Run]] (pre-flight check) | `CryptoPerpetual` |
| Trading calendar | [[Run]] (coverage checks, equity sampling), [[Results]] (annualization) | 24/7 |
| Annualization basis | [[Results]] metrics | 365 days |
| Carry module | [[Run]] (added to the venue) | funding |
| Margin and liquidation defaults | venue profiles ([[Spec]]) | leveraged margin, liquidation on |
| Reference prices needed | [[Data]] (download), carry module | mark price |
| Valuation price | [[Run]]: nautilus portfolio valuation (`PortfolioConfig.use_mark_prices`), read by the equity sampler | mark price |
| Buy-and-hold convention | [[Results]] benchmarks | perp price, no funding, entry fee only |

One run uses one asset class and one settlement currency. The run's asset class is named by its **venue profile** (see [[Spec]]); pre-flight checks every instrument's type against it. Different asset classes run as **separate backtests**, never mixed in one account.

## Carry modules

Some costs aren't trades: funding on perps, rollover on FX, borrow fees and dividends on equities. Nautilus doesn't charge all of them. An asset class fills that gap with a **carry module**: a nautilus `SimulationModule`, the official extension hook nautilus itself uses for FX rollover interest.

A carry module reads its inputs (e.g. funding rates, mark prices) from the nautilus cache. They come from the catalog and stream with the run like any other data. It:
1. at each charge time, looks at open positions,
2. charges or credits the account balance,
3. records every payment in a **carry ledger**, so reports can break costs down,

so carry appears in equity, PnL and every metric. The asset class's page describes its own module, e.g. funding on [[Crypto perpetuals]].

| Asset class | Status | Page |
|---|---|---|
| Crypto perpetuals | first | [[Crypto perpetuals]] |

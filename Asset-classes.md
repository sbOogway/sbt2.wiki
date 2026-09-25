# Asset classes

The framework core never assumes a particular asset class. Anything that differs between asset classes is supplied by an **asset-class plug-in**, the same way [[Data sources]] supply raw data.

| An asset class defines | Used by | Example (crypto perps) |
|---|---|---|
| Nautilus instrument type | [[Ingest]] | `CryptoPerpetual` |
| Trading calendar | [[Runner]] (coverage checks), [[Engine]] (equity sampling), [[Metrics]] (annualization) | 24/7 |
| Annualization basis | [[Metrics]] | 365 days |
| Carry module | [[Venue]] | funding |
| Margin and liquidation defaults | [[Venue]] | leveraged margin, liquidation on |
| Reference prices needed | [[Download]], carry module | mark price |
| Valuation price | [[Engine]] equity sampler (mark-to-market) | mark price |
| Buy-and-hold convention | [[Analysis]] benchmarks | perp price, no funding, entry fee only |

One run uses one asset class and one settlement currency. The run's asset class is named by its **venue profile** (see [[Venue]]); the runner checks every instrument's type against it.

| Asset class | Status | Page |
|---|---|---|
| Crypto perpetuals | first | [[Crypto perpetuals]] |

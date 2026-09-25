# Asset classes

The framework core never assumes a particular asset class. Anything that differs between asset classes is supplied by an **asset-class plug-in**, the same way [[Data sources]] supply raw data.

| An asset class defines | Used by | Example (crypto perps) |
|---|---|---|
| Nautilus instrument type | [[Ingest]] | `CryptoPerpetual` |
| Trading calendar | [[Engine]] (coverage checks), [[Analysis]] (annualization, equity sampling) | 24/7 |
| Annualization basis | [[Analysis]] | 365 days |
| Carry module | [[Venue]] | funding |
| Margin and liquidation defaults | [[Venue]] | leveraged margin, liquidation on |
| Reference prices needed | [[Download]], carry module | mark price |
| Default benchmark | [[Analysis]] | spot buy-and-hold |

One run uses one asset class and one settlement currency.

| Asset class | Status | Page |
|---|---|---|
| Crypto perpetuals | first | [[Crypto perpetuals]] |

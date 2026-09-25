# Analysis

**How did it do, and why?** Benchmarks, comparisons and reports, read from [[Results]]. The formulas live in [[Metrics]]. Analysis never runs backtests and never writes runs.

## Metrics

All formulas come from [[Metrics]]: mark-to-market equity, segment dates only, annualization from the asset class's calendar. Analysis adds per-instrument breakdowns and the cost waterfall (gross → fees → carry → net) to reports.

## Benchmarks

Optional and **chosen per strategy**: the strategy declares a default in its metadata, and `sbt2 report --benchmark` can override it. The benchmark is not part of the run spec, because it doesn't change the backtest. A market-neutral strategy compared against a long-only index would be misleading.
- **Buy and hold** one instrument; the asset class's buy-and-hold convention defines how it's held (e.g. for crypto perps: the perp price series, no funding, entry fee only)
- **Equal-weight basket** of the universe
- **External series** supplied as a file
- **None / cash**

Benchmarks are computed from our own data (via [[Data]]), on the same segment and the same sampling grid.

## Reports

Generated **on demand**, never automatically after every run.
- **Single run:** a QuantStats-style tearsheet, with the benchmark overlaid when one is set.
- **Comparisons:** train vs validation with the degradation stated plainly, and batch tables across parameters, symbols or strategies.

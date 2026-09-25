# Metrics

**Pure metric formulas.** Equity, fills, positions and a calendar in; numbers out. No I/O, no storage, no reports.

It is its own module so two callers can share it without depending on each other:
- the [[Runner]] computes **headline metrics** for the results index when it commits a run;
- [[Analysis]] computes the full set for tearsheets and comparisons.

## Rules

- Built on **mark-to-market equity** from the engine's equity sampler, never realized PnL alone.
- Computed over the **segment's dates only**. Warm-up is excluded.
- **Annualization comes from the asset class's calendar**, passed in by the caller.
- Nautilus's statistic classes can be reused as formulas, fed with our mark-to-market returns rather than its defaults (252-day annualization, realized-PnL returns).

## Metrics

| Group | Metrics |
|---|---|
| Performance | total and annualized return, volatility, Sharpe, Sortino, max drawdown and its duration, Calmar |
| Trades | count, win rate, average win vs average loss, profit factor, expectancy, holding time, turnover |
| Costs | gross PnL → fees → carry (from the carry ledger) → net PnL |
| Exposure | gross and net leverage over time, time in market |
| Per instrument | the same numbers, split by symbol |

**Headline metrics** (stored in the index): net return, annualized return, Sharpe, max drawdown, trade count, total fees, total carry.

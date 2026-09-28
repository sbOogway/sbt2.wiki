# Quality

v1 had no lint, no type checking and no CI. v2 has all of them from day one.

| Safeguard | Purpose |
|---|---|
| **Synthetic test data** | A small generated dataset, so tests run fast with no downloads. |
| **Golden-run tests** | A fixed spec must keep producing the same numbers. This catches refactors or nautilus upgrades that change results. |
| **Nautilus characterization tests** | Pin every nautilus behavior the design relies on, so a wheel upgrade names the assumption it broke. See *Nautilus characterization tests* below. |
| **Funding round-trip test** | The hand-written funding-rate file must stream back through a `BacktestNode` as the same `FundingRateUpdate`s and settle the expected payment. See [[Data]]. Part of the characterization tests. |
| **Book verification** | Replayed L2 deltas must match the next snapshot. See [[Data]]. |
| **Lint + type checking** | ruff and a type checker, enforced. |
| **CI** | **Woodpecker CI** (v3), self-hosted with rootless Podman, with GitHub as the forge. Pull requests from forks need approval before they run. |

nautilus_trader **v2** is **pinned to an exact release**, currently `2.0.0rc6.dev20260927`.

That's a `nightly` wheel, not on PyPI, so the project adds Nautech's package index for this one package only and the lockfile records the exact wheel:

```toml
[[tool.uv.index]]
name = "nautech"
url = "https://packages.nautechsystems.io/simple"
explicit = true

[tool.uv.sources]
nautilus-trader = { index = "nautech" }
```

with `"nautilus_trader==2.0.0rc6.dev20260927"` in the dependencies. CI installs from the lockfile. Nautilus is never built from source here: it needs more memory than the local machine has.

**Retention on Nautech's index** (nautilus README, "Retention policies"):
- `develop` wheels (`.devYYYYMMDD+run`, a CI run number) keep **only the most recent build**, so the next merged commit deletes them. **Never pin one.** The earlier pin `2.0.0rc6.dev20260927+18861` was one, and CI got a 404 the next day.
- `nightly` wheels (`.devYYYYMMDD`) keep the **30 most recent publication dates**, so roughly a month.
- PyPI releases are permanent.

A nightly pin therefore expires. Before it ages out, move to a PyPI release, or bump to a newer nightly through the upgrade steps below.

Upgrading: release candidates still change the API (rc5 → rc6 renamed methods and fee-model arguments), so upgrades are deliberate. Bump the pin, run `uv run pytest -m characterization` first, then the golden-run tests. A golden run includes funding, so a nautilus change to funding settlement fails CI.

## Nautilus characterization tests

Characterization tests record how nautilus behaves **today** on the pinned wheel, whether or not that behavior is documented. They live in `tests/characterization/nautilus/` under the `characterization` pytest marker. They use a few synthetic ticks, need no network and run in CI with the rest of the suite.

Each test protects a design decision. When one fails after an upgrade, the decision it names has to be re-checked before the pin moves.

| Test file | Pinned behavior | Protects |
|---|---|---|
| `test_funding_settlement.py` | Funding = rate × **mark** notional, recorded as a `PositionAdjusted` (`FUNDING`); never settles without `interval`; settles **only when `ts_event` is an exact multiple of `interval` since the Unix epoch**; a position opened at the funding timestamp pays it, one opened 1 ns later doesn't | Native funding in [[Crypto perpetuals]], the carry ledger in [[Results]], funding ingest in [[Source Bybit]] |
| `test_venue.py` | A venue without an explicit `fee_model` is refused; positions are valued at mark price by default and at quotes with `use_mark_prices=False` | Venue profiles in [[Spec]], valuation in [[Run]] |
| `test_portfolio_snapshots.py` | The default equity curve snapshots at start, every UTC midnight and end; `equity_curve=False` turns it off; `snapshot_interval_ms` samples only while a position is open | Equity from portfolio snapshots in [[Run]] |
| `test_internal_bars.py` | `INTERNAL` time bars built from trades close on the right edge, include a trade exactly on the boundary, and never emit the trailing partial bar | Bars built at run time in [[Data]] |
| `test_catalog.py` | Files are named after the `start`/`end` passed to the writer (after the first and last timestamps without them); adjacent day files form one covered interval; a missing day is reported exactly; there is no Python funding writer; a hand-written funding file in nautilus's schema reads back unchanged | Day files and coverage in [[Data]] |
| `test_backtest_node.py` | `BacktestNode` streams quotes, mark prices and funding from the catalog and the venue settles the funding; with `dispose_on_completion=False` the cache and snapshots stay readable; the default disposal **silently empties** the engine cache | `execute` in [[Run]], the funding round trip |

Findings from these tests that the design depends on:

- **Funding timestamps must be exact.** A record that is off its epoch-aligned interval boundary, even by 1 ns, is never charged and nothing reports it. See [[Source Bybit]].
- **`dispose_on_completion=False` is required.** With the default, the run returns normally but the cache has no account, positions or funding adjustments. See [[Run]].

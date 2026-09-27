# Quality

v1 had no lint, no type checking and no CI. v2 has all of them from day one.

| Safeguard | Purpose |
|---|---|
| **Synthetic test data** | A small generated dataset, so tests run fast with no downloads. |
| **Golden-run tests** | A fixed spec must keep producing the same numbers. This catches refactors or nautilus upgrades that change results. |
| **Funding round-trip test** | The hand-written funding-rate file must stream back through a `BacktestNode` as the same `FundingRateUpdate`s and settle the expected payment. See [[Data]]. |
| **Book verification** | Replayed L2 deltas must match the next snapshot. See [[Data]]. |
| **Lint + type checking** | ruff and a type checker, enforced. |
| **CI** | **Woodpecker CI** (v3), self-hosted with rootless Podman, with GitHub as the forge. Pull requests from forks need approval before they run. |

nautilus_trader **v2** is **pinned to an exact release**, currently `2.0.0rc6.dev20260927+18861`.

That's a `develop` wheel, not on PyPI, so the project adds Nautech's package index for this one package only and the lockfile records the exact wheel:

```toml
[[tool.uv.index]]
name = "nautech"
url = "https://packages.nautechsystems.io/simple"
explicit = true

[tool.uv.sources]
nautilus-trader = { index = "nautech" }
```

with `"nautilus_trader==2.0.0rc6.dev20260927+18861"` in the dependencies. CI installs from the lockfile. Nautilus is never built from source here: it needs more memory than the local machine has.

Upgrading: release candidates still change the API (rc5 → rc6 renamed methods and fee-model arguments), so upgrades are deliberate and must pass the golden-run and round-trip tests. A golden run includes funding, so a nautilus change to funding settlement fails CI.

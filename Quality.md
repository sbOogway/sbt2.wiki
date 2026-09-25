# Quality

v1 had no lint, no type checking and no CI. v2 has all of them from day one.

| Safeguard | Purpose |
|---|---|
| **Synthetic test data** | A small generated dataset, so tests run fast with no downloads. |
| **Golden-run tests** | A fixed spec must keep producing the same numbers. This catches refactors or nautilus upgrades that change results. |
| **Arrow round-trip test** | The direct-Arrow catalog writer must match the public nautilus write path exactly. See [[Ingest]]. |
| **Book verification** | Replayed L2 deltas must match the next snapshot. See [[Ingest]]. |
| **Lint + type checking** | ruff and a type checker, enforced. |
| **CI** | **Woodpecker CI** (v3), self-hosted with rootless Podman, with GitHub as the forge. Pull requests from forks need approval before they run. |

nautilus_trader is **pinned** (currently 1.231.0). Upgrades are deliberate and must pass the golden-run and round-trip tests.

# Core

**Shared types, nothing else.** A leaf module: it depends on nothing of ours, and every other module may import it. It exists so modules can exchange data without depending on each other just for a type.

| Type | Produced by | Consumed by |
|---|---|---|
| `RunSpec` | [[Spec]] | [[Runner]] |
| `ResolvedRunSpec` | [[Runner]] (resolve) | [[Engine]], [[Results]], [[Analysis]] |
| `RunOutput` schema | [[Engine]] (through its output sink) | [[Results]], [[Metrics]], [[Analysis]] |
| Intents (`TargetPosition`, `TargetQuotes`, `Flatten`) | strategies | [[Strategy]] pipeline |
| Output sink interface | [[Runner]] supplies it | [[Engine]] writes to it |
| Plug-in interfaces (source adapter, asset class) | `sources/*`, `assets/*` | [[Download]], [[Ingest]], [[Venue]], [[Runner]], [[Analysis]] |
| Typed errors | everyone | [[Runner]], [[CLI]] |

Rules:
- **No logic** beyond validation of the types themselves.
- **No nautilus engine imports.** Nautilus value types (e.g. `InstrumentId`) are fine.

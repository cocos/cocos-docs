# Configuration and Policy

Thermal configuration has two layers:

- **ThermalConfig**: controller construction parameters; only takes effect on the **first** `enable(config)`;
- **ThermalAutoPolicy**: the automatic-mode policy; `setAutoPolicy()` **can be changed at runtime**, and accepts a partial object.

## ThermalConfig

Only takes effect on the **first** `enable()`. Later configs are ignored and a warning is logged; use the corresponding setters to change parameters at runtime.

| Field | Default | Description | Runtime change |
| :-- | :-- | :-- | :-- |
| `triggerPercent` | 10 | Percentage over the frame-time budget that triggers a downgrade decision | `setThreshold(pct)` |
| `minFrameRate` | 30 | Frame-rate floor; downgrades never go below it | No |
| `minScale` | 0.7 | Resolution floor; configurable range 0.3–1.0 | No |
| `windowSeconds` | 20 | Sampling window (seconds); frame times are averaged over it | No (next enable) |
| `warmupSeconds` | 20 | Warm-up (seconds); no decision is made during it, avoiding false downgrades from startup jank | No |
| `spikeCapFactor` | 3 | Per-frame spike cap factor (relative to the frame-time budget), preventing a single spike from triggering a downgrade | No |
| `enableScale` | true | Master switch for the resolution lever | `setScaleEnabled(bool)` |
| `enableFrameRate` | true | Master switch for the frame-rate lever | `setFrameRateEnabled(bool)` |
| `enableFsr` | true | Master switch for FSR | `setFsrEnabled(bool)` |

> `minScale`: 0 / negative / invalid values fall back to the default 0.7; values above 1 converge to 1; everything else is clamped to [0.3, 1]. `spikeCapFactor` is clamped when out of range; 0 / negative values are not allowed.

## ThermalAutoPolicy

`setAutoPolicy(policy)` can be changed at runtime and accepts a partial object (fields you omit keep their current values).

| Field | Default | Range | Description |
| :-- | :-- | :-- | :-- |
| `triggerPercent` | 10 | 1–100 | Downgrade trigger threshold. Invalid values **fall back to 10**, not clamped |
| `cooldownSeconds` | 10 | 0–60 | Minimum interval between two automatic actions (seconds) |
| `probeIntervalSeconds` | 60 | 5–600 | Quiet period after a downgrade before the first probe upgrade (seconds) |
| `recoveryProbeSeconds` | 15 | 5–60 | Observation window after an upgrade (seconds); another downgrade inside it counts as a failed upgrade |
| `recoveryBackoffSeconds` | 60 | 5–600 | Base backoff after a failed upgrade (seconds); doubles on each consecutive failure |
| `recoveryBackoffMaxSeconds` | 600 | 60–3600 | Backoff cap (seconds) |
| `enableAutoUpgrade` | true | — | Whether automatic upgrades are allowed; false = downgrade only |
| `warmupSeconds` | 20 | 0–60 | Warm-up period (seconds); no decision is made during it |
| `windowSeconds` | 20 | 5–60 | Sampling window (seconds). **Only takes effect on the next enable; changing it at runtime has no effect** |
| `spikeCapFactor` | 3 | 1–10 | Per-frame spike cap factor |

## Changing the policy

- To replace the whole policy: call `setAutoPolicy()` with all the fields you need before the first `enable()`;
- To tweak at runtime: pass only the fields to change, for example `thermal.setAutoPolicy({ triggerPercent: 15 })`;
- To downgrade only and never auto-upgrade: `thermal.setAutoPolicy({ enableAutoUpgrade: false })`;
- `windowSeconds` is a construction-time parameter; changing it at runtime has no effect and the controller must be rebuilt.

## Related

- [API Reference](./api.md)
- [Limitations and FAQ](./limitations.md)

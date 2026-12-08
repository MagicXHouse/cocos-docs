# Configuration and Policy

Thermal configuration has two layers:

- **ThermalConfig**: controller construction parameters; only takes effect on the **first** `enable(config)`;
- **ThermalAutoPolicy**: the automatic-mode policy; `setAutoPolicy()` can be changed at runtime (except the two construction-time fields `windowSeconds` / `spikeCapFactor`), and accepts a partial object.

## ThermalConfig

Only takes effect on the **first** `enable()`. Later configs are ignored and a warning is logged; use the corresponding setters to change parameters at runtime.

| Field | Default | Description | Runtime change |
| :-- | :-- | :-- | :-- |
| `triggerPercent` | 10 | Percentage over the frame-time budget that triggers a downgrade decision | `setThreshold(pct)` |
| `minFrameRate` | 30 | Frame-rate floor; downgrades never go below it | No |
| `minScale` | 0.7 | Resolution floor; configurable range 0.3–1.0 | No |
| `windowSeconds` | 20 | Sampling window (seconds); frame times are averaged over it | No (construction-time; a later enable does not rebuild the controller) |
| `warmupSeconds` | 20 | Warm-up (seconds); no decision is made during it, avoiding false downgrades from startup jank | No |
| `spikeCapFactor` | 3 | Per-frame spike cap factor (relative to the frame-time budget), preventing a single spike from triggering a downgrade | No (construction-time; `setAutoPolicy` ignores it too) |
| `enableScale` | true | Master switch for the resolution lever | `setScaleEnabled(bool)` |
| `enableFrameRate` | true | Master switch for the frame-rate lever | `setFrameRateEnabled(bool)` |
| `enableFsr` | true | Master switch for FSR | `setFsrEnabled(bool)` |

> `minScale`: 0 / negative / invalid values fall back to the default 0.7; values above 1 converge to 1; everything else is clamped to [0.3, 1]. `spikeCapFactor` is clamped when out of range; 0 / negative values are not allowed.

> `ThermalConfig` also accepts the automatic-policy fields (`cooldownSeconds` / `probeIntervalSeconds` /
> `recoveryProbeSeconds` / `recoveryBackoffSeconds` / `recoveryBackoffMaxSeconds` / `enableAutoUpgrade`);
> passing them to the first `enable(config)` is equivalent to calling `setAutoPolicy()` right after enable.
> See the table below for defaults.

## ThermalAutoPolicy

`setAutoPolicy(policy)` can be changed at runtime and accepts a partial object (fields you omit keep their current values).

| Field | Default | Range | Description |
| :-- | :-- | :-- | :-- |
| `triggerPercent` | 10 | 1–100 | Downgrade trigger threshold. Invalid values **fall back to 10**, not clamped |
| `cooldownSeconds` | 10 | 0–60 | Minimum interval between two downgrade decisions (seconds); does not gate upgrade probes |
| `probeIntervalSeconds` | 60 | 5–600 | Quiet period after a downgrade before the first probe upgrade (seconds); counted from the downgrade and includes the cooldown |
| `recoveryProbeSeconds` | 15 | 5–60 | Observation window after an upgrade (seconds); another downgrade inside it counts as a failed upgrade |
| `recoveryBackoffSeconds` | 60 | 5–600 | Base backoff after a failed upgrade (seconds); doubles on each consecutive failure |
| `recoveryBackoffMaxSeconds` | 600 | 60–3600 | Backoff cap (seconds) |
| `enableAutoUpgrade` | false | — | Whether automatic upgrades are allowed; false = downgrade only |
| `warmupSeconds` | 20 | 0–60 | Warm-up period (seconds); no decision is made during it |
| `windowSeconds` | 20 | 5–60 | Sampling window (seconds). **Construction-time parameter; changing it at runtime has no effect (a later enable does not rebuild the controller)** |
| `spikeCapFactor` | 3 | 1–10 | Per-frame spike cap factor. **Construction-time parameter; `setAutoPolicy` has no effect at runtime** |

## Changing the policy

- To replace the whole policy: call `setAutoPolicy()` with all the fields you need before the first `enable()`;
- To tweak at runtime: pass only the fields to change, for example `thermal.setAutoPolicy({ triggerPercent: 15 })`;
- To downgrade only and never auto-upgrade: `thermal.setAutoPolicy({ enableAutoUpgrade: false })`;
- `windowSeconds` and `spikeCapFactor` are construction-time parameters; changing them at runtime has no effect (a later `enable()` does not rebuild the controller).

## Related

- [API Reference](./api.md)
- [Limitations and FAQ](./limitations.md)

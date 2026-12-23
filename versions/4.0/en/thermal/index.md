# Thermal Control

Thermal Control uses **frame time** as its probe: when the average frame time exceeds the budget, it lowers the frame rate and rendering resolution along a tier ladder, and uses FSR to compensate, trading visual quality for lower overall power consumption and heat.

The thermal system currently has two built-in levers: frame rate and resolution. FSR compensates when the resolution is lowered. More levers may be added later based on real-world needs.

## Why frame time as the probe

Not every platform exposes the real device temperature — WeChat Mini Games and iOS 26 and later, for example, do not provide a real temperature API.

Frame time reflects the current device load to some extent. In the future we may also use real temperature (Android) or real power (iOS) as the probe, depending on what is available.

## Capability matrix

| Capability | Requirement | When not met |
| :-- | :-- | :-- |
| Frame-rate downgrade | Any pipeline | — |
| Resolution downgrade | custom-pipeline + a single 3D camera window | Silently ineffective on non-custom pipelines; downgrade refused with a warning in multi-camera windows |
| FSR | The above + the camera has `BuiltinPipelineSettings` + `setFsrMaterial()` has been called | Falls back to plain downsampling |
| Auto mode | The build includes the `thermal-auto` unit | `setAutoMode()` is unavailable (manual tiers still work) |

## Two optional units

Thermal Control is split into two units that can be trimmed independently:

| Unit | Contents | Notes |
| :-- | :-- | :-- |
| `thermal` | Full manual thermal control: tiers, callbacks, resolution/frame-rate levers, FSR | Installing it alone still writes the engine fields |
| `thermal-auto` | Adds the automatic downgrade / probe-upgrade state machine on top of `thermal` | Check it when you need auto mode |

With `thermal` only, `setTier()` / `stepDown()` / `stepUp()` / `restore()` all work, but there is no automatic decision. `thermal-auto` only adds the decision logic and does not duplicate the levers.

## Auto policy flow

Thermal Control has two loops: one **downgrades** (drop one tier when the frame time exceeds the budget), the other **upgrades** (wait quietly after a downgrade, then probe upward). Both share the same sampling window and run in parallel; they are not mutually exclusive.

**Downgrade loop**

[![Downgrade loop](./images/flow-downgrade.png)](./images/flow-downgrade.png)

*Every 20 seconds it averages the frame time; if the budget is exceeded by 10%, it drops one tier (frame rate first, then resolution) and then cools down for 10 seconds.
A single frame over 3× the budget is recorded as 3×; fake frames longer than 1 second are discarded. When both levers reach the floor, no further action is taken except for a warning.*

**Upgrade loop**

[![Upgrade loop](./images/flow-upgrade.png)](./images/flow-upgrade.png)

*After a downgrade it waits 60 seconds, then probes one tier up and observes for 15 seconds: if the budget is still exceeded, the upgrade is reverted and the next probe is backed off (60→120→240→600 seconds); otherwise the new tier is kept.
`enableAutoUpgrade` is off by default — the engine only downgrades unless it is enabled.*

> The parenthesized values in the diagrams are defaults and match the `ThermalAutoPolicy` field names. All of them except the sampling window can be changed at runtime with `setAutoPolicy()`.

## Next steps

- [Getting Started](./getting-started.md): enable the feature, minimal example, verify it works
- [Tiers and Ladder](./tiers.md): base and tier objects, inheritance rules, why to lock the frame rate first
- [Limitations and FAQ](./limitations.md): boundaries you must know before shipping

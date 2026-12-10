# API Reference

```ts
import { thermal } from 'cc';
```

`thermal` is a singleton. The signatures below follow `cc.thermal` and cover the commonly used APIs.

## Lifecycle

| API | Description |
| :-- | :-- |
| `enable(config?: ThermalConfig): void` | Enables Thermal Control. **Only the first call takes effect**; a later config is ignored and a warning is logged |
| `disable(): void` | Disables Thermal Control and restores the engine state |

## Tiers and ladder

| API | Description |
| :-- | :-- |
| `setDowngradeLadder(tiers: ThermalTier[], opts?: ThermalLadderOptions): void` | Defines “base + downgrade ladder”; `base` is index 0 and `tiers` starts at index 1 |
| `getDowngradeLadder(): ThermalTier[]` | Returns the expanded ladder (index 0 = base) |
| `setBase(tier?: ThermalTier): void` | Changes the base; without an argument it re-snapshots the current runtime state |
| `getBase(): ThermalTier` | Reads the current base |
| `setTier(index: number): boolean` | Requests a tier (0 = base); applied at the end of the frame. `true` only means “accepted” |
| `stepDown(): boolean` | Drops one tier, applied at the end of the frame; rejected in auto mode |
| `stepUp(): boolean` | Raises one tier, applied at the end of the frame; rejected in auto mode |
| `restore(): void` | Returns to base |
| `getTier(): number` | Current tier index (0 = base) |
| `getShadingScale(): number` | Current rendering-resolution multiplier |

Two-axis shorthand (expanded automatically into an equivalent ladder):

| API | Description |
| :-- | :-- |
| `setScaleTiers(tiers: number[]): void` | Defines resolution tiers only, for example `[0.85, 0.70]` |
| `setFrameRateTiers(tiers: number[]): void` | Defines frame-rate tiers only, for example `[60, 30]` |

> After `setDowngradeLadder()` has been called, `setScaleTiers()` / `setFrameRateTiers()` are ignored.

## Queries

| API | Description |
| :-- | :-- |
| `getState(): ThermalState` | Current state snapshot: `frameRate`, `shadingScale`, `scaleEnabled`, `enabled`, `paused` |
| `getMode(): 'auto' \| 'manual' \| 'unset'` | Three-state mode: `auto` / `manual` / `unset` |

## Runtime configuration

| API | Description |
| :-- | :-- |
| `setThreshold(percent: number): void` | Sets the downgrade trigger threshold (percentage) and writes it into the config; calling it before `enable()` also works |
| `setScaleEnabled(enabled: boolean): void` | Turns the resolution lever on/off at runtime; disabling restores the original scale and FSR state |
| `setFrameRateEnabled(enabled: boolean): void` | Turns the frame-rate lever on/off at runtime; disabling restores the original frame rate |
| `setAutoMode(enabled: boolean): void` | Turns the automatic state machine on/off; auto mode rejects `setTier` / `stepDown` / `stepUp` and **does not** switch to manual automatically |
| `setAutoPolicy(policy: ThermalAutoPolicy): void` | Changes the automatic policy; accepts a partial object. See [Configuration](./config.md) |
| `pause(): void` | Pauses automatic decisions (manual APIs are unaffected) |
| `resume(): void` | Resumes automatic decisions |

## FSR

| API | Description |
| :-- | :-- |
| `setFsrEnabled(enabled: boolean): void` | Turns FSR on/off independently of the resolution lever; disabling restores the camera's original FSR settings |
| `setFsrMaterial(material: Material \| null): void` | Sets the FSR material; `null` clears it. Without a material, FSR falls back to plain downsampling |

## Callbacks

| API | Description |
| :-- | :-- |
| `onTierChange(cb: (index: number, tier: ThermalTier) => void): void` | Tier-change callback (fires for automatic, manual and restore changes) |
| `onAction(cb: (event: ThermalActionEvent) => void): void` | Fires for every upgrade/downgrade action, with `direction` / `lever` / `from` / `to` / `reason` |

## Behaviors you must know

1. **`enable(config)` only takes effect the first time.** Later configs are ignored and a warning is logged; use setters such as `setThreshold()` / `setScaleEnabled()` to change parameters at runtime.
2. **`setTier` / `stepDown` / `stepUp` are applied at the end of the frame.** `true` only means “accepted”; multiple calls in the same frame use the last one. Do not read `getTier()` immediately afterwards to decide whether it succeeded.
3. **The three manual APIs are rejected in auto mode.** Rejection does not switch to manual mode; it only logs a warning.
4. **`getMode()` is three-state.** `unset` means `setAutoMode()` has never been called: the automatic state machine is running and the manual APIs are still available; `auto` / `manual` are explicit settings.
5. **`onTierChange` / `onAction` are single-slot callbacks.** A later registration replaces the earlier one; there is no `off`. To remove a callback, overwrite it with an empty function.

# Tiers and Ladder

## Ladder model

Thermal Control does not “change parameters tier by tier” in isolation; it uses a **downgrade ladder that starts from `base`**:

- `base` is index 0 and represents “normal quality”: the default frame rate and rendering resolution;
- the `tiers` array starts at index 1; each object describes what this tier lowers relative to the previous one;
- upgrades walk back up the ladder; `restore()` / `setTier(0)` always return to `base`.

```ts
thermal.setDowngradeLadder(
    [
        { frameRate: 30 },                      // index 1: lock the frame rate only
        { frameRate: 30, scale: 0.85 },         // index 2: locked frame rate + 0.85
        { frameRate: 30, scale: 0.70 },         // index 3: locked frame rate + 0.70
    ],
    { base: { frameRate: 60, scale: 1.0 } },    // index 0
);
```

## ThermalTier fields

| Field | Type | Description |
| :-- | :-- | :-- |
| `frameRate?` | `number` | Target frame rate, such as 60 / 30 / 20. Inherited from the previous tier when omitted |
| `scale?` | `number` | Rendering-resolution multiplier, such as 1.00 / 0.85 / 0.70. Inherited from the previous tier when omitted |
| `onApply?` | `(ctx: ThermalTierApplyContext) => void` | Business logic to run when entering this tier. **Not inherited**; each tier owns its own callback. Omitted means “this tier has nothing to do” |

The `ctx` passed to `onApply(ctx)`:

| Field | Type | Description |
| :-- | :-- | :-- |
| `index` | `number` | Index of the tier being entered |
| `previous` | `number` | Index of the tier before the change (may equal `index` on a re-apply) |
| `tier` | `Readonly<ThermalTier>` | This tier's object after inheritance is expanded |
| `reason` | `ThermalTierChangeReason` | Why the change happened (auto / manual / restore, etc.) |

`onApply` means “**make the world look like this tier**”, not “switch from the previous tier”, so it must be idempotent: it runs again when an upgrade passes through this tier. Do not write `shadingScale` / `frameRate` here — that would desynchronize the tier index from the real state; the engine fields have already been applied by the ladder.

## Inheritance and onApply

- `frameRate` / `scale`: **inherited**. A tier that only sets `{ scale: 0.85 }` keeps the previous frame rate;
- `onApply`: **not inherited**. A tier without it simply has no business action; it does not reuse the previous tier's callback.

```ts
thermal.setDowngradeLadder(
    [
        { frameRate: 30 },                                      // frame rate 30, scale inherited as 1.0
        { scale: 0.85 },                                        // frame rate inherited as 30, scale 0.85
        { scale: 0.70, onApply: () => this.setShadow(false) },  // frame rate inherited as 30
    ],
    { base: { frameRate: 60, scale: 1.0, onApply: () => this.setShadow(true) } },
);

thermal.onTierChange((index, tier) => console.log('tier', index, tier));
```

## Two ways to define a ladder

**Two-axis shorthand**: when you only care about “how far the resolution drops from 1.0” or “how far the frame rate drops from 60”, use `setScaleTiers()` / `setFrameRateTiers()`; the engine expands them into an equivalent ladder:

```ts
thermal.setScaleTiers([0.85, 0.70]);
thermal.setFrameRateTiers([60, 30]);
```

**Custom ladder**: when you need both axes combined, `onApply`, or non-uniform tiers, use `setDowngradeLadder()`.

> Once `setDowngradeLadder()` has been called, the ladder is the single source of truth; later calls to `setScaleTiers()` / `setFrameRateTiers()` are ignored.

## Why “lock the frame rate first, then lower the resolution”

This is the most important lesson from phase 1, and it is why the default ladder is built in this order.

If you only lower the resolution while the frame rate is free, the GPU headroom is immediately consumed by a higher frame rate: the frame rate goes up, power consumption does not drop, and the device temperature barely changes.

If you lock the frame rate first and then lower the resolution, the frame rate is pinned; the headroom can no longer be converted into frame rate and becomes lower power consumption instead, so the temperature can actually move.

In our measurements, lowering the resolution alone barely changed the temperature; locking the frame rate first and then lowering the resolution produced a clear benefit.

So the default recommendation is: **lock the frame rate in the first tier, and only lower the resolution afterwards**. This is also the direct source of the phase-1 conclusion that “lowering the resolution alone does not reduce heat”.

## restore() and base

- `restore()`: returns to `base` (index 0) and fires one `onTierChange`;
- `setBase(tier?)`: changes the base; without an argument it re-snapshots the current runtime state;
- `getBase()`: reads the current base.

> **Note**: calling `setDowngradeLadder()` again **resets the current tier to base** (and notifies a restore); it does not keep the current tier while switching to the new ladder. If the tier suddenly returns to 0, check whether the ladder was just redefined.

Manual tiers do not take part in any decision; they only apply the tier selected by the game to the engine:

[![Manual tier flow](./images/flow-manual.png)](./images/flow-manual.png)

*`setTier()` / `stepDown()` / `stepUp()` are applied once at the end of the frame: first the frame rate and shading scale are written, then that tier's
`onApply` runs. `restore()` can return to base at any time. FSR is enabled automatically when `shadingScale < 1`.*

## Related

- [Configuration and Policy](./config.md)
- [API Reference](./api.md)
- [Limitations and FAQ](./limitations.md)

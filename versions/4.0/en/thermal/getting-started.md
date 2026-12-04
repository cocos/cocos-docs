# Getting Started

## 1. Enable the feature (build time)

Thermal Control is a **build-time** feature: if it is not checked, `cc.thermal` is not included in the build and calls return `undefined` at runtime.

In Creator, open **Project Settings → Engine Manager → Feature Cropping** and find the **Performance / Thermal** group:

- Check **Thermal Control** (`thermal`) — this is all you need for manual tiers;
- Check **Thermal Control - Auto Policy** (`thermal-auto`) if you also need the automatic policy.

[![Feature cropping panel](./images/build-feature.png)](./images/build-feature.png)

*Both switches are off by default. Checking “Thermal Control - Auto Policy” also requires “Thermal Control”; unchecking the latter also unchecks the former.
The screenshot shows the checked state.*

You must **rebuild** after checking — this is a build-time configuration, not a runtime switch.

## 2. Pipeline requirement

Resolution downgrade and FSR **only work with custom-pipeline**; on non-custom (legacy) pipelines the resolution lever is silently ineffective (see [Limitations](./limitations.md)). Frame-rate downgrade works with any pipeline.

## 3. Minimal example

The code below can run inside a component method (`this.setShadow()` is your own quality switch, used only as an `onApply` example):

```ts
import { thermal } from 'cc';

thermal.enable({ minScale: 0.3, minFrameRate: 20, warmupSeconds: 0, enableFsr: true });

thermal.setDowngradeLadder(
    [
        { frameRate: 30 },
        { frameRate: 30, scale: 0.85 },
        { frameRate: 30, scale: 0.70, onApply: () => this.setShadow(false) },
    ],
    { base: { frameRate: 60, scale: 1.0, onApply: () => this.setShadow(true) } },
);

thermal.onTierChange((index) => console.log('tier', index));
thermal.onAction((e) => console.log(e.direction, e.lever, e.from, '->', e.to, e.reason));
```

A few notes:

- `enable(config)` **only takes effect the first time**; later configs are ignored and a warning is logged. Use setters such as `setThreshold()` / `setScaleEnabled()` to change parameters at runtime.
- In `setDowngradeLadder(tiers, { base })`, `base` is index 0 and the `tiers` array starts at index 1.
- `onApply` is for your business logic and is **not inherited**; write it for every tier that needs it. `frameRate` / `scale` are engine fields and are applied automatically.
- Ladder rebuilds, `base`, and the “lock the frame rate first, then lower the resolution” rule are covered in [Tiers and Ladder](./tiers.md).

## 4. FSR material

FSR needs a material (for example `builtin-fsr.mtl`). Call this after it is loaded asynchronously (the path depends on your project's resource layout):

```ts
resources.load('fsr/builtin-fsr', Material, (err, material) => {
    if (!err && material) {
        thermal.setFsrMaterial(material);
    }
});
```

Without a material, FSR **falls back to plain downsampling**; the image looks softer, but resolution downgrade itself still works.

## 5. Verify it works

Do not look at the frame rate alone. Check in this order:

1. `thermal.getTier()`: did the tier index actually change (0 = base)?
2. `thermal.getShadingScale()`: did the resolution scale follow?
3. The `thermal.onAction(...)` logs: do `direction` / `lever` / `from` / `to` / `reason` look right?
4. Only then look at the frame-time and frame-rate curves.

If `getTier()` stays 0, first check whether you called the manual APIs while in auto mode (auto mode rejects `setTier` / `stepDown` / `stepUp`), and whether the ladder is empty.

## Next steps

- [Tiers and Ladder](./tiers.md)
- [Configuration and Policy](./config.md)
- [API Reference](./api.md)

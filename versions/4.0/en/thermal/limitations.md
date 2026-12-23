# Limitations and FAQ

Thermal Control phase 1 has clear boundaries. Check each item before shipping; do not assume it “will always reduce heat”.

## 1. The resolution lever is silently ineffective on non-custom pipelines

The resolution lever writes `pipeline.shadingScale`. Non-custom pipelines do not have this accessor; the call neither throws nor takes effect — it is **silently ineffective**.

Use **custom-pipeline** when you need resolution downgrade. The frame-rate lever is not affected.

## 2. Multi-camera windows do not support per-camera resolution downgrade

When a window contains multiple 3D cameras, render targets are allocated per window and the final composite clears the whole window, so it is impossible to shrink only one camera.

In this case Thermal Control **refuses to downgrade and logs a warning** instead of forcing an incorrect scale. Merge the cameras first, or use only the frame-rate lever.

## 3. FSR only picks one camera

FSR upscales the 3D render target of a single camera; multiple cameras cannot each have their own FSR. When multiple cameras exist, only the selected camera gets FSR compensation; the others keep their original settings.

## 4. 2D / UI does not participate in resolution downgrade

The resolution lever only shrinks the render targets of **3D cameras**; Canvas / UI cameras always render at native resolution.

- 3D-heavy games: both the resolution and frame-rate levers are available;
- 2D / UI-heavy games: only the frame-rate lever is effective. Consider turning off `enableScale` / `enableFsr` and using the frame-rate lever only.

## 5. Parameter ranges

- `minScale`: configurable floor **0.3**, default **0.7**; 0 / negative / invalid values fall back to 0.7, values above 1 converge to 1;
- A ladder can have at most **32 tiers** (including base).

## 6. Upgrade backoff can reach 600 seconds

Failed upgrades back off exponentially, capped at **600 seconds** by default.

After repeated failed probes in a heavy scene, recovery waits until the backoff expires even if the scene becomes lighter — this is intentional, to avoid repeated “upgrade then downgrade”. If recovery feels slow during testing, first check whether the controller is in a backoff period rather than assuming it is broken.

## 7. The sampling window cannot be changed at runtime

`windowSeconds` is a controller construction parameter and can only be specified on the **first `enable()`**. Changing it with `setAutoPolicy({ windowSeconds })` at runtime **has no effect**; the controller must be rebuilt (next enable). Other policy fields can be changed at runtime.

## 8. Downgrading does not reduce heat on iOS

iOS keeps the device temperature near the upper limit, and the system-level thermal policy is more aggressive than the app's. In phase-1 measurements, even locking the frame rate and lowering the resolution did not change the device temperature on iOS.

Android GPU-bound scenes benefit the most; on iOS and CPU-bound scenes, do not expect the temperature to drop. Dropping frames does not equal generating heat.

## FAQ

**When should I use Thermal Control only (without Auto Policy)?**

If you need to adjust the in-game load dynamically based on the current load or game logic, you can enable Thermal Control only, define several tiers, and have each tier use the engine's resolution and frame-rate levers, or add your own callbacks (for example, spawning or removing monsters). This does not guarantee a cooler device: lowering the load may raise the frame rate, and total power may not drop. If the goal is to reduce load, lock the frame rate first; if the goal is to fix stutter, you can use it directly.

**When do I need Auto Policy?**

If all of the following are true, we recommend enabling Auto Policy:

1. Many Android / HarmonyOS players report their phones getting hot (non-iOS users; thermal control currently performs modestly on iOS).

2. The game's main load comes from the GPU rather than the CPU; CPU load can also raise frame time, but usually does not make the device hot.

A simple check: lower the game's resolution. If the game is GPU-bound, the frame rate should rise noticeably; if it is CPU-bound, the frame rate barely moves.

**Downgraded but the temperature did not change?**

1. First check the load type: CPU-bound scenes generate almost no heat, so downgrading cannot change the temperature. Then check whether you are on iOS. Finally, check whether the frame rate was actually locked (if you only lower the resolution, the saved GPU time is consumed by a higher frame rate).

2. Thermal effectiveness also depends on the device. We can only say it **will not make the device hotter; it is likely to make it cooler, but cooling is not guaranteed**. Some devices have little difference between an empty scene and the game itself, so thermal control has limited room to help; the same strategy will produce different cooling experiences on different devices.

**`getTier()` always returns 0?**

Check whether you called `setTier` / `stepDown` / `stepUp` in auto mode (they are rejected), whether the ladder is empty, and whether `enable()` has been called.

**FSR is on but nothing changes?**

Check three things: you are using custom-pipeline; the camera has `BuiltinPipelineSettings`; and you passed a material via `setFsrMaterial()`. Missing any one of them falls back to plain downsampling.

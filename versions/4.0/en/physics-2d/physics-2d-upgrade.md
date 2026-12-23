# Migrate to Box2D v3

For independent box angles, boundary intersections, or cross-node attachments, start with [2D Colliders and Solvers in Practice](./physics-2d-examples.md). Existing projects can keep Builtin or Box2D v2. Consider the experimental Box2D 3.2.0 for capsule colliders, shape casts, solver substeps, or joint break events.

## Choose a backend

Select one option under **Project → Project Settings → Feature Cropping → 2D Physics System**. In this guide, v2 and v3 refer to Box2D versions.

| Editor option | When to use it | Build module |
| --- | --- | --- |
| Builtin 2D Physics System | Detect overlaps and query intersections and tangents without rigid body simulation | `physics-2d-builtin` |
| Box2D 2.3.2 (JavaScript) | Default option. Uses `@cocos/box2d` with v2 bodies, joints, and contact callbacks | `physics-2d-box2d` |
| Box2D v2 (WASM / asm.js) | Keep the v2 WASM or asm.js implementation, with optional manual loading | `physics-2d-box2d-wasm` |
| Box2D 2.4.0 (Native JSB) | Call native v2 through JSB. Non-native targets fall back to the v2 WASM / asm.js option | `physics-2d-box2d-jsb` |
| Box2D 3.2.0 (Experimental) | Use v3 solver substeps, capsules, shape casts, surface materials, hit events, or break events | `physics-2d-box2d-v3` |

**Choose either v2 or v3 at build time.** Rebuild the project after switching, and recompile native applications. To compare a level, build into separate directories and run each build independently. A running game cannot switch between versions with `selector.switchTo()`.

Builtin and v2 builds strip the v3 backend, capsule components, and joint breaking. Only v3 builds export `Box2D3`, `EPhysicsMaterialCombine2D`, `Physics2DEventType`, `CapsuleCollider2D`, and `ECapsuleDirection2D`. Keep capsule components and their imports in v3-specific assets and scripts. In shared scripts, check `PhysicsSystem2D.PHYSICS_BOX2D_V3` or the specific capability before accessing v3 APIs through the `cc` namespace.

**Existing collider type tables need no changes.** On every backend, `ECollider2DType` keeps exactly four entries, `None`, `BOX`, `CIRCLE`, and `POLYGON`, with values 0 through 3. Existing `Record<ECollider2DType, string>` tables and exhaustive `switch` statements still compile. Capsules inherit `TYPE = ECollider2DType.None`. In v3-only scripts, use `collider instanceof CapsuleCollider2D` to identify a capsule. Checking `None` alone cannot distinguish it from other unclassified colliders.

v3 uses the same [local box angles](./physics-2d-examples.md#rotate-boxes-independently-on-one-node) and [compound body bindings](./physics-2d-examples.md#assemble-a-compound-body-with-box2d). Attached boxes and polygons retain shear. Circles and capsules use the scale along the radius axis and retain circular arcs. Boundary intersection queries remain specific to Builtin.

## Tune the solver by backend

Keep the fixed timestep when migrating. Replace v2 velocity and position iterations with v3 solver substeps. There is no fixed conversion ratio. Follow the [solver configuration](./physics-2d-examples.md#tune-the-box2d-solver) rules for timing and validation. When annotating an options object, use `IPhysics2DSolverOptions` for v2 or `IBox2D3SolverOptions` for v3.

```ts
import { PhysicsSystem2D } from 'cc';

export function tuneSolver() {
    const physics = PhysicsSystem2D.instance;
    if (physics.supportsSolverOption('solverSubStepCount')) {
        physics.configureSolver({ solverSubStepCount: 4, hitEventThreshold: 2 });
    } else if (physics.supportsSolverOption('velocityIterations')) {
        physics.configureSolver({ velocityIterations: 8, positionIterations: 8 });
    }
    if (physics.supportsSolverOption('continuousCollision')) {
        physics.configureSolver({ continuousCollision: true });
    }
}
```

| Option | Backend | Meaning |
| --- | --- | --- |
| `velocityIterations`, `positionIterations` | v2 | Velocity and position constraint iterations per step. Both are non-negative integers and default to 10 |
| `continuousCollision`, `warmStarting` | v2 JS, the bundled v2 WASM / asm.js and native JSB, and v3 | Enable continuous collision detection and reuse impulses from the previous step. Older bindings may lack these options. Check each option with `supportsSolverOption()`. |
| `solverSubStepCount` | v3 | Number of solver substeps per fixed tick. A positive integer, default 4 |
| `restitutionThreshold`, `hitEventThreshold` | v3 | Normal approach speed thresholds for bouncing and hit events respectively, in m/s |
| `maximumLinearSpeed` | v3 | Linear speed limit in m/s. Must be positive |
| `contactTuning` | v3 | Supply all three fields together. `hertz` sets the contact stiffness frequency in Hz, `dampingRatio` sets the damping ratio, and `pushSpeed` limits the separation speed for resolving penetration in m/s |

With `fixedTimeStep = 1 / 60`, each physics tick lasts about 16.67 ms. With `solverSubStepCount = 4` in v3, each solver substep lasts about 4.17 ms. The game still advances by one fixed tick. `maxSubSteps` caps the number of **whole ticks** the engine can run to catch up in one frame. To evaluate substeps, keep the fixed timestep constant and compare joint stretch, stack stability, and CPU time. A `PhysicsComponent2D` receives one `fixedUpdate(dt)` before each automatic fixed tick. With four internal substeps, the callback still runs once with `dt = 1 / 60` seconds. A manual `step()` does not invoke it.

## Check clearance in a narrow passage with v3

A center ray can pass through a gap while the character's shoulders hit a barrier. `shapeCast()` sweeps a shape with a fixed orientation along a path. Both endpoints are world positions of the shape's center. Dimensions use scene units. Pass a mask that includes only the obstacle groups.

```ts
import { ERaycast2DType, PhysicsSystem2D, Vec2 } from 'cc';

export function checkRoute(start: Vec2, end: Vec2, obstacleMask: number) {
    const physics = PhysicsSystem2D.instance;
    if (!physics.supportsShapeCast) return;

    const [hit] = physics.shapeCast(
        { type: 'capsule', radius: 12, height: 48, angle: 0 },
        start, end, ERaycast2DType.Closest, obstacleMask,
    );
    if (!hit) return;
    const center = Vec2.lerp(new Vec2(), start, end, hit.fraction);
    console.log(hit.collider.node.name, hit.point, hit.normal, center);
    return center;
}
```

`hit.point` is the contact point. Interpolate along the path using `hit.fraction` to get the center at impact. Your movement code can leave an additional stopping margin. The query ignores zero-length casts and fixtures overlapping the initial shape. Other fixtures of a split polygon can still be hit, so handle initial overlap separately.

Casts support circles (`type: 'circle'` and `radius`), boxes (`type: 'box'` and `size`), and capsules. Box and capsule angles are counterclockwise in degrees, with an upright capsule at zero. For physical collision response, add a `CapsuleCollider2D` to the character and set `radius`, `height`, and `direction`. Height includes both rounded ends. A capsule whose height is at most its diameter becomes a circle.

In `Physics2DLab`, click **Open gap**. The white dot reaches the end of the center ray. A circle of radius 46 following the same path still hits the corner of the left box. The purple outline shows its position at contact.

![The ray clears the gap but the circle hits the left box](./image/box2d-v3-clearance.png)

## Build a conveyor and a breakable gate with v3

In a cargo station, a belt moves freight, a hit can play a sound, and an overloaded latch releases the gate. In v2 you can use `contact.setTangentSpeed()` in `PRE_SOLVE` for the belt and write gameplay code to estimate impact speed and decide when to release the gate. In v3 the solver handles these conditions directly.

1. Get the settings for an upward-facing floor with `Box2D3.collider(ground)`. Set `tangentSpeed = 2.5` and call `ground.apply()`. Positive speeds move objects to the right. The solver adds the speeds of both surfaces in m/s. Increase `rollingResistance` to slow rolling objects.
2. Call `configureSolver({ hitEventThreshold: 0.7 })` to match the cargo station’s impact threshold of 0.7 m/s. Set `Box2D3.collider(gate).enableHitEvents = true` and listen for `HIT` on the collider. This event works independently of the body's `enabledContactListener`. Sensors produce no hits. `hit.approachSpeed` is the normal approach speed in m/s, and `hit.normal` points from this collider to the other.
3. Set `breakForce` (N) or `breakTorque` (N·m) on `Box2D3.joint(latch)`. When either active threshold is exceeded, the engine disables the joint. Then `Box2D3.joint(latch)` and `PhysicsSystem2D.instance` each emit `Physics2DEventType.JOINT_BREAK` once with the disabled joint as the argument. Set a threshold to zero to disable that condition. Re-enable the joint to restore its constraint.

You can share this conveyor script across backends. If the current backend lacks surface materials, the function returns `false` so the caller can keep using its existing v2 contact logic.

```ts
import * as cc from 'cc';

export function setConveyor(ground: cc.Collider2D, speed = 2.5) {
    if (!cc.PhysicsSystem2D.instance.supportsSurfaceMaterial) return false;
    const surface = cc.Box2D3.collider(ground);
    surface.tangentSpeed = speed;
    surface.frictionCombine = cc.EPhysicsMaterialCombine2D.Default;
    ground.apply();
    return true;
}
```

Use the following gate script only in a Box2D v3 build. Listen for hits on the collider and for breaks on the joint's v3 options object.

```ts
import { Box2D3, Collider2D, Joint2D, Physics2DEventType, PhysicsSystem2D } from 'cc';
import type { IPhysics2DHitEvent } from 'cc';

export function monitorGate(gate: Collider2D, latch: Joint2D) {
    const physics = PhysicsSystem2D.instance;
    if (!physics.supportsHitEvents || !physics.supportsJointBreakEvents) return;

    const onHit = (self: Collider2D, other: Collider2D, hit: IPhysics2DHitEvent) => {
        console.log(self.node.name, other.node.name, hit.point, hit.approachSpeed);
    };
    const onBreak = (joint: Joint2D) => console.log(joint.node.name, joint.enabled);

    Box2D3.collider(gate).enableHitEvents = true;
    gate.on(Physics2DEventType.HIT, onHit);
    const overload = Box2D3.joint(latch);
    overload.breakForce = 16;
    overload.on(Physics2DEventType.JOINT_BREAK, onBreak);

    return () => {
        gate.off(Physics2DEventType.HIT, onHit);
        overload.off(Physics2DEventType.JOINT_BREAK, onBreak);
    };
}
```

Call `monitorGate()` when enabling your component. Save the returned cleanup function and call it on disable to remove the listeners. Your game still controls how the gate opens. A v2 script sampling reaction forces at the end of a tick can miss peaks detected within v3 substeps. Recalibrate thresholds when migrating.

Set `frictionCombine` and `restitutionCombine` on `Box2D3.collider(ground)` to control how the solver combines friction and restitution. `EPhysicsMaterialCombine2D.Default` uses the geometric mean for friction and the maximum for restitution. If the two surfaces use different modes, the first applicable mode wins in this order — `Maximum`, `Multiply`, `Minimum`, `Average`, `Default`. Call `ground.apply()` after editing these settings at runtime.

If you tried an earlier v3 preview, move v3-only fields from the components to `Box2D3.collider(collider)`, `Box2D3.body(body)`, and `Box2D3.joint(joint)`. Check your saved values in the **Box2D v3** section of the Inspector. Existing Builtin and v2 projects need no migration.

## Migration checklist

| Area | Behavior in v3 |
| --- | --- |
| Joints | Distance, spring, fixed, wheel, hinge, and slider joints are supported. Keep scenes that depend on `MouseJoint2D` or `RelativeJoint2D` on v2. `collideConnected` controls solid contacts. Sensor overlaps use group filtering separately |
| Contacts | Use `BEGIN_CONTACT` and `END_CONTACT`. Read `getWorldManifold()` when solid contact begins. v3 omits `PRE_SOLVE` and `POST_SOLVE`. `getImpulse()` returns `null`. Calling `getManifold()`, disabling a contact, or writing to its material raises an error |
| Sleep and motion | In v2, set `RigidBody2D.allowSleep` per body. The v2 world still permits sleep when the system property records `false`. v3 honors the global switch. After initialization, call `getSleepThreshold()` and `setSleepThreshold(speed)` on `Box2D3.body(body)` to read or change the speed threshold in m/s. If `supportsMotionLocks` is true, set `lockPositionX` or `lockPositionY` on the same object to lock translation of the center of mass along world axes |
| Timing and debugging | When accumulated time exactly equals one fixed tick, Builtin and v2 wait for more time, while v3 advances immediately. v3 debug drawing supports `Shape` and `Aabb`. Retest collisions, jumps, constraints, and sensors from identical starting conditions. Individual frames can differ |

## Build and troubleshoot v3

- Use the **browser preview** in Creator for v3. The default native simulator only includes Box2D v2 bindings. Changing the project’s feature selection does not recompile the simulator. To test v3 over JSB, build and run a standalone native app.
- In a **custom ccbuild script**, list the features you need and select only `physics-2d-box2d-v3` as the 2D backend. The feature list includes a module-free `physics-2d-legacy-default` marker for compatibility with existing `getFeatures().filter(...)` scripts. Keeping this marker strips v3 in `BUILD` and `PREVIEW` even if the list includes v3. If you start with all features, remove every entry beginning with `physics-2d-`, then add `physics-2d-box2d-v3`. It includes the framework. Without the marker, selecting v3 alongside another 2D backend raises an error.
- On **native platforms, including iOS and Android**, regenerate and recompile the project. Check that CMake sets `USE_BOX2D_V3=ON` and `USE_BOX2D_JSB=OFF`. The latter switch belongs to v2. The engine compiles C17 sources from `sources/box2d-v3/src` in the external repository and exposes `b2v3jsb` through JSB. Native builds run without WebAssembly. On this path `loadWasmModuleBox2DV3()` only obtains the native binding. If it is missing, verify the build options and recompile the app.
- For a custom engine, use `cocos-engine-external@v4.0.0-11`. This tag was updated. If CMake reports an outdated `joint.c` or v2 WASM lacks the solver switches, refresh local and CI caches and verify commit [32d2eb6a](https://github.com/cocos/cocos-engine-external/commit/32d2eb6a60276090ece3d8be265cb09a57a83e51). It includes the v3 joint break fix and both v2 WASM solver switches.
- On **Web, WeChat Mini Games, and ByteDance Mini Games**, set `nativeCodeBundleMode` to `wasm` or `both`. Both modes require host WebAssembly support. v3 has no asm.js fallback. For mini games, disable the separate engine option that uses the full-feature engine cache. You can enable WASM subpackages independently. Other mini game platforms currently lack a v3 option. Verify loading, collisions, and restarts on your target devices before release.

## Run the examples

Open `assets/cases/2D/physics-2d` in [cocos-test-projects](https://github.com/cocos/cocos-test-projects/tree/v4.0.0/assets/cases/2D/physics-2d). For each of the 17 scenes below, select the indicated backend, restart preview or rebuild, and check the backend displayed on screen. The Worker experiment requires a Web Mobile build.

| Scene file | Example | Backend |
| --- | --- | --- |
| `Physics2DLab.scene` | Two boxes and gap clearance | Builtin / v2 / v3 |
| `PhysicsCargoStation.scene` | Cargo station | v2 / v3 |
| `PhysicsRescuePassage.scene` | Narrow passage rescue | v2 / v3 |
| `PhysicsShapeQuery.scene` | Ray, shape cast and capsule | v2 / v3 |
| `PhysicsMaterials.scene` | Bounce, friction and solver settings | v2 / v3 |
| `PhysicsJoints.scene` | Six joint types | v2 / v3 |
| `PhysicsCollisionFilters.scene` | Sensors and collision filtering | v2 / v3 |
| `PhysicsCompoundBody.scene` | Compound bodies and reattachment | v2 / v3 |
| `PhysicsBoxAngles.scene` | Box angles and ray hits | v2 / v3 |
| `PhysicsBuiltinIntersections.scene` | World intersections and tangents | Builtin |
| `PhysicsFixedUpdate.scene` | Fixed ticks per frame and script scheduling | Builtin / v2 / v3 |
| `PhysicsSolverOptions.scene` | Iterations, continuous collision, and warm starting | v2 |
| `PhysicsScaleBinding.scene` | Cross-node binding and source scaling | v2 |
| `PhysicsLegacyScale.scene` | Scaling with default same-node binding | v2 |
| `PhysicsSurfaceMaterial.scene` | Surface materials and hits | v3 |
| `PhysicsBreakableJoint.scene` | Joint breaking and repair | v3 |
| `PhysicsWorkerTrajectory.scene` | Worker trajectory prediction | v3 Web |

**Play the levels.** Select v2 or v3 in Feature Cropping and restart the preview. In **PhysicsCargoStation**, click **发车 / 补推** to launch the load and watch the gate. In **PhysicsRescuePassage**, try moving straight ahead. Then tap waypoints 1, 2 and 3 in order, pressing **驶向目标** after each selection. Both versions can complete the rescue. In v3, try toggling sweep assistance or changing the hull shape.

**Run the Worker experiment.** Enable Worker and WorkerPool and build for Web Mobile. Use a browser with Web Workers, WebAssembly and Resource Timing. This scene reads the URL of the v3 WASM asset loaded by the engine. A Worker predicts a trajectory in an isolated world. The main thread still steps the active scene.

See [Try the scenes in Creator](./physics-2d-examples.md#try-the-scenes-in-creator) for the baseline controls and measurements. In **Physics2DLab** with v3, select **Open gap** to compare the center ray with a moving circle.

### Compare two Web builds side by side

For side-by-side Web builds, install the engine checkout's dependencies, including external libraries. Run these commands from the test project root, replacing `/path/to/cocos4` with your engine directory.

```sh
ENGINE_ROOT=/path/to/cocos4 node demos/physics-2d/build.cjs
python3 -m http.server 48761 --bind 127.0.0.1 --directory build/physics-2d
```

Open `http://127.0.0.1:48761/compare.html` in a browser. The two panels run independent v2 WASM and v3 WASM builds.

- In **Narrow passage (狭道救援)**, keep the two box probes the same size. Clear **v3 扫掠辅助停车** to make both probes stop on contact. Select it again to see the script use `shapeCast()` and the hit fraction to stop 6 scene units early. Then switch the v3 probe to a capsule to isolate the effect of shape.
- In **Cargo station (货运站)**, launch both loads with the same impulse, belt speed, and gate threshold. Set the threshold to 0 to require manual release on both sides. The v2 WASM example reads reaction forces from the underlying joint. Check the corresponding bindings before porting it to JSB.

Open `http://127.0.0.1:48761/` and select **Worker 轨迹预测** in the v3 build. Compare the trajectory, first contact step, and timing for the same snapshot on the main thread and in a `WorkerPool`. The sample predicts motion in a separate physics world. The main scene still steps on the main thread.

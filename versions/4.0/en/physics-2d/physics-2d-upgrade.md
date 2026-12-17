# Choosing a 2D Physics Backend and Migrating Box2D

**Keep Box2D v2** if all you need is to rotate two boxes independently on one node or combine colliders from different nodes into a single body. Builtin can give you the points and tangents where two outlines intersect. Consider the experimental Box2D 3.2.0 backend for capsules, shape casts, or joint break events.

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

A v2-only build strips the v3 backend, `CapsuleCollider2D`, `ECapsuleDirection2D`, and joint breaking. Keep capsule components and their imports in v3-specific assets and scripts. In shared scripts, check the capabilities of `PhysicsSystem2D.instance` before calling optional APIs. To confirm that v3 is active, read `PhysicsSystem2D.PHYSICS_BOX2D_V3`.

## Rotate two boxes on one node

Builtin, v2, and v3 all support `BoxCollider2D.angle`. To build a ramp, add two `BoxCollider2D` components to one node, adjust their `Offset` values, then set their individual `Angle` values to `25` and `-25`. Each box rotates about its own offset after scaling. Angles are in degrees. The node and other colliders keep their orientation. Existing scenes default to `0`.

After editing a live Box2D shape, call `apply()` on each changed component. Enable `EPhysics2DDrawFlags.Shape` in preview to inspect the physics outlines.

```ts
import { BoxCollider2D, Node } from 'cc';

export function setRampAngles(node: Node) {
    const [left, right] = node.getComponents(BoxCollider2D);
    if (!left || !right) return;
    left.angle = 25;
    right.angle = -25;
    left.apply();
    right.apply();
}
```

## Query world intersections and tangents with Builtin

Pass two initialized colliders to `intersectColliders()` to find where their outlines meet. The query takes an independent snapshot using their current world transforms. It ignores collision groups and works outside contact callbacks.

```ts
import { Collider2D, PhysicsSystem2D } from 'cc';

export function inspectPair(a: Collider2D, b: Collider2D) {
    const physics = PhysicsSystem2D.instance;
    if (!physics.supportsColliderIntersections) return;

    const result = physics.intersectColliders(a, b);
    for (const { point, tangentsA, tangentsB } of result.points) {
        console.log(point.x, point.y, tangentsA, tangentsB);
    }
    return result;
}
```

- Each entry in `points` contains a world-space `point`. The unit tangents in `tangentsA` and `tangentsB` belong to the first and second collider respectively. A corner can have two tangents.
- For shared edges, `segments` provides `start`, `end`, `tangentA`, and `tangentB`. For two completely coincident circles, `coincidentBoundary` is `true`.
- Check `overlaps` to detect contact or containment. If one shape lies entirely inside the other, `overlaps` is `true` even when `points` is empty.

The `Physics2DLab` example below starts with the boxes at −25° and 35°. The white dots mark four world-space intersections. The cyan and orange lines show the tangent of each outline at those points.

![Builtin shows four intersections and the tangents of both boxes](./image/builtin-tangents.png)

## Build a compound body with Box2D

In v2 or v3, add one dynamic `RigidBody2D` to the chassis of a forklift. Put the forks on separate child nodes, each with a collider. Set **Attached Rigid Body** on both colliders to the chassis body, or assign it in a script after the components initialize.

```ts
import { Collider2D, RigidBody2D } from 'cc';

export function attachForks(body: RigidBody2D, left: Collider2D, right: Collider2D) {
    left.attachedRigidBody = body;
    right.attachedRigidBody = body;

    const parts: Collider2D[] = [];
    const solidCount = body.getAttachedColliders(parts, false);
    console.log(body.attachedColliderCount, solidCount, body.getMass());
}
```

When you bind a collider, the engine converts its world pose into the local space of the target body in the same scene. The shape then moves with the chassis. Solid shapes with density contribute to the dynamic body's mass, center of mass, and rotational inertia. Rigidly attached forks need no joints. If the forks must move relative to the chassis, give them a separate body and an appropriate joint.

- `attachedRigidBody` defaults to `null`, which uses the body on the same node, if present. Assign `null` to clear an explicit binding. Read `collider.body` to identify the actual body.
- Binding preserves the source node's hierarchy and transform. Parent the visuals to the chassis if you want them to follow it. Disabling and re-enabling a collider preserves its bound pose. Calling `apply()` samples the source node's **current** world pose again. Take particular care with independent nodes.
- Boxes and polygons retain shear. Circles and capsules use the scale along the radius axis and retain circular arcs.
- `attachedColliderCount` counts initialized collider components, including sensors and disabled components. `getAttachedColliders(parts, false)` reuses the array and excludes sensors. A concave polygon counts as one component even if split into multiple shapes.

## Tune the solver by backend

Call `configureSolver()` outside a physics step, for example in a component's `start()` method. Omitted options retain their current values. Unsupported options, invalid values, and calls during a physics step raise errors. To provide startup options, use `physics.physics2D` in the game settings.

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
| `continuousCollision`, `warmStarting` | v2 JS, v2 JSB with the corresponding bindings, v3 | Enable continuous collision detection and reuse impulses from the previous step. v2 WASM exposes neither switch |
| `solverSubStepCount` | v3 | Number of solver substeps per fixed tick. A positive integer, default 4 |
| `restitutionThreshold`, `hitEventThreshold` | v3 | Normal approach speed thresholds for bouncing and hit events respectively, in m/s |
| `maximumLinearSpeed` | v3 | Linear speed limit in m/s. Must be positive |
| `contactTuning` | v3 | Supply all three fields together. `hertz` sets the contact stiffness frequency in Hz, `dampingRatio` sets the damping ratio, and `pushSpeed` limits the separation speed for resolving penetration in m/s |

With `fixedTimeStep = 1 / 60`, each physics tick lasts about 16.67 ms. With `solverSubStepCount = 4` in v3, each solver substep lasts about 4.17 ms. The game still advances by one fixed tick. `maxSubSteps` caps the number of **whole ticks** the engine can run to catch up in one frame. To evaluate substeps, keep the fixed timestep constant and compare joint stretch, stack stability, and CPU time.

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

1. Check `supportsSurfaceMaterial`. On an upward-facing floor collider, set `tangentSpeed = 2.5` and call `apply()`. Positive speeds move objects to the right. The solver adds the speeds of both surfaces in m/s. Increase `rollingResistance` to slow rolling objects.
2. Set the impact threshold with `configureSolver({ hitEventThreshold: 2 })`. Enable `enableHitEvents` on the solid collider you want to monitor. `HIT` works independently of the body's `enabledContactListener`. Sensors produce no hits. `hit.approachSpeed` is the normal approach speed in m/s, and `hit.normal` points from this collider to the other.
3. Set the latch joint's `breakForce` to 16 N. You can also set `breakTorque` in N·m. Once either enabled threshold is exceeded, the joint is disabled and the joint and physics system each emit `BREAK` once. Set a threshold to zero to disable that condition. Re-enable the joint to restore its constraint.

```ts
import { Collider2D, Contact2DType, Joint2D, PhysicsSystem2D } from 'cc';
import type { IPhysics2DHitEvent } from 'cc';

export function monitorGate(gate: Collider2D, latch: Joint2D) {
    const physics = PhysicsSystem2D.instance;
    if (!physics.supportsHitEvents || !physics.supportsJointBreakEvents) return;

    const onHit = (self: Collider2D, other: Collider2D, hit: IPhysics2DHitEvent) => {
        console.log(self.node.name, other.node.name, hit.point, hit.approachSpeed);
    };
    const onBreak = (joint: Joint2D) => console.log(joint.node.name, joint.enabled);

    gate.enableHitEvents = true;
    gate.on(Contact2DType.HIT, onHit);
    latch.breakForce = 16;
    latch.on(Joint2D.EventType.BREAK, onBreak);

    return () => {
        gate.off(Contact2DType.HIT, onHit);
        latch.off(Joint2D.EventType.BREAK, onBreak);
    };
}
```

Call `monitorGate()` when enabling your component. Save the returned cleanup function and call it on disable to remove the listeners. Your game still controls how the gate opens. A v2 script sampling reaction forces at the end of a tick can miss peaks detected within v3 substeps. Recalibrate thresholds when migrating.

Set `frictionCombine` and `restitutionCombine` to control how the solver combines friction and restitution. `EPhysicsMaterialCombine2D.Default` uses the geometric mean for friction and the maximum for restitution. If the two surfaces use different modes, the first applicable mode wins in this order — `Maximum`, `Multiply`, `Minimum`, `Average`, `Default`. Call `apply()` after editing these settings at runtime.

## Migration checklist

| Area | Behavior in v3 |
| --- | --- |
| Joints | Distance, spring, fixed, wheel, hinge, and slider joints are supported. Keep scenes that depend on `MouseJoint2D` or `RelativeJoint2D` on v2. `collideConnected` controls solid contacts. Sensor overlaps use group filtering separately |
| Contacts | Use `BEGIN_CONTACT` and `END_CONTACT`. Read `getWorldManifold()` when solid contact begins. v3 omits `PRE_SOLVE` and `POST_SOLVE`. `getImpulse()` returns `null`. Calling `getManifold()`, disabling a contact, or writing to its material raises an error |
| Sleep and motion | In v2, set `RigidBody2D.allowSleep` per body. The v2 world still permits sleep when the system property records `false`. v3 honors the global switch and provides `getSleepThreshold()` and `setSleepThreshold()` on initialized bodies. If `supportsMotionLocks` is true, use `lockPositionX` and `lockPositionY` to lock translation along world axes |
| Timing and debugging | When accumulated time exactly equals one fixed tick, Builtin and v2 wait for more time, while v3 advances immediately. v3 debug drawing supports `Shape` and `Aabb`. Retest collisions, jumps, constraints, and sensors from identical starting conditions. Individual frames can differ |

## Build and troubleshoot v3

- On **native platforms, including iOS and Android**, regenerate and recompile the project. Check that CMake sets `USE_BOX2D_V3=ON` and `USE_BOX2D_JSB=OFF`. The latter switch belongs to v2. The engine compiles C17 sources from `sources/box2d-v3/src` in the external repository and exposes `b2v3jsb` through JSB. Native builds run without WebAssembly. On this path `loadWasmModuleBox2DV3()` only obtains the native binding. If it is missing, verify the build options and recompile the app.
- For a **custom engine**, use the pinned `cocos-engine-external@v4.0.0-11`. If CMake reports an outdated `joint.c`, refresh any earlier cached copy of the same tag to [856d4cbf](https://github.com/cocos/cocos-engine-external/commit/856d4cbf7c711fbca8a2a7e8743eda776798a3c3), which includes a joint break event fix.
- On **Web, WeChat Mini Games, and ByteDance Mini Games**, set `nativeCodeBundleMode` to `wasm` or `both`. Both modes require host WebAssembly support. v3 has no asm.js fallback. For mini games, disable the separate engine option that uses the full-feature engine cache. You can enable WASM subpackages independently. Other mini game platforms currently lack a v3 option. Verify loading, collisions, and restarts on your target devices before release.

## Run the examples

Open `assets/cases/2D/physics-2d` on the [v4.0.0 branch of cocos-test-projects](https://github.com/cocos/cocos-test-projects/tree/v4.0.0). Double-click any scene below and preview it in Creator. The test project selects Builtin by default. Start with **PhysicsBuiltinIntersections** and drag outline B to see the intersections and both sets of tangents.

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
| `PhysicsSurfaceMaterial.scene` | Surface materials and hits | v3 |
| `PhysicsBreakableJoint.scene` | Joint breaking and repair | v3 |
| `PhysicsWorkerTrajectory.scene` | Worker trajectory prediction | v3 Web |

**Play the levels.** Select v2 or v3 in Feature Cropping and restart the preview. In **PhysicsCargoStation**, click **发车 / 补推** to launch the load and watch the gate. In **PhysicsRescuePassage**, try moving straight ahead. Then tap waypoints 1, 2 and 3 in order, pressing **驶向目标** after each selection. Both versions can complete the rescue. In v3, try toggling sweep assistance or changing the hull shape.

**Run the Worker experiment.** Enable Worker and WorkerPool and build for Web Mobile. Use a browser with Web Workers, WebAssembly and Resource Timing. This scene reads the URL of the v3 WASM asset loaded by the engine. A Worker predicts a trajectory in an isolated world. The main thread still steps the active scene.

**Inspect the two boxes.** In **Physics2DLab**, select the `DoubleBox` node to inspect the two independent angles.

1. In preview, click **Rotate A +15°** or **Rotate B +15°** to rotate one box. Click **Reset** to restore both initial values.
2. With Builtin, white dots mark intersections and colored lines show the tangents for each box.
3. With Box2D, click **Open gap** to check whether the center ray passes through. v3 also shows whether a circle can travel along the same path.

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

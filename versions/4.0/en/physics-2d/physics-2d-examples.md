# 2D Colliders and Solvers in Practice

Suppose a forklift needs two forks that you can angle independently. Both forks should move and collide with the chassis. The way you build the forklift depends on which parts you want to edit separately.

| Goal | Backend | Approach |
| --- | --- | --- |
| Give two boxes on one node different orientations | Builtin or Box2D v2 / v3 | Set [`BoxCollider2D.angle`](#rotate-boxes-independently-on-one-node) on each box |
| Locate world-space intersections and draw both tangents | Builtin | Call [`intersectColliders()`](#query-world-space-intersections-and-tangents-with-builtin) |
| Assemble parts on different nodes into a single body | Box2D v2 / v3 | Assign [`Collider2D.attachedRigidBody`](#assemble-a-compound-body-with-box2d) |
| Tune stacking, constraints, or high-speed collisions | Box2D v2 / v3 | Check backend support, then call [`configureSolver()`](#tune-the-box2d-solver) |
| Run code on each automatic physics step | Builtin or Box2D v2 / v3 | Extend `PhysicsComponent2D` and implement [`fixedUpdate()`](#observe-fixed-physics-steps) |

Select a backend under **Project → Project Settings → Feature Cropping → 2D Physics System**. Restart the preview or rebuild after switching. The [eight sample scenes](#try-the-scenes-in-creator) demonstrate each feature. These examples describe the Builtin and Box2D v2 results. For capsules, shape casts, hits and break events, see [Migrate to Box2D v3](./physics-2d-upgrade.md).

**Existing projects can keep their settings.** Local box angles default to 0 and explicit body references default to empty. Builtin computes boundary intersections only on request. Omitted solver options retain their current values.

## Rotate boxes independently on one node

Add two **BoxCollider2D** components to one node. In the **Inspector**, set **Size** and **Offset** for each box and set their **Angle** values to `-25` and `35`. The engine scales each box and then rotates it about the local Z axis through its offset center. Angles are in degrees. Changing one angle leaves both the node and the other box unchanged.

Call this function after the components have initialized to turn the first box another 15°.

```ts
import { BoxCollider2D, Node } from 'cc';

export function rotateFirstBox(node: Node) {
    const box = node.getComponents(BoxCollider2D)[0];
    if (!box) return;
    box.angle += 15;
    box.apply();
}
```

- Angles must be finite. Assigning `NaN` or infinity throws a `RangeError`.
- In Box2D, call `apply()` once after changing the angle, size, or offset of a live box to rebuild its fixture. Boxes without a rigid body also support angles. Use [physics debug drawing](./physics-2d-system.md#draw-physics-debugging-information) in the preview to verify the outline.
- Builtin queries use the latest geometry. For a Box2D shape [attached across nodes](#assemble-a-compound-body-with-box2d), `apply()` also reads the source node's current world transform.

## Query world-space intersections and tangents with Builtin

Open `Physics2DLab`. White dots mark the intersections of the two boxes. The cyan and orange lines show each box's tangents. Selecting **Open gap** separates the outlines and drops the intersection count from 4 to 0.

![Two boxes on one node with a pair of colored tangents at each of four intersections](./image/builtin-tangents.png)

Check `supportsColliderIntersections` first. Pass two valid, initialized box, circle, or polygon colliders. For example, call this function from a component's `start()` method.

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

The query reads the current world transforms, ignores collision groups, and works for two components on the same node. It runs without waiting for a physics step and does not trigger [contact callbacks](./physics-2d-contact-callback.md). Each result is an independent snapshot. Query again after moving the shapes. The call throws if the backend lacks support, a collider has been destroyed, or a shape has yet to initialize.

| Field | How to interpret it |
| --- | --- |
| `overlaps` | True for touching, crossing, or full containment. If one box lies entirely inside the other, `points` can be empty |
| `points` | Distinct world-space intersections. Each `point` has two arrays of unit tangents, `tangentsA` for the first argument and `tangentsB` for the second. They follow polygon vertex order or the counterclockwise direction around a circle. A corner can have two tangents. A shape reduced to a point can have none |
| `segments` | Each shared edge segment has `start` and `end` ordered along the first edge, plus the two directions `tangentA` and `tangentB`. Its endpoints also appear in `points` |
| `coincidentBoundary` | True when two circles share their entire circumference |

## Assemble a compound body with Box2D

Add a **Dynamic** [RigidBody2D](./physics-2d-rigid-body.md) to the forklift chassis. Create a node and collider for each fork in the same scene. Drag the chassis body into the **Attached Rigid Body** field of both colliders. Alternatively, bind them in a script after the components have initialized.

```ts
import { Collider2D, RigidBody2D } from 'cc';

export function attachForks(body: RigidBody2D, left: Collider2D, right: Collider2D) {
    left.attachedRigidBody = body;
    right.attachedRigidBody = body;

    const parts: Collider2D[] = [];
    const count = body.getAttachedColliders(parts, false);
    console.log(body.attachedColliderCount, count, body.getMass());
}
```

On attachment, the engine converts the source node's world transform into the target body's local coordinates and creates a shape on that body. The shape then moves with the chassis. Parts with positive density contribute to the dynamic body's mass, center of mass, and rotational inertia. Boxes and polygons retain shear from combined rotation and nonuniform scale. Circles stay round. For a part that needs to move relative to the chassis, give it its own body and a [joint](./physics-2d-joint.md).

### Attach, reassign, and detach

- `attachedRigidBody` holds the explicit target. Its default value of `null` preserves same-node lookup. `collider.body` returns the explicit target or the same-node body found during initialization or detachment. Builtin rejects non-null assignments.
- `body.attachedColliderCount` counts initialized collider components associated with the body, including sensors and disabled components. A concave polygon counts once even if it has several fixtures. `getAttachedColliders(out)` replaces the array contents and returns the count. Pass `false` as the second argument to exclude sensors.
- Assigning a different body to `attachedRigidBody` updates the shape automatically. The source node keeps its parent and transform. Parent visual nodes to the chassis if they should move with it. When switching bodies, first position the source node where you want the shape to appear, then assign the new target.
- Disabling and re-enabling a collider preserves its attachment pose. Reassigning the same target leaves the pose unchanged. Call `apply()` to resample the source node. If the body has moved independently, the shape can jump to the source node's current position.
- Set `collider.attachedRigidBody = null` to clear the binding and look up a body on the same node. Without one, the shape uses Box2D's static ground body. Destroying the explicit target removes the shape and makes `collider.body` return `null`. Clear the binding or assign a valid target to restore the shape.
- Prefer to change bindings outside a physics step. If you reassign a collider in a contact callback, the engine waits until the step finishes to rebuild explicitly bound fixtures. Check mass and point hits after that step.

### Why scaling A preserves the mass of B

In `PhysicsScaleBinding`, node A holds three `64 × 32` boxes. The first uses default binding, the second explicitly targets body B, and the third explicitly targets body A. Both bodies are dynamic. Each box starts at unit scale with a density of 1. At 32 world units per meter, each box has an initial mass of `(64 / 32) × (32 / 32) × 1 = 2`.

Scaling A still visits every collider on node A. The first and third boxes rebuild with A. The second belongs to B and retains its previous shape. To check the actual collision area alongside mass, the scene calls `testPoint()` 48 world units to the right of each center. A box starts with a half-width of 32 and reaches 64 when doubled.

Select **A 横向放大至 2 倍** to double A’s width. In the screenshot, both cyan boxes are 128 pixels wide and contain their probes. The orange box stays 64 pixels wide, leaving its red probe outside. Select **中间盒执行 apply()** to rebuild the middle box on B using A’s current scale.

![After doubling the X scale of A, its mass is 8 kg, B stays at 2 kg, and two of three point probes hit](./image/physics-scale-binding.png)

| Actions in order | Mass of A (kg) | Mass of B (kg) | Boxes hit |
| --- | --- | --- | --- |
| Start | 4 | 2 | 0 / 3 |
| Set the X scale of A to 2 | 8 | 2 | 2 / 3 |
| Call `apply()` on the middle box | 8 | 4 | 3 / 3 |
| Clear the middle box's explicit binding | 12 | No colliders | 3 / 3 |
| Reset | 4 | 2 | 0 / 3 |

Compare this with `PhysicsLegacyScale`, where all three boxes use default binding. When the X scale of A goes from 1 to 2, all three boxes rebuild with A. Mass rises from 6 to 12 and hits from 0 to 3. Resetting returns the mass to 6 and all three probes miss.

## Tune the Box2D solver

Keep the [physics timestep](./physics-2d-system.md#set-physics-timestep) fixed and vary one option at a time. Iterations determine how often the solver processes constraints within a step. Increasing iterations leaves the physics update frequency unchanged.

| Option | What to observe | Values and defaults |
| --- | --- | --- |
| `velocityIterations` | Residual relative velocity after contact | Integer, default 10 |
| `positionIterations` | Remaining overlap or joint displacement after correcting positional errors | Integer, default 10 |
| `continuousCollision` | Whether fast bodies pass through thin obstacles | Boolean, enabled by default in Box2D v2 |
| `warmStarting` | How reusing the previous step's impulses affects convergence | Boolean, enabled by default in Box2D v2 |

JavaScript, WASM and asm.js support all four options in matching Box2D v2 builds. Native JSB supports both iteration counts. Each switch requires its corresponding native binding. Builtin has no rigid body solver. Call `supportsSolverOption()` to check availability. A supported switch returns `true` even when it is turned off.

The two WASM and asm.js switches require [external `v4.0.0-11`](https://github.com/cocos/cocos-engine-external/releases/tag/v4.0.0-11) with [#529](https://github.com/cocos/cocos-engine-external/pull/529), or a later build with the same bindings. Projects using `-10` or a cached copy of `-11` from before the tag update can still set both iteration counts. For `-11`, check for commit `32d2eb6a` or verify the file checksums on the release page. After refreshing the dependency, recompile the custom engine and restart the preview.

Call this function in `start()` or at another time outside the physics step. It passes only supported options to the solver.

```ts
import { PhysicsSystem2D } from 'cc';
import type { IPhysics2DSolverOptions } from 'cc';

export function tuneSolver() {
    const physics = PhysicsSystem2D.instance;
    const options: IPhysics2DSolverOptions = {};
    if (physics.supportsSolverOption('velocityIterations')) options.velocityIterations = 8;
    if (physics.supportsSolverOption('positionIterations')) options.positionIterations = 4;
    if (physics.supportsSolverOption('continuousCollision')) options.continuousCollision = true;
    if (physics.supportsSolverOption('warmStarting')) options.warmStarting = true;
    if (Object.keys(options).length) physics.configureSolver(options);
}
```

Runtime settings affect the current world. Omitted fields and those set to `undefined` retain their current values. The engine validates the entire request before applying changes. Iteration counts must be integers from 0 to 2147483647 inclusive. Invalid counts throw a `RangeError`. The switches require booleans. Passing a number throws a `TypeError`. Explicitly requesting an unsupported option or configuring a locked world throws an error. If a contact callback requests a change, apply it after the physics step.

If your project provides its own game settings, merge the following example into the settings object. The physics system reads `physics.physics2D` when it creates the world. Supply only startup options that the selected backend supports.

```json
{
    "physics": {
        "physics2D": {
            "velocityIterations": 8,
            "positionIterations": 4
        }
    }
}
```

### Compare two experiments

In `PhysicsSolverOptions`, every parameter change starts a fresh 90-step trial from the same initial conditions. Select **按当前参数重跑** to repeat the trial or **恢复初始设置** to restore the initial settings. Unsupported switches display **不支持**.

The screenshot shows the default result in Creator preview with the Box2D v2 JavaScript backend. On the left, ten blocks form a stack. On the right, pale dots trace the ball's center over the first seven steps. The ball moves 32 pixels per step and the wall is only 4 pixels thick.

![Ten velocity and ten position iterations, with both switches on. At step 90 the stack is 245.3 pixels tall and the wall stops the ball](./image/physics-solver-defaults.png)

Follow the rows in order. Change one setting at a time and wait for step 90. **Total overlap** sums the overlaps between adjacent layers and between the bottom layer and the floor at that step. The readings and positions shown here come from this preview. Other engine versions or backends may produce different results.

| Action | Velocity / position iterations | Continuous collision / warm starting | Height (px) | Total overlap (px) | Ball |
| --- | --- | --- | --- | --- | --- |
| Start | 10 / 10 | On / On | 245.3 | 0.0 | Stopped |
| Turn off continuous collision | 10 / 10 | Off / On | 245.3 | 0.0 | Passed through |
| Set velocity iterations to 1 | 1 / 10 | Off / On | 247.2 | 0.0 | Passed through |
| Set position iterations to 1 | 1 / 1 | Off / On | 235.8 | 4.8 | Passed through |
| Turn off warm starting | 1 / 1 | Off / Off | 108.4 | 131.6 | Passed through |

- Compare the first two rows. With **continuous collision** (连续碰撞) off, the ball crosses the wall in a single step and discrete detection misses the contact.
- Compare the last two rows. With only one iteration for each constraint type, **warm starting** (热启动) lets the solver reuse the previous step's contact impulses. Turning it off compresses the stack considerably. The screenshot below shows the last row.

![One iteration for each constraint type and both switches off. The stack is down to 108.4 pixels and the ball has passed through the wall](./image/physics-solver-low-iterations.png)

## Observe fixed physics steps

Open `PhysicsFixedUpdate`. The cyan ball follows render frames. The orange ball advances through the engine's [`fixedUpdate(dt)` callback](./physics-2d-system.md#run-a-script-before-each-automatic-physics-step). Both target the same speed. Each column in the chart represents one render frame and its height shows the number of physics steps taken in that frame.

![Creator preview at 120 Hz with two physics steps in this frame, each lasting 8.333 ms](./image/physics-fixed-update.png)

1. Select **30 Hz**. Each step lasts about 33.333 ms. At a steady 60 frames per second, some frames have no physics step.
2. Switch to **120 Hz**. Each step lasts about 8.333 ms. The example sets `maxSubSteps` to 8 to allow several steps per frame. The bars can change with frame rate while the step duration stays fixed.
3. Pause physics. The cyan ball keeps moving while the orange ball and step count stop. Reset while paused to return the orange ball to X = 64 and clear the step count. Resume to continue at 30 Hz.

## Try the scenes in Creator

Open the [sample project](https://github.com/cocos/cocos-test-projects/pull/991) through Dashboard and select an engine that includes the [2D physics additions](https://github.com/cocos/cocos4/pull/531). In `assets/cases/2D/physics-2d`, double-click a scene and start the preview. The project defaults to Builtin.

To try `PhysicsSolverOptions`, select Box2D v2 JS or WASM in Feature Cropping. For Creator 3.8.4 preview, enable the project's `physics-preview` extension. Restart the preview after switching and check the backend label in the upper right. For WASM, verify that the browser loads `box2d.release.wasm.wasm`. Run a native build to test JSB. When comparing warm starting on and off, keep continuous collision and both iteration counts unchanged. Stack heights can differ slightly across backends.

| Scene | Backend | Actions and expected results |
| --- | --- | --- |
| `Physics2DLab` | Builtin / Box2D v2 | Select `Canvas/DoubleBox` and adjust each angle. At the default angles, **Open gap** changes the intersection count from 4 to 0 or the ray from BLOCKED to CLEAR |
| `PhysicsBoxAngles` | Box2D v2 | Rotate each box and the node in 15° increments. Compare the outlines and ray hits |
| `PhysicsBuiltinIntersections` | Builtin | Choose crossing, containment, shared edge, tangency, coincident circles, or polygon. Drag B to inspect points and both sets of tangents |
| `PhysicsCompoundBody` | Box2D v2 | Pause and transfer the circle from A to B. The counts change from 3 and 1 to 2 and 2, and total mass stays constant |
| `PhysicsScaleBinding` | Box2D v2 | Scale A, rebuild the middle box, then unbind it. Compare the [mass and hit counts](#why-scaling-a-preserves-the-mass-of-b) |
| `PhysicsLegacyScale` | Box2D v2 | With default binding, scale and reset. Mass goes from 6 to 12 and back to 6 |
| `PhysicsSolverOptions` | Box2D v2 | Vary the iteration counts and toggle continuous collision and warm starting. Compare the results from identical initial conditions |
| `PhysicsFixedUpdate` | Builtin / Box2D v2 | Switch to 120 Hz, pause, and reset. Compare step duration, count, and ball positions |

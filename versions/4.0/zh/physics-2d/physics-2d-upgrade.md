# 选择 2D 物理后端与迁移 Box2D

如果你只想在同一节点上摆出两个不同角度的盒子，或把多个节点的碰撞体拼成一个刚体，**现有 Box2D v2 项目可以直接使用这些能力**。要查询两条轮廓的交点和切线，可以使用 Builtin。需要胶囊碰撞体、形状扫掠或关节断裂事件时，再评估实验性的 Box2D 3.2.0。

## 选择后端

打开 **项目 → 项目设置 → 功能裁剪 → 2D 物理系统**，选择一个后端。下文中的 v2 和 v3 指 Box2D 的版本。

| 编辑器选项 | 适用场景 | 构建模块 |
| --- | --- | --- |
| 内置 2D 物理系统（Builtin） | 检测重叠、查询轮廓交点和切线，无需刚体求解 | `physics-2d-builtin` |
| Box2D 2.3.2（JavaScript） | 默认选项，使用 `@cocos/box2d`，保留 v2 的刚体、关节和接触回调 | `physics-2d-box2d` |
| Box2D v2（WASM / asm.js） | 继续使用 v2 的 WASM 或 asm.js 实现，支持手动加载 | `physics-2d-box2d-wasm` |
| Box2D 2.4.0（原生 JSB） | 通过 JSB 调用原生 v2，非原生目标回退到 v2 WASM / asm.js 选项 | `physics-2d-box2d-jsb` |
| Box2D 3.2.0（实验性） | 需要 v3 的求解子步、胶囊、扫掠、表面材质、撞击或断裂事件 | `physics-2d-box2d-v3` |

**v2 和 v3 在构建时互斥。** 切换后重新构建项目，原生平台还要重新编译。要比较同一个关卡，请输出到不同目录并分别运行。游戏运行时不能通过 `selector.switchTo()` 在两个版本间切换。

仅选 v2 时，游戏构建会裁掉 v3 后端、`CapsuleCollider2D`、`ECapsuleDirection2D` 和关节断裂功能。把胶囊组件和对应导入放在 v3 专用的资源和脚本中。共享脚本应查询 `PhysicsSystem2D.instance` 的能力开关，再使用可选接口。可通过 `PhysicsSystem2D.PHYSICS_BOX2D_V3` 确认当前是否使用 v3。

## 独立旋转同一节点上的盒子

Builtin、v2 和 v3 都支持 `BoxCollider2D.angle`。例如，用两个盒子组成斜坡，在同一节点上添加两个 `BoxCollider2D`，分别调整 **Offset**，再把各自的 **Angle** 设为 `25` 和 `-25`。每个盒子在缩放后绕自己的偏移点旋转，单位为度。节点和其他碰撞体的角度保持不变。旧场景的默认值为 `0`。

运行时修改已生效的 Box2D 形状后，对修改过的组件调用 `apply()`。可在预览时打开 `EPhysics2DDrawFlags.Shape` 查看物理轮廓。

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

## 用 Builtin 查询世界交点和切线

画出两个碰撞体轮廓相交的位置时，可直接传入两个已初始化的碰撞体。`intersectColliders()` 按当前世界变换返回独立的几何快照，忽略碰撞分组，也无需等待碰撞回调。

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

- `points` 中的 `point` 是世界坐标。`tangentsA` 和 `tangentsB` 分别属于传入的第一个和第二个碰撞体。切线是单位向量，角点处可能有两条。
- 共边时，`segments` 记录重合线段的 `start`、`end` 和双方的 `tangentA`、`tangentB`。两个圆的轮廓完全重合时，`coincidentBoundary` 为 `true`。
- 判断是否相交或包含请读 `overlaps`。一个形状完全在另一个内部时，`overlaps` 为 `true`，`points` 可以为空。

在文末的 `Physics2DLab` 示例中，两个盒子的初始角度分别为 −25° 和 35°。白点是四个世界交点，青色和橙色短线分别表示两个轮廓在交点处的切线。

![Builtin 显示两个盒子的四个交点与各自的切线](./image/builtin-tangents.png)

## 用 Box2D 拼装复合刚体

在 v2 或 v3 中，给叉车车身添加一个动态 `RigidBody2D`，再把左右货叉放在两个子节点上。每个货叉只需添加碰撞体。将两个碰撞体的 **Attached Rigid Body** 都指向车身，也可以在组件初始化后用脚本赋值。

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

绑定时，引擎把碰撞体的世界姿态换算到同一场景中的目标刚体局部空间。形状随后随车身运动。带密度的实体形状一起参与动态刚体的质量、质心和转动惯量计算。货叉和车身之间无需关节。如果货叉要相对车身运动，则需要单独的刚体和合适的关节。

- `attachedRigidBody` 默认为 `null`，沿用同节点刚体规则。赋回 `null` 可解除显式绑定。读取 `collider.body` 可查看实际关联的刚体。
- 绑定保留源节点的层级和变换。希望画面跟随车身时，可把可视节点放在车身下。禁用后重新启用会保留绑定姿态。再次调用 `apply()` 会按源节点**当前**世界姿态重新取样，独立节点尤其要注意这一点。
- 盒形和多边形保留剪切变换。圆形和胶囊按半径方向的缩放计算半径，圆弧保持圆形。
- `attachedColliderCount` 统计已初始化的碰撞体组件，包含传感器和已禁用组件。`getAttachedColliders(parts, false)` 复用数组并排除传感器。一个凹多边形即使拆成多个形状也只计一个组件。

## 按后端调整求解器

在组件的 `start()` 等物理步进之外的时机调用 `configureSolver()`。未提供的选项沿用当前值。显式传入不支持的选项、非法值，或在物理步进期间调用都会报错。需要在启动时配置的项目也可在游戏设置的 `physics.physics2D` 中提供对应选项。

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

| 参数 | 后端 | 含义 |
| --- | --- | --- |
| `velocityIterations`、`positionIterations` | v2 | 每步速度和位置约束的迭代次数，均为非负整数，默认各 10 次 |
| `continuousCollision`、`warmStarting` | v2 JS、提供相应绑定的 v2 JSB、v3 | 开关连续碰撞检测、复用上一步冲量。v2 WASM 未开放这两个开关 |
| `solverSubStepCount` | v3 | 一个固定物理步内的求解子步数，正整数，默认 4 |
| `restitutionThreshold`、`hitEventThreshold` | v3 | 分别控制反弹和撞击事件的法向接近速度阈值，单位 m/s |
| `maximumLinearSpeed` | v3 | 线速度上限，单位 m/s，须大于 0 |
| `contactTuning` | v3 | 同时传入接触刚度频率 `hertz`（Hz）、阻尼比 `dampingRatio` 和修正穿透的最大分离速度 `pushSpeed`（m/s） |

例如，`fixedTimeStep = 1 / 60` 时，一次物理步约为 16.67 ms。v3 将 `solverSubStepCount` 设为 4 后，每个求解子步约为 4.17 ms。游戏仍推进一次固定物理步。`maxSubSteps` 控制的是每帧最多追赶几个完整物理步。迁移时可保持 `fixedTimeStep` 不变，只改求解子步数，观察关节拉伸、堆叠和耗时。

## 在 v3 中检测角色能否通过狭道

中心射线可能穿过窄缝，但角色的肩膀会碰到挡板。`shapeCast()` 让一个有宽度的形状沿路径平移，朝向保持不变。下面的起点和终点都是形状中心的世界坐标，尺寸使用场景单位。用碰撞掩码只查询障碍物所在的组。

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

`hit.point` 是接触点。`hit.fraction` 是中心走过的路径比例，用它插值得到接触时的中心位置。需要提前停车时，由移动逻辑再留出安全距离。零位移和起点已重叠的夹具会被忽略。凹多边形拆分后的其他夹具仍可能被命中，因此需要单独处理初始重叠。

扫掠支持圆形（`type: 'circle'`、`radius`）、盒形（`type: 'box'`、`size`）和胶囊。盒形与胶囊的 `angle` 按逆时针角度填写，胶囊在 0 度时竖直。若还需要实际碰撞响应，请给角色添加 `CapsuleCollider2D`，设置 `radius`、`height` 和 `direction`。总高度包含两端圆弧，高度小于或等于直径时退化为圆形。

在 `Physics2DLab` 中点击 **Open gap**。白点到达路径终点，表示中心射线通过。沿同一路径移动的圆半径为 46，仍会碰到左侧盒子的角。紫色圆表示发生接触时的位置。

![中心射线通过间隙，半径为 46 的圆在左侧盒子的角上受阻](./image/box2d-v3-clearance.png)

## 在 v3 中制作传送带和过载闸门

货运站里，传送带推动货物，撞击可以播放音效，锁扣受力过大时松开。v2 可以在 `PRE_SOLVE` 中调用 `contact.setTangentSpeed()` 制作传送带，并在玩法脚本中估算撞击速度、判断是否开闸。v3 可以把这些条件交给求解器。

1. 确认 `supportsSurfaceMaterial` 后，在朝上的地面碰撞体上设置 `tangentSpeed = 2.5`，再调用 `apply()`。正值向右推，单位 m/s，两个接触面的带速相加。调大 `rollingResistance` 可增加滚动阻力。
2. 通过 `configureSolver({ hitEventThreshold: 2 })` 设定撞击阈值，再对要监听的实体碰撞体开启 `enableHitEvents`。`HIT` 独立于刚体的 `enabledContactListener`，传感器不产生撞击。`hit.approachSpeed` 是法向接近速度（m/s），`hit.normal` 从自身指向对方。
3. 将锁扣关节的 `breakForce` 设为 16 N。也可设置 `breakTorque`（N·m）。任一启用的条件超过阈值时，关节先禁用，再向关节和物理系统各派发一次 `BREAK`。将阈值设为 0 可关闭对应条件，重新启用关节可恢复约束。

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

在启用组件时调用 `monitorGate()`，保存返回的清理函数，禁用时调用它以取消监听。实际开闸动作由游戏处理。v2 脚本按固定步末采样的反力与 v3 在子步内判断的峰值可能不同，迁移时应重新校准阈值。

`frictionCombine` 和 `restitutionCombine` 可分别设置摩擦和反弹系数的合并方式。`EPhysicsMaterialCombine2D.Default` 对摩擦取几何平均，对反弹取最大值。双方模式不同时，按 `Maximum`、`Multiply`、`Minimum`、`Average`、`Default` 的顺序优先采用靠前的模式。运行时修改后调用 `apply()`。

## 迁移前检查

| 检查项 | v3 的处理方式 |
| --- | --- |
| 关节 | 支持距离、弹簧、固定、轮子、铰链和滑块关节。依赖 `MouseJoint2D` 或 `RelativeJoint2D` 的场景应先保留 v2。`collideConnected` 控制实体接触，传感器重叠另按分组过滤 |
| 接触回调 | 使用 `BEGIN_CONTACT` 和 `END_CONTACT`。在实体开始接触时用 `getWorldManifold()` 读世界接触信息。v3 没有 `PRE_SOLVE` 和 `POST_SOLVE`，`getImpulse()` 返回 `null`，`getManifold()`、禁用当前接触或写入接触材质会报错 |
| 休眠和运动限制 | v2 可用 `RigidBody2D.allowSleep` 控制单个刚体，系统记录 `false` 时底层世界仍允许休眠。v3 支持全局休眠开关及已初始化刚体的 `getSleepThreshold()`、`setSleepThreshold()`。`supportsMotionLocks` 为真时可用 `lockPositionX`、`lockPositionY` 锁定世界轴向平移 |
| 步进与调试 | 累计时间恰好等于一个固定步时，Builtin 和 v2 沿用等待逻辑，v3 立即推进。v3 调试绘制支持 `Shape` 和 `Aabb`。用相同初始条件复测碰撞、角色跳跃、关节和传感器，避免依赖逐帧结果完全相同 |

## 构建和排查 v3

- 在 **iOS、Android 等原生平台**，请重新生成并编译工程。CMake 应有 `USE_BOX2D_V3=ON`、`USE_BOX2D_JSB=OFF`，后一个开关专用于 v2。引擎编译 external 中 `sources/box2d-v3/src` 的 C17 源码，通过 JSB 暴露 `b2v3jsb`。原生端无需 WebAssembly，`loadWasmModuleBox2DV3()` 在此路径只获取原生绑定。缺少绑定时请检查编译选项并重编应用。
- 如果使用**自定义引擎**，请获取引擎锁定的 `cocos-engine-external@v4.0.0-11`。若 CMake 提示 `joint.c` 过旧，请将早期同名缓存刷新到 [856d4cbf](https://github.com/cocos/cocos-engine-external/commit/856d4cbf7c711fbca8a2a7e8743eda776798a3c3)，其中包含关节断裂事件修复。
- 在 **Web、微信小游戏和抖音小游戏** 上，将 `nativeCodeBundleMode` 设为 `wasm` 或 `both`。两种模式都需要宿主提供 WebAssembly，v3 没有 asm.js 回退。小游戏需关闭使用全功能引擎缓存的 **分离引擎**，可以独立开启 **WASM 分包**。其他小游戏平台暂未开放 v3 选项。发布前请在目标设备上验证加载、碰撞和重启。

## 运行示例

在 [cocos-test-projects 的 v4.0.0 分支](https://github.com/cocos/cocos-test-projects/tree/v4.0.0)中，打开 `assets/cases/2D/physics-2d`。双击下表中的场景，在 Creator 里直接预览。项目默认选用 Builtin，可以先运行 **PhysicsBuiltinIntersections**，拖动轮廓 B，观察交点和两组切线。

| 场景文件 | 演示内容 | 后端 |
| --- | --- | --- |
| `Physics2DLab.scene` | 同节点双盒与开缝 | Builtin / v2 / v3 |
| `PhysicsCargoStation.scene` | 货运站 | v2 / v3 |
| `PhysicsRescuePassage.scene` | 狭道救援 | v2 / v3 |
| `PhysicsShapeQuery.scene` | 射线、扫掠与胶囊 | v2 / v3 |
| `PhysicsMaterials.scene` | 弹性、摩擦与求解设置 | v2 / v3 |
| `PhysicsJoints.scene` | 六种关节 | v2 / v3 |
| `PhysicsCollisionFilters.scene` | 传感器与碰撞分组 | v2 / v3 |
| `PhysicsCompoundBody.scene` | 复合刚体与换绑 | v2 / v3 |
| `PhysicsBoxAngles.scene` | 独立角度与射线命中 | v2 / v3 |
| `PhysicsBuiltinIntersections.scene` | 世界交点与双侧切线 | Builtin |
| `PhysicsSurfaceMaterial.scene` | 表面材质与撞击 | v3 |
| `PhysicsBreakableJoint.scene` | 关节断裂与修复 | v3 |
| `PhysicsWorkerTrajectory.scene` | Worker 轨迹预测 | v3 Web |

**体验关卡**。在功能裁剪中选 v2 或 v3 后重新预览。打开 **PhysicsCargoStation**，点击 **发车 / 补推** 观察闸门和货件。打开 **PhysicsRescuePassage**，先试直行，再依次点击航点 1、2、3，每次选好后点击 **驶向目标**。v3 可切换扫掠辅助和艇体形状。v2 可以用同一条路线完成救援。

**运行 Worker 实验**。启用 Worker 和 WorkerPool，构建 Web Mobile。浏览器需要支持 Worker、WebAssembly 和资源计时。这个场景会读取已加载的 v3 WASM 资源地址。Worker 负责在独立世界预测轨迹，主场景的步进仍在主线程执行。

**检查同节点双盒**。在 **Physics2DLab** 中选中 `DoubleBox` 节点，查看两个盒子的独立角度。

1. 在预览中点击 **Rotate A +15°** 或 **Rotate B +15°**，观察对应盒子的旋转。点击 **Reset** 恢复初始值。
2. 选择 Builtin 时，白点标记交点，两种颜色的线分别显示两个盒子的切线。
3. 选择 Box2D 时，点击 **Open gap** 查看中心射线能否通过。v3 还会显示沿同一路径扫掠的圆形是否被挡住。

### 在浏览器中并排对照

要在浏览器并排比较后端，请先在引擎目录安装依赖并获取 external，再在测试项目根目录执行以下命令。将 `/path/to/cocos4` 换成实际的引擎目录。

```sh
ENGINE_ROOT=/path/to/cocos4 node demos/physics-2d/build.cjs
python3 -m http.server 48761 --bind 127.0.0.1 --directory build/physics-2d
```

在浏览器打开 `http://127.0.0.1:48761/compare.html`。左右两侧分别运行 v2 WASM 和 v3 WASM 的独立构建。

- 在 **狭道救援** 中保留相同尺寸的盒形探头，关闭 **v3 扫掠辅助停车**，让两边都在接触后停车。再开启辅助，观察脚本如何根据 `shapeCast()` 的命中比例提前 6 个场景单位停车。最后单独切换 v3 的胶囊探头，观察形状变化的影响。
- 在 **货运站** 中保持相同的发车力度、带速和开闸阈值，同时发车。将阈值设为 0 后，两边都需要手动开闸。该示例在 v2 WASM 中通过底层关节读取反力，移植到 JSB 时要核对相应绑定。

打开 `http://127.0.0.1:48761/`，选择 v3 的 **Worker 轨迹预测**，可对比主线程和 `WorkerPool` 使用同一份快照计算的轨迹、首次接触步和耗时。示例在独立物理世界做预测，主场景的物理步进仍由主线程执行。

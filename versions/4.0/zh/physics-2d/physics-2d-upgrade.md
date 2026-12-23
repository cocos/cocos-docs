# 迁移到 Box2D v3

需要同节点双盒角度、轮廓交点或跨节点绑定时，请先阅读 [2D 碰撞体与求解器实战](./physics-2d-examples.md)。已有项目可以继续使用 Builtin 或 Box2D v2。需要胶囊碰撞体、形状扫掠、求解子步或关节断裂事件时，再评估实验性的 Box2D 3.2.0。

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

Builtin 和 v2 构建会裁掉 v3 后端、胶囊组件和关节断裂功能。`Box2D3`、`EPhysicsMaterialCombine2D`、`Physics2DEventType`、`CapsuleCollider2D` 和 `ECapsuleDirection2D` 仅在 v3 构建中导出。请将胶囊组件和对应导入放在 v3 专用资源和脚本中。共享脚本可通过 `PhysicsSystem2D.PHYSICS_BOX2D_V3` 确认当前后端，或先检查具体能力，再通过 `cc` 命名空间访问 v3 接口。

**旧项目无需修改碰撞体枚举。** 所有后端的 `ECollider2DType` 都只包含 `None`、`BOX`、`CIRCLE` 和 `POLYGON`，值依次为 0 到 3。原有的 `Record<ECollider2DType, string>` 和穷举 `switch` 可以继续使用。胶囊沿用基类的 `TYPE = ECollider2DType.None`。在 v3 专用脚本中，请用 `collider instanceof CapsuleCollider2D` 识别胶囊，单独判断 `None` 无法区分胶囊和其他未分类的碰撞体。

v3 沿用 [盒形局部角度](./physics-2d-examples.md#分别旋转同一节点上的盒子) 和 [复合刚体](./physics-2d-examples.md#用-box2d-拼装复合刚体) 的用法。绑定的盒形和多边形保留剪切变换。圆形和胶囊按半径方向的缩放计算半径，圆弧保持圆形。轮廓交点查询仍只适用于 Builtin。

## 按后端调整求解器

迁移时，先保留原来的固定步长。把 v2 的速度、位置迭代改为 v3 的求解子步，两者没有固定的换算比例。沿用[求解器配置](./physics-2d-examples.md#调整-box2d-求解器)的调用时机和参数校验规则。需要给配置对象标注类型时，v2 使用 `IPhysics2DSolverOptions`，v3 使用 `IBox2D3SolverOptions`。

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
| `continuousCollision`、`warmStarting` | v2 JS、配套的 v2 WASM / asm.js 和原生 JSB、v3 | 开关连续碰撞检测、复用上一步冲量。旧版绑定可能缺少这两个接口，请逐项调用 `supportsSolverOption()` 检查 |
| `solverSubStepCount` | v3 | 一个固定物理步内的求解子步数，正整数，默认 4 |
| `restitutionThreshold`、`hitEventThreshold` | v3 | 分别控制反弹和撞击事件的法向接近速度阈值，单位 m/s |
| `maximumLinearSpeed` | v3 | 线速度上限，单位 m/s，须大于 0 |
| `contactTuning` | v3 | 同时传入接触刚度频率 `hertz`（Hz）、阻尼比 `dampingRatio` 和修正穿透的最大分离速度 `pushSpeed`（m/s） |

例如，`fixedTimeStep = 1 / 60` 时，一次物理步约为 16.67 ms。v3 将 `solverSubStepCount` 设为 4 后，每个求解子步约为 4.17 ms。游戏仍推进一次固定物理步。`maxSubSteps` 控制的是每帧最多追赶几个完整物理步。迁移时可保持 `fixedTimeStep` 不变，只改求解子步数，观察关节拉伸、堆叠和耗时。 继承 `PhysicsComponent2D` 的脚本在每个自动固定步前收到一次 `fixedUpdate(dt)`。上例的 4 个内部子步只触发一次回调，传入的 `dt` 仍为 `1 / 60` 秒。手动调用 `step()` 不会触发这个回调。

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

1. 通过 `Box2D3.collider(ground)` 取得地面碰撞体的表面设置。对朝上的地面设置 `tangentSpeed = 2.5`，再调用 `ground.apply()`。正值向右推，单位 m/s，两个接触面的带速相加。调大 `rollingResistance` 可增加滚动阻力。
2. 按货运站示例调用 `configureSolver({ hitEventThreshold: 0.7 })`，将撞击阈值设为 0.7 m/s。用 `Box2D3.collider(gate).enableHitEvents = true` 开启闸门的撞击报告，在碰撞体上监听 `HIT`。该事件独立于刚体的 `enabledContactListener`，传感器不产生撞击。`hit.approachSpeed` 是法向接近速度（m/s），`hit.normal` 从自身指向对方。
3. 通过 `Box2D3.joint(latch)` 设置断裂力 `breakForce`（N）或扭矩 `breakTorque`（N·m）。任一启用的条件超过阈值时，关节先禁用，然后 `Box2D3.joint(latch)` 和 `PhysicsSystem2D.instance` 各派发一次 `Physics2DEventType.JOINT_BREAK`，参数为该关节。将阈值设为 0 可关闭对应条件，重新启用关节可恢复约束。

以下传送带脚本可以在不同后端共用。若当前后端不提供表面材质，函数会直接返回 `false`，调用方可继续使用原有的 v2 接触逻辑。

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

以下闸门脚本仅用于 Box2D v3 构建。在碰撞体上监听撞击，在关节的 v3 设置对象上监听断裂。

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

在启用组件时调用 `monitorGate()`，保存返回的清理函数，禁用时调用它以取消监听。实际开闸动作由游戏处理。v2 脚本按固定步末采样的反力与 v3 在子步内判断的峰值可能不同，迁移时应重新校准阈值。

在 `Box2D3.collider(ground)` 上设置 `frictionCombine` 和 `restitutionCombine`，可分别指定摩擦和反弹系数的合并方式。`EPhysicsMaterialCombine2D.Default` 对摩擦取几何平均，对反弹取最大值。双方模式不同时，按 `Maximum`、`Multiply`、`Minimum`、`Average`、`Default` 的顺序优先采用靠前的模式。运行时修改后调用 `ground.apply()`。

如果项目用过早期的 v3 预览版，请把直接写在碰撞体、刚体和关节上的 v3 专有字段分别迁移到 `Box2D3.collider(collider)`、`Box2D3.body(body)` 和 `Box2D3.joint(joint)`，并在检查器的 **Box2D v3** 分组中核对已保存的参数。普通 Builtin 和 v2 项目无需迁移。

## 迁移前检查

| 检查项 | v3 的处理方式 |
| --- | --- |
| 关节 | 支持距离、弹簧、固定、轮子、铰链和滑块关节。依赖 `MouseJoint2D` 或 `RelativeJoint2D` 的场景应先保留 v2。`collideConnected` 控制实体接触，传感器重叠另按分组过滤 |
| 接触回调 | 使用 `BEGIN_CONTACT` 和 `END_CONTACT`。在实体开始接触时用 `getWorldManifold()` 读世界接触信息。v3 没有 `PRE_SOLVE` 和 `POST_SOLVE`，`getImpulse()` 返回 `null`，`getManifold()`、禁用当前接触或写入接触材质会报错 |
| 休眠和运动限制 | v2 可用 `RigidBody2D.allowSleep` 控制单个刚体，系统记录 `false` 时底层世界仍允许休眠。v3 支持全局休眠开关。刚体初始化后，在 `Box2D3.body(body)` 上调用 `getSleepThreshold()` 和 `setSleepThreshold(speed)` 读写休眠速度阈值（m/s）。`supportsMotionLocks` 为真时，在同一对象上设置 `lockPositionX`、`lockPositionY` 可锁定质心沿世界轴的平移 |
| 步进与调试 | 累计时间恰好等于一个固定步时，Builtin 和 v2 沿用等待逻辑，v3 立即推进。v3 调试绘制支持 `Shape` 和 `Aabb`。用相同初始条件复测碰撞、角色跳跃、关节和传感器，避免依赖逐帧结果完全相同 |

## 构建和排查 v3

- 在 **Creator** 中，请使用浏览器预览 v3。默认原生模拟器的 Box2D 绑定仅支持 v2，切换功能裁剪不会重编模拟器。验证 v3 的 JSB 路径时，请构建并运行独立原生应用。
- 使用 **ccbuild** 自定义构建时，建议明确列出所需功能，在 2D 物理后端中只加入 `physics-2d-box2d-v3`。为兼容旧脚本的 `getFeatures().filter(...)`，功能列表含有不加载模块的标记 `physics-2d-legacy-default`。在 `BUILD` 和 `PREVIEW` 中保留该标记时，即使列表包含 v3，也会裁掉 v3。若从完整列表生成 v3 配置，先移除所有以 `physics-2d-` 开头的项，再加入 `physics-2d-box2d-v3`，它会自动包含框架。移除标记后同时选择 v3 和其他 2D 后端会报错。
- 在 **iOS、Android 等原生平台**，请重新生成并编译工程。CMake 应有 `USE_BOX2D_V3=ON`、`USE_BOX2D_JSB=OFF`，后一个开关专用于 v2。引擎编译 external 中 `sources/box2d-v3/src` 的 C17 源码，通过 JSB 暴露 `b2v3jsb`。原生端无需 WebAssembly，`loadWasmModuleBox2DV3()` 在此路径只获取原生绑定。缺少绑定时请检查编译选项并重编应用。
- 自定义引擎使用 `cocos-engine-external@v4.0.0-11`。此标签曾更新。如果 CMake 提示 `joint.c` 过旧，或 v2 WASM 缺少求解器开关，请刷新本地和 CI 中的旧缓存，核对提交 [32d2eb6a](https://github.com/cocos/cocos-engine-external/commit/32d2eb6a60276090ece3d8be265cb09a57a83e51)。其中包含 v3 关节断裂修复和 v2 WASM 的两个求解器开关。
- 在 **Web、微信小游戏和抖音小游戏** 上，将 `nativeCodeBundleMode` 设为 `wasm` 或 `both`。两种模式都需要宿主提供 WebAssembly，v3 没有 asm.js 回退。小游戏需关闭使用全功能引擎缓存的 **分离引擎**，可以独立开启 **WASM 分包**。其他小游戏平台暂未开放 v3 选项。发布前请在目标设备上验证加载、碰撞和重启。

## 运行示例

打开 [cocos-test-projects](https://github.com/cocos/cocos-test-projects/tree/v4.0.0/assets/cases/2D/physics-2d) 中的 `assets/cases/2D/physics-2d`。下表列出 17 个场景。选择对应的物理后端，重新预览或构建，再核对画面显示的实际后端。Worker 实验需要构建 Web Mobile。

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
| `PhysicsFixedUpdate.scene` | 每帧的固定步数与脚本调度 | Builtin / v2 / v3 |
| `PhysicsSolverOptions.scene` | 迭代次数、连续碰撞和热启动 | v2 |
| `PhysicsScaleBinding.scene` | 跨节点绑定与源节点缩放 | v2 |
| `PhysicsLegacyScale.scene` | 同节点默认绑定与缩放 | v2 |
| `PhysicsSurfaceMaterial.scene` | 表面材质与撞击 | v3 |
| `PhysicsBreakableJoint.scene` | 关节断裂与修复 | v3 |
| `PhysicsWorkerTrajectory.scene` | Worker 轨迹预测 | v3 Web |

**体验关卡**。在功能裁剪中选 v2 或 v3 后重新预览。打开 **PhysicsCargoStation**，点击 **发车 / 补推** 观察闸门和货件。打开 **PhysicsRescuePassage**，先试直行，再依次点击航点 1、2、3，每次选好后点击 **驶向目标**。v3 可切换扫掠辅助和艇体形状。v2 可以用同一条路线完成救援。

**运行 Worker 实验**。启用 Worker 和 WorkerPool，构建 Web Mobile。浏览器需要支持 Worker、WebAssembly 和资源计时。这个场景会读取已加载的 v3 WASM 资源地址。Worker 负责在独立世界预测轨迹，主场景的步进仍在主线程执行。

基础场景的操作和对照读数见[在 Creator 中验证](./physics-2d-examples.md#在-creator-中验证)。在 v3 的 **Physics2DLab** 中，点击 **Open gap** 比较中心射线与圆形扫掠。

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

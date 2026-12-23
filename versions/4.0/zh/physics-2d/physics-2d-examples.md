# 2D 碰撞体与求解器实战

一辆叉车有车身和两根货叉。货叉需要单独调角度，车身移动时又要和货叉一起参与碰撞。如何选择组件取决于你想在场景里单独编辑什么。

| 目标 | 后端 | 做法 |
| --- | --- | --- |
| 在一个节点上摆出两个方向不同的盒子 | Builtin 或 Box2D v2 / v3 | 分别设置 [`BoxCollider2D.angle`](#分别旋转同一节点上的盒子) |
| 找到两个轮廓的世界坐标交点，绘制双方切线 | Builtin | 调用 [`intersectColliders()`](#用-builtin-查询世界交点和切线) |
| 把不同节点上的部件拼成一个刚体 | Box2D v2 / v3 | 指定 [`Collider2D.attachedRigidBody`](#用-box2d-拼装复合刚体) |
| 改善堆叠、约束或高速碰撞的表现 | Box2D v2 / v3 | 查询后端支持的选项，再调用 [`configureSolver()`](#调整-box2d-求解器) |
| 每个自动物理步执行一次脚本 | Builtin 或 Box2D v2 / v3 | 继承 `PhysicsComponent2D` 并实现 [`fixedUpdate()`](#观察固定物理步) |

在 **项目 → 项目设置 → 功能裁剪 → 2D 物理系统** 中选择后端。切换后重新预览或构建。文末的[八个示例场景](#在-creator-中验证)可以分别验证这些效果。 本页记录 Builtin 和 Box2D v2 的实验结果。胶囊、扫掠、撞击和断裂事件见[迁移到 Box2D v3](./physics-2d-upgrade.md)。

**已有项目可以继续使用原设置。** 盒子的局部角度默认为 0，显式刚体绑定默认为空。Builtin 只在调用查询时计算交点。没有提供求解参数时，引擎沿用当前设置。

## 分别旋转同一节点上的盒子

给一个节点添加两个 **BoxCollider2D**。在 **属性检查器** 中分别设置 **Size**、**Offset**，把两个 **Angle** 设为 `-25` 和 `35`。引擎先缩放盒形，再绕各自的偏移中心沿局部 Z 轴旋转，单位为度。改变其中一个角度，节点和另一个盒子的角度都保持不变。

下面的函数让第一个盒子再转 15°。传入的节点应已完成组件初始化。

```ts
import { BoxCollider2D, Node } from 'cc';

export function rotateFirstBox(node: Node) {
    const box = node.getComponents(BoxCollider2D)[0];
    if (!box) return;
    box.angle += 15;
    box.apply();
}
```

- 角度必须是有限数值。写入 `NaN` 或无穷大会抛出 `RangeError`。
- 在 Box2D 中，对运行中的碰撞体改完角度、大小和偏移后，调用一次 `apply()` 重建夹具。没有刚体的盒子也能设置角度。可在预览时开启[物理调试绘制](./physics-2d-system.md#绘制物理调试信息)查看实际轮廓。
- Builtin 查询会读取最新的几何信息。对于[跨节点绑定](#用-box2d-拼装复合刚体)的 Box2D 形状，`apply()` 还会重新读取源节点的世界变换。

## 用 Builtin 查询世界交点和切线

打开 `Physics2DLab`。两个盒子初始相交，白点标记轮廓交点，青色和橙色短线分别表示两个盒子的切线。点击 **Open gap** 后，轮廓分开，交点数从 4 变为 0。

![同一节点上的两个盒子相交，四个白点处各有两条不同颜色的切线](./image/builtin-tangents.png)

先检查 `supportsColliderIntersections`，再传入两个已初始化且有效的盒形、圆形或多边形碰撞体。可以在组件的 `start()` 中调用下面的函数。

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

这次查询直接使用当前世界变换，不受碰撞分组限制，同节点的两个组件也可以查询。它无需等待物理步进，不会触发[碰撞回调](./physics-2d-contact-callback.md)。返回值是一次独立的快照。移动后需要再次查询才能取得新结果。后端不支持、组件已销毁或形状尚未初始化时，直接调用会抛出异常。

| 读哪个字段 | 如何解读 |
| --- | --- |
| `overlaps` | 边界接触、相交或完整包含均为 `true`。一个盒子完全位于另一个内部时，`points` 可以为空 |
| `points` | 去重后的世界坐标交点。每个 `point` 配有两组单位切向量，`tangentsA` 对应第一个入参，`tangentsB` 对应第二个。多边形沿顶点顺序，圆沿逆时针方向。角点可以有两条切线，退化为点时可能没有切线 |
| `segments` | 共边段的 `start` 和 `end` 沿第一条边排列，端点也出现在 `points` 中。`tangentA` 和 `tangentB` 分别给出双方方向 |
| `coincidentBoundary` | 两个圆周完全重合时为 `true`，表示整段圆周重合 |

## 用 Box2D 拼装复合刚体

给叉车车身添加一个 **Dynamic** 类型的 [RigidBody2D](./physics-2d-rigid-body.md)。在同一场景里，给两根货叉各建一个节点并添加碰撞体。将车身刚体拖到两个碰撞体各自的 **Attached Rigid Body** 字段。也可以在组件初始化后通过脚本绑定。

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

绑定时，引擎将碰撞体源节点的世界变换换算到目标刚体的局部坐标系，在该刚体上创建形状。形状随后随车身运动。带密度的部件共同影响动态刚体的质量、质心和转动惯量。盒子和多边形保留非均匀缩放与旋转叠加产生的剪切，圆形仍保持为圆。需要让货叉相对车身活动时，为活动部件创建独立刚体并使用[关节](./physics-2d-joint.md)。

### 绑定、换绑与解除

- `attachedRigidBody` 记录显式指定的目标。默认为 `null`，沿用同节点规则。`collider.body` 返回显式目标，或初始化、解除绑定时找到的同节点刚体。Builtin 不接受非空绑定。
- `body.attachedColliderCount` 统计已初始化且关联到这个刚体的碰撞体组件，包括传感器和被禁用的组件。一个凹多边形即使拆成多个夹具，也只计一次。`getAttachedColliders(out)` 替换数组内容并返回数量，第二个参数传 `false` 可排除传感器。
- 给 `attachedRigidBody` 赋另一个刚体时会自动更新形状。绑定不会改变源节点的父子关系或变换。希望画面跟随车身时，可将可视节点放到车身下。换绑时先将源节点摆到希望形状出现的世界位置，再指定新目标。
- 禁用再启用碰撞体会保留绑定姿态。重新赋同一个目标不会刷新姿态。需要重新读取源节点时，显式调用 `apply()`。若源节点独立于已移动的刚体，形状可能随这次调用跳到源节点的当前位置。
- 设置 `collider.attachedRigidBody = null` 解除绑定，重新查找同节点刚体。若同节点没有刚体，形状使用 Box2D 的静态地面刚体。显式目标被销毁时，`collider.body` 返回 `null`，形状会移除，需解除绑定或指定有效目标。
- 建议在物理步进之外修改绑定。如果在接触回调中换绑，显式绑定的夹具会等到物理步进结束后重建，再检查质量和命中结果。

### 缩放 A 时 B 的质量为何不变

在 `PhysicsScaleBinding` 中，节点 A 上有三个 `64 × 32` 的盒子。第一个使用默认绑定，第二个显式绑定刚体 B，第三个显式绑定刚体 A。两个刚体均为动态刚体。三个盒子的密度均为 1，初始缩放为 1。每米对应 32 个世界单位，所以每个盒子的初始质量为 `(64 / 32) × (32 / 32) × 1 = 2`。

缩放 A 时，引擎仍会遍历 A 节点上的所有碰撞体。第一个和第三个盒子随 A 重建。第二个盒子已属于 B，保留上次绑定时的形状。借助 `testPoint()` 在每个盒子中心右侧 48 个世界单位处取样，可以同时验证质量和实际碰撞范围。原半宽为 32，放大后半宽为 64。

点击 **A 横向放大至 2 倍**。下图中，青色盒子都变为 128 像素宽，采样点落在盒内。橙色盒子仍为 64 像素宽，红点落在盒外。此时再点击 **中间盒执行 apply()**，才会按 A 当前的缩放重建 B 上的形状。

![A 横向放大两倍后，A 的质量为 8 kg，B 的质量保持 2 kg，三个采样点中有两个命中](./image/physics-scale-binding.png)

| 按顺序操作 | A 的质量（kg） | B 的质量（kg） | 命中盒子数 |
| --- | --- | --- | --- |
| 初始状态 | 4 | 2 | 0 / 3 |
| 将 A 的 X 缩放设为 2 | 8 | 2 | 2 / 3 |
| 对中间盒子调用 `apply()` | 8 | 4 | 3 / 3 |
| 解除中间盒子的显式绑定 | 12 | 无碰撞体 | 3 / 3 |
| 恢复初始设置 | 4 | 2 | 0 / 3 |

对照 `PhysicsLegacyScale`，三个盒子都没有设置显式目标。A 的 X 缩放从 1 改为 2 时，三个盒子都随 A 重建，质量从 6 变为 12，命中数从 0 变为 3。复位后质量回到 6，三个采样点均未命中。

## 调整 Box2D 求解器

先固定[物理步长](./physics-2d-system.md#设置物理步长)，每次只改一个选项。迭代次数决定每个物理步内求解约束的次数，增加迭代不会提高物理更新频率。

| 参数 | 用途 | 取值和默认行为 |
| --- | --- | --- |
| `velocityIterations` | 求解速度约束，观察接触后剩余的相对速度 | 整数，默认 10 |
| `positionIterations` | 修正位置误差，观察重叠深度或关节偏移 | 整数，默认 10 |
| `continuousCollision` | 连续碰撞检测，降低快速刚体穿过薄障碍物的风险 | 布尔值，Box2D v2 默认开启 |
| `warmStarting` | 热启动，复用上一物理步的冲量作为求解初值 | 布尔值，Box2D v2 默认开启 |

Box2D v2 的 JavaScript、WASM 和 asm.js 后端在配套版本中都支持以上四项。原生 JSB 支持两项迭代设置，两个开关分别取决于对应的原生绑定。Builtin 没有刚体求解器。调用 `supportsSolverOption()` 可以判断当前后端是否支持某一项，即使开关已关闭，受支持的选项仍返回 `true`。

WASM 和 asm.js 的两个开关需要 [external `v4.0.0-11`](https://github.com/cocos/cocos-engine-external/releases/tag/v4.0.0-11) 中包含 [#529](https://github.com/cocos/cocos-engine-external/pull/529) 的版本，或带有相同绑定的后续版本。若项目使用 `-10` 或缓存了更新前的 `-11`，则仍可设置迭代次数。使用 `-11` 时请核对提交 `32d2eb6a` 或发布页列出的文件校验值。更新依赖后，重新编译自定义引擎并刷新预览。

在组件的 `start()` 或其他位于物理步进之外的时机调用下面的函数。它只提交当前后端支持的字段。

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

运行时配置作用于当前物理世界。省略或设为 `undefined` 的字段保留当前值。引擎会先校验整组参数再应用。迭代次数必须为 0 到 2147483647 之间的整数，越界会抛出 `RangeError`。开关必须使用布尔值，传入数字会抛出 `TypeError`。显式传入不支持的选项或在物理世界锁定时调用会报错。请将碰撞回调中的调参请求留到物理步结束后处理。

如果项目自行提供游戏启动设置，可将下面的片段合并到设置对象中。物理系统创建世界时会读取 `physics.physics2D`。只为确定支持这些参数的后端提供启动值。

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

### 用两组对照实验理解参数

在 `PhysicsSolverOptions` 中，每次修改参数都会从相同的初始状态重新运行 90 步。选择 **按当前参数重跑** 可复测，选择 **恢复初始设置** 回到进入场景时的设置。后端未开放的开关会标为 **不支持**。

下图是 Creator 预览中 Box2D v2 JavaScript 后端的默认结果。左侧显示十层堆叠，右侧的浅色点记录前 7 步的球心位置。小球每步移动 32 像素，墙厚仅 4 像素。

![默认速度和位置迭代各 10 次，连续碰撞和热启动都开启。第 90 步堆高为 245.3 像素，小球被薄墙拦住](./image/physics-solver-defaults.png)

按照下表依次操作，每次只改一项，等到第 90 步再读数。**累计重叠** 是该步各层之间以及底层与地面之间重叠量的总和。表中的数字和图中的位置是本次预览的实测示例，其他引擎版本或后端的结果可能不同。

| 操作 | 速度 / 位置迭代 | 连续碰撞 / 热启动 | 堆高（px） | 累计重叠（px） | 小球 |
| --- | --- | --- | --- | --- | --- |
| 初始状态 | 10 / 10 | 开 / 开 | 245.3 | 0.0 | 被拦住 |
| 关闭连续碰撞 | 10 / 10 | 关 / 开 | 245.3 | 0.0 | 穿过 |
| 速度迭代调到 1 | 1 / 10 | 关 / 开 | 247.2 | 0.0 | 穿过 |
| 位置迭代调到 1 | 1 / 1 | 关 / 开 | 235.8 | 4.8 | 穿过 |
| 关闭热启动 | 1 / 1 | 关 / 关 | 108.4 | 131.6 | 穿过 |

- 比较前两行。关闭 **连续碰撞** 后，球心一步就从墙的一侧移动到另一侧，离散检测漏掉了中途的接触。
- 比较最后两行。速度和位置都只迭代一次时，开启 **热启动** 可以复用上一步的接触冲量。关闭后，堆叠明显压缩。下图对应最后一行。

![两种迭代均为 1，两个开关都关闭。堆高降至 108.4 像素，右侧球心已越过薄墙](./image/physics-solver-low-iterations.png)

## 观察固定物理步

在 `PhysicsFixedUpdate` 里，青球按渲染帧更新，橙球由引擎调度的 [`fixedUpdate(dt)` 回调](./physics-2d-system.md#在每个自动物理步前运行脚本)驱动。两球的目标速度相同。下方每一列代表一个渲染帧，柱高代表那一帧实际执行的物理步数。

![Creator 预览中切换到 120 Hz，本帧执行了两个物理步，每步 8.333 毫秒](./image/physics-fixed-update.png)

1. 选择 **30 Hz**。每步约 33.333 毫秒。若渲染稳定在 60 帧每秒，通常有些帧没有物理步。
2. 切到 **120 Hz**。每步约 8.333 毫秒。示例把 `maxSubSteps` 设为 8，允许同一帧执行多个物理步。帧率会影响柱高，固定步长保持不变。
3. **暂停物理** 后青球继续移动，橙球和物理步数停住。暂停中重置，橙球回到 X = 64，物理步数归零。继续物理后恢复 30 Hz 步进。

## 在 Creator 中验证

通过 Dashboard 打开[配套示例项目](https://github.com/cocos/cocos-test-projects/pull/991)，选择包含 [2D 物理扩展](https://github.com/cocos/cocos4/pull/531) 的引擎。在 `assets/cases/2D/physics-2d` 中双击场景并预览。项目默认使用 Builtin。

验证 `PhysicsSolverOptions` 时，在功能裁剪中选用 Box2D v2 JS 或 WASM。使用 Creator 3.8.4 预览时，请启用项目自带的 `physics-preview` 扩展。切换后重新预览，检查右上角的后端名称。选择 WASM 时，浏览器应加载 `box2d.release.wasm.wasm`。验证 JSB 时运行原生构建。比较热启动效果时，保持两次实验的连续碰撞设置和迭代次数一致，各后端的堆高允许有细微差异。

| 场景 | 后端 | 操作和观察结果 |
| --- | --- | --- |
| `Physics2DLab` | Builtin / Box2D v2 | 选中 `Canvas/DoubleBox`，分别调整两个角度。默认角度下点击 **Open gap**，交点数从 4 变为 0 或射线从 BLOCKED 变为 CLEAR |
| `PhysicsBoxAngles` | Box2D v2 | 分别旋转盒子和节点，每次增加 15°，比较轮廓和射线命中 |
| `PhysicsBuiltinIntersections` | Builtin | 切换交叉、包含、共边、相切、圆周重合、多边形六种预设，拖动 B，观察交点和两组切线 |
| `PhysicsCompoundBody` | Box2D v2 | 暂停运动，将圆形部件从 A 换绑到 B。两者的组件数从 3 和 1 变为 2 和 2，总质量保持不变 |
| `PhysicsScaleBinding` | Box2D v2 | 依次缩放 A、重建中间盒子和解除绑定，对照[质量和命中表](#缩放-a-时-b-的质量为何不变) |
| `PhysicsLegacyScale` | Box2D v2 | 不使用显式绑定，缩放再复位，质量从 6 变为 12 再回到 6 |
| `PhysicsSolverOptions` | Box2D v2 | 改变迭代次数，切换连续碰撞和热启动，比较同一场景的求解结果 |
| `PhysicsFixedUpdate` | Builtin / Box2D v2 | 切换到 120 Hz，暂停并重置，观察步长、步数和两球的位置 |

# 世界空间 UI

将 [Canvas](../editor/canvas.md) 的 **Space** 设为 **WORLD**，就能把整块 UI 面板放进 3D 场景，沿用原来的布局、控件和按钮回调。

以码头上的标牌为例，玩家从侧面看标牌时，按钮也随标牌一起倾斜。引擎会根据面板的位置和朝向计算按钮在屏幕上的点击范围，玩家仍能直接点击按钮。

如果标记只需跟随场景中的目标，并在屏幕上保持固定大小，可以使用 **SCREEN**，通过 [UICoordinateTracker](../editor/ui-coordinate-tracker.md) 获取目标在界面中的位置。如果面板要随物体旋转、呈现近大远小的透视效果，或被场景中的物体遮挡，请使用 **WORLD**。

| 正面看标牌 | 从侧面看前后关系 |
| --- | --- |
| ![码头标牌左侧有按钮，右侧被琥珀色玻璃覆盖](./world-space-ui/harbor.png) | ![从侧面看，青色玻璃在标牌后方，琥珀色玻璃在标牌前方](./priority/harbor-side.png) |

标牌上的按钮和文字属于同一个 Canvas。青色玻璃在整块面板后方，琥珀色玻璃在面板前方。

## 制作世界空间面板 {#first-panel}

在[项目设置](../../../editor/project/index.md#world-ui)的 **功能裁剪** 中找到 **世界空间 UI**，勾选 **启用世界空间 UI**。接下来，可以直接创建世界空间面板，也可以转换已有的屏幕界面。

### 直接制作新面板

1. 打开带透视相机的 3D 场景。在场景根节点下创建一个带 [Canvas](../editor/canvas.md) 组件的节点。本例将该节点命名为 `WorldCanvas`。
2. 在 **属性检查器** 中，将 Canvas 的 **Space** 设为 **WORLD**。
3. 在 `WorldCanvas` 下创建一个 [Button](../editor/button.md)，将它的局部位置设为 `(0, 0, 0)`。Canvas 只定义面板范围，按钮、文字和背景由子节点绘制。

### 从已有的屏幕界面（HUD）转换

- **面板独占一个 Canvas 时**，将 **Space** 从 **SCREEN** 切换到 **WORLD** 即可把整个界面放入场景，原有的控件层级和按钮回调都可以保留。
- **只转换部分控件时**，在原 Canvas 的同级创建一个 **WORLD** Canvas。例如，要把操作面板放到场景中的设备上，同时让计分板留在屏幕上，只需将操作面板的容器节点移到新 Canvas 下。移动后，请检查容器的尺寸和对齐方式，以及脚本中依赖原节点路径的引用。

切换 **Space** 不会改变节点的父子关系。请勿将新的世界 Canvas 放在 HUD 的 Canvas 下。

### 摆放并检查面板

**让所有控件保持在 Canvas 的局部 `Z = 0` 平面上。** 要让标牌倾斜，请旋转根节点 `WorldCanvas`。如果单独改变按钮的 Z 坐标，或让按钮绕 X 轴或 Y 轴旋转，按钮的显示位置可能与点击区域错开。

下表以新建的 `WorldCanvas` 为例，根节点使用 `UI_2D` 层，父节点的缩放为 `(1, 1, 1)`。如果面板由 HUD 转换而来，可以保留原来的相机参数和面板设计尺寸，调整面板的位置和缩放，让面板出现在场景相机的视野内。

| 节点 | 属性 | 示例值 |
| --- | --- | --- |
| 场景相机 | Position / Rotation | `(0, 0, 5)` / `(0, 0, 0)`，朝向世界坐标的 −Z 方向 |
| 场景相机 | Projection / Visibility | 透视投影，包含 `DEFAULT` 层 |
| `WorldCanvas` | UITransform 的 Content Size / Anchor Point | `300 × 200` / `(0.5, 0.5)` |
| `WorldCanvas` | Position / Rotation / Scale | `(0, 0, 0)` / `(0, 0, 0)` / `(0.01, 0.01, 0.01)` |

当根节点使用 `UI_2D` 或 `UI_3D` 层时，世界面板通过 `DEFAULT` 层显示。因此，`WorldCanvas` 可以保留在 `UI_2D` 层，场景相机的 **Visibility** 则需要包含 `DEFAULT`。

按上表设置后预览场景，按钮应出现在视野中央，按下时应有状态变化。将 `WorldCanvas` 绕 Y 轴旋转 20° 后再次预览，检查倾斜后的按钮能否响应点击。

使用默认 UI 材质时，从标牌背面看到的是镜像，按钮仍能响应点击。如果只允许从正面操作，请在相机位于标牌背面时禁用相应控件。

**Content Size 决定布局范围，Scale 控制整块面板在场景中的缩放。** 本例中，面板宽 `300 × 0.01 = 3` 个世界单位，高 `200 × 0.01 = 2` 个世界单位。要缩小标牌并保留原来的排版，调整节点的 **Scale** 即可。要改变文字换行的位置或子控件的排列空间，请调整 [UITransform](../editor/ui-transform.md) 的 **Content Size**。

## 布局与空间切换 {#layout}

图中的滑块位于轨道从左起 80% 的位置。面板从 **SCREEN** 切换到 **WORLD** 后，滑块的局部 X 坐标仍为 `144`。

| SCREEN | WORLD |
| --- | --- |
| ![屏幕面板上，滑块的局部 X 坐标为 144](./world-space-ui/panel-screen.png) | ![面板在世界空间中倾斜，滑块的局部 X 坐标仍为 144](./world-space-ui/panel-world.png) |

- 切换到 **WORLD** 时，Canvas 根节点上已启用的 [Widget](../editor/widget.md) 会暂停屏幕对齐，子节点的 Widget 和 Layout 仍按各自的父节点布局。
- 首次在编辑器中切换到 **WORLD** 时，如果根节点原本通过 Widget 对齐屏幕，且场景中有合适的相机，Creator 会将面板放到相机前。首次在运行时通过脚本切换，节点会保留原来的位置、旋转和缩放，请根据场景调整面板的变换。
- Canvas 分别保存两个空间的位置、旋转、缩放、尺寸和锚点。切回某个空间时，Canvas 会恢复该空间的布局。切回 **SCREEN** 时，之前暂停的屏幕组件也会恢复。

::: details 用脚本切换同一块面板的空间
```ts
import { Canvas, CanvasSpace } from 'cc';

function toggleSpace(canvas: Canvas) {
    canvas.space = canvas.space === CanvasSpace.SCREEN
        ? CanvasSpace.WORLD
        : CanvasSpace.SCREEN;
}
```
:::

**WORLD Canvas 不能包含其他 Canvas，也不能放在其他 Canvas 下。** 要让多块面板一起移动，可将它们放在同一个普通父节点下。要给面板内的控件分组，可使用带 UITransform 的普通节点。

```text
Scene
├── Main Camera
├── Dock
│   ├── WorldCanvas  (Canvas · WORLD)
│   │   └── Button
│   └── PriceList    (Canvas · WORLD)
└── HUD              (Canvas · SCREEN)
```

## 相机、遮挡与输入 {#camera-and-input}

如果面板根节点使用自定义层，请将该层加入[场景相机](../../../editor/components/camera-component.md)的 **Visibility**。

要把屏幕 HUD 叠加在场景上，请让 HUD 相机在场景相机之后绘制，并在 HUD 相机的 **Visibility** 中勾选 HUD 所在的 `UI_2D` 层。将 **ClearFlags** 设为 `DEPTH_ONLY`，即可保留已经绘制的场景画面。

::: details 切换空间时关联相机的处理规则
如果关联相机挂在 Canvas 的直接子节点上，切换到 **WORLD** 时，Canvas 会检查是否有其他相机能把面板显示在屏幕上。

- 有其他相机可用时，Canvas 会暂停关联的子相机，切回 **SCREEN** 时再恢复。
- 如果该子相机是唯一可用的屏幕输出相机，Canvas 会让它继续工作。

外部相机仍由场景控制。
:::

### 点击命中与裁剪 {#哪些位置可以点击}

和屏幕 UI 一样，点击要落在控件范围内，并通过 [Mask](../editor/mask.md) 的命中检查。图片遮罩和自定义 Graphics 遮罩都按矩形范围判断，因此点击透明像素也可能触发控件。

**WORLD 还会按 Canvas 根矩形裁剪。** 超出矩形的部分不可见，玩家也无法在该区域按下控件或开始拖动。

- **屏幕菜单盖住面板时**，菜单可以先接收并拦截点击。
- **同一相机下的两块面板重叠时**，如果点击位置同时落在两个可响应的控件上，后绘制的面板优先接收点击。详见[面板排序](./priority.md#world-panels)。

::: details 多台相机叠加显示时的点击顺序
在多台相机的视口重叠处，引擎先检查最后绘制的相机。如果这台相机保留了下层画面，点击上层空白处仍可能命中下层面板。如果这台相机清除了下层画面，下层面板就不会收到该位置的点击。

只向 RenderTexture 输出画面的相机不接收屏幕点击。
:::

::: warning 为什么隔着墙仍能点到按钮？
绘制时，场景深度决定哪些像素可见。处理输入时，UI 将触点投影到面板上，检查控件和遮罩的范围，既不读取场景深度，也不检测 3D 碰撞体。

因此，玩家隔着玻璃可以操作标牌上的按钮，隔着墙也可能点到按钮。如果墙壁需要阻止操作，请在游戏逻辑中判断视线是否受阻，并在有遮挡时禁用按钮或隐藏控件。如果等到点击回调才检查，按钮可能已经显示了按下状态。
:::

### 拖动、隐藏与恢复

按下控件后，即使指针移出面板，控件仍能通过按下时的相机接收后续拖动。ScrollView 接管拖动时，原控件会收到取消事件。

将目标节点或其任一祖先节点的 `node.visible` 设为 `false`，也会取消相关触点。恢复显示后，玩家需要重新按下控件。

如果要在触摸回调中禁用 Canvas，请先读取所需坐标，因为取消事件可能在面板移除后才送达。如果在取消回调中需要重新启用当前 Canvas，请将启用操作延迟到下一帧。

## 将触点转换到面板内 {#local-position}

内置控件会自动处理触点投影。编写自定义控件时，可调用 `canvas.getLocalPosition(event, node, out)`，将触摸或鼠标位置转换为相对于目标节点锚点的局部坐标。

要让子节点跟随触点移动，请将**父节点**作为 `node` 参数传入。这样得到的坐标可以直接用于子节点的 `setPosition`，因为两者使用同一个坐标系。

下面的示例让一个小 Sprite 跟随触点移动。

1. 在 `WorldCanvas` 下创建一个带 UITransform 的节点作为触摸区域。
2. 在触摸区域下添加一个小 Sprite 作为标记。
3. 将以下脚本挂在触摸区域节点上。
4. 将 `WorldCanvas` 上的 Canvas 组件拖到 **Canvas** 属性，将标记节点拖到 **Marker** 属性。

本例中的 `marker.parent` 就是触摸区域节点。在区域内按住并拖动，标记的锚点会跟随触点。

```ts
import { _decorator, Canvas, Component, EventTouch, Node, Vec2 } from 'cc';
const { ccclass, property } = _decorator;

@ccclass('PanelCursor')
export class PanelCursor extends Component {
    @property(Canvas)
    canvas: Canvas | null = null;

    @property(Node)
    marker: Node | null = null;

    private readonly point = new Vec2();

    onEnable () {
        this.node.on(Node.EventType.TOUCH_START, this.moveMarker, this);
        this.node.on(Node.EventType.TOUCH_MOVE, this.moveMarker, this);
    }

    onDisable () {
        this.node.off(Node.EventType.TOUCH_START, this.moveMarker, this);
        this.node.off(Node.EventType.TOUCH_MOVE, this.moveMarker, this);
    }

    private moveMarker (event: EventTouch) {
        const marker = this.marker;
        if (!marker || !marker.parent || !this.canvas) return;
        if (this.canvas.getLocalPosition(event, marker.parent, this.point)) {
            marker.setPosition(this.point.x, this.point.y, marker.position.z);
        }
    }
}
```

启用世界空间 UI 后，**SCREEN** 和 **WORLD** 都可以使用这段代码。若目标节点不属于当前 Canvas，或触点无法投影到面板上，`getLocalPosition` 会返回 `false`，并保留 `out` 的原值。

`getLocalPosition` 只换算坐标，不判断裁剪、遮罩或场景遮挡，也不会改变 `event.getUILocation()` 返回的坐标含义。

## 选择渲染后端 {#backends}

**Space 按 Canvas 设置，渲染后端按项目选择。** 启用世界空间 UI 后，项目默认使用 Direct。勾选 **使用渲染纹理（RT）** 后，项目中的所有世界面板都会改用 RT，原有场景和预制体可以继续使用。

更改[功能裁剪](../../../editor/project/index.md#world-ui)后，请重新构建项目。场景编辑器可能加载全部功能，因此请在项目预览或构建产物中比较两种后端的效果。

| 后端 | 适用场景 | 绘制成本 |
| --- | --- | --- |
| Direct | 近距离观看、内容经常变化或纹理预算有限 | 每个看得到面板的相机都要在透明队列中绘制面板内的 UI 批次 |
| RT | 内部批次多、内容变化少或多台相机共用 | 每块面板占用一张颜色纹理。更新时重绘整块面板，内容未变时各相机可复用纹理 |

Direct 使用模板缓冲中的 1 位来裁剪面板边界。如果渲染目标的模板缓冲为 8 位，同一控件最多可以嵌套在 7 层 Mask 内。

RT 根据根节点 UITransform 的逻辑尺寸确定纹理分辨率，同时受面板在场景中的宽高比和设备最大纹理尺寸限制。相机靠近面板时，纹理分辨率不会自动提高。非等比缩放可能降低其中一个方向的分辨率，因此建议等比缩放面板。

一张 `512 × 256` 的 RGBA8 颜色纹理占用 512 KiB。估算显存时，还要计入深度模板附件等开销。

如果标牌近看不够清晰，可以把逻辑尺寸从 `300 × 200` 增至 `600 × 400`，同时将等比缩放值从 `0.01` 调至 `0.005`。这样，标牌在场景中仍占 `3 × 2` 个世界单位。请相应调整控件布局和字号，或直接选用 Direct。

## RT 面板的刷新时机 {#refresh}

修改 Label 文字、Sprite 颜色或图片，替换材质，或改变子控件的可见性、布局和层级时，引擎会自动刷新面板。仅移动整块面板或相机时，通常可以复用原纹理。面板隐藏期间发生的变化会在恢复显示时呈现。

如果直接向现有纹理写入像素，或在已有材质实例上调用 `setProperty()`，请在修改后调用 `canvas.markWorldDirty()`。若多块面板共用该资源，每个受影响的 Canvas 都需要调用一次。

```ts
texture.uploadData(pixels);
canvas.markWorldDirty();
```

如果面板使用逐帧更新像素的视频纹理、随时间变化的着色器，或带动画或形变的 UIMeshRenderer，请在画面发生变化的每一帧调用 `canvas.markWorldDirty()`。

在引擎开始收集面板内容之前，同一块面板的多次刷新请求可以合并。收集开始后再发出的请求会保留到下一个可见帧。面板使用 **SCREEN** 空间或项目使用 Direct 后端时，调用 `canvas.markWorldDirty()` 无效。

## 常见问题 {#troubleshooting}

| 现象 | 检查方法 |
| --- | --- |
| 找不到 Space | 检查当前项目是否启用了世界空间 UI。仅使用屏幕 UI 时该属性默认隐藏 |
| 切到 **WORLD** 后面板消失 | 检查面板的世界位置、缩放、根尺寸、相机视锥和 Visibility。先用[示例参数](#first-panel)排查 |
| 主相机能看见，副相机的纹理上看不见 | Direct 需要模板缓冲。若为副相机的 `RenderTexture` 自定义了 `passInfo`，请为深度模板附件选择 `Format.DEPTH_STENCIL`。原生平台不会自动补齐缺少的模板缓冲 |
| VideoPlayer 或 WebView 的内容不随世界面板倾斜 | 浏览器或原生系统叠加显示的视图不参与 Direct 或 RT 的面板绘制，因此不受面板裁剪和场景深度遮挡的影响。使用 RT 时，`canvas.markWorldDirty()` 也无法捕获这些视图 |
| Web 输入框与面板位置不一致 | 投影后的 EditBox 可能与浏览器输入框错位。需要精确定位时，可将文本输入放在屏幕 Canvas 上 |
| 原生平台报错 `9018` | 检查原生引擎与脚本的[世界 UI 构建开关](../../../editor/project/index.md#world-ui)是否匹配，重新生成绑定并构建 |

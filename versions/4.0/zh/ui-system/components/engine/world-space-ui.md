# 世界空间 UI

要把可点击的标牌固定在码头上，或让血条跟随角色移动，可以将 [Canvas](../editor/canvas.md) 的 **Space** 设为 **WORLD**。面板随场景相机的视角变化，内部仍使用 Button、Label、Widget 等 UI 组件。始终固定在屏幕上的菜单或状态栏可以继续使用 **SCREEN**。

![码头上的世界空间标牌，左侧是按钮，琥珀色玻璃挡在标牌右侧](./world-space-ui/harbor.png)

上图的标牌和按钮属于同一个 Canvas。青色玻璃在面板后方，琥珀色玻璃在面板前方。[从侧面查看这三层的顺序](./priority.md#world-panels)。

## 放置第一块面板 {#first-panel}

以下示例使用一个带透视相机的 3D 场景。所有示例节点的父节点都保持单位缩放。

1. 在 [项目设置](../../../editor/project/index.md#world-ui) 的 **功能裁剪** 中找到 **世界空间 UI**，勾选 **启用世界空间 UI**。先保持 **使用渲染纹理（RT）** 关闭。
2. 在场景根下创建 Canvas，命名为 `Sign`。在 **属性检查器** 中，将 Canvas 的 **Space** 切换为 **WORLD**。如果场景中已有屏幕 Canvas，请将 `Sign` 和它放在同一级。
3. 在 `Sign` 下创建一个 [Button](../editor/button.md)，将按钮的局部位置设为 `(0, 0, 0)`。Canvas 只定义面板范围，按钮、文字和背景由子节点绘制。
4. 按下表设置场景相机和 `Sign`。保留 `Sign` 的 `UI_2D` 层。

| 节点 | 属性 | 示例值 |
| --- | --- | --- |
| 场景相机 | Position / Rotation | `(0, 0, 5)` / `(0, 0, 0)`，朝向世界坐标的 −Z 方向 |
| 场景相机 | Projection / Visibility | 透视投影，包含 `DEFAULT` 层 |
| Sign | UITransform 的 Content Size / Anchor Point | `300 × 200` / `(0.5, 0.5)` |
| Sign | Position / Rotation / Scale | `(0, 0, 0)` / `(0, 0, 0)` / `(0.01, 0.01, 0.01)` |

预览场景。按钮应出现在视野中央，按下时可看到按钮的状态变化。将 `Sign` 绕 Y 轴旋转 20° 后再次预览，点击倾斜后的按钮，检查它是否仍能响应。

**Content Size 决定布局范围，Scale 决定面板在场景中的大小。** 本例的面板宽 `300 × 0.01 = 3` 个世界单位，高 `200 × 0.01 = 2` 个世界单位。若只想让标牌在场景里变小，调整节点缩放即可。若要改变文字换行或子控件的排列空间，调整 [UITransform](../editor/ui-transform.md) 的尺寸。

## 布局与空间切换 {#layout}

- 切到 WORLD 时，Canvas 根节点上已启用的 [Widget](../editor/widget.md) 会暂停屏幕对齐。子节点的 Widget 和 Layout 仍按各自的父节点布局。
- 首次在编辑器中切换时，Creator 可以把原先对齐屏幕的面板放到场景相机前。首次通过脚本切换时，节点保留原来的位置、旋转和缩放。若按钮仍在原来的屏幕坐标处，请为面板指定场景中的变换。
- Canvas 分别保存两个空间的变换、尺寸和锚点。再次切回某个空间时恢复该空间的布局。切回 SCREEN 还会恢复切换时暂停的屏幕组件。切换空间不会改变父子关系。

**只要任一 Canvas 使用 WORLD，就不支持 Canvas 嵌套。** 需要多块面板一起移动时，将它们作为同一个普通节点的子节点。面板内的分组使用带 UITransform 的普通节点。

```text
Scene
├── Main Camera
├── Dock
│   ├── Sign         (Canvas · WORLD)
│   │   └── Button
│   └── PriceList    (Canvas · WORLD)
└── HUD              (Canvas · SCREEN)
```

## 相机、遮挡与输入 {#camera-and-input}

[相机](../../../editor/components/camera-component.md) 的 **Visibility** 必须包含面板的显示层。根节点使用 `UI_2D` 或 `UI_3D` 时，世界面板通过 `DEFAULT` 层显示。根节点使用自定义层时，场景相机需包含该层。

如果场景中另有可显示面板的屏幕输出相机，切到 WORLD 时，Canvas 会暂停自己直接持有的子相机。若该子相机是唯一可用的观察相机，Canvas 会保留它。外部相机仍由场景控制。叠加屏幕 HUD 时，让 HUD 相机后绘制，包含 `UI_2D`，并保留已有颜色缓冲。

### 点击会落在哪个控件上

- 两种渲染后端都会裁掉 Canvas 根矩形以外的内容。新触点必须落在根矩形和控件范围内，并通过 [Mask](../editor/mask.md) 的命中检查。图片和自定义 Graphics 遮罩按矩形区域判断，透明像素也可能响应。
- 屏幕 HUD 可以优先接收并拦截输入。多个屏幕相机覆盖同一位置时，先考虑后绘制的相机。上层相机若保留原有颜色且未命中面板，输入可继续向下查找。清除颜色后，被覆盖的下层画面不接收该位置的新点击。只输出到 RenderTexture 的相机不接收屏幕点击。
- 同一相机内，重叠的面板按透明队列绘制顺序反向拾取，后绘制的面板优先。不要只根据相机到点击点的距离判断结果。

::: warning 物体挡住了按钮，按钮仍可能被点击
UI 拾取会将屏幕点投影到面板上，不读取场景深度，也不查询 3D 碰撞体。若隔墙不能操作，请在业务层判断视线，并在不能操作时禁用目标控件或隐藏它。只在点击回调中检查视线，仍可能先出现按下反馈。
:::

### 拖动、隐藏与恢复

已经按下的控件可以在指针移出面板后继续接收拖动，手势沿用按下时的相机。ScrollView 接管拖动时，原控件收到取消事件。将目标或祖先的 `visible` 设为 `false` 也会取消相关触点。恢复显示后，需要重新按下。

如果在触摸回调中禁用 Canvas，请在禁用前读取所需坐标。取消事件可能在面板已移除后才送达。如果需要在该 Canvas 自己的取消回调中重新启用它，请延迟到下一帧。

## 将触点转换到面板内 {#local-position}

内置控件可以直接使用。编写自定义控件时，使用 `canvas.getLocalPosition(event, node, out)` 将触摸或鼠标位置换算为相对目标节点锚点的局部坐标。移动子节点时，传入它的**父节点**，因为 `setPosition` 使用父节点的坐标系。

在 `Sign` 下创建一个带 UITransform 的触摸区域，在区域下添加一个小 Sprite 作为标记。将以下脚本挂在触摸区域上，将 `Sign` 的 Canvas 拖到 **Canvas** 属性，将标记节点拖到 **Marker** 属性。按住并拖动，标记的锚点会跟随触点。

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

启用世界空间 UI 后，同一段代码可以用于 SCREEN 和 WORLD。目标节点不属于此 Canvas 或投影失败时，方法返回 `false`，输出值保持不变。坐标转换不判断裁剪、遮罩或遮挡。它也不改变 `event.getUILocation()` 的含义。

## 选择渲染后端 {#backends}

**Space 按 Canvas 设置，渲染后端按项目选择。** 启用世界空间 UI 后默认使用 Direct。勾选 **使用渲染纹理（RT）** 后，项目中所有世界面板改用 RT，场景和预制体仍可复用。修改[功能裁剪](../../../editor/project/index.md#world-ui)后重新构建。场景编辑器可能加载全部功能，请在项目预览或构建产物中比较效果。

| 后端 | 适用场景 | 绘制成本 |
| --- | --- | --- |
| Direct | 近距离观看、内容经常变化或纹理预算有限 | 每个看得到面板的相机都要在透明队列中绘制面板内的 UI 批次 |
| RT | 内部批次多、内容变化少或多台相机共用 | 每块面板占用一张颜色纹理。更新时重绘整块面板，内容未变时各相机可复用纹理 |

RT 的分辨率取决于根 UITransform 的逻辑尺寸，并受面板宽高比和设备最大纹理尺寸限制。相机靠近时不会自动提高分辨率。一张 `512 × 256` 的 RGBA8 颜色纹理占用 512 KiB，另需考虑深度模板等开销。

要让本例中的标牌近看更清晰，可以把逻辑尺寸从 `300 × 200` 改为 `600 × 400`，同时把统一缩放从 `0.01` 改为 `0.005`。面板仍占 `3 × 2` 个世界单位。相应调整子控件的布局和字号，或直接选用 Direct。

## 何时需要刷新 RT {#refresh}

修改 Label 文字、Sprite 颜色或图片，替换材质，或改变子控件的可见性、布局和层级时，RT 会自动更新。仅移动整块面板或相机通常可以复用原纹理。隐藏期间修改内容，面板恢复可见时会显示最新结果。

如果在原纹理上写入像素，或在已有材质实例上调用 `setProperty()`，请在修改后调用 `canvas.markWorldDirty()`。同一资源供多块面板使用时，要通知每个受影响的 Canvas。

```ts
texture.uploadData(pixels);
canvas.markWorldDirty();
```

视频、时间驱动的着色器以及 UIMeshRenderer 的动画或形变需要在输出变化的帧通知 Canvas。多次请求可以合并。UI 收集完成后发出的请求会留到下一轮收集。此方法对 SCREEN 和 Direct 无效。

## 常见问题 {#troubleshooting}

| 现象 | 检查方法 |
| --- | --- |
| 找不到 Space | 检查当前项目是否启用了世界空间 UI。仅使用屏幕 UI 时该属性默认隐藏 |
| 切到 WORLD 后面板消失 | 检查面板的世界位置、缩放、根尺寸、相机视锥和 Visibility。先用[示例参数](#first-panel)排查 |
| 主相机能看见，副相机的纹理上看不见 | Direct 需要带模板缓冲的渲染目标。原生平台不会自动补齐模板附件，请为副相机的目标保留深度模板附件 |
| Web 输入框与面板位置不一致 | 投影后的 EditBox 可能与浏览器输入框错位。需要精确定位时，可将文本输入放在屏幕 Canvas 上 |
| 原生平台报错 `9018` | 检查原生引擎与脚本的[世界 UI 构建开关](../../../editor/project/index.md#world-ui)是否匹配，重新生成绑定并构建 |

# Canvas（画布）组件参考

Canvas 继承自 `RenderRoot2D`，是收集子树中 UI 渲染数据的入口。一个场景可以有多个 Canvas。例如，使用一个屏幕 Canvas 显示计分板，另一个世界 Canvas 显示场景中的交互面板。

默认情况下，Canvas 使用屏幕空间。要将面板放入 3D 场景，请在[项目设置](../../../editor/project/index.md#world-ui)中启用世界空间 UI，然后将 **Space** 设为 **WORLD**。参见[世界空间 UI 实践指南](../engine/world-space-ui.md)。

## Canvas 属性

下图是未启用世界空间 UI 时的属性面板。

![屏幕 Canvas 的相机和屏幕对齐属性](canvas/canvas.png)

| 属性 | 说明 |
| --- | --- |
| Space | **SCREEN**（默认）使用屏幕布局。**WORLD** 将整棵 UI 子树作为一块平面放入场景 |
| CameraComponent | 仅 SCREEN 显示。指定关联的相机。哪些相机实际绘制内容还取决于节点的 Layer 和相机的 Visibility |
| AlignCanvasWithScreen | 仅 SCREEN 显示。勾选后，Canvas 自动调整关联相机的参数以对齐屏幕。需要自行控制相机时可取消勾选 |

**SCREEN** 使用项目的设计分辨率和适配方案。详见[多分辨率适配方案](../engine/multi-resolution.md)。

![项目设置中的设计分辨率](canvas/design-resolution.png)

**WORLD** 使用根 [UITransform](ui-transform.md) 的尺寸和锚点定义面板范围，使用节点的位置、旋转和缩放控制面板在场景中的摆放。根矩形外的内容被裁剪。场景相机负责显示面板，详见[相机、遮挡与输入](../engine/world-space-ui.md#camera-and-input)。

启用世界空间 UI 后，属性检查器会显示 **Space**。如果从其他项目导入了 WORLD 预制体，即使当前项目关闭了该功能，也可以在编辑器中将它切回 **SCREEN**。

切换空间时会保存各自的布局。下图中，同一面板上的滑块仍停在 80%。顶部导航条属于另一个屏幕 Canvas，所以位置不变。

| SCREEN | WORLD |
| --- | --- |
| ![屏幕布局中的交互面板](canvas/panel-screen.png) | ![相同控件随世界面板一起倾斜](canvas/panel-world.png) |

## 脚本接口

以下接口随世界空间 UI 功能一起构建。关闭该功能时，发布脚本应避免导入 `CanvasSpace` 或依赖这些接口。

- `canvas.space` 可设为 `CanvasSpace.SCREEN` 或 `CanvasSpace.WORLD`。首次在运行时切换到 WORLD 会保留当前节点变换。
- `canvas.getLocalPosition(event, node, out)` 将 `EventTouch` 或 `EventMouse` 的位置转换为本 Canvas 内节点的局部坐标，写入 `Vec2`。转换失败时返回 `false`，保留原输出值。[触摸示例](../engine/world-space-ui.md#local-position)
- `canvas.markWorldDirty()` 请求重绘使用 RT 的世界面板。通常只需在原地更新纹理或材质参数等外部变化后调用。[RT 刷新规则](../engine/world-space-ui.md#refresh)

下面的函数在两个空间之间切换同一个 Canvas。

```ts
import { Canvas, CanvasSpace } from 'cc';

function toggleSpace(canvas: Canvas) {
    canvas.space = canvas.space === CanvasSpace.SCREEN
        ? CanvasSpace.WORLD
        : CanvasSpace.SCREEN;
}
```

## 注意事项

- 涉及 WORLD 的 Canvas 不能嵌套。要一起移动多块面板，可将它们放在同一个普通父节点下。
- 多相机叠加时，请检查各相机的优先级、可见层和清除设置。参见[渲染排序说明](../engine/priority.md#注意事项)。

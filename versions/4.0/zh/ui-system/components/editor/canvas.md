# Canvas（画布）组件参考

下图是项目未启用世界空间 UI 时的 Canvas 属性面板。

![屏幕 Canvas 的相机和屏幕对齐属性](canvas/canvas.png)

Canvas 继承自 [RenderRoot2D](./renderroot2d.md)，是 UI 渲染数据的收集入口。一个场景可以有多个 Canvas。**使用 UI 渲染系统的 Sprite、Label 等组件必须位于 Canvas 或其他 RenderRoot2D 的节点树中。**

默认情况下，Canvas 使用屏幕空间（**SCREEN**），负责界面的屏幕适配。在 **项目设置** 中配置设计分辨率和适配方案。详见[多分辨率适配方案](../engine/multi-resolution.md)。

![项目设置中的设计分辨率](canvas/design-resolution.png)

同一台相机可以显示多个屏幕 Canvas。请检查相机的 **Visibility** 是否包含要显示的 UI 节点所在的 **Layer**。

## Canvas 属性

在[项目设置](../../../editor/project/index.md#world-ui)中启用世界空间 UI 后，属性检查器会显示 **Space**。如果导入的预制体已使用 **WORLD**，即使项目关闭了该功能，也可以在编辑器中将它切回 **SCREEN**。

| 属性 | 说明 |
| --- | --- |
| Space | **SCREEN**（默认）使用屏幕布局。**WORLD** 将整块面板放入 3D 场景，按根 [UITransform](./ui-transform.md) 的矩形范围裁剪 |
| CameraComponent | 仅在 **SCREEN** 下显示。指定与 Canvas 对齐的相机。此相机不一定会渲染 Canvas 下的内容 |
| AlignCanvasWithScreen | 仅在 **SCREEN** 下显示。勾选后，Canvas 自动调整关联相机的参数以对齐屏幕。在卷轴游戏等需要自行控制相机位置的场景中，可取消勾选 |

切换空间时会保存各自的布局。参见[同一面板在两个空间中的效果](../engine/world-space-ui.md#layout)。

## 脚本接口

启用世界空间 UI 后，可以使用以下接口。关闭该功能时，请勿在发布脚本中导入 `CanvasSpace` 或依赖这些接口。

- [`canvas.space`](../engine/world-space-ui.md#layout) 可设为 `CanvasSpace.SCREEN` 或 `CanvasSpace.WORLD`。
- [`canvas.getLocalPosition(event, node, out)`](../engine/world-space-ui.md#local-position) 将触点或鼠标位置转换到目标节点的局部坐标系。
- [`canvas.markWorldDirty()`](../engine/world-space-ui.md#refresh) 请求重绘使用渲染纹理（RT）的世界面板。

## 注意事项

- **WORLD** Canvas 不能包含其他 Canvas，也不能放在其他 Canvas 下。
- 如果遇到 UI 渲染出错、花屏或闪屏，请检查相机的可见层、优先级和清除设置。参见[渲染排序说明](../engine/priority.md#注意事项)。

# 渲染排序说明

## 2D 渲染节点排序

2D 渲染节点可分为在 Canvas 下的节点和不在 Canvas 下的节点两种：

- 在 Canvas 下的节点默认使用 **[UI 节点排序](#ui-节点排序)** ，如需自定义渲染排序则使用 [Sorting2D 组件](../../../engine/rendering/sorting-2d.md)。

- 不在 Canvas 下的节点，用户可选择通过 [自定义材质](ui-material.md) 来开启深度检测实现和 3D 物体的遮挡显示，开启后会按照物体的 Z 轴坐标进行遮挡渲染（可参考范例 **2d-rendering-in-3d**（[GitHub](https://github.com/cocos/cocos-test-projects/tree/v3.8/assets/cases/2D) | [Gitee](https://gitee.com/mirrors_cocos-creator/test-cases-3d/tree/v3.8/assets/cases/2d-rendering-in-3d)）。

## UI 节点排序

UI 节点特指在 Canvas 节点下的 UI 节点，节点的混合是严格按照节点树进行排序的。UI 的渲染排序采用的是一个深度优先的排序方式，节点树的排序方式即为最终渲染数据提交的顺序。所以用户可以通过设置节点的 siblingIndex 来改变节点在父节点下的顺序，从而改变渲染顺序。

举个例子：

![priority.png](priority/priority.png)

上图中整体的渲染顺序则是：**A -> a1 -> a2 -> B -> b1 -> C**，在屏幕上的呈现状态为：**C -> b1 -> B -> a2 -> a1 -> A** 即 **从上往下**。

setSiblingIndex 的使用说明：此操作是用于变更当前节点在父节点 children 数组中的位置，如果通过脚本在运行时设置，则变更过后的节点树数据不会被序列化。传入的参数如果大于 children 数组的长度，则会设置到数组最后，如果在范围内，则会插入到对应的位置上。所以此操作和节点树的状态实时相关，用户需要知道节点树当前的状态并进行操作才能得到预期的效果。

## 世界空间面板的排序 {#world-panels}

场景把一个 [WORLD Canvas](./world-space-ui.md) 作为一个整体放入透明队列。`siblingIndex` 可以改变面板内的控件顺序。若要在两组控件之间放置 3D 物体，请将两组控件分别放在独立的世界 Canvas 上。

![从侧面看，青色玻璃、世界空间标牌和琥珀色玻璃依次排列](./priority/harbor-side.png)

图中青色玻璃在标牌后方，琥珀色玻璃在标牌前方。整个标牌参加场景排序，按钮与文字仍按面板内的 UI 顺序绘制。

Direct 和 RT 都对场景深度进行测试，且不写入场景深度。Direct 的面板内容使用 `LESS_EQUAL`，自定义 UI 材质不能覆盖该深度设置。透明物体与面板相交时，按整体排序无法保证每个像素都满足前后关系。需要稳定分层时，请将它们在空间上分开。

视觉遮挡不会自动阻止点击。详见[相机、遮挡与输入](./world-space-ui.md#camera-and-input)。

## 注意事项

多相机叠加时，后绘制的相机如果清除了颜色缓冲，就会擦掉之前绘制的内容。遇到画面消失或闪烁时，先检查各[相机](../../../editor/components/camera-component.md)的 **Priority**、**Visibility** 和 **ClearFlags**。

- 首台绘制到目标的相机通常用 `SOLID_COLOR` 清屏。需要天空盒时使用 `SKYBOX`。
- 对于场景中的世界空间 UI，让场景相机同时绘制面板和 3D 物体。保留场景深度，才能让前景物体正确遮挡面板。
- 要在场景上叠加独立的屏幕 HUD，让 HUD 相机后绘制，并将 **ClearFlags** 设为 `DEPTH_ONLY`，保留场景颜色。

![sort](./priority/sort.png)

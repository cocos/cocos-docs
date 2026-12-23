# 相机

游戏中的相机是用来捕捉场景画面的主要工具。我们通过调节相机相关参数来控制可视范围的大小，在 Cocos Creator 编辑器中相机呈如下表示：

![camera](camera/camera.png)

相机的可视范围是通过 6 个平面组成一个 **视锥体（Frustum）** 构成，**近裁剪面（Near Plane）** 和 **远裁剪面（Far Plane）** 用于控制近处和远处的可视距离与范围，同时它们也构成了视口的大小。

![camera view](camera/camera-view.gif)

相机组件接口请参考 [Camera API](%__APIDOC__%/zh/class/Camera)。

## 相机组件

相机组件是我们用来呈现场景画面的重要功能组件。

![camera component](camera/camera-component.png)

| 属性名称 | 说明 |
|:-------|:---|
| Priority | 相机的渲染优先级，值越小越优先渲染 |
| Visibility | 可见性掩码，声明在当前相机中可见的节点层级集合 |
| ClearFlags | 指定每帧清除的缓冲区。<br>`DONT_CLEAR` 保留已有内容。<br>`DEPTH_ONLY` 清除深度和模板，保留颜色。<br>`SOLID_COLOR` 清除颜色、深度和模板。<br>`SKYBOX` 启用天空盒，并清除深度和模板。 |
| ClearColor | 指定清空颜色 |
| ClearDepth | 指定深度缓冲清空值 |
| ClearStencil | 指定模板缓冲清空值 |
| Projection | 相机投影模式。分为 **透视投影（PERSPECTIVE）** 和 **正交投影（ORTHO）** |
| FovAxis | 指定视角的固定轴向，在此轴上不会跟随屏幕长宽比例变化 |
| Fov | 相机的视角大小 |
| OrthoHeight | 正交模式下的视角 |
| Near | 相机的近裁剪距离，应在可接受范围内尽量取最大 |
| Far | 相机的远裁剪距离，应在可接受范围内尽量取最小 |
| Aperture | 相机光圈，影响相机的曝光参数 |
| Shutter | 相机快门，影响相机的曝光参数 |
| Iso | 相机感光度，影响相机的曝光参数 <br> **Aperture**，**Shutter** 和 **Iso** 属性请参考下方 **曝光量** 获取更多信息 |
| Rect | 相机最终渲染到屏幕上的视口位置和大小 |
| TargetTexture | 指定相机的渲染输出目标贴图，默认为空，直接渲染到屏幕 |
| [Screen Scale](#screen-scale) | 旧渲染管线下相机的渲染分辨率倍率，对该相机绘制的 2D 和 UI 也生效。默认值为 `1`，面板可调范围为 `0.1` 至 `1`。 |

## 按相机缩放渲染分辨率 {#screen-scale}

在 [旧渲染管线](../../render-pipeline/builtin-pipeline.md) 下，选中游戏相机，将 **ClearFlags** 设为 `SOLID_COLOR` 或 `SKYBOX`，再将 **Screen Scale** 设为 `0.5`。例如，1920 × 1080 的视口会先按 960 × 540 渲染，再放大到原视口。视口位置、大小和 UI 布局不变。运行时可用 `camera.screenScale = 0.5` 调整倍率，设为 `1` 可关闭该相机的主动缩放。

使用新管线时，请在相机的 `BuiltinPipelineSettings` 组件中设置 [Shading Scale](../../render-pipeline/use-post-process.md#渲染缩放-shading-scale)。

### 只降低游戏画面的分辨率 {#keep-hud-sharp}

同一台相机绘制的文字和按钮也会跟着画面缩放。要让这些界面元素（HUD）保持清晰，可以将游戏画面和 HUD 放在不同的 Layer，分别交给两台相机绘制。两台相机使用同一个输出目标和视口。

| 相机 | Priority | Visibility | ClearFlags | 缩放设置 |
| --- | --- | --- | --- | --- |
| 游戏相机 | `0` | 只勾选游戏内容所在层 | `SOLID_COLOR` | `0.5` |
| HUD 相机 | `1` | 只勾选 HUD 所在层 | `DEPTH_ONLY` | 保持默认值 |

例如，纯 2D 项目可将游戏内容留在 `UI_2D` 层，给独立的 HUD Canvas 和它的子节点指定自定义层，并将两个 Canvas 分别绑定到对应相机。运行时把游戏相机的倍率在 `0.5` 和 `1` 之间切换，游戏画面的细节应有变化，HUD 文字应始终清晰。

> 旧管线缩放后只写回颜色，不传递缩放相机的深度和模板，也不保证保留目标中原有的深度和模板。若后续相机或渲染阶段需要这些数据，请关闭缩放。

## 相机分组渲染

分组渲染功能是通过相机组件的 Visibility 属性配合节点的 [Layer 属性](../../concepts/scene/node-component.md#%E8%AE%BE%E7%BD%AE%E8%8A%82%E7%82%B9%E7%9A%84-layer-%E5%B1%9E%E6%80%A7) 共同决定的。用户可通过代码设置 Visibility 的值来完成分组渲染。所有节点默认都属于 DEFAULT 层，在所有相机都可见。

### 设置 Visibility 属性

Visibility 属性用于设置哪些层级（Layer）的节点应该被相机观察到，可同时选择多个 Layer。

> **注意**：从 Cocos Creator 3.0 开始，2D 元素（例如 Sprite）的渲染也遵从 Layer 与 Visibility 的判断，开发者可以根据需要自行调整 Layer 与 Visibility。

当开发者在 Visibility 属性中勾选了多个 Layer 时，Visibility 属性值便是通过将多个 Layer 的属性值执行 `|` 操作计算得出。

例如，下图中相机的 Visibility 属性同时勾选了 **UI_3D** 和 **DEFAULT** 这两个 Layer，通过 [查询 Layer 属性值](../../concepts/scene/layer.md) 可以知道 **UI_3D** 的属性值是 **1 << 23**，**DEFAULT** 的属性值是 **1 << 30**，那么 Visibility 属性值便是 **1 << 23 | 1 << 30  = 1082130432**。

![camera visibility gizmo](camera/camera-visibility-gizmo.png)

关于 Layer 的实现详情，请参考 [层级](../../concepts/scene/layer.md) 文档。

### 相机的可见性计算

Visibility 属性可以同时选择多个 Layer，同时 Node 上的 Layer 也有自身的值，因此相机的 Visibility 属性是一个 2<sup>32</sup> 位的整数，每一种可见的 layer 占一位，采用位操作运算，最高支持 32 个不同的 Layer 标签（每一种 Layer 值占一位，即用 2<sup>32</sup> 表示）。在相机 culling 时，每个节点的 layer 值会跟相机进行 `&` 操作运算，如果相机的 Visibility 属性包含这个 Layer，那么当前节点就会被相机所看见，反之则看不见。

### 曝光量

**Aperture**, **Shutter**，**Iso** 这三个相机的物理参数会决定进光量，进而影响曝光量（Exposure Value）。仅在场景开启 HDR 的情况下生效。其算法通常为：

ev = <mlog>log</mlog> <sub>2</sub> (ApertureValue<sup>2</sup> / ShutterValue*k / IsoValue)

其中 `ApertureValue`、`ShutterValue` 和 `IsoValue` 通过 **Aperture**, **Shutter**，**Iso** 这三个属性的枚举值查表得出。k 为常量。

下图演示了曝光量对场景的影响：

![hdr1](./camera/hdr1.png)

![hdr2](./camera/hdr2.png)

若要启用场景 HDR 可以参考：[切换 HDR/LDR 模式](../../concepts/scene/skybox.md#切换-hdrldr-模式)。

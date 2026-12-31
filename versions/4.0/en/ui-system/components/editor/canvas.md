# Canvas Component Reference

The Inspector shows the following Canvas properties when World-space UI is disabled.

![Camera and alignment settings for a screen Canvas](canvas/canvas.png)

Canvas inherits from [RenderRoot2D](./renderroot2d.md) and collects UI rendering data. A scene can contain multiple canvases. **Components that use the UI rendering system, such as Sprite and Label, must be in a node hierarchy rooted at a Canvas or another RenderRoot2D.**

By default, Canvas uses screen space (**SCREEN**) and adapts the interface to the screen. Configure the design resolution and adaptation settings in **Project Settings**. See [Multi-Resolution Adaptation](../engine/multi-resolution.md).

![Design resolution in Project Settings](canvas/design-resolution.png)

One camera can display several screen canvases. Check that the camera's **Visibility** includes the **Layer** of the UI nodes you want to display.

## Canvas Properties

Enable World-space UI in [Project Settings](../../../editor/project/index.md#world-ui) to show **Space** in the Inspector. If you import a prefab that already uses **WORLD**, the Inspector lets you switch it back to **SCREEN** even when the feature is disabled.

| Property | Description |
| --- | --- |
| Space | **SCREEN** (default) uses a screen layout. **WORLD** places the whole panel in the 3D scene and clips it to the root [UITransform](./ui-transform.md) rectangle. |
| CameraComponent | **SCREEN** only. Selects the camera to align with the Canvas. This camera does not necessarily render the contents of the Canvas. |
| AlignCanvasWithScreen | **SCREEN** only. Lets the Canvas adjust the associated camera to align with the screen. Clear this option to control the camera position yourself, for example in a side-scrolling game. |

Canvas saves a separate layout for each space. See [the same panel in both spaces](../engine/world-space-ui.md#layout).

## Scripting API

Enable World-space UI to use these members. If you disable this feature, avoid importing `CanvasSpace` or relying on these members in the built project.

- [`canvas.space`](../engine/world-space-ui.md#layout) accepts `CanvasSpace.SCREEN` or `CanvasSpace.WORLD`.
- [`canvas.getLocalPosition(event, node, out)`](../engine/world-space-ui.md#local-position) converts a touch or mouse position to the target node's local coordinates.
- [`canvas.markWorldDirty()`](../engine/world-space-ui.md#refresh) requests a redraw of a world panel that uses a render texture (RT).

## Caution

- A **WORLD** Canvas cannot contain another Canvas or sit under one.
- If UI elements render incorrectly or the screen flickers or shows artifacts, check the cameras' visible layers, priorities and clear flags. See [Rendering Order](../engine/priority.md#detailed-explanation).

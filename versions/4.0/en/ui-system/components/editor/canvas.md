# Canvas Component Reference

Canvas inherits from `RenderRoot2D` and collects UI rendering data for its subtree. A scene can contain multiple canvases. For example, a screen Canvas can display a scoreboard while a world Canvas displays an interactive panel in the scene.

Canvas uses screen space by default. To place a panel in a 3D scene, enable World-space UI in [Project Settings](../../../editor/project/index.md#world-ui) and set **Space** to **WORLD**. See the [World-space UI guide](../engine/world-space-ui.md).

## Canvas Properties

The Inspector shows the following properties when World-space UI is disabled.

![Camera and alignment settings for a screen Canvas](canvas/canvas.png)

| Property | Description |
| --- | --- |
| Space | **SCREEN** (default) uses a screen layout. **WORLD** places the entire UI subtree on a flat panel in the scene. |
| CameraComponent | SCREEN only. Sets the camera associated with this Canvas. The node's Layer and each camera's Visibility also determine which cameras draw the content. |
| AlignCanvasWithScreen | SCREEN only. Lets the Canvas adjust the associated camera to align with the screen. Clear this option to control the camera yourself. |

**SCREEN** uses the project's design resolution and adaptation settings. See [Multi-Resolution Adaptation](../engine/multi-resolution.md).

![Design resolution in Project Settings](canvas/design-resolution.png)

**WORLD** uses the root [UITransform](ui-transform.md) size and anchor to define the panel bounds. Position, rotate and scale the node to place the panel in the scene. Content outside the root rectangle is clipped. See [Cameras, occlusion and input](../engine/world-space-ui.md#camera-and-input) for scene camera setup.

Enabling World-space UI reveals **Space** in the Inspector. If you import a WORLD prefab into a project with this feature disabled, the Inspector still lets you switch it back to **SCREEN**.

Switching spaces saves each layout. In the example below, the slider stays at 80% in both spaces. The navigation bar stays in place because it belongs to a separate screen Canvas.

| SCREEN | WORLD |
| --- | --- |
| ![Controls in a screen layout](canvas/panel-screen.png) | ![The same controls on a tilted world panel](canvas/panel-world.png) |

## Scripting API

The following API is included with World-space UI. If you disable this feature, avoid importing `CanvasSpace` or relying on these members in the built project.

- `canvas.space` accepts `CanvasSpace.SCREEN` or `CanvasSpace.WORLD`. The first switch to WORLD at runtime preserves the node transform.
- `canvas.getLocalPosition(event, node, out)` converts an `EventTouch` or `EventMouse` position to the local coordinates of a node in this Canvas and writes it to a `Vec2`. On failure, the method returns `false` and leaves the output unchanged. [Touch example](../engine/world-space-ui.md#local-position)
- `canvas.markWorldDirty()` requests a redraw of an RT world panel. Typical uses include in-place changes to textures or material parameters. [RT refresh rules](../engine/world-space-ui.md#refresh)

The following function switches one Canvas between the two spaces.

```ts
import { Canvas, CanvasSpace } from 'cc';

function toggleSpace(canvas: Canvas) {
    canvas.space = canvas.space === CanvasSpace.SCREEN
        ? CanvasSpace.WORLD
        : CanvasSpace.SCREEN;
}
```

## Caution

- Nested canvases are unsupported when either Canvas uses WORLD. To move multiple panels together, put them under a regular parent node.
- When combining multiple cameras, check their priorities, visible layers and clear flags. See [Rendering Order](../engine/priority.md#detailed-explanation).

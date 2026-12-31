# World-space UI

To place an interactive panel in a 3D scene, set **Space** on its [Canvas](../editor/canvas.md) to **WORLD**. You can keep the existing layout, controls and button callbacks.

On the pier sign below, the button tilts with the sign as the player moves to one side. Creator projects the button's hit area onto the screen so the player can click the button where it appears.

Use **WORLD** for a panel that turns with an object, appears smaller at a distance or passes behind objects in the scene. For a marker that follows a target but stays the same size on screen, use **SCREEN** with [UICoordinateTracker](../editor/ui-coordinate-tracker.md) to get the target's position in UI coordinates.

| Front view | Side view |
| --- | --- |
| ![A sign on a pier with a button on the left and amber glass covering its right side](./world-space-ui/harbor.png) | ![The blue glass sits behind the sign and the amber glass sits in front](./priority/harbor-side.png) |

The button and text on the sign share a Canvas. The blue glass sits behind the entire panel and the amber glass sits in front.

## Create a world-space panel {#first-panel}

Open [Project Settings](../../../editor/project/index.md#world-ui). Under **Feature Cropping**, find **World-space UI** and select **Enable World-space UI**. You can then create a world-space panel or convert an existing screen interface.

### Create a new panel

1. In a 3D scene with a perspective camera, create a node with a [Canvas](../editor/canvas.md) component at the scene root. This example uses `WorldCanvas` as the node name.
2. In the **Inspector**, set **Space** on the Canvas to **WORLD**.
3. Create a [Button](../editor/button.md) under `WorldCanvas` and set its local position to `(0, 0, 0)`. The Canvas defines the panel bounds. Its children draw the button, text and background.

### Convert an existing screen interface (HUD)

- If the **entire interface** has its own Canvas, switch **Space** on that Canvas from **SCREEN** to **WORLD**. You can keep the control hierarchy and button callbacks.
- To move **part of the interface** into the scene, create a **WORLD** Canvas alongside the original Canvas. For example, to mount a control panel on a machine while keeping a scoreboard on screen, move only the panel's container to the new Canvas. Check the container's size and alignment, then update any scripts that depend on the old node paths.

Changing **Space** leaves the node under its current parent. Keep the world Canvas outside the HUD Canvas.

### Position and check the panel

**Keep all controls on the Canvas's local `Z = 0` plane.** To tilt the sign, rotate the root node, `WorldCanvas`. If you change the button's Z position or rotate the button around its own X or Y axis, its hit area may no longer line up with the button.

In this example, `WorldCanvas` stays on the `UI_2D` layer and its parents have a scale of `(1, 1, 1)`. If you converted an existing HUD, you can keep the camera settings and the panel's design dimensions. Position and scale the panel to bring it into the camera's view.

| Node | Property | Example value |
| --- | --- | --- |
| Scene camera | Position / Rotation | `(0, 0, 5)` / `(0, 0, 0)`, looking down the negative Z axis |
| Scene camera | Projection / Visibility | Perspective, with `DEFAULT` visible |
| `WorldCanvas` | UITransform Content Size / Anchor Point | `300 × 200` / `(0.5, 0.5)` |
| `WorldCanvas` | Position / Rotation / Scale | `(0, 0, 0)` / `(0, 0, 0)` / `(0.01, 0.01, 0.01)` |

When the panel root uses `UI_2D` or `UI_3D`, the scene camera sees the panel on the `DEFAULT` layer. You can therefore leave `WorldCanvas` on `UI_2D` as long as the camera's **Visibility** includes `DEFAULT`.

Preview the scene. The button should appear in the center of the view and change state when pressed. Rotate `WorldCanvas` by 20° around the Y axis, preview the scene again and check that the tilted button still responds.

With the default UI materials, players can see a mirror image of the sign from behind and can still click the button. To allow input only from the front, disable the controls while the camera is behind the sign.

**Content Size defines the layout area. Scale changes how large the panel appears in the scene.** In this example, the panel is `300 × 0.01 = 3` world units wide and `200 × 0.01 = 2` units high. Reduce **Scale** to shrink the sign without changing the layout. To change where text wraps or how much space the controls have, adjust **Content Size** on the [UITransform](../editor/ui-transform.md).

## Layout and switching spaces {#layout}

The handle is 80% of the way along the track. Its local X coordinate stays at `144` when the panel switches from **SCREEN** to **WORLD**.

| SCREEN | WORLD |
| --- | --- |
| ![The handle has a local X coordinate of 144 in screen space](./world-space-ui/panel-screen.png) | ![The handle stays at local X 144 on the tilted world panel](./world-space-ui/panel-world.png) |

- When you switch to **WORLD**, the Canvas suspends screen alignment on its root [Widget](../editor/widget.md) if enabled. Child Widgets and Layouts still use their respective parents for layout.
- On the first switch to **WORLD** in the editor, Creator can place the panel in front of a suitable scene camera if a Widget aligned the root to the screen. On the first switch from a script at runtime, the node keeps its position, rotation and scale. Adjust these to place the panel in the scene.
- The Canvas stores the position, rotation, scale, size and anchor separately for each space. Switching back restores that layout. Returning to **SCREEN** also restores any screen components suspended during the switch.

::: details Switch the same panel between spaces in a script
```ts
import { Canvas, CanvasSpace } from 'cc';

function toggleSpace(canvas: Canvas) {
    canvas.space = canvas.space === CanvasSpace.SCREEN
        ? CanvasSpace.WORLD
        : CanvasSpace.SCREEN;
}
```
:::

**A WORLD Canvas cannot contain another Canvas or sit under one.** To move several panels together, give them a common parent without a Canvas. To group controls within a panel, use a regular node with a UITransform.

```text
Scene
├── Main Camera
├── Dock
│   ├── WorldCanvas  (Canvas · WORLD)
│   │   └── Button
│   └── PriceList    (Canvas · WORLD)
└── HUD              (Canvas · SCREEN)
```

## Cameras, occlusion and input {#camera-and-input}

If the panel root uses a custom layer, include that layer in **Visibility** on the [scene camera](../../../editor/components/camera-component.md).

To display a HUD over the scene, set the HUD camera to render after the scene camera. Include the HUD's `UI_2D` layer in **Visibility** and set **ClearFlags** to `DEPTH_ONLY` to preserve the scene image.

::: details How switching spaces affects the associated camera
If the associated camera is on a direct child of the Canvas, its state in **WORLD** depends on whether another camera can display the panel on screen.

- If another camera can display the panel, the Canvas suspends the child camera until you switch back to **SCREEN**.
- If the child camera is the only one available for on-screen output, it stays active.

The scene retains control of external cameras.
:::

### Hit testing and clipping {#where-can-players-click}

As with screen UI, a press must land inside the control and pass any [Mask](../editor/mask.md) hit tests. Image masks and custom Graphics masks use rectangular hit areas, so even a transparent pixel can respond.

**WORLD also clips the panel to the Canvas root rectangle.** Players cannot see the clipped area or start a press or drag there.

- A **screen menu** covering a panel can intercept clicks before they reach the panel.
- If **two panels overlap** in the same camera view and each has a control that can receive the click, the panel drawn last takes precedence. See [Ordering world-space panels](./priority.md#world-panels).

::: details Click priority in overlapping camera views
Where camera views overlap, the camera that renders last takes priority. If it preserves the underlying image, a click in an empty area of the top view can reach a panel underneath. If it clears the image, clicks cannot reach the panels it erased.

Cameras that render only to a RenderTexture do not receive screen clicks.
:::

::: warning Why can players click a button behind a wall?
Rendering uses scene depth to determine which pixels are visible. To handle input, Creator projects the pointer onto the panel and checks the control and mask bounds without reading scene depth or testing 3D colliders.

This lets players operate the sign through glass, but it can also let them click through a wall. If a wall should block interaction, check the line of sight in your game and disable or hide the control while the view is blocked. By the time the click callback runs, the button may already have shown its pressed state.
:::

### Dragging and visibility

Once a control captures a touch, the drag can continue outside the panel using the camera that received the press. If a ScrollView takes over the drag, the original control receives a cancellation.

Setting `node.visible` to `false` on the target node or any ancestor also cancels the affected touches. The player must press again after the control reappears.

If you disable a Canvas in a touch callback, read the coordinates you need first. The cancellation event may arrive after the panel has been detached. To re-enable the same Canvas from its cancellation callback, schedule the change for the next frame.

## Convert a touch to local coordinates {#local-position}

Built-in controls handle projection automatically. For custom controls, use `canvas.getLocalPosition(event, node, out)` to convert a touch or mouse position to local coordinates relative to the target node's anchor. To move a child with `setPosition`, pass **the child's parent** as the reference node so both calls use the same coordinate system.

The following example moves a small Sprite with the pointer.

1. Under `WorldCanvas`, create a node with a UITransform to serve as the touch area.
2. Add a small Sprite under the touch area to use as a marker.
3. Attach the script below to the touch area.
4. Assign the Canvas on `WorldCanvas` to **Canvas** and the marker node to **Marker**.

Here, `marker.parent` is the touch area. Press and drag inside it to make the marker's anchor follow the pointer.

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

With World-space UI enabled, the same script works in **SCREEN** and **WORLD**. If the target node is outside this Canvas hierarchy or projection fails, `getLocalPosition` returns `false` and leaves `out` unchanged.

`getLocalPosition` converts coordinates without testing clipping, masks or occlusion. It does not change the coordinates returned by `event.getUILocation()`.

## Choose a rendering backend {#backends}

**Set Space for each Canvas and choose one rendering backend for the project.** World-space UI uses Direct by default. Select **Use Render Textures (RT)** to switch all world panels to RT while keeping the same scenes and prefabs.

Rebuild after changing [Feature Cropping](../../../editor/project/index.md#world-ui). The scene editor may load the full feature set, so compare the backends in project preview or in a build.

| Backend | When to use it | Rendering cost |
| --- | --- | --- |
| Direct | Close-ups, frequent changes or tight texture budgets. | Each camera that sees a panel draws its UI batches through the transparent queue. |
| RT | Many batches, infrequent changes or multiple views. | Each panel needs a color texture. A refresh redraws the whole panel. Cameras can reuse unchanged content. |

Direct reserves one stencil bit to clip the panel. With an 8-bit stencil buffer, a control can be inside up to seven nested masks.

RT bases the texture resolution on the logical size of the root UITransform, the panel's aspect ratio in world space and the device's maximum texture size. Moving the camera closer does not increase the resolution. Use uniform scaling where possible, as nonuniform scaling can reduce resolution along one axis.

A `512 × 256` RGBA8 color texture alone uses 512 KiB. Allow additional memory for depth and stencil storage and driver overhead.

For a sharper close-up of the sign, increase the logical size from `300 × 200` to `600 × 400` and reduce the uniform scale from `0.01` to `0.005`. This keeps the sign at `3 × 2` world units. Adjust the controls and font sizes to fit the larger layout, or choose Direct.

## Refreshing RT panels {#refresh}

RT refreshes a panel automatically when you change Label text, a Sprite's frame or color, or the visibility, layout or hierarchy of child nodes. Replacing a material also triggers a refresh. Moving the whole panel or the camera usually lets the engine reuse the texture. Changes made while the panel is hidden appear when it becomes visible again.

When you write pixels to an existing texture or call `setProperty()` on an existing material instance, call `canvas.markWorldDirty()` after the change. If several panels share the resource, call the method on each affected Canvas.

```ts
texture.uploadData(pixels);
canvas.markWorldDirty();
```

For video textures that receive new pixels, time-driven shaders and UIMeshRenderer animations or morphs, call `canvas.markWorldDirty()` on each frame when the output changes.

Creator can combine refresh requests for the same panel until it starts collecting that panel's content for rendering. Later requests stay pending until the next frame in which the panel is visible. Calling `canvas.markWorldDirty()` has no effect on a **SCREEN** Canvas or in a project that uses Direct.

## Troubleshooting {#troubleshooting}

| Symptom | What to check |
| --- | --- |
| Space is missing | Check that World-space UI is enabled. Screen-only projects hide this property by default. |
| The panel disappears in **WORLD** | Check its world position, scale, root dimensions, camera frustum and Visibility. Try the [example settings](#first-panel). |
| The main camera shows the panel but a second camera's texture does not | Direct requires a stencil buffer. If you supply custom `passInfo` for the second camera's `RenderTexture`, use `Format.DEPTH_STENCIL` for its depth/stencil attachment. Native builds do not add missing stencil storage automatically. |
| VideoPlayer or WebView content does not tilt with the world panel | Browser and native view overlays render separately from both Direct and RT panels. Panel clipping and scene depth tests do not apply to overlays, and `canvas.markWorldDirty()` cannot capture them in RT mode. |
| A Web text field appears offset | A projected EditBox can be offset from the browser's text field. For precise placement, put text input on a screen Canvas. |
| Native error `9018` | Check that the script and native [world UI build options](../../../editor/project/index.md#world-ui) match. Regenerate the bindings and rebuild. |

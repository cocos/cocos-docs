# World-space UI

To mount a clickable sign on a pier or make a health bar follow a character, set **Space** on a [Canvas](../editor/canvas.md) to **WORLD**. The panel appears in perspective as the camera moves. You can keep using Button, Label, Widget and other UI components inside it. Use a separate **SCREEN** Canvas for menus or status bars that stay fixed on the screen.

![A sign on a pier with a button on the left and amber glass covering its right side](./world-space-ui/harbor.png)

The sign and its button belong to one Canvas. The blue glass sits behind the panel and the amber glass sits in front. [See the three layers from the side](./priority.md#world-panels).

## Place your first panel {#first-panel}

Start with a 3D scene and a perspective camera. Leave the scale of all parent nodes at `(1, 1, 1)`.

1. Open [Project Settings](../../../editor/project/index.md#world-ui) and find **World-space UI** under **Feature Cropping**. Select **Enable World-space UI**. Leave **Use Render Textures (RT)** off for now.
2. Create a Canvas at the scene root and name it `Sign`. In the **Inspector**, set **Space** to **WORLD**. If you already have a screen Canvas, make `Sign` its sibling.
3. Create a [Button](../editor/button.md) under `Sign` and set its local position to `(0, 0, 0)`. The Canvas defines the panel bounds. Its children draw the button, text and background.
4. Use the following settings for the scene camera and `Sign`. Leave `Sign` on the `UI_2D` layer.

| Node | Property | Example value |
| --- | --- | --- |
| Scene camera | Position / Rotation | `(0, 0, 5)` / `(0, 0, 0)`, looking down the negative Z axis |
| Scene camera | Projection / Visibility | Perspective, with `DEFAULT` visible |
| Sign | UITransform Content Size / Anchor Point | `300 × 200` / `(0.5, 0.5)` |
| Sign | Position / Rotation / Scale | `(0, 0, 0)` / `(0, 0, 0)` / `(0.01, 0.01, 0.01)` |

Preview the scene. The button should appear in the center of the view and respond when pressed. Rotate `Sign` by 20° around the Y axis, preview again and click the tilted button.

**Content Size sets the layout area. Scale sets the panel's size in the scene.** This panel measures `300 × 0.01 = 3` world units across and `200 × 0.01 = 2` units high. Scale the node to make the sign smaller in the scene. Change the [UITransform](../editor/ui-transform.md) dimensions to give text and child controls more room.

## Layout and switching spaces {#layout}

- Switching to WORLD suspends screen alignment on the Canvas root's enabled [Widget](../editor/widget.md). Child Widgets and Layouts continue to use their parents.
- On the first switch in the editor, Creator can place a screen-aligned panel in front of the scene camera. On the first switch from a script at runtime, the node keeps its position, rotation and scale. If the button is still at its screen coordinates, place the panel in the scene explicitly.
- Canvas saves the transform, size and anchor for each space. Returning to a space restores its layout. Returning to SCREEN also restores screen components suspended during the switch. Switching spaces leaves the node under the same parent.

**Nesting canvases is unsupported when either Canvas uses WORLD.** To move several panels together, make them siblings under a regular node. To group controls inside a panel, use ordinary nodes with UITransform.

```text
Scene
├── Main Camera
├── Dock
│   ├── Sign         (Canvas · WORLD)
│   │   └── Button
│   └── PriceList    (Canvas · WORLD)
└── HUD              (Canvas · SCREEN)
```

## Cameras, occlusion and input {#camera-and-input}

The [camera](../../../editor/components/camera-component.md) must include the panel's display layer in **Visibility**. A world panel whose root uses `UI_2D` or `UI_3D` appears on the `DEFAULT` layer. For a root on a custom layer, include that layer instead.

When another on-screen camera can display the panel, switching to WORLD suspends the Canvas's own camera on a direct child. If that child camera is the only available viewer, the Canvas keeps it active. External cameras remain under scene control. To overlay a screen HUD, render its camera later, include `UI_2D` and preserve the existing color buffer.

### Which control receives a click?

- Both backends clip content to the Canvas root rectangle. A new press must fall inside the root and control bounds and pass any [Mask](../editor/mask.md) hit tests. Image masks and custom Graphics masks use rectangular hit bounds, so a transparent pixel can still respond.
- A screen HUD can intercept input first. Where on-screen cameras overlap, picking considers the camera that renders later first. A miss can fall through to another camera if the upper camera preserves the previous color buffer. Clearing color blocks input to the pixels it erased. Cameras that render only to a RenderTexture do not receive screen clicks.
- Within one camera, overlapping panels are picked in reverse transparent draw order. The last panel drawn takes precedence. Distance to the point of intersection alone cannot predict the result.

::: warning A button behind a mesh can still receive clicks
UI picking projects the pointer onto the panel. It does not read scene depth or query 3D colliders. If an obstacle should block interaction, check line of sight in your game and disable or hide the affected controls. Waiting until the click callback can still allow press feedback.
:::

### Dragging and visibility

A captured drag can continue outside the panel using the camera that received the press. When a ScrollView takes over, the child control receives a cancellation. Setting `visible` to `false` on a target or ancestor also cancels the affected touches. Showing the control again requires a new press.

If you disable a Canvas in a touch callback, read any coordinates you need first. Cancellation may arrive after the panel has been detached. To re-enable the Canvas from its own cancellation callback, defer the change until the next frame.

## Convert a touch to local coordinates {#local-position}

Built-in controls handle projection for you. For a custom control, `canvas.getLocalPosition(event, node, out)` converts a touch or mouse position to coordinates relative to the target node's anchor. To move a child, pass **its parent** as the reference node because `setPosition` uses the parent's coordinate system.

Create a touch area with a UITransform under `Sign`. Add a small Sprite as a child of the area. Attach the following script to the area, assign the Canvas on `Sign` to **Canvas**, and assign the Sprite node to **Marker**. Press and drag to move the marker's anchor to the pointer.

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

With World-space UI enabled, the same code works in SCREEN and WORLD. If the node is outside this Canvas hierarchy or projection fails, the method returns `false` and leaves the output unchanged. Coordinate conversion does not test clipping, masks or occlusion. It also leaves the meaning of `event.getUILocation()` unchanged.

## Choose a rendering backend {#backends}

**Choose Space per Canvas and the rendering backend per project.** Enabling World-space UI selects Direct by default. Select **Use Render Textures (RT)** to switch all world panels to RT. Both backends use the same scenes and prefabs. Rebuild after changing [Feature Cropping](../../../editor/project/index.md#world-ui). The scene editor can load the full feature set, so compare the results in project preview or a build.

| Backend | When to use it | Rendering cost |
| --- | --- | --- |
| Direct | Close-ups, frequent changes or tight texture budgets. | Each camera that sees a panel draws its UI batches through the transparent queue. |
| RT | Many batches, infrequent changes or multiple views. | Each panel needs a color texture. A refresh redraws the whole panel. Cameras can reuse unchanged content. |

The root UITransform's logical dimensions determine the RT resolution, subject to the panel's aspect ratio and the device's maximum texture size. Moving the camera closer does not increase resolution. One `512 × 256` RGBA8 color texture uses 512 KiB before depth, stencil and driver overhead.

For a sharper close-up of the example sign, increase its logical size from `300 × 200` to `600 × 400` and reduce its uniform scale from `0.01` to `0.005`. The panel still measures `3 × 2` world units. Adjust the layout and font sizes accordingly, or choose Direct.

## When to refresh an RT panel {#refresh}

RT automatically tracks changes to Label text, Sprite frames and colors, material replacement, visibility, layout and child hierarchy. Moving the entire panel or camera can usually reuse the texture. Changes made while the panel is hidden appear when it becomes visible again.

After uploading pixels into an existing texture or calling `setProperty()` on an existing material instance, call `canvas.markWorldDirty()`. If several panels share the resource, notify each affected Canvas.

```ts
texture.uploadData(pixels);
canvas.markWorldDirty();
```

For video, time-driven shaders and UIMeshRenderer animations or morphs, notify the Canvas on each frame where the output changes. Requests can coalesce. Requests made after UI collection stay pending until the next collection. The method has no effect on SCREEN or Direct.

## Troubleshooting {#troubleshooting}

| Symptom | What to check |
| --- | --- |
| Space is missing | Check that World-space UI is enabled. Screen-only projects hide this property by default. |
| The panel disappears in WORLD | Check its world position, scale, root dimensions, camera frustum and Visibility. Try the [example settings](#first-panel). |
| The main camera shows the panel but a second camera's texture does not | Direct needs stencil storage. Native builds do not add it automatically. Keep a depth/stencil attachment on the second camera's target. |
| A Web text field appears offset | A projected EditBox can be offset from the browser's text field. For precise placement, put text input on a screen Canvas. |
| Native error `9018` | Check that the script and native [world UI build options](../../../editor/project/index.md#world-ui) match. Regenerate the bindings and rebuild. |

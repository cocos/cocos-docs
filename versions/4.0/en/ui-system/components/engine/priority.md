# Rendering Order

## 2D rendering node ordering

2D rendering nodes can be divided into nodes under Canvas and nodes that are not under Canvas:

- Nodes under Canvas use **[UI node ordering](#ui-node-ordering)** by default. Use the [Sorting2D component](../../../engine/rendering/sorting-2d.md) for custom rendering order.

- The nodes that are not under Canvas, the user can choose to enable depth detection and occlusion display of 3D objects through [custom materials](ui-material.md), which will render the occlusion according to the Z-axis coordinates of the object when enabled (see example [2d-rendering-in-3d](https://github.com/cocos/cocos-test-projects/tree/v3.8/assets/cases/2D)).

## UI node ordering

Within a Canvas, the default UI rendering order follows a depth-first traversal of the node hierarchy. Change a node's `siblingIndex` to change its order among children of the same parent.

For example:

![priority.png](priority/priority.png)

Therefore, the overall rendering order in the figure above is **A -> a1 -> a2 -> B -> b1 -> C**, and the rendering state on the screen is **C -> b1 -> B -> a2 -> a1 -> A**. i.e. **from top to bottom**.

`setSiblingIndex` is used to change the position of the current node in the children array of the parent node. If set at runtime by script, the changed node tree data will not be serialized. If the parameter passed in is larger than the length of the children array, it will be set to the end of the array, and if it is within the range, it will be inserted into the corresponding position. This operation is related to the state of the node tree in real time, and the user needs to know the current state of the node tree and perform the operation to get the expected result.

## Ordering world-space panels {#world-panels}

The scene sorts each [WORLD Canvas](./world-space-ui.md) as a single item in the transparent queue. Use `siblingIndex` to reorder controls within a panel. To put a 3D object between two groups of controls, put each group on a separate world Canvas.

![Side view of blue glass behind the world-space sign and amber glass in front](./priority/harbor-side.png)

The blue glass sits behind the sign and the amber glass sits in front. The scene sorts the sign as a whole. Its button and text keep their UI order within the panel.

Both Direct and RT test against scene depth and leave it unchanged. Direct uses `LESS_EQUAL` for panel content and ignores custom UI material overrides of that depth state. Where a transparent object intersects a panel, sorting whole objects cannot guarantee the correct order at every pixel. Separate them in space for predictable layering.

Visual occlusion does not automatically block clicks. See [Cameras, occlusion and input](./world-space-ui.md#camera-and-input).

## Detailed Explanation

When cameras share a target, a later camera that clears color erases the earlier image. If content disappears or flickers, check **Priority**, **Visibility** and **ClearFlags** on each [camera](../../../editor/components/camera-component.md).

- The first camera to draw to a target typically clears it with `SOLID_COLOR`. Use `SKYBOX` to draw a skybox.
- For world-space UI, let the scene camera draw the panels and 3D objects together. Keep scene depth so foreground objects can occlude the panels.
- For a separate screen HUD, render the HUD camera later with **ClearFlags** set to `DEPTH_ONLY` to preserve the scene color.

![sort](./priority/sort.png)

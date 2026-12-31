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

**In the scene**, each [WORLD Canvas](./world-space-ui.md) follows the rules of 3D space. Its projection changes with the viewing angle. Opaque objects in front of the panel that write to the depth buffer hide the parts they cover. The scene sorts the panel as a single object alongside other transparent objects.

**Within a panel**, controls follow the default depth-first [UI node order](#ui-node-ordering). Use [Sorting2D](../../../engine/rendering/sorting-2d.md) to adjust the draw order of individual controls. Adding `Sorting` to the Canvas root does not change the order of the panel relative to other transparent objects.

![Side view of blue glass behind the world-space sign and amber glass in front](./priority/harbor-side.png)

The blue glass sits behind the sign and the amber glass sits in front. To place a 3D object between two groups of controls, put the groups on separate world canvases.

Both Direct and RT test against scene depth and leave it unchanged. Direct uses `LESS_EQUAL` for panel content and ignores custom UI material overrides of that depth state. Where a transparent object intersects a panel, sorting whole objects cannot guarantee the correct order at every pixel. Separate them in space for predictable layering.

Visual occlusion does not automatically block clicks. See [Cameras, occlusion and input](./world-space-ui.md#camera-and-input).

## Detailed Explanation

**Sorting** is a very simple function, but the final rendering is based on the rendering capabilities provided by different platforms. <br>
Therefore, explain here. If you encounter an error in **UI rendering**, such as flickering or unwanted artifacts or other please consider the following. The first thing to check is the **ClearFlag** of all cameras (**Camera** and **Canvas**) in the scene, and make sure that the lowest **Canvas** or **Camera**'s **ClearFlag** property is set to **SOLID_COLOR** in each scene.

To set the **ClearFlag** property, please refer to the following situations:

- If there is only one **UI Canvas** or **3D Camera** in the scene, then the **ClearFlag** property is set to `Solid_Color`.
- If the scene contains 2D background layer, 3D scene layer, 2D UI layer, then:
    - For cameras used for 3D scene rendering, make sure the first rendered camera is **SOLID_COLOR** (or set to **SKYBOX** if there is a skybox configured), and the rest of the cameras are determined by the project requirements.
    - Cameras used for UI rendering (under Canvas) should be **DEPTH ONLY**.
    - If a camera has a targetTexture set, set it to **SOLID_COLOR**.
  ![sort](./priority/sort.png)

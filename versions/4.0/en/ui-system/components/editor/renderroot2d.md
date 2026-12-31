# RenderRoot2D 

![renedertoot2d.png](./renderroot2d/renedertoot2d.png)

RenderRoot2D is the base class of [Canvas](./canvas.md). Nodes drawn by the UI rendering system must be in a node hierarchy rooted at a RenderRoot2D or Canvas.

The RenderRoot2D collects information from 2D/UI components in its children and submits it to the render pipeline. 3D Objects, like mesh, even if it is under the RenderRoot2D node, will not be collected by the RenderRoot2D component.

The UITransform component is required and automatically added when add a RenderRoot2D component to the node.

There are two typical usages of the RenderRoot2D component.

- Inherited by other class like [Canvas](./canvas.md) to handle the render of 2D/UI elements, and screen adaptation.
- Draw 2D/UI elements in the 3D Space.

To display a single Label in the scene, use a RenderRoot2D as its parent as shown below. For an interactive panel with buttons, layout and clipping, keep the Canvas and follow the [World-space UI guide](../engine/world-space-ui.md).

It can be noticed that, when creating a 2D element, Cocos Creator will automatically create a Canvas node.

![canvas-label.png](./renderroot2d/canvas-label.png)

So, to create a Label in the 3D space, after the creation, delete the Canvas and Camera node, and drag the Label to the RenderRoot2D as a child node to make it visible.

![3dui.png](./renderroot2d/3dui.png)

Normally, the scene camera(Main Camera) will not render nodes with layer UI_2D. For 2D/UI nodes to be displayed in the 3D space, please make sure they have the right visibility layer such as UI_3D.

![preview.png](./renderroot2d/preview.png)

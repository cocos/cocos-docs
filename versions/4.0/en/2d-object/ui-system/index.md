# UI System

This section introduces the powerful and flexible UI (User Interface) system in Cocos Creator. By assembling different UI components to produce UI interfaces that can be adapted to multiple screen resolutions, dynamically generate and update display content from data, and support multiple layout styles.

## Getting Started with UI

Screen adaptation and interaction are the main differences between UI and other 2D rendering objects. Place buttons, text and backgrounds for a screen interface under a Canvas node. Canvas inherits from `RenderRoot2D` and collects UI rendering data from its subtree.

The design resolution defines the size of the area you use to lay out the interface. Set it under **Project -> Project Settings -> Project Data**.

![resolution-config](resolution_config.png)

Click **+** in the upper-left corner of the **Hierarchy** and choose **UI Component -> Canvas**. This creates a node with a [Canvas](../../ui-system/components/editor/canvas.md) component.

> **Notes**:
>
> 1. Multiple Canvas nodes can exist in a scene, but a Canvas node should not be nested under another Canvas node or its children.
> 2. A camera can display more than one Canvas. For each screen Canvas, check that the camera's **Visibility** includes the **Layer** of the nodes you want to display.

Next, create UI nodes under the Canvas node. The editor comes with the following UI nodes:

![create-ui](./create-ui.png)

UI components can be viewed by selecting the node and clicking **Add Component** in the **Inspector** panel.

![add-ui-component](./add-ui-component.png)

Within a Canvas, Creator draws UI in depth-first order by default. It draws a node and its descendants before moving to the next sibling. For example, place the background before the button so that the button appears on top. See [Rendering Order](../../ui-system/components/engine/priority.md).

In general game development, the necessary UI elements are not only basic 2D renderable components such as Sprite, Label (text), Mask, but also Layout, Widget (alignment), etc., which are used to quickly build the interface. Sprite and Label are used to render images and text, Mask is mainly used to limit the display content, more commonly used in chat boxes and backpacks, etc. Layout is generally used for single arrangement of buttons, neat arrangement of props in backpacks, etc. <br>
The last important feature is the Widget, which is mainly used for display alignment. When finishing designing the UI and publish it to different platforms, the actual device resolution of the platform is bound to be different from our design resolution, therefore some trade-offs need to be made in order to adapt it. It is necessary to add a widget component to it, and always ensure that it is aligned to the top left of our design resolution. Please review the [Alignment Strategy](../../ui-system/components/engine/widget-align.md) and [Alignment](../../ui-system/components/editor/widget.md) documentation.

Once the interface is created, some people may notice that the iPhone 7 displays differently than the iPhone X. This is actually the same problem with the device resolution we mentioned above. When you design in design resolution and finally publish in device resolution, there is a pixel deviation because the resolution of different models of mobile devices may not be the same, so there is another conversion process that needs to be done that is screen adaptation. <br>
Notice in the **Projects -> Project Settings -> Project Data** page in the menu bar, there are two more options **Fit Width / Fit Height**, which can be easily adapted to different devices by following the screen adaptation rules and combining with the Widget component. The specific adaptation rules can be found in the [Multi-Resolution Adaptation Scheme](../../ui-system/components/engine/multi-resolution.md) documentation.

## UI components

UI components mostly do not have rendering capabilities themselves, but hold 2D renderable components for rendering, which themselves have more ability to quickly form user-interactive interfaces, and take on functions such as event response, typography adaptation, etc.

For specific descriptions of each UI component, please refer to the [UI Components](../../ui-system/components/editor/base-component.md) documentation.

## UI Practice Guide

- [Multi-Resolution Adaptation Scheme](../../ui-system/components/engine/multi-resolution.md)
- [Alignment Strategy](../../ui-system/components/engine/widget-align.md)
- [Label Layout](../../ui-system/components/engine/label-layout.md)
- [Auto Layout Container](../../ui-system/components/engine/auto-layout.md)
- [Create a List of Dynamically Generated Content](../../ui-system/components/engine/list-with-data.md)
- [Use a Sliced Sprite to make a UI image](../../ui-system/components/engine/sliced-sprite.md)
- [World-space UI](../../ui-system/components/engine/world-space-ui.md)

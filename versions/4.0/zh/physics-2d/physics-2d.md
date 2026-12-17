# 2D 物理简介

Builtin 适合检测碰撞、查询轮廓交点和切线。需要模拟重力、刚体运动或关节约束时，请使用 Box2D。

在 **项目 → 项目设置 → 功能裁剪 → 2D 物理系统** 中选择后端。默认使用 Box2D 2.3.2（JavaScript）。切换到实验性的 Box2D 3.2.0 后需要重新构建。

![feature cropping](./image/module.png)

## 内容

- [选择 2D 物理后端与迁移 Box2D](./physics-2d-upgrade.md)
- [2D 物理系统](./physics-2d-system.md)
- [2D 刚体组件](./physics-2d-rigid-body.md)
- [2D 碰撞组件](./physics-2d-collider.md)
- [2D 碰撞回调](./physics-2d-contact-callback.md)
- [2D 物理关节](./physics-2d-joint.md)

## 2D 物理示例

请参考范例 **physics-samples**（[GitHub](https://github.com/cocos-creator/physics-samples/tree/v3.x/2d) | [Gitee](https://gitee.com/mirrors_cocos-creator/physics-samples/tree/v3.x/2d)）。
s
# 快速接入

## 1. 开启功能（构建期）

温控是**构建期裁剪**的功能：不勾选时 `cc.thermal` 不会被打进包里，运行时调用会得到 `undefined`。

在 Creator 里打开：**项目设置 → 引擎管理器 → 功能裁剪**，找到「性能 / 温控」分组：

- 勾选 **温控系统**（`thermal`）——手动挡只需要这一个；
- 需要自动挡时再勾 **温控系统 · 自动策略**（`thermal-auto`）。

[![功能裁剪面板](./images/build-feature.png)](./images/build-feature.png)

*两个开关默认关闭。勾选「温控系统 · 自动策略」会连带要求「温控系统」；取消后者时前者也会被取消。
截图是勾选之后的样子。*

勾选后必须**重新构建**才生效——这是构建期配置，不是运行时开关。

## 2. 渲染管线前提

分辨率降档与 FSR **只在 custom-pipeline 下生效**；非 custom（legacy）管线下分辨率杠杆静默无效（见[限制](./limitations.md)）。帧率降档不挑管线。

## 3. 最小示例

以下代码放在组件方法内即可运行（`this.setShadow()` 是业务自己的画质开关，仅作 `onApply` 示例）：

```ts
import { thermal } from 'cc';

thermal.enable({ minScale: 0.3, minFrameRate: 20, warmupSeconds: 0, enableFsr: true });

thermal.setDowngradeLadder(
    [
        { frameRate: 30 },
        { frameRate: 30, scale: 0.85 },
        { frameRate: 30, scale: 0.70, onApply: () => this.setShadow(false) },
    ],
    { base: { frameRate: 60, scale: 1.0, onApply: () => this.setShadow(true) } },
);

thermal.onTierChange((index) => console.log('tier', index));
thermal.onAction((e) => console.log(e.direction, e.lever, e.from, '->', e.to, e.reason));
```

几个要点：

- `enable(config)` **只有第一次生效**，之后再传 config 会被忽略并告警；运行时改参数用 `setThreshold()` / `setScaleEnabled()` 等 setter。
- `setDowngradeLadder(tiers, { base })` 里 `base` 是索引 0，`tiers` 数组从索引 1 开始。
- `onApply` 走业务，**不继承**，每一档都要自己写；`frameRate` / `scale` 是引擎字段，会自动应用。
- 阶梯的重建、`base` 与"先锁帧、再降分辨率"的规则见[档位与阶梯](./tiers.md)。

## 4. FSR 材质

FSR 需要一份材质（如 `builtin-fsr.mtl`）。异步加载完成后调用（路径以项目实际资源目录为准）：

```ts
resources.load('fsr/builtin-fsr', Material, (err, material) => {
    if (!err && material) {
        thermal.setFsrMaterial(material);
    }
});
```

没有材质时 FSR 会**退化为普通降采样**，画面会糊一些，但降分辨率本身仍然生效。

## 5. 确认是否生效

不要只看帧率。按顺序确认：

1. `thermal.getTier()`：档位索引是否真的变了（0 = base）；
2. `thermal.getShadingScale()`：分辨率倍率是否跟着变；
3. `thermal.onAction(...)` 的日志：`direction` / `lever` / `from` / `to` / `reason` 是否符合预期；
4. 最后再看帧时间与帧率曲线。

如果 `getTier()` 一直是 0，先检查是否在自动模式下调用了手动接口（自动模式会拒绝 `setTier` / `stepDown` / `stepUp`），以及阶梯是否为空。

## 下一步

- [档位与阶梯](./tiers.md)
- [配置与策略参数](./config.md)
- [API 参考](./api.md)

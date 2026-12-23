# 档位与阶梯

## 阶梯模型

温控的降档不是"一档一档改参数"，而是一条**从 base 出发的降档阶梯**：

- `base` 是索引 0，代表"正常画质"：默认帧率、默认渲染分辨率；
- `tiers` 数组从索引 1 开始，每个对象描述"这一档比上一档多降什么"；
- 升档时沿着阶梯往回走，`restore()` / `setTier(0)` 一律回到 `base`。

```ts
thermal.setDowngradeLadder(
    [
        { frameRate: 30 },                      // 索引 1：只锁帧
        { frameRate: 30, scale: 0.85 },         // 索引 2：锁帧 + 0.85
        { frameRate: 30, scale: 0.70 },         // 索引 3：锁帧 + 0.70
    ],
    { base: { frameRate: 60, scale: 1.0 } },    // 索引 0
);
```

## ThermalTier 字段

| 字段 | 类型 | 说明 |
| :-- | :-- | :-- |
| `frameRate?` | `number` | 目标帧率，如 60 / 30 / 20。省略时沿用上一档 |
| `scale?` | `number` | 渲染分辨率倍率，如 1.00 / 0.85 / 0.70。省略时沿用上一档 |
| `onApply?` | `(ctx: ThermalTierApplyContext) => void` | 进入该档时执行业务逻辑。**不继承**，每档各自拥有；省略表示"这一档不用做事" |

`onApply(ctx)` 的 `ctx`：

| 字段 | 类型 | 说明 |
| :-- | :-- | :-- |
| `index` | `number` | 正在进入的档位索引 |
| `previous` | `number` | 变化前的档位索引（重复应用时可能与 `index` 相同） |
| `tier` | `Readonly<ThermalTier>` | 这一档展开继承后的对象 |
| `reason` | `ThermalTierChangeReason` | 变化原因（自动/手动/恢复等） |

`onApply` 的语义是"**把世界设成本档该有的样子**"，不是"从上一档切过来"，所以它必须幂等：升档穿过某一档时它会再跑一次。不要在这里写 `shadingScale` / `frameRate`——那会让档位索引和真实状态脱节；引擎字段已经由阶梯应用完毕。

## 字段继承与 onApply

- `frameRate` / `scale`：**继承**。某一档只写 `{ scale: 0.85 }`，帧率沿用上一档；
- `onApply`：**不继承**。某一档没写，就是"这一档没有业务动作"，不会沿用上一档的回调。

```ts
thermal.setDowngradeLadder(
    [
        { frameRate: 30 },                                      // 帧率 30，scale 沿用 1.0
        { scale: 0.85 },                                        // 帧率沿用 30，scale 0.85
        { scale: 0.70, onApply: () => this.setShadow(false) },  // 帧率沿用 30
    ],
    { base: { frameRate: 60, scale: 1.0, onApply: () => this.setShadow(true) } },
);

thermal.onTierChange((index, tier) => console.log('tier', index, tier));
```

## 两种写法

**两轴简写**：只关心"分辨率从 1.0 降到多少"或"帧率从 60 降到多少"时，用 `setScaleTiers()` / `setFrameRateTiers()`，引擎会自动展开成等价阶梯：

```ts
thermal.setScaleTiers([0.85, 0.70]);
thermal.setFrameRateTiers([60, 30]);
```

**自定义阶梯**：需要两轴组合、需要 `onApply`、需要非均匀档位时，用 `setDowngradeLadder()`。

> 一旦调用过 `setDowngradeLadder()`，阶梯就是唯一事实来源，之后再调 `setScaleTiers()` / `setFrameRateTiers()` 会被忽略。

## 为什么要"先锁帧、再降分辨率"

这是温控一期最重要的结论，也是默认阶梯的构造顺序。

只降分辨率、帧率自由时：GPU 省下来的算力会立刻被更高的帧率吃回去，帧率上去了、功耗没降，机身温度基本不变。

先锁帧、再降分辨率时：帧率被钉住，省下来的算力不能再换成帧率，只能变成更低的功耗，温度才会动。

实测只降分辨率时，温度基本不变；先锁帧再降分辨率，才有明显收益。

所以默认建议：**第一档先锁帧，后面再动分辨率**。这也是一期"只降分辨率换不到温度"的直接来源。

## restore() 与 base

- `restore()`：回到 `base`（索引 0），并触发一次 `onTierChange`；
- `setBase(tier?)`：更换 base；不带参数表示按当前运行时状态重新快照；
- `getBase()`：读取当前 base。

> **注意**：重新调用 `setDowngradeLadder()` 会把当前档位**打回 base**（并通知一次恢复），不是"保持当前档位继续用新阶梯"。如果用户看到档位突然回到 0，先检查是不是刚重设过阶梯。

手动挡不参与判定，只负责把业务选的档位落到引擎上：

[![手动挡流程](./images/flow-manual.png)](./images/flow-manual.png)

*`setTier()` / `stepDown()` / `stepUp()` 在帧末统一应用：先写帧率和渲染缩放，再触发该档的
`onApply`；`restore()` 任意时刻可回到 base。`shadingScale < 1` 时 FSR 自动开启。*

## 相关

- [配置与策略参数](./config.md)
- [API 参考](./api.md)
- [限制与常见问题](./limitations.md)

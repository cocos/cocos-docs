# API 参考

```ts
import { thermal } from 'cc';
```

`thermal` 是单例。以下签名以 `cc.thermal` 为准，只列常用接口。

## 生命周期

| 接口 | 说明 |
| :-- | :-- |
| `enable(config?: ThermalConfig): void` | 启用温控。**只有第一次生效**，后续再传 config 会被忽略并告警 |
| `disable(): void` | 关闭温控并还原引擎状态 |

## 档位与阶梯

| 接口 | 说明 |
| :-- | :-- |
| `setDowngradeLadder(tiers: ThermalTier[], opts?: ThermalLadderOptions): void` | 定义"base + 降档阶梯"，`base` 为索引 0，`tiers` 从索引 1 开始 |
| `getDowngradeLadder(): ThermalTier[]` | 返回展开后的阶梯（索引 0 = base） |
| `setBase(tier?: ThermalTier): void` | 更换 base；不带参数表示按当前运行时状态重新快照 |
| `getBase(): ThermalTier` | 读取当前 base |
| `setTier(index: number): boolean` | 请求跳到某档（0 = base），帧末统一应用；返回 `true` 只代表"已受理" |
| `stepDown(): boolean` | 降一档，帧末应用；自动模式下被拒绝 |
| `stepUp(): boolean` | 升一档，帧末应用；自动模式下被拒绝 |
| `restore(): void` | 回到 base |
| `getTier(): number` | 当前档位索引（0 = base） |
| `getShadingScale(): number` | 当前渲染分辨率倍率 |

两轴简写（会自动展开成等价阶梯）：

| 接口 | 说明 |
| :-- | :-- |
| `setScaleTiers(tiers: number[]): void` | 只定义分辨率档位，如 `[0.85, 0.70]` |
| `setFrameRateTiers(tiers: number[]): void` | 只定义帧率档位，如 `[60, 30]` |

> 调用过 `setDowngradeLadder()` 之后，`setScaleTiers()` / `setFrameRateTiers()` 会被忽略。

## 查询

| 接口 | 说明 |
| :-- | :-- |
| `getState(): ThermalState` | 当前状态快照：`frameRate`、`shadingScale`、`scaleEnabled`、`enabled`、`paused` |
| `getMode(): 'auto' \| 'manual' \| 'unset'` | 模式三态：`auto` / `manual` / `unset` |

## 运行时配置

| 接口 | 说明 |
| :-- | :-- |
| `setThreshold(percent: number): void` | 设置降档触发阈值（百分比），同时写入配置，`enable()` 前调用也生效 |
| `setScaleEnabled(enabled: boolean): void` | 运行时开关分辨率杠杆；禁用时还原原始缩放与 FSR |
| `setFrameRateEnabled(enabled: boolean): void` | 运行时开关帧率杠杆；禁用时还原原始帧率 |
| `setAutoMode(enabled: boolean): void` | 开关自动状态机；自动模式拒绝 `setTier` / `stepDown` / `stepUp`，且**不会**自动切成手动 |
| `setAutoPolicy(policy: ThermalAutoPolicy): void` | 修改自动策略，支持部分字段；具体字段见[配置](./config.md) |
| `pause(): void` | 暂停自动判定（手动接口不受影响） |
| `resume(): void` | 恢复自动判定 |

## FSR

| 接口 | 说明 |
| :-- | :-- |
| `setFsrEnabled(enabled: boolean): void` | 独立于分辨率杠杆开关 FSR；禁用时还原相机原来的 FSR 设置 |
| `setFsrMaterial(material: Material \| null): void` | 设置 FSR 材质；`null` 表示清空。没有材质时退化为普通降采样 |

## 回调

| 接口 | 说明 |
| :-- | :-- |
| `onTierChange(cb: (index: number, tier: ThermalTier) => void): void` | 档位变化回调（自动、手动、恢复都会触发） |
| `onAction(cb: (event: ThermalActionEvent) => void): void` | 每次升/降档动作回调，含 `direction` / `lever` / `from` / `to` / `reason` |

## 必须知道的行为

1. **`enable(config)` 只有第一次生效。** 之后再传 config 会被忽略并告警；运行时改参数用 `setThreshold()` / `setScaleEnabled()` 等 setter。
2. **`setTier` / `stepDown` / `stepUp` 是帧末应用。** 返回 `true` 只代表"已受理"，同一帧内多次调用以最后一次为准；不要在这之后立刻读 `getTier()` 判断是否成功。
3. **自动模式下三个手动接口会被拒绝。** 拒绝时不会自动切换成手动模式，只告警。
4. **`getMode()` 是三态。** `unset` 表示从未调用过 `setAutoMode()`：此时自动状态机在跑，同时手动接口可用；`auto` / `manual` 是显式设置。
5. **`onTierChange` / `onAction` 是单槽回调。** 后设覆盖前设，没有 `off`；需要移除回调只能覆盖成一个空函数。

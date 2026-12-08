# 配置与策略参数

温控的配置分两层：

- **ThermalConfig**：控制器构建参数，只在**首次** `enable(config)` 时生效；
- **ThermalAutoPolicy**：自动模式策略，`setAutoPolicy()` 支持运行时修改（`windowSeconds` / `spikeCapFactor` 两个构建期参数除外），传部分字段即可。

## ThermalConfig

只在**第一次** `enable()` 时生效。之后再传 config 会被忽略并告警；运行时改参数请用对应的 setter。

| 字段 | 默认值 | 说明 | 运行时修改 |
| :-- | :-- | :-- | :-- |
| `triggerPercent` | 10 | 超出帧时间预算的百分比，超过即触发降档判定 | `setThreshold(pct)` |
| `minFrameRate` | 30 | 帧率地板，降档不会低于它 | 否 |
| `minScale` | 0.7 | 分辨率地板，可配范围 0.3~1.0 | 否 |
| `windowSeconds` | 20 | 采样窗口（秒），窗口内的帧时间取平均 | 否（构建期参数；再次 enable 不会重建控制器） |
| `warmupSeconds` | 20 | 预热（秒），期间不判定，避免启动卡顿误降档 | 否 |
| `spikeCapFactor` | 3 | 单帧钳制倍数（相对帧时间预算），防止一次尖刺误触发 | 否（构建期参数；`setAutoPolicy` 也会忽略） |
| `enableScale` | true | 分辨率杠杆总开关 | `setScaleEnabled(bool)` |
| `enableFrameRate` | true | 帧率杠杆总开关 | `setFrameRateEnabled(bool)` |
| `enableFsr` | true | FSR 总开关 | `setFsrEnabled(bool)` |

> `minScale` 传 0 / 负数 / 非法值会回落到默认 0.7，大于 1 收敛到 1，其余钳制到 [0.3, 1]；`spikeCapFactor` 越界会钳制，0 / 负数不允许。

> `ThermalConfig` 也接受自动策略字段（`cooldownSeconds` / `probeIntervalSeconds` / `recoveryProbeSeconds` /
> `recoveryBackoffSeconds` / `recoveryBackoffMaxSeconds` / `enableAutoUpgrade`）；首次 `enable(config)` 时
> 传入等价于 enable 后立刻 `setAutoPolicy()`，默认值见下表。

## ThermalAutoPolicy

`setAutoPolicy(policy)` 支持运行时修改，传部分字段即可（未传的保持当前值）。

| 字段 | 默认值 | 范围 | 说明 |
| :-- | :-- | :-- | :-- |
| `triggerPercent` | 10 | 1~100 | 降档触发阈值。非法值**回落 10**，不是钳制 |
| `cooldownSeconds` | 10 | 0~60 | 两次降档判定之间的最小间隔（秒）；不约束升档试探 |
| `probeIntervalSeconds` | 60 | 5~600 | 降档后到第一次试探升档的静默期（秒），从降档时刻起算、冷却期包含在内 |
| `recoveryProbeSeconds` | 15 | 5~60 | 升档后的观察窗（秒），窗内又降档视为升档失败 |
| `recoveryBackoffSeconds` | 60 | 5~600 | 升档失败的基础退避（秒），连续失败翻倍 |
| `recoveryBackoffMaxSeconds` | 600 | 60~3600 | 退避上限（秒） |
| `enableAutoUpgrade` | false | — | 是否允许自动升档；false = 只降不升 |
| `warmupSeconds` | 20 | 0~60 | 预热期（秒），期间不判定 |
| `windowSeconds` | 20 | 5~60 | 采样窗口（秒）。**构建期参数，运行时改不生效（再次 enable 不会重建控制器）** |
| `spikeCapFactor` | 3 | 1~10 | 单帧钳制倍数。**构建期参数，运行时 `setAutoPolicy` 不生效** |

## 改写建议

- 想整体换策略：在首次 `enable()` 前用 `setAutoPolicy()` 把需要的字段一次写全；
- 想运行中微调：只传要改的字段，例如 `thermal.setAutoPolicy({ triggerPercent: 15 })`；
- 想只做"降档、不自动升"：`thermal.setAutoPolicy({ enableAutoUpgrade: false })`；
- 采样窗口 `windowSeconds` 和单帧钳制 `spikeCapFactor` 属于"构建期参数"，运行中改不会生效（再次 enable 也不会重建控制器）。

## 相关

- [API 参考](./api.md)
- [限制与常见问题](./limitations.md)

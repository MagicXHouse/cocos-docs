# 温控系统

温控（Thermal）用**帧时间**当探针：当平均帧时间超过预算时，按阶梯降低帧率、降低渲染分辨率，并用 FSR 把画面补回来，用画质换更低的整机发热。

当前的温控系统内置两个杠杆：帧率和分辨率，降分辨率时由 FSR 补偿；后续会根据实际情况考虑加入其它杠杆。

## 为什么用帧时间作为探针

不是所有平台都能拿到真实机身温度，比如微信小游戏、iOS 26 及以上的系统，均未提供真实温度接口。

帧时间可以一定程度反映当前机器的负载状况，后续也会根据实际情况考虑用真实温度（安卓系统）或者真实功率（iOS 系统）作为探针。

## 能力生效矩阵

| 能力 | 生效条件 | 不满足时 |
| :-- | :-- | :-- |
| 帧率降档 | 任意管线 | — |
| 分辨率降档 | custom-pipeline + 单 3D 相机窗口 | 非 custom 管线下静默无效；多相机窗口拒绝降档并告警 |
| FSR | 上述条件 + 相机有 BuiltinPipelineSettings + 已调用 `setFsrMaterial()` | 退化为普通降采样 |
| 自动模式 | 构建包含 `thermal-auto` 单元 | `setAutoMode()` 不可用（手动档位仍可用） |

## 两个可裁剪单元

温控拆成两个功能单元，按需裁剪：

| 单元 | 内容 | 说明 |
| :-- | :-- | :-- |
| `thermal` | 完整的手动温控：档位、回调、分辨率/帧率杠杆、FSR | 只装它也能真正写引擎字段 |
| `thermal-auto` | 在 `thermal` 之上增加自动降档与试探升档的状态机 | 需要自动档时再勾 |

只装 `thermal` 时，`setTier()` / `stepDown()` / `stepUp()` / `restore()` 都可用，只是没有自动判定；`thermal-auto` 只负责自动决策，不重复实现杠杆。

## 自动策略整体流程

温控有两条回路：一条负责**降**（帧时间超预算就降一档），一条负责**升**（降档后静默一段时间，
试探升回去）。两条回路共用同一个采样窗口，并行运行，不互斥。

**降档回路**

[![降档回路](./images/flow-downgrade.png)](./images/flow-downgrade.png)

*引擎每 1 秒评估一次；采样窗内攒够足够的前台样本后，用窗口平均值与当前帧时间预算比较，
超出 `triggerPercent` 就降一档（先帧率、后分辨率），再按 `cooldownSeconds` 冷却。
单帧样本按 `spikeCapFactor` 钳制，超长假帧（引擎固定阈值）直接丢弃；两个杠杆都到底后不再动作，
只保留告警。具体默认值见[配置与策略参数](./config.md)。*

**升档回路**

[![升档回路](./images/flow-upgrade.png)](./images/flow-upgrade.png)

*降档后静默 `probeIntervalSeconds` 开始试探（从降档时刻起算，冷却期包含在内），
升一档后观察 `recoveryProbeSeconds`：仍超预算就撤销并退避（从 `recoveryBackoffSeconds` 起、
按失败次数翻倍，`recoveryBackoffMaxSeconds` 封顶），没超预算就保留。
`enableAutoUpgrade` 默认关闭，引擎默认只降不升。*

> 图里标注的是 `ThermalAutoPolicy` 的字段名；采样窗口（`windowSeconds`）和单帧钳制（`spikeCapFactor`）
> 是构建期参数，运行时改不生效，其余字段可通过 `setAutoPolicy()` 调整。具体默认值以
> [配置与策略参数](./config.md)为准。

## 下一步

- [快速接入](./getting-started.md)：开启功能、最小示例、确认生效
- [档位与阶梯](./tiers.md)：base 与档位对象、继承规则、"先锁帧"的原因
- [限制与常见问题](./limitations.md)：上线前必须知道的边界

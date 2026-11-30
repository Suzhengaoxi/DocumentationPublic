---
summary: 选择双环龙门控制模式（一个或两个负载编码器）。
keyword: GantryDLoopOn
availability:
- controller
- ci-master
can_code: 675
attributes:
  access: rw
  scope: axis
  flash: true
  type: scalar
  array_size: 1
  data_type: int32
  ok_in_motion: false
  ok_motor_on: false
  units: none
  range:
  - 0
  - 2
  default: 0
  scaling: 1.0
  implemented: final
overrides: {}
last_updated: '2026-11-30'
doc_revision: '2026.11'
language: zh-CN
---
# GantryDLoopOn

选择双环龙门控制模式（一个或两个负载编码器）。

## 概述

`GantryDLoopOn` 选择龙门位置环是基于两个电机编码器还是负载端反馈来闭环：

| 值 | 模式 | 线性位置环闭合于 |
|:-----:|------|-------------------------------|
| 0 | 单环龙门（默认） | 两个电机编码器的共模（均值）。 |
| 1 | 双环龙门，一个负载编码器 | 由 [GantryFdbkSrc](../02-gantry-kinematic-feedback/GantryFdbkSrc.md) 选择的反馈（通常为直接负载测量），两个电机编码器作为辅助/速度反馈。 |
| 2 | 双环龙门，两个负载编码器（仅 AGM800） | 主轴与偏摆轴各自 [GantryFdbkSrc](../02-gantry-kinematic-feedback/GantryFdbkSrc.md) 的平均值。偏摆环也在负载端闭环，使用两者之差。 |

该参数按轴设置，保存至闪存，且只能在电机关闭且不在运动中时更改（在开启电机并启用 [GantryOn](GantryOn.md) 之前进行配置）。在模式 0 和 1 下，**偏摆**（差模）环路从两个电机编码器运行，因此模式 1 仅改变*线性*位置的测量方式。模式 2 用于两侧各有一个负载编码器的龙门：线性和偏摆位置环都在负载编码器上闭环，两个速度环仍使用电机编码器。

这是单轴双环功能在龙门场景的对应实现：线性环路在负载端闭环，而电机编码器稳定内环并测量偏摆。负载单位与电机单位之间的双环缩放因子与单轴双环相同。

## 工作原理

在单环模式下，控制器由两个电机编码器（均值）形成共模位置，因此主轴上的 [GantryFdbk](../02-gantry-kinematic-feedback/GantryFdbk.md) 是线性环路的跟随位置。在双环模式下，控制器改为使用 [GantryFdbkSrc](../02-gantry-kinematic-feedback/GantryFdbkSrc.md) 选择的负载反馈作为线性环路，并将电机编码器均值报告为辅助反馈 [GantryAuxFdbk](../02-gantry-kinematic-feedback/GantryAuxFdbk.md)；速度环在经双环因子缩放后的辅助（电机编码器）速度 [GantryAuxVel](../02-gantry-kinematic-feedback/GantryAuxVel.md) 上运行。控制器还根据双环因子调整内部位置限制和跟随误差边界，并在接入时捕获偏置，使报告的线性位置不发生跳变。完整的各模式反馈和速度源表，请参见[双环龙门控制概述](../04-dual-loop-gantry-control/00-overview.md)。

### 两个负载编码器（模式 2）

每侧在自己的驱动器上各接一个电机编码器和一个负载编码器。支持两种接法，两个轴须使用同一种：

| 接法 | DualLoopOn（两轴） | GantryFdbkSrc（主轴 / 偏摆轴） | 换相 |
|---|---|---|---|
| 负载编码器接**主**输入，电机编码器接辅助输入（负载编码器为绝对式、而辅助输入只支持增量式时必须用此接法） | 1 | `APos` / `BPos` | 辅助（电机）编码器 |
| 电机编码器接主输入，负载编码器接辅助输入 | 0 | `AAuxPos` / `BAuxPos` | 主（电机）编码器 |

在两个轴上将 [DualLoopFact](../../11-control-tuning/02-dual-loop-control/DualLoopFact.md) 设为每个电机计数对应的负载计数；两个负载编码器的分辨率必须相同。负载编码器接主输入时，龙门关闭期间各轴运行自己的双环，位置、限位和误差边界始终为负载计数，接入龙门时主轴的位置参考保持不变，因此线性反馈就是两个负载编码器的绝对平均值。电机编码器接主输入时，接入龙门会像模式 1 一样按 `DualLoopFact` 将主轴的参考、限位和误差边界从电机计数换算为负载计数。

- **线性** — 主轴上的 [GantryFdbk](../02-gantry-kinematic-feedback/GantryFdbk.md) 为两个负载编码器的平均值，接入时加偏移以避免跳变。速度环与模式 1 相同。
- **偏摆** — 偏摆轴上的 `GantryFdbk` 为 负载(主轴) − 负载(偏摆轴)，单位为负载计数。其速度环使用两个电机编码器之差乘以主轴的 `DualLoopFact`，因此偏摆速度环同样以负载计数运行。偏摆轴上的 `GantryAuxFdbk` 和 `GantryAuxVel` 报告电机编码器之差及其导数。
- **接入时的偏摆** — [GantryMode](GantryMode.md) 为 0 时偏摆参考为 0，保持接入时负载端已有的偏斜。`GantryMode` 为 1 时偏摆反馈为负载之差加偏摆轴的 [GantryOffset](../02-gantry-kinematic-feedback/GantryOffset.md)，偏摆参考从该值开始。`GantryMode` 为 2 时偏摆参考从 0 开始，横梁对正到 负载(主轴) − 负载(偏摆轴) = −偏摆轴 `GantryOffset`。如需绝对对正，请先对两个负载编码器回零。
- **误差边界** — 电机编码器接主输入时，偏摆轴的跟随误差和速度误差边界与主轴一样，按主轴的 `DualLoopFact` 缩放。负载编码器接主输入时不做任何缩放。

## 示例

```text
AGantryDLoopOn=1     ; 将线性龙门环路闭合至负载反馈（双环）
AGantryDLoopOn=2     ; 线性和偏摆环路都闭合至两个负载编码器（AGM800）
AGantryDLoopOn=0     ; 将线性环路闭合至电机编码器（单环）
AGantryDLoopOn       ; 读取已配置的模式
```

### 边界情况

- **电机使能或运动中写入**——被拒绝（`NOMOTN`、`NOMTRON`）。请在启用任一龙门成员之前配置双环模式。
- **超出范围**——`0`–`2` 之外的值将被拒绝。
- **不支持模式 2 的产品**——写入 `2` 返回错误 `242`。模式 2 仅适用于 AGM800，Orbit 版本不支持。
- **模式 2 与 [DualEncSwapOn](../../11-control-tuning/02-dual-loop-control/DualEncSwapOn.md)**——`DualEncSwapOn` 已设置时写入 `2` 返回错误 `237`。模式 2 不切换到单环；之后再设置的 `DualEncSwapOn` 在模式 2 下被忽略。
- **模式 2 未设置偏摆轴的 `GantryFdbkSrc`**——偏摆环读取偏摆轴指针所选的变量；请在启用龙门前将其设为第二个负载编码器。
- **[DualLoopOn](../../11-control-tuning/02-dual-loop-control/DualLoopOn.md)**——模式 1 不允许非零的 `DualLoopOn`：`DualLoopOn` 已设置时写入 `GantryDLoopOn` = 1 返回错误 `303`，`GantryDLoopOn` = 1 时设置 `DualLoopOn` 返回错误 `310`。模式 2 允许 `DualLoopOn` = 1（负载编码器接主输入）；`DualLoopOn` = 2 仍被拒绝。
- **设置在错误轴上**——引擎在**主轴**（与 [GantryOn](GantryOn.md) 设置在同一轴）上读取 `GantryDLoopOn`。在偏摆轴或非龙门轴上的写入虽被接受，但不会被查询。
- **`GantryDLoopOn = 1` 而无有效的 [GantryFdbkSrc](../02-gantry-kinematic-feedback/GantryFdbkSrc.md)**——负载反馈指针回落至零，线性环路无实时参考；请在启用龙门之前配置 `GantryFdbkSrc`。
- **模式 0 和 1 的偏摆环路**——差模（偏摆）环路在电机编码器上运行；只有模式 2 将其移至负载编码器。
- **保存**——可保存至闪存；启动时重新加载。
- **平台**——适用于独立式和 Central-i v5 控制器上配置为龙门运行的轴。v4 不支持双环龙门。

## 另请参阅

- [GantryOn](GantryOn.md) — 启用龙门 MIMO 控制
- [GantryFdbkSrc](../02-gantry-kinematic-feedback/GantryFdbkSrc.md) — 当本参数为 1 或 2 时使用的负载反馈源
- [GantryAuxFdbk](../02-gantry-kinematic-feedback/GantryAuxFdbk.md) / [GantryAuxVel](../02-gantry-kinematic-feedback/GantryAuxVel.md) — 双环模式下的辅助（电机编码器）反馈和速度
- [GantryYawRef](GantryYawRef.md) — 偏摆校正参考值
- [GantryPosGain](../03-gantry-tuning/GantryPosGain.md) — 偏摆位置环增益

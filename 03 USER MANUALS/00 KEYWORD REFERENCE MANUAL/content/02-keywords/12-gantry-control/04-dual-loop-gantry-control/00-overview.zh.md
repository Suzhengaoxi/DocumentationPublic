# 双环龙门控制

在双环龙门控制中，控制器通过独立的负载端反馈（而非两台主电机的编码器）来闭合线性位置环。负载反馈由 [GantryFdbkSrc](../02-gantry-kinematic-feedback/GantryFdbkSrc.md) 指针选择，两台主电机的编码器则用于内部速度环和偏摆（差模）环。

![双环龙门反馈结构：线性环使用负载反馈，内部速度环和偏摆环使用电机编码器](gantry-dual-loop.svg)

下表中，[GantryFdbkSrc](../02-gantry-kinematic-feedback/GantryFdbkSrc.md) 所选的反馈记为"编码器 C"。该表比较了三种控制结构下各反馈和速度项的来源。

| 反馈关键字 | 默认控制 | 双环控制 | 伪双环控制 |
|---|---|---|---|
| 龙门反馈（GantryFdbk）<br>如适用 | 来自 2 个主编码器<br>单位：主编码器计数 | 来自编码器 C<br>单位：编码器 C 计数 | 来自 2 个主编码器<br>单位：编码器 C 计数 |
| 龙门辅助反馈（GantryAuxFdbk）<br>如适用 | - | 来自 2 个主编码器<br>单位：主编码器计数 | 来自 2 个主编码器<br>单位：主编码器计数 |
| 速度（GantryVel） | Pos 的导数<br>单位：主编码器计数 / s | 若 DualLoopFact ≥ 65536，<br>GantryAuxFdbk * (DualLoopFact / 65536) 的导数<br>单位：编码器 C 计数 / s<br>若 DualLoopFact < 65536，<br>GantryAuxFdbk 的导数<br>单位：主编码器计数 / s | 若 DualLoopFact ≥ 65536，<br>GantryAuxFdbk * (DualLoopFact / 65536) 的导数<br>单位：编码器 C 计数 / s<br>若 DualLoopFact < 65536，<br>GantryAuxFdbk 的导数<br>单位：主编码器计数 / s |
| 辅助速度（GantryAuxVel） | - | GantryAuxFdbk 的导数<br>单位：主编码器计数 / s | GantryAuxFdbk 的导数<br>单位：主编码器计数 / s |

## 两个负载编码器

[GantryDLoopOn](../01-general-variables/GantryDLoopOn.md) = 2（AGM800）时，龙门两侧各有一个负载编码器，分别由主轴和偏摆轴的 [GantryFdbkSrc](../02-gantry-kinematic-feedback/GantryFdbkSrc.md) 选择（下文记为"编码器 C"和"编码器 D"，分辨率相同）。主轴的各项来源与双环控制相同，只是 GantryFdbk 为 C 与 D 的平均值。偏摆轴的来源如下。

| 偏摆轴关键字 | 两个负载编码器（GantryDLoopOn = 2） |
|---|---|
| 龙门反馈（GantryFdbk） | C − D，加上取决于 GantryMode 的偏移<br>单位：编码器 C 计数 |
| 龙门辅助反馈（GantryAuxFdbk） | 2 个主编码器之差<br>单位：主编码器计数 |
| 速度（GantryVel） | GantryAuxFdbk * (主轴 DualLoopFact / 65536) 的导数<br>单位：编码器 C 计数 / s |
| 辅助速度（GantryAuxVel） | GantryAuxFdbk 的导数<br>单位：主编码器计数 / s |

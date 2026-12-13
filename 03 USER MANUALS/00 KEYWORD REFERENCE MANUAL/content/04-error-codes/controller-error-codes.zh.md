# 控制器错误代码

*错误代码*

控制器运行期间，可能发生导致轴禁用的故障。错误代码被赋值至 [ConFlt](../02-keywords/07-status-and-faults/ConFlt.md) 并记录于 ErrLog。

以下为控制器错误代码及其说明列表。

代码 0 表示无故障。

<!-- BEGIN generated error-code table; do not edit -->

| 错误代码 | 说明 |
|---|---|
| 1001 | 检测到中止信号 |
| 1002 | 电机相线与地短路 |
| 1003 | 编码器错误（断开连接或其他错误） |
| 1004 | 没收到FPGA看门狗程序 |
| 1005 | PWM死区时间太短 |
| 1006 | 霍尔输入断开连接 |
| 1007 | 电机堵转 |
| 1008 | 母线电压过高 |
| 1009 | 母线电压过低 |
| 1010 | 逻辑电压过高 |
| 1011 | 逻辑电压过低 |
| 1012 | 母线电流过高 |
| 1013 | A相电流过高 |
| 1014 | B相电流过高 |
| 1015 | C相电流过高 |
| 1016 | 电机电流过高 |
| 1017 | 驱动器功率超过限制 |
| 1018 | IPM温度过高 |
| 1019 | 速度过高 |
| 1020 | 位置误差超过限制 |
| 1021 | 速度误差超过限制 |
| 1022 | CPU温度过高 |
| 1023 | 母线电压过高 - 超过绝对限制值 |
| 1024 | STO1被激活 |
| 1025 | 在A轴电机上检测到电流过流 |
| 1026 | 辅助编码器错误（断开连接或其他错误） |
| 1027 | IPM故障 |
| 1028 | 不支持选定的编码器类型 |
| 1029 | 不支持选定的辅助编码器类型 |
| 1030 | ECAM主轴变量在1个采样周期内的变化超过1个ECAM循环 |
| 1031 | FIFO到达的运动程序段导致加速度过低：低于1/Ts |
| 1032 | 主编码器模量不能与输入整形功能同时使用 |
| 1033 | 在BIT上电时检测到故障。请使用BITFault读取其代码 |
| 1034 | STO2被激活或内部放大器电源故障 |
| 1035 | 用于控制的交流输入电源被切断 |
| 1036 | 在B轴电机上检测到电流过流 |
| 1037 | 内置线性放大器检测到连续电流过高 |
| 1038 | 内置线性放大器检测到电压过高 |
| 1039 | AAmpType和BAmpType取值冲突。不能一个为线性、另一个为PWM |
| 1040 | 电机温度过高 |
| 1041 | 意外错误代码。请咨询Agito客服 |
| 1042 | 放大器5v隔离电路故障 |
| 1043 | CI通讯断开连接 |
| 1044 | 电机电流超过I2T |
| 1045 | 力误差超过限制 |
| 1046 | 力控制：未定义模拟量力反馈 |
| 1047 | 编码器或I/O的某个5v输出引脚触发了限流保护。检查您的硬件连接！ |
| 1048 | 其他参与轴的电机下使能 |
| 1049 | 全闭环两路编码器速度反馈相差太大 |
| 1050 | 外部故障输入（例如：来自外部驱动器）被激活 |
| 1051 | 内部继电器仍处于断开状态。在使能电机之前，请尝试在通电后等待更多时间 |
| 1052 | STO2被激活 |
| 1053 | AmpType的值不允许用于本产品 |
| 1054 | 交流电源输入其中至少一相被切断 |
| 1055 | 开环位置误差超过限制 |
| 1056 | 开环速度误差超过限制 |
| 1057 | 开环力误差超过限制 |
| 1058 | 在10.5v电源（8v阈值）上检测到电压不足 |
| 1059 | 在C轴电机上检测到电流过流 |
| 1060 | 产品温度（BoardTemp）过高 |
| 1061 | 其他龙门参与轴电机下使能 |
| 1062 | 外部请求的受控停止故障：电机已停止并且下使能 |
| 1063 | 其他矢量运动参与轴的电机下使能 |
| 1064 | **已停用**：编码器正弦/余弦信号读数错误 |
| 1065 | 失速检测已激活，电机正在下使能 |
| 1066 | 虚拟编码器超过每个中断允许的最大脉冲数 |
| 1067 | 系统检测到异常/碰撞 |
| 1068 | 绝对编码器错误位被置位，可能是装配的编码器读头出现问题，或者需要检查编码器刻度 |
| 1069 | 绝对编码器的CRC在超过 EncAbsErrTime 所设定的时间阈值后依然出错，可能是噪声水平过高 |
| 1070 | 无法检测到绝对编码器，似乎已经断开连接 |
| 1071 | 检测到不稳定的电流环 |
| 1072 | 检测到高噪声 / 高抖动 |
| 1073 | 检测到碰撞：负载估计器异常值 \|AnomOut\| 超过 AnomThrld，电机已下使能 |
| 1074 | 伺服使能被拒绝：AnomDetectEn=1，但负载估计器所需的参数无效。EncRes 必须大于 1，且以下参数必须大于 0：旋转电机的 MotTorqConst 和 MotorJ，直线无刷电机的 MotForceConst、MotorMass 和 MagneticPitch，音圈电机的 MotForceConst 和 MotorMass。 |
| 1075 | 龙门开启期间与另一台驱动器的龙门链路丢失（无心跳）。请检查龙门电缆和另一台驱动器 |
| 1080 | 未检测到相位 |
| 1081 | CPU后台循环看门狗超时 |
| 1082 | 外部放大器故障（例如：Varedan欠压） |
| 1300 | **保留**：用户1：齿轮跟踪误差过高 |
| 1301 | **保留**：A相电流过高，由FPGA检测到 |
| 1302 | **保留**：B相电流过高，由FPGA检测到 |
| 1303 | **保留**：C相电流过高，由FPGA检测到 |
| 1304 | **保留**：Allegro故障输出被激活 |
| 1305 | **保留**：FPGA关闭了28v |

<!-- END generated error-code table -->

## 常见保护的跳闸条件

每种禁用轴的保护均有与客户关键字相关联的定义跳闸条件。某些故障在单个采样越限时立即触发；另一些故障则需在消抖期间（以控制器采样数计）持续满足条件后才会触发。下表汇总了最常见的故障码；表中列出的限值名称为可调节的已记录关键字。

| 故障码 | 跳闸条件 | 消抖 |
|---|---|---|
| 1003 | 硬件报告主编码器断开或错误 | 立即（硬件） |
| 1007 | 速度持续低于/等于 [StuckVel](../02-keywords/06-protections/03-motion/motor-stuck-protection/StuckVel.md) 且电机电流持续高于/等于 [StuckCurr](../02-keywords/06-protections/03-motion/motor-stuck-protection/StuckCurr.md) | 持续 [StuckTime](../02-keywords/06-protections/03-motion/motor-stuck-protection/StuckTime.md) 个采样 |
| 1008 | 母线电压超过 [MaxVBus](../02-keywords/06-protections/02-current-and-voltage/MaxVBus.md) | 持续 [MaxVBusTime](../02-keywords/06-protections/02-current-and-voltage/MaxVBusTime.md) 个采样 |
| 1009 | 母线电压低于/等于 [MinVBus](../02-keywords/06-protections/02-current-and-voltage/MinVBus.md) | 立即（单个采样） |
| 1013–1016 | 相电流或电机电流超过过流限值 | 持续 4 个连续采样 |
| 1018 | 功率级温度超过 [MaxPwrTemp](../02-keywords/06-protections/07-board-temperature/MaxPwrTemp.md) | 单个采样 |
| 1019 | 速度反馈幅值超过 1.25 × [MaxVel](../02-keywords/06-protections/03-motion/general-maximum-limits/MaxVel.md) | 单个采样 |
| 1020 | 位置误差幅值超过 [MaxPosErr](../02-keywords/06-protections/03-motion/general-maximum-limits/MaxPosErr.md)（开环变体 `1055`） | 单个采样 |
| 1021 | 速度误差幅值超过 [MaxVelErr](../02-keywords/06-protections/03-motion/general-maximum-limits/MaxVelErr.md)（开环变体 `1056`） | 单个采样 |
| 1023 | 母线电压超过绝对限值 [MaxVBusAbs](../02-keywords/06-protections/02-current-and-voltage/MaxVBusAbs.md) | 立即（无消抖） |
| 1040 | 电机温度超过 [MaxMotorTemp](../02-keywords/06-protections/05-motor-temperature/MaxMotorTemp.md)；仅在使用电机温度传感器时有效（[MotorTempUsed](../02-keywords/06-protections/05-motor-temperature/MotorTempUsed.md) ≠ 0） | 单个采样 |
| 1049 | 双环速度差超过 [DualStuckVel](../02-keywords/06-protections/03-motion/dual-loop-stuck-protection/DualStuckVel.md) | 持续 [DualStuckTime](../02-keywords/06-protections/03-motion/dual-loop-stuck-protection/DualStuckTime.md) 个采样 |
| 1060 | 产品温度（[BoardTemp](../02-keywords/06-protections/07-board-temperature/BoardTemp.md)）超过固定内部限值（不可调节） | 单个采样 |

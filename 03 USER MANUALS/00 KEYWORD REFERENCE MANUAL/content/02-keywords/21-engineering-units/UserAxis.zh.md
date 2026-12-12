---
keyword: UserAxis
summary: 轴或 Central-i 主站端口的可选显示名称。
can_code: 967
availability:
- controller
- ci-master
attributes:
  access: rw
  scope: axis
  flash: true
  type: array
  array_size: 17
  data_type: int32
  ok_in_motion: true
  ok_motor_on: true
  units: none
  range:
  - 0
  - 65535
  default: 0
  scaling: 1.0
  implemented: final
overrides: {}
last_updated: '2026-12-01'
doc_revision: '2026.12'
language: zh-CN
---
# UserAxis

如果固件的 About 数据中列出了 `UserAxis`，就可以为每个轴单独保存显示名称。在 Central-i 主站上，名称属于主站的本地端口。发送命令时仍使用轴字母。

## 设置名称

在支持用户轴名称的 PC Suite 版本中，选择目标轴，打开 **Config / User Units**，输入轴名称，然后点击 **Apply All**。点击 **Save to Flash** 后，重启控制器仍会保留名称。要清除名称，请清空输入框，再应用并保存。

## 存储格式

索引 `[1]` 至 `[16]` 各存储一个 UTF-16 码元，取值范围为 0 至 65535。第一个零值表示名称结束。如果名称占满全部 16 个码元，则无需结束符。以代理对编码的字符占用两个码元。索引 0 为保留位置。

例如，依次存入 88、45、49、0 表示 **X-1**，依次存入 20013、36724、0 表示**中轴**。`[1]` 为 0 表示该轴尚未命名。加载引入此关键字之前保存的参数时，轴名称默认为空。

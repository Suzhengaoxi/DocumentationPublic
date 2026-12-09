---
keyword: SettleSamples
summary: Move time and per-window settle times of the last motion, in controller cycles.
availability:
- controller
- ci-master
can_code: 980
attributes:
  access: ro
  scope: axis
  flash: false
  type: array
  array_size: 11
  data_type: int32
  ok_in_motion: true
  ok_motor_on: true
  units: none
  range:
  - -1
  - 2147483647
  default: -1
  scaling: 1.0
  implemented: final
overrides: {}
last_updated: '2026-12-09'
doc_revision: '2026.12'
---
# SettleSamples

Move time and per-window settle times of the last motion, in controller cycles.

## Overview

`SettleSamples` reports when the axis entered settling windows A, B and C after the last motion. Values are controller cycles; `-1` means not measured. It does not affect [MotionSamples](MotionSamples.md).

| Index | Meaning |
|----|----|
| 1 | Move time (profiler time), copied from `MotionSamples[1]` when the motion ends |
| 2 / 4 / 6 | Window A / B / C: motion start until first entry into the window |
| 3 / 5 / 7 | Window A / B / C: motion end until first entry into the window |
| 8 / 9 / 10 | Window A / B / C: motion end until the latest entry that set the unlatched bit |

"Entry" is the cycle the error entered the window, not counting [SettleTime](SettleTime.md). `0` in index 3/5/7 means the error was already inside the window on the first cycle after the motion.

## How it works

Indexes 2–7 are written once per motion, when the window's latched bit in [SettleStat](SettleStat.md) is set, so:

$$
\text{SettleSamples}[2w] = \text{SettleSamples}[1] + \text{SettleSamples}[2w+1]
$$

Indexes 8–10 are rewritten each time the unlatched bit is set again. If the error never left the window they equal 3/5/7.

All entries are set to `-1` when a motion starts and when the motor is switched off. A window that was never entered keeps `-1`. Motor on without a motion fills nothing.

## Examples

```text
ASettleSamples[3]   ; settle time into window A
ASettleSamples[10]  ; latest re-entry into window C
```

### Edge cases

- **Read-only.**
- **Current/force control:** windows are not judged; the last values are kept until the next motion or motor off.
- **Counter limit:** values stop at 2,000,000,000 cycles.

## See also

- [SettleStat](SettleStat.md), [SettleTol](SettleTol.md), [SettleTime](SettleTime.md)
- [MotionSamples](MotionSamples.md) — move/settle times for `InTargetStat`, unchanged

---
summary: Selects the dual-loop gantry control mode (one or two load encoders).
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
---
# GantryDLoopOn

Selects the dual-loop gantry control mode (one or two load encoders).

## Overview

`GantryDLoopOn` selects whether the gantry closes its position loops on the two motor encoders or on load-side feedback:

| Value | Mode | Linear position loop closes on |
|:-----:|------|-------------------------------|
| 0 | Single-loop gantry (default) | The common-mode (mean) of the two motor encoders. |
| 1 | Dual-loop gantry, one load encoder | The feedback selected by [GantryFdbkSrc](../02-gantry-kinematic-feedback/GantryFdbkSrc.md) (typically a direct load measurement), with the two motor encoders kept as the auxiliary/velocity feedback. |
| 2 | Dual-loop gantry, two load encoders (AGM800 only) | The mean of the master's and the yaw axis's [GantryFdbkSrc](../02-gantry-kinematic-feedback/GantryFdbkSrc.md). The yaw loop also closes on the load side, on their difference. |

It is set per axis, saved to flash, and can be changed only with the motor off and not in motion (configure it before turning the motors on and enabling [GantryOn](GantryOn.md)). In modes 0 and 1 the **yaw** (differential) loop runs from the two motor encoders, so mode 1 only changes how the *linear* position is measured. Mode 2 is for a gantry with a load encoder on each side: both the linear and the yaw position loops close on the load encoders, and both velocity loops stay on the motor encoders.

This is the gantry counterpart of the single-axis dual-loop feature: the linear loop is closed on the load while the motor encoders stabilise the inner loop and measure yaw. The dual-loop scaling between load units and motor units uses the same dual-loop factor as single-axis dual loop.

## How it works

In single-loop mode the controller forms the common-mode position from the two motor encoders (the mean), so [GantryFdbk](../02-gantry-kinematic-feedback/GantryFdbk.md) on the master axis is the position the linear loop follows. In dual-loop mode the controller instead uses the load feedback selected by [GantryFdbkSrc](../02-gantry-kinematic-feedback/GantryFdbkSrc.md) for the linear loop and reports the motor-encoder mean as the auxiliary feedback [GantryAuxFdbk](../02-gantry-kinematic-feedback/GantryAuxFdbk.md); the velocity loop runs on the auxiliary (motor-encoder) velocity [GantryAuxVel](../02-gantry-kinematic-feedback/GantryAuxVel.md), scaled by the dual-loop factor. The controller also adjusts the internal position-limit and following-error bounds by the dual-loop factor, and captures an offset at engagement so the reported linear position does not step. See the [dual-loop gantry control overview](../04-dual-loop-gantry-control/00-overview.md) for the full per-mode feedback and velocity sourcing table.

### Two load encoders (mode 2)

Each foot has a motor encoder and a load encoder on its own drive. Two wirings are supported; use the same one on both axes:

| Wiring | DualLoopOn (both axes) | GantryFdbkSrc (master / yaw) | Commutation |
|---|---|---|---|
| Load encoder on the **main** input, motor encoder on aux (needed for an absolute load encoder where the aux input reads incremental only) | 1 | `APos` / `BPos` | aux (motor) encoder |
| Motor encoder on main, load encoder on aux | 0 | `AAuxPos` / `BAuxPos` | main (motor) encoder |

Set [DualLoopFact](../../11-control-tuning/02-dual-loop-control/DualLoopFact.md) to the load counts per motor count, on both axes; both load encoders must have the same resolution. With the load encoders on the main inputs each axis runs its own dual loop while gantry is off, positions, limits and error bounds are in load counts throughout, and gantry engagement keeps the master's position reference as it is, so the linear feedback is the absolute mean of the two load encoders. With the motor encoders on main, engagement converts the master's reference, limits and error bounds from motor to load counts by `DualLoopFact`, as in mode 1.

- **Linear** — [GantryFdbk](../02-gantry-kinematic-feedback/GantryFdbk.md) on the master is the mean of the two load encoders, offset at engagement so it does not step. The velocity loop is the same as in mode 1.
- **Yaw** — `GantryFdbk` on the yaw axis is load(master) − load(yaw), in load counts. Its velocity loop uses the difference of the two motor encoders scaled by the master's `DualLoopFact`, so the yaw velocity loop also runs in load counts. `GantryAuxFdbk` and `GantryAuxVel` on the yaw axis report the motor-encoder difference and its derivative.
- **Yaw at engagement** — with [GantryMode](GantryMode.md) 0 the yaw reference is 0 and the load skew present at engagement is held. With `GantryMode` 1 the yaw feedback is the load difference plus the yaw axis's [GantryOffset](../02-gantry-kinematic-feedback/GantryOffset.md) and the yaw reference starts at that value. With `GantryMode` 2 the yaw reference starts at 0, so the beam aligns until load(master) − load(yaw) = −`GantryOffset` of the yaw axis. Home both load encoders first if the alignment must be absolute.
- **Error bounds** — with the motor encoders on main, the yaw axis's following-error and velocity-error bounds are scaled by the master's `DualLoopFact`, as the master's are. With the load encoders on main nothing is scaled.

## Examples

```text
AGantryDLoopOn=1     ; close the linear gantry loop on the load feedback (dual-loop)
AGantryDLoopOn=2     ; close the linear and yaw loops on two load encoders (AGM800)
AGantryDLoopOn=0     ; close the linear loop on the motor encoders (single-loop)
AGantryDLoopOn       ; read the configured mode
```

### Edge cases

- **Motor on / in motion at write** — rejected (`NOMOTN`, `NOMTRON`). Configure the dual-loop mode before enabling either gantry member.
- **Out of range** — values outside `0`–`2` are rejected.
- **Mode 2 on a product without it** — rejected with error `242`. Mode 2 is available on AGM800 only, and not on the Orbit build.
- **Mode 2 with [DualEncSwapOn](../../11-control-tuning/02-dual-loop-control/DualEncSwapOn.md)** — writing `2` while `DualEncSwapOn` is set is rejected with error `237`. Mode 2 has no switch-over to single loop; a `DualEncSwapOn` set later is ignored in mode 2.
- **Mode 2 without the yaw axis's `GantryFdbkSrc`** — the yaw loop reads whatever the yaw axis's pointer selects; set it to the second load encoder before enabling gantry.
- **[DualLoopOn](../../11-control-tuning/02-dual-loop-control/DualLoopOn.md)** — modes 1 and 0 refuse a nonzero `DualLoopOn`: writing `GantryDLoopOn` = 1 while it is set gives error `303`, and setting it while `GantryDLoopOn` = 1 gives error `310`. Mode 2 accepts `DualLoopOn` = 1 (load encoders on main); `DualLoopOn` = 2 is still refused.
- **Set on wrong axis** — the engine reads `GantryDLoopOn` on the **master** axis (the same axis where [GantryOn](GantryOn.md) is set). Writes on a yaw or non-gantry axis are accepted but never consulted.
- **`GantryDLoopOn = 1` without a valid [GantryFdbkSrc](../02-gantry-kinematic-feedback/GantryFdbkSrc.md)** — the load-feedback pointer falls back to zero and the linear loop has no live reference; configure `GantryFdbkSrc` before enabling gantry.
- **Yaw loop in modes 0 and 1** — the differential (yaw) loop runs on the motor encoders; only mode 2 moves it to the load encoders.
- **Save** — flash-saveable; reloaded at boot.
- **Platform** — Standalone and Central-i v5 on axes configured for gantry operation. There is no dual-loop gantry on v4.

## See also

- [GantryOn](GantryOn.md) — enables gantry MIMO control
- [GantryFdbkSrc](../02-gantry-kinematic-feedback/GantryFdbkSrc.md) — load feedback source used when this is 1 or 2
- [GantryAuxFdbk](../02-gantry-kinematic-feedback/GantryAuxFdbk.md) / [GantryAuxVel](../02-gantry-kinematic-feedback/GantryAuxVel.md) — auxiliary (motor-encoder) feedback and velocity in dual-loop mode
- [GantryYawRef](GantryYawRef.md) — yaw correction reference
- [GantryPosGain](../03-gantry-tuning/GantryPosGain.md) — yaw position-loop gain

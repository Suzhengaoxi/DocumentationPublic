# Dual-loop gantry control

In dual-loop gantry control the controller closes the linear position loop on a separate load-side feedback rather than on the two main motor encoders. The load feedback is selected by the [GantryFdbkSrc](../02-gantry-kinematic-feedback/GantryFdbkSrc.md) pointer, while the two main motor encoders are kept for the inner velocity loop and the yaw (differential) loop.

![Dual-loop gantry feedback arrangement: load feedback for the linear loop, motor encoders for the inner velocity and yaw loops](gantry-dual-loop.svg)

In the table below the feedback selected by [GantryFdbkSrc](../02-gantry-kinematic-feedback/GantryFdbkSrc.md) is denoted "encoder C". The table compares how each feedback and velocity term is sourced under the three control structures.

| Feedback keywords | Default control | Dual-loop control | Pseudo dual-loop control |
|---|---|---|---|
| Gantry feedback (GantryFdbk) <br>If applicable | From 2 main encoders <br>Unit: Main encoder count | From encoder C <br>Unit: Encoder C count | From 2 main encoders <br>Unit: Encoder C count |
| Gantry auxiliary feedback (GantryAuxFdbk) <br>If applicable | - | From 2 main encoders <br>Unit: Main encoder count | From 2 main encoders <br>Unit: Main encoder count |
| Velocity (GantryVel) | Derivative of Pos <br>Unit: Main encoder count / s | If DualLoopFact ≥ 65536, <br>Derivative of GantryAuxFdbk * (DualLoopFact / 65536) <br>Unit: Encoder C count / s <br>If DualLoopFact < 65536, <br>Derivative of GantryAuxFdbk <br>Unit: Main encoder count / s | If DualLoopFact ≥ 65536, <br>Derivative of GantryAuxFdbk * (DualLoopFact / 65536) <br>Unit: Encoder C count / s <br>If DualLoopFact < 65536, <br>Derivative of GantryAuxFdbk <br>Unit: Main encoder count / s |
| Auxiliary velocity (GantryAuxVel) | - | Derivative of GantryAuxFdbk <br>Unit: Main encoder count / s | Derivative of GantryAuxFdbk <br>Unit: Main encoder count / s |

## Two load encoders

With [GantryDLoopOn](../01-general-variables/GantryDLoopOn.md) = 2 (AGM800) each side of the gantry has its own load encoder, selected by the master's and the yaw axis's [GantryFdbkSrc](../02-gantry-kinematic-feedback/GantryFdbkSrc.md) ("encoder C" and "encoder D" below, same resolution). The master axis is sourced as in dual-loop control, except that GantryFdbk is the mean of C and D. The yaw axis is sourced as follows.

| Yaw-axis keywords | Two load encoders (GantryDLoopOn = 2) |
|---|---|
| Gantry feedback (GantryFdbk) | C − D, plus an offset that depends on GantryMode <br>Unit: Encoder C count |
| Gantry auxiliary feedback (GantryAuxFdbk) | Difference of the 2 main encoders <br>Unit: Main encoder count |
| Velocity (GantryVel) | Derivative of GantryAuxFdbk * (master's DualLoopFact / 65536) <br>Unit: Encoder C count / s |
| Auxiliary velocity (GantryAuxVel) | Derivative of GantryAuxFdbk <br>Unit: Main encoder count / s |

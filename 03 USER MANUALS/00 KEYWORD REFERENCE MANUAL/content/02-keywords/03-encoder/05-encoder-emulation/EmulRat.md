---
keyword: EmulRat
summary: Ratio between feedback encoder counts and the quadrature pulses emitted on the emulation output.
availability:
- controller
- ci-master
can_code: 69
attributes:
  access: rw
  scope: axis
  flash: true
  type: scalar
  array_size: 1
  data_type: int32
  ok_in_motion: true
  ok_motor_on: true
  units: none
  range:
  - -65536
  - 65536
  default: 0
  scaling: 1.0
  implemented: final
overrides: {}
last_updated: '2026-12-13'
doc_revision: '2026.12'
---
# EmulRat

Ratio between feedback encoder counts and the quadrature pulses emitted on the emulation output.

## Overview

`EmulRat` sets the divide ratio between the feedback encoder counts and the A/B quadrature pulses emitted on the encoder emulation interface. It lets the emulated output match the resolution a downstream device expects, and its sign selects the count direction of the emulated signal. It works together with [EmulFilter](EmulFilter.md) (output filtering) and [EmulIndexType](EmulIndexType.md) (index pulse type), and relates to the feedback resolution set by [EncRes](../01-general-settings/EncRes.md). It is an axis-scope parameter saved to flash and can be changed while the motor is on or in motion. The range is -65536 to 65536.

## How it works

`EmulRat` is applied by the emulation hardware. Writing the keyword programs the per-axis emulation factor and the A/B phase order:

| `EmulRat` | Emulation factor | A/B phase (direction) |
|---|---|---|
| > 0 | `EmulRat − 1` | normal |
| 0 | `0` (behaves like a factor of 1) | normal |
| < 0 | `−EmulRat − 1` | inverted (A and B swapped) |

The hardware emits one quadrature edge per (factor + 1) internal counts, so a positive `EmulRat = N` divides the feedback by `N`. A value of 0 collapses to the same behaviour as `EmulRat = 1` (factor 0 — pass-through). A negative value uses the magnitude as the divide ratio while inverting the A/B phase, which reverses the apparent count direction at the downstream device.

On older hardware revisions the emulation output also has to be muxed onto the differential output pins (selecting emulation vs. plain differential outputs); on current revisions the output mux is configured per axis as part of the same write. On those older revisions `EmulRat = 0` is a special case: instead of emitting a pass-through emulated signal it switches the pins back to the plain differential outputs (emulation off). On current revisions `EmulRat = 0` keeps emulation enabled with factor-1 (pass-through) behaviour as shown above.

![Encoder emulation A/B/Z waveforms: with EmulRat = 4 the hardware emits one A/B quadrature edge for every 4 feedback counts, so the downstream device sees one-quarter the feedback resolution](emul-rat-waveform.svg)

**Worked example.** With a rotary motor at [EncRes](../01-general-settings/EncRes.md) = 10000 counts/revolution and `EmulRat = 4`, the emulated output emits one A/B quadrature edge for every 4 feedback counts. Per revolution that is `10000 / 4 = 2500` A/B edges (≈ 625 full A/B cycles). Setting `EmulRat = -4` keeps the same 1:4 ratio but swaps A/B, so the downstream device counts in the opposite direction.

## Central-i encoder emulation

On an AGM800 or AGM800-EC master (firmware with [Firmware-Main #2354](https://github.com/akribis-agito/Firmware-Main/issues/2354)), `EmulRat` also drives encoder emulation on a connected Central-i remote. This applies only when the remote reports the capability: FEATURES word 4 bit 0, read as bit 0 of [CIIdentity](../../01-system/05-central-i/CIIdentity.md)`[28]`, which AGA155 FPGA images set from [FPGA-main #871](https://github.com/akribis-agito/FPGA-main/pull/871). Other remotes are unchanged, and the master writes nothing to them.

- **Settings.** The master sends `EmulRat` and [VEncOn](../06-virtual-encoder/VEncOn.md) together as one setting. It applies them when you write either keyword, and again on every connect and reconnect.
  - The divisor is `|EmulRat|`, with 0 treated as 1.
  - With `VEncOn = 0`, the remote re-emits its physical main encoder as A quad B, divided by that divisor. A negative value exchanges A and B.
  - With `VEncOn = 1`, the virtual encoder pair is never exchanged, whatever the sign of `EmulRat`.
  - While an [EventLoad](../../18-event-generation/EventLoad.md) run holds the remote's outputs, a write of either keyword is accepted but takes effect only when the run ends.
- **Outputs.** The emulated A and B are the remote's [DOutSelect](../../05-inputs-outputs/05-digital-outputs/DOutSelect.md) selectors 8 (A) and 9 (B), so you can route them to any output.
  - There is no emulated index (Z) output.
  - [EmulFilter](EmulFilter.md) and [EmulIndexType](EmulIndexType.md) do not apply on Central-i.
- **VEncOn = 1.** Selectors 8/9 carry the virtual encoder, as before.
- **Default.** With the default `VEncOn = 0`, selectors 8/9 emulate the main encoder after connect (`EmulRat = 0` is 1:1). Set `VEncOn = 1` to keep the virtual encoder on them.
- **Source.** The remote's main encoder must be incremental A quad B ([EncType](../01-general-settings/EncType-AuxEncType.md) `1` with [EncSubType](../01-general-settings/EncSubType-AuxEncSubType.md) `0`).
  - With any other encoder type the setting is still applied and no error is logged, but the remote holds A and B low.
  - When `EncType` selects A quad B, the master reapplies the setting and the outputs start, with no further write.
  - The order in which `EncType` and `EmulRat`/`VEncOn` are written does not matter.
- **Link loss.** A link loss while emulating holds A and B low until the master reapplies the setting on reconnect.
- **Route changes.** For any change that involves emulation (`VEncOn = 0` before or after it), and for the first apply after a connect, the master briefly unassigns outputs routed to 8/9. It restores them once the remote confirms the new setting.
- **Errors.** If the remote does not confirm a setting you wrote, the master logs error 151 in [ErrLog](../../07-status-and-faults/ErrLog.md). When the change involved emulation, outputs routed to 8/9 stay unassigned, and [DOutSelect](../../05-inputs-outputs/05-digital-outputs/DOutSelect.md) writes made meanwhile apply 8/9 as unassigned. The keyword write itself is still accepted and the value is stored. A failed apply logs nothing when no user write triggered it, such as on connect. It is retried on the next connect, or on the next write of `EmulRat`, `VEncOn` or the main encoder configuration.

## Examples

```text
AEmulRat=4           ; one quadrature step per 4 feedback counts, normal direction
AEmulRat=-4          ; same 1:4 ratio, reversed emulated direction
AEmulRat=1           ; pass-through (one emulated step per feedback count)
AEmulRat             ; query the configured ratio
```

## See also

- [EmulFilter](EmulFilter.md) — filter applied to the emulated output
- [EmulIndexType](EmulIndexType.md) — index pulse type on the emulated output
- [EncRes](../01-general-settings/EncRes.md) — feedback encoder resolution

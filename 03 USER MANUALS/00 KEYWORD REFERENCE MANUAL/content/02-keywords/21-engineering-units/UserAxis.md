---
keyword: UserAxis
summary: Optional display name for an axis or a Central-i master port.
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
---
# UserAxis

On firmware whose About data lists `UserAxis`, each axis can store its own display name. On a Central-i master, the name belongs to the local port. Commands continue to use the axis letter.

## Setting a name

In a PC Suite version that supports User Axes, select the axis, open **Config / User Units**, enter the axis name and choose **Apply All**. Choose **Save to Flash** to keep it after a restart. To clear the name, empty the field, apply and save.

## Stored value

Elements `[1]` through `[16]` each hold one UTF-16 code unit from 0 to 65535. The first zero ends the name. A name that fills all 16 elements needs no terminator. A character encoded as a surrogate pair uses two elements. Index 0 is reserved.

For example, the stored values 88, 45, 49 and 0 represent **X-1**. The values 20013, 36724 and 0 represent **中轴**. A zero in element `[1]` means the axis has no name. This is also the default when loading saved parameters that predate the keyword.

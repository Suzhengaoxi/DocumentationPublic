# Controller error codes

*Error codes*

While controller is operating, it may encounter fault that disables the axis. The error code is assigned to [ConFlt](../02-keywords/07-status-and-faults/ConFlt.md) and recorded at ErrLog.

The following is the list of controller error codes and their descriptions.

Code 0 means no fault.

<!-- BEGIN generated error-code table; do not edit -->

| Error code | Descriptions |
|---|---|
| 1001 | Abort signal was detected |
| 1002 | Short from motor phase to ground |
| 1003 | Encoder error (disconnected or other errors) |
| 1004 | FPGA watchdog not received |
| 1005 | PWM dead time too short |
| 1006 | Hall input disconnected |
| 1007 | Motor is stuck |
| 1008 | Bus Voltage too high |
| 1009 | Bus Voltage too low |
| 1010 | Logic Voltage too high |
| 1011 | Logic Voltage too low |
| 1012 | Bus current too high |
| 1013 | Phase A current too high |
| 1014 | Phase B current too high |
| 1015 | Phase C current too high |
| 1016 | Motor current too high |
| 1017 | Driver power exceeds limit |
| 1018 | IPM temperature too high |
| 1019 | Velocity too high |
| 1020 | Position error exceeds limit |
| 1021 | Velocity error exceeds limit |
| 1022 | CPU temperature too high |
| 1023 | Bus Voltage too high - exceed absolute limitation |
| 1024 | STO1 activated |
| 1025 | Over current detected on motor A |
| 1026 | Auxiliary encoder error (disconnected or other errors) |
| 1027 | IPM fault |
| 1028 | The selected encoder type is currently not supported |
| 1029 | The selected auxiliary encoder type is currently not supported |
| 1030 | The ECAM master variables changed more than 1 ECAM cycle in 1 sample |
| 1031 | The FIFO reached a motion segment which results with a too small acceleration: below 1/Ts |
| 1032 | The main encoder modulus can't be used with input shaping feature |
| 1033 | Some fault was detected during power on BIT. Use BITFault to read its code |
| 1034 | STO2 activated or internal amp. power failure |
| 1035 | AC Power supply to the control was cut off |
| 1036 | Over current detected on motor B |
| 1037 | Over continuous current detected on built-in Linear Amplifier |
| 1038 | Over voltage detected by the built-in Linear Amplifier |
| 1039 | AAmpType and BAmpType have conflicting values. Can not be one Linear and one PWM |
| 1040 | Motor temperature too high |
| 1041 | Unexpected error code. Please consult Agito support |
| 1042 | Amplifier isolated 5v fault |
| 1043 | CI Communication was disconnected |
| 1044 | Motor current over I2T |
| 1045 | Force error exceeds limit |
| 1046 | Force control: analog force feedback not defined |
| 1047 | One of the 5v output pins for encoders or I/O activated the current limitation. Check your HW connections! |
| 1048 | Other member axis got motor off |
| 1049 | Dual Loop high difference between velocities |
| 1050 | External fault input (for example: of external drive) is activated |
| 1051 | Internal relay is still switched off. Try waiting more time after power on before enabling the motor |
| 1052 | STO2 activated |
| 1053 | AmpType value not allowed for this product |
| 1054 | At least one required phase of the AC Power inputs was cut off |
| 1055 | Position error exceeds limit in open-loop |
| 1056 | Velocity error exceeds limit in open-loop |
| 1057 | Force error exceeds limit in open-loop |
| 1058 | Undervoltage detected on 10.5v supply (8v threshold) |
| 1059 | Over current detected on motor C |
| 1060 | Product temperature (BoardTemp) too high |
| 1061 | Other gantry member axis got motor off |
| 1062 | External request to Fault with Controlled Stop: stop ended and motor was disabled |
| 1063 | Other vector member axis got motor off |
| 1064 | **RETIRED**: There is an error in the encoder sine/cosine reading |
| 1065 | Stall detection activated, motor is turning off |
| 1066 | Virtual encoder has exceeded the max number of possible pulses per interrupt |
| 1067 | Anomaly/collision detected in the system |
| 1068 | Abs Encoder Error bit is asserted, either the assembly encoder readhead is not good, or the encoder scale needs to be inspected |
| 1069 | Abs Encoder CRC has failed beyond a time threshold set by EncAbsErrTime. The noise level might be too high |
| 1070 | Abs Encoder could not be detected and looks like is disconnected |
| 1071 | Unstable current loop detected |
| 1072 | High noise/jitter detected |
| 1073 | Collision detected: the load estimator anomaly \|AnomOut\| exceeded AnomThrld, motor was turned off |
| 1074 | Motor-on refused: load estimator enabled (AnomDetectEn) but a required parameter is invalid. Requires EncRes > 1 and positive motor parameters: rotary MotTorqConst + MotorJ; linear MotForceConst + MotorMass + MagneticPitch; voice coil MotForceConst + MotorMass (AGM800, #1304) |
| 1075 | Gantry link to the other drive lost (no heartbeat) while the gantry was on. Check the gantry cable and the other drive |
| 1080 | No phasing is detected |
| 1081 | CPU background loop watchdog timeout |
| 1082 | External amplifier fault (e.g. Varedan undervoltage) |
| 1300 | **RESERVED**: User1: Gear tracking error too high |
| 1301 | **RESERVED**: Phase A current too high, detected by FPGA |
| 1302 | **RESERVED**: Phase B current too high, detected by FPGA |
| 1303 | **RESERVED**: Phase C current too high, detected by FPGA |
| 1304 | **RESERVED**: Allegro fault output was activated |
| 1305 | **RESERVED**: FPGA shut down the 28v |

<!-- END generated error-code table -->

## Trip conditions for the common protections

Each protection that disables an axis has a defined trip condition tied to a customer keyword. Some faults trip on a single sample that crosses the limit; others must hold the condition for a debounce period (counted in controller samples) before the fault is raised. The most frequently seen codes are summarised below; the limits named here are the documented keywords you adjust.

| Code | Trips when | Debounce |
|---|---|---|
| 1003 | The hardware reports the main encoder disconnected or in error | Immediate (hardware) |
| 1007 | Speed stays at/below [StuckVel](../02-keywords/06-protections/03-motion/motor-stuck-protection/StuckVel.md) while the motor current stays at/above [StuckCurr](../02-keywords/06-protections/03-motion/motor-stuck-protection/StuckCurr.md) | Held for [StuckTime](../02-keywords/06-protections/03-motion/motor-stuck-protection/StuckTime.md) samples |
| 1008 | Bus voltage exceeds [MaxVBus](../02-keywords/06-protections/02-current-and-voltage/MaxVBus.md) | Held for [MaxVBusTime](../02-keywords/06-protections/02-current-and-voltage/MaxVBusTime.md) samples |
| 1009 | Bus voltage at/below [MinVBus](../02-keywords/06-protections/02-current-and-voltage/MinVBus.md) | Immediate (single sample) |
| 1013–1016 | A phase or motor current exceeds its over-current limit | Held for 4 consecutive samples |
| 1018 | Power-stage temperature exceeds [MaxPwrTemp](../02-keywords/06-protections/07-board-temperature/MaxPwrTemp.md) | Single sample |
| 1019 | Velocity feedback magnitude exceeds 1.25 × [MaxVel](../02-keywords/06-protections/03-motion/general-maximum-limits/MaxVel.md) | Single sample |
| 1020 | Position error magnitude exceeds [MaxPosErr](../02-keywords/06-protections/03-motion/general-maximum-limits/MaxPosErr.md) (open-loop variant `1055`) | Single sample |
| 1021 | Velocity error magnitude exceeds [MaxVelErr](../02-keywords/06-protections/03-motion/general-maximum-limits/MaxVelErr.md) (open-loop variant `1056`) | Single sample |
| 1023 | Bus voltage exceeds the absolute limit [MaxVBusAbs](../02-keywords/06-protections/02-current-and-voltage/MaxVBusAbs.md) | Immediate (no debounce) |
| 1040 | Motor temperature exceeds [MaxMotorTemp](../02-keywords/06-protections/05-motor-temperature/MaxMotorTemp.md); only when a motor temperature sensor is in use ([MotorTempUsed](../02-keywords/06-protections/05-motor-temperature/MotorTempUsed.md) ≠ 0) | Single sample |
| 1049 | Dual-loop velocity difference exceeds [DualStuckVel](../02-keywords/06-protections/03-motion/dual-loop-stuck-protection/DualStuckVel.md) | Held for [DualStuckTime](../02-keywords/06-protections/03-motion/dual-loop-stuck-protection/DualStuckTime.md) samples |
| 1060 | Product temperature ([BoardTemp](../02-keywords/06-protections/07-board-temperature/BoardTemp.md)) exceeds a fixed internal limit (not adjustable) | Single sample |

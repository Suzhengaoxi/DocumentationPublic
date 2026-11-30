# AGD200

## Product Description

### General Description

The AGD200 is a series of dual‑axis, standalone, high‑performance motion controllers with integrated servo amplifiers.

It is equipped with Ethernet, USB, CAN bus, RS232, and RS485 communication ports to interface with host devices such as PCs, PLCs, and HMIs. It can control any external driver via analog or digital command.

At 16 kHz sampling (profiler, position and velocity control loops) frequency, AGD200 controllers are ideal for any tightly coordinated motion systems.

The AGD200 has two integrated amplifiers, enabling it to drive two motors directly. It can also control a third axis through an external driver. It can drive all types of motors, such as steppers, voice coils, brushed or brushless motors, and including direct‑drive linear and rotary motors.

Agito PCSuite software and IDE is used for AGD200 programming, configuration, tuning, and operation. Agito PCSuite provides a configuration wizard, time‑domain tuning and analysis, frequency‑domain identification and design, auto‑tuning, and an easy‑to‑use GUI for all the features of AGD200 controllers.

### Part Numbering

| Product description | Part number format |
|---|---|
| Standalone Integrated Drive | AGD200‑ET‑2Dxx[‑CCC] |

Where:

- `ET`: Ethernet
- `2D`: 12–90 VDC
- `xx`: Continuous current rating
  - `01`: 1.4 Arms continuous, 2.8 Arms peak
  - `02`: 2.8 Arms continuous, 5.6 Arms peak
  - `05`: 5.6 Arms continuous, 11.2 Arms peak
- `CCC`: Optional customization number

Example: **AGD200‑ET‑2D02** is a standard variant for 2.8 Arms continuous current, 5.6 Arms peak.

### System Design

![Figure 1. AGD200 system design](diagrams/agd200-system-wiring.png)

### Technical Specifications

**Electrical specifications**

| Feature | AGD200‑ET‑2D01 | AGD200‑ET‑2D02 | AGD200‑ET‑2D05 |
|---|---|---|---|
| Number of axes | 2 (3rd axis with external amplifier) | 2 (3rd axis with external amplifier) | 2 (3rd axis with external amplifier) |
| Nominal supply voltage | 12–90 VDC | 12–90 VDC | 12–90 VDC |
| Minimum supply voltage | 11 VDC | 11 VDC | 11 VDC |
| Maximum supply voltage | 95 VDC | 95 VDC | 95 VDC |
| Logic power supply (optional) * | 12–36 VDC | 12–36 VDC | 12–36 VDC |
| Continuous output current (internally limited by firmware) | 1.4 Arms | 2.8 Arms | 5.6 Arms |
| Peak output current (internally limited by firmware) | 2.8 Arms | 5.6 Arms | 11.2 Arms |
| Output power @ 90 VDC | 0.12 kVA | 0.24 kVA | 0.48 kVA |
| Peak current time | 2 sec | 2 sec | 2 sec |
| Output frequency | 0–599 Hz | 0–599 Hz | 0–599 Hz |
| Isolated digital inputs | 12 | 12 | 12 |
| Isolated digital outputs | 4 | 4 | 4 |
| Differential inputs | 8 | 8 | 8 |
| Differential outputs | 4 | 4 | 4 |
| Analog inputs | 4 | 4 | 4 |
| Analog outputs | 4 | 4 | 4 |
| Brake outputs | 2 | 2 | 2 |
| Encoder ports | 3 | 3 | 3 |
| Motor types | Voice coil, brushed or brushless linear or rotary motor;<br>2‑phase steppers (open and closed loop, micro‑stepping) | Voice coil, brushed or brushless linear or rotary motor;<br>2‑phase steppers (open and closed loop, micro‑stepping) | Voice coil, brushed or brushless linear or rotary motor;<br>2‑phase steppers (open and closed loop, micro‑stepping) |
| Communication | Ethernet, CAN, RS232, RS485, USB | Ethernet, CAN, RS232, RS485, USB | Ethernet, CAN, RS232, RS485, USB |
| PWM frequency | 16 kHz | 16 kHz | 16 kHz |
| Power supply to external devices | Voltage: 5 V;<br>Overall max. current: 1.5 A | Voltage: 5 V;<br>Overall max. current: 1.5 A | Voltage: 5 V;<br>Overall max. current: 1.5 A |

Note: * Logic power supply is supported as of product hardware Rev 4 (X1 connector labeled BKP PWR).

**Encoder ports specifications**

| Feature | Specification |
|---|---|
| Encoder types | Ports 1, 2: Incremental AqB, Sin/Cos, Absolute EnDat 2.2, Absolute BiSS‑C;<br>Port 3: Incremental AqB, Absolute EnDat 2.2, Absolute BiSS‑C |
| Power supply to encoder | 0.5 A per encoder port |
| Max. cable length | 40 m |
| Incremental encoder | Hardware: Differential RS422/RS485;<br>Max. input frequency: 6.25 MHz;<br>Termination: 120 Ω;<br>Commutation: auto‑phasing, Hall sensors |
| Sin/Cos encoder (on Main Encoder port only) | Hardware: Differential RS422/RS485, 1V pkp @ 2.5V;<br>Max. input frequency: 250 kHz;<br>Termination: 120 Ω;<br>Max. interpolation: 13 bits (x 8192);<br>Commutation: auto‑phasing, Hall sensors |
| Absolute BiSS‑C | Hardware: Differential RS422/RS485, clock (MA), data (SLO);<br>Clock frequency: 2 MHz;<br>Max. position bits: 32 bits;<br>Commutation: auto‑phasing, by absolute offset |
| Absolute EnDat 2.2 * | Hardware: Differential RS422/RS485, clock, data;<br>Clock frequency: 2 MHz;<br>Max. position bits: 32 bits;<br>Commutation: auto‑phasing, by absolute offset |
| Hall sensors | Opto‑isolated 5 V with internal or external power supply |

Note: * EnDat 2.2 is not supported in the standard FPGA version due to space constraints. The default production FPGA supports BiSS‑C only. If you are interested in an FPGA version that supports EnDat 2.2, contact Technical Support.

**I/O specifications**

| Feature | Specification |
|---|---|
| Power supply for optically isolated I/Os | Voltage: 5–28 VDC |
| Optically isolated digital inputs | Type: PNP/NPN;<br>Propagation delay: 10 µs;<br>Max. frequency: 100 kHz;<br>Functionality: limit switches, home, captures, start motion, gain scheduling, and others |
| Optically isolated digital outputs | Type: Sink/Source;<br>Max. current: 0.5 A (for Sink type), 0.3 A (for Source type);<br>Propagation delay: 10 µs;<br>Max. frequency: 100 kHz;<br>Functionality: alarm, in‑position, event (PEG), and others |
| Differential inputs | Hardware: Differential RS422;<br>Termination: 120 Ω;<br>Propagation delay: 100 ns;<br>Max. frequency: 5 MHz;<br>Functionality: position lock (capture), pulse and direction, AqB encoder following |
| Differential outputs | Hardware: Differential RS422;<br>Termination: NA;<br>Propagation delay: 100 ns;<br>Max. frequency: 5 MHz;<br>Functionality: position event, encoder emulation, alarm, statuses, and others;<br>Differential output voltage: 3.3 VDC |
| Analog inputs | Operational voltage: ±12 V;<br>Resolution: 12 bits (16 bits with extension board) |
| Analog outputs | Operational voltage: ±12 V;<br>Resolution: 16 bits |
| Safety inputs | 2 independent inputs;<br>Voltage: 5–28 VDC |
| Static brake output | Operational voltage: 24 V;<br>Maximum current: 3 A |

**Mechanical specifications**

| Feature | Specification |
|---|---|
| Unit dimensions (max) | H = 107 mm, W = 50 mm, D = 88 mm |
| Package dimensions | H = 150 mm, W = 120 mm, D = 120 mm |
| Unit weight | 0.2 kg |
| Shipping weight | 0.24 kg |

![Figure 2. AGD200 product dimensions (mm)](diagrams/agd200-dimensions.png)

### Motion Control Specifications

| Feature | Specification |
|---|---|
| Key features | Encoder error mapping: 1D, 2D or 3D;<br>Auto‑loop shaping (auto‑tuning);<br>Frequency‑domain system identification and modeling;<br>Flexible gain scheduling based on motion conditions;<br>Position lock and event;<br>Advanced auto‑tuning algorithm in frequency domain;<br>Force control and mode switching |
| Advanced features | UltraPrecision mode (UPM);<br>Input‑shaping;<br>profile‑shaping;<br>Machine vibration control with external sensor;<br>Spring and friction compensation;<br>Active‑yaw gantry control |
| Control sampling rate | 16 kHz (profiler, position, velocity, optional force, current) |
| Motion modes | Point‑to‑point, repetitive, CNC sequential contour (G‑codes), vector and tracking motion modes, jog, ECAM, gearing, joystick, handwheel, pulse and direction |
| Operational modes | Position, velocity, force, current (torque) modes |
| Motion‑mode switching | Motion parameters, such as speed, acceleration, deceleration, and target position, can all be modified on‑the‑fly |
| Programming interfaces | Standalone user programs;<br>Multi‑threaded with priority‑setting environment, up to 8 threads;<br>Execution time: 50 low script commands in 1 millisecond;<br>High‑level C‑language‑like script programming language integrated in Agito PCSuite |
| IDE and host interfaces | Windows PCSuite IDE and configuration software;<br>Windows .NET API available in NuGet package manager;<br>Linux .NET API;<br>The API can also be used in MATLAB, LabVIEW and other environments compatible with Windows .NET;<br>Standard TCP/IP communication;<br>ASCII string commands or binary CAN format |

### Environmental Specifications

| Feature | Specification |
|---|---|
| Operating temperature | 0 °C to 50 °C |
| Storage temperature | −20 °C to 70 °C |
| Operating humidity | < 90% |
| Storage humidity | < 40% |
| Pollution degree | 2 |
| Vibration | 1 G @ 150 Hz according to IEC 60068‑2‑6 |
| Operating conditions | Protection class: IP20 |

## Safety

### Safety Symbols

Safety symbols indicate a potential for personal injury or equipment damage if the prescribed precautions and safe operating practices are not followed. The following safety symbols are used in the product documentation.

| Symbol | Description |
|---|---|
| Hazardous voltage | Indicates hazards arising from dangerous voltages. |
| Earthing, PE (protective earth) | Identifies any terminal which is intended for connection to an external conductor for protection against electric shock in case of a fault, or the terminal of a protective‑earth (ground) electrode. |
| Caution, hot surface | Indicates the marked item can be hot and should not be touched without taking care. |

### Safety Guidelines

To achieve optimum and safe operation of the product, it is important to follow the safety procedures specified in this manual.

- Only qualified personnel may install, maintain, or repair the product. Before starting installation, maintenance, or operation, ensure that all system components are connected to protective‑earth ground (PE).
- The PE wire must be colored green‑yellow, in accordance with local electrical wiring standards.
- This product contains electrostatic‑sensitive components. Proper handling procedures must be observed to avoid damage to the product.
- To avoid electric arcing and hazards, never connect or disconnect any connector while the power source is on.
- The maximum power‑supply voltage connected to the product must comply with the ratings provided in this manual.
- Always disconnect the power cables before servicing the product.
- Pay attention to safety symbols on the product or in the manual. Follow proper safety precautions when installing or operating the product.

Important: All power connectors must be securely tightened before any operation.

Important: Connectors X22, X21, X24 and X25 are high power. Do not touch these connectors when the product is powered.

Important: Do not attempt to hinder or override the product's or system's fault‑detection or protection circuits. You must determine the cause of a fault and correct it before you attempt to operate the system. Failure to correct the fault could result in personal injury and/or damage to equipment.

### Compliance

| Directive | Standard |
|---|---|
| 2014/35/EU — EC Machinery Low Voltage Directive | IEC 61800‑5‑1:2007/A1:2017 |
| 2014/30/EU — Electromagnetic Compatibility Directive (EMC) | IEC 61800‑3‑2017 |
| RoHS 2011/65/EU + (EU)2015/863 | EN 50581:2012 |

This product is intended to operate in a machine or equivalent end‑product. The machine or end‑product must comply with any necessary safety standard as typically required for the same type of machine or end‑product. It is the responsibility of the machine or end‑product manufacturer to ensure the final machine or end‑product meets the requirements of any safety and EMC regulations.

## Installation

### Unpacking and Packing

Save the original box and packing materials in case you need to pack and return the product to the manufacturer.

To unpack the product:

1. Carefully remove the product from the box and the packing materials.
2. Visually inspect the product to ensure that there is no damage. If any damage has occurred, report it immediately to the carrier that delivered the package.
3. After unpacking, locate the part‑number label on the product, and make sure it matches the product you ordered, and that the voltage meets your specific requirements.

### Mounting

Important: The product is supplied with the mounting plate built into the heatsink. At full‑power operation, the heatsink can be quite warm, around 50 °C. It is recommended to mount the product on a large metal panel to help dissipate the heat generated in the product.

#### Mounting the AGD200

The heatsink on the back of the AGD200 includes 4 holes for mounting the unit. The AGD200 can be mounted vertically (book mounting) or horizontally (shelf mounting).

The AGD200 is mounted using 4 M4 screws. It is important to mount the product on a metal panel for both grounding and secure connections.

The heatsink of the AGD200 is electrically conductive and serves as the protective‑earth (PE) ground of the product. However, it is critical to ensure the PE screws are electrically conducting between the PE of the AGD200 and the PE of the main power supply in the system.

All cables connected to the product must be securely constrained to avoid vibration that causes stress concentration at the cables or connectors, which may result in breakage of electrical conductivity.

#### Mounting Multiple Motion Controllers

When mounting multiple units within a cabinet, clearance between units must be at least 40 mm. In addition, top and bottom clearance must be at least 40 mm.

Ambient temperature in the cabinet must not exceed 50 °C. If controllers are mounted on a backplane, the backplane temperature must not exceed 50 °C.

It is recommended to install a cooling fan at the bottom of the cabinet for best circulation.

![Figure 3. Horizontal Mounting Multiple Amplifiers within Cabinet](diagrams/agd200-mounting-horizontal.png)

![Figure 4. Vertical Mounting Multiple Amplifiers within Cabinet](diagrams/agd200-mounting-vertical.png)

### Electrical Installation

#### Power Wiring

The AGD200 is designed to operate on voltage ranging from 12 VDC to 90 VDC, which is supplied to bus voltage, to motor, and to logic power.

#### Regeneration

The AGD200 uses the main DC power input to output a controlled electrical power through the phases of the motor. The motor converts this electrical power to a mechanical power that moves the load. During motor deceleration and stopping, the inertia of the load drives the movement of the motor, not the servo drive. Due to back EMF, the motor acts as a generator and returns energy to the DC bus supply, which causes the DC bus voltage to increase to an undesirable level.

Maximum allowable DC bus voltage is 90 VDC. To prevent excessive DC bus voltage, a regeneration resistor can be connected to the AGD200 X25 connector to dissipate excess regenerated energy, and prevent it from reaching undesirable levels. The regeneration resistor starts to dissipate energy at 85 VDC. Regeneration voltage threshold parameters are software configurable and can be modified according to the motor's maximum voltage specification.

AGD200 controllers have one regeneration resistor input for both axes. Regeneration power of two motors must be taken into consideration when selecting the resistor.

Important: DC Vbus is monitored, and motors will be disabled if voltage is too high. However, there is no protection against the connection of an excessive‑voltage power supply that will damage the product.

For connection details, refer to the section *Interface X25: Regeneration*.

Important notes on regeneration:

- The regeneration feature, once enabled, is always active, regardless of the motor status (enabled/disabled).
- Current will flow in the regeneration resistor depending on the values of RegenOn and RegenOff, and the power supply voltage.
- There are no current or power protections to protect the regeneration resistor or the internal MOSFET.
- Be sure to set the suitable regeneration parameters for the supply voltage and the external regeneration resistor.
- Plug in the regeneration resistor only after all parameters are set properly, and always when the controller power is off.
- Let the regeneration resistor cool down before touching it. Unplug it only when the controller power is off.
- During development, if the supply voltage is to be modified, first disconnect the regeneration resistor and, before reconnecting the regeneration resistor, be sure to adjust the regeneration parameters to match the new supply voltage.
- We recommend adding external protections (such as PTC) to protect the regeneration resistor.

#### Grounding

It is recommended to install the AGD200 on a metal plate for better power dissipation, reduced EMI, and grounding connection. Make sure the plate is not painted.

The heatsink of the AGD200 is electrically conductive and serves as the protective‑earth (PE) ground of the product. However, it is critical to ensure the PE screws are electrically conducting between the chassis connection screw of the AGD200 and the PE of the main power supply in the system.

![Figure 5. Chassis Connection Screw|509](diagrams/agd200-chassis-screw.png)

Note: Within the product, the chassis is not connected to the power supply ground.

![Figure 6. System Grounding|552](diagrams/agd200-grounding.png)

**Ground Domains**

The AGD200 system has the following ground domains:

- **GND.** Reference voltage for digital/analog circuits and signals.
- **PGND.** High‑voltage ground domain (internal).
- **General.** Usually at DC potential close to GND, but not connected internally.

| Interface | Ground domain | Notes |
|---|---|---|
| DC power input | GND (digital ground) | External DC power supply |
| Isolated digital inputs/outputs | General | Isolated |
| Differential digital inputs/outputs | GND | Not isolated;<br>To controller/PLC. |
| Analog inputs/outputs | GND | Not isolated |
| Brake control output | General | Isolated;<br>External DC power supply. |
| Regeneration output | PGND |  |
| Ethernet communication | General | Isolated |
| Other communication | GND | Not isolated (unless otherwise stated in manual). |

**Grounding Policy**

Grounding of the product must comply with the following guidelines:

- The enclosures and other external parts that may be touched by the user must be in the safe domain.
- The AGD200 must be connected to protective earth (PE) and connected to the building's ground. PE is protected with an earth‑leakage circuit breaker (ELCB); hence it is safe to touch. Refer to Figure 6.
- PGND is connected directly to mains wires, hence it is just as dangerous as mains to the user.
- All shielded cables, including but not limited to motor, encoders, and power input, have their shield connected to PE as part of the external metal enclosure.
- It is critical to avoid ground loops in the system. A ground loop allows currents to return by two or more different paths, causing electromagnetic interference or even damage to wires.
- The system designer must carefully examine all GND connections in the system to ensure that no loops are created, and that all GND‑referenced signals have a GND wire nearby (for both return currents and common‑mode voltage).

### Electrical Interfaces

This section provides a detailed description of all the power and signal interfaces of the product.

#### Interface X21: Main Power

Connector X21 is used to supply 12–90 VDC to the AGD200.

The input voltage is directly connected to the amplifier power bridge, to drive the motors. In addition, it is used to generate internal logic power to the controller board and to external devices such as encoders and I/Os.

The AGD200 is fully operational with this single power supply.

![Figure 7. Main Power Connector|522](diagrams/conn-x21-power.png)

| Pin # | Name | Description |
|---|---|---|
| 1 | Power GND | Power GND |
| 2 | Main Power | Main power input: 12 V to 90 V, up to 16 A continuous |

| Property | Value |
|---|---|
| Mating connector (Degson) | 2EDGKF‑5.08‑02P‑14‑1000A |
| Mating connector (Phoenix Contact) | 1779987 |
| Connector pitch | 5.08 mm |
| Wiring | 14–18 AWG, insulation rated for 300 V |

Important: The AGD200 does not include protection against inversed polarity at the input power. Make sure you connect power input according to the connector pinout above.

Important: Hot plugging is not supported. Plug or unplug the power connector only when power is off. Plugging the power connector when power is on may cause power surges through connected devices and possibly damage them.

Note: The AGD200 can support fully isolated power supplies, one for the power circuitry to drive the motor, and one for the digital logic. If you are interested in such a scheme, contact Technical Support.

#### Interface X1: Backup Power

Important: Do NOT use this port to connect logic power if the interface is marked SPECIAL (older product version). This may cause permanent damage to the product. You may use this port to connect logic power if the interface is marked BKP PWR.

Connector X1 provides optional backup (9–36 VDC) power for the logic components and enables communication with the controller when interface X21: PWR is disconnected.

![Figure 8. Backup Power Connector|446](diagrams/conn-x1-backup-power.png)

| Pin # | Label | Name | Description |
|---|---|---|---|
| 1 | + | Backup/Logic Power | 9–36 VDC — backup/logic power, up to 50 W |
| 2 | − | Backup Power GND | Ground — backup/logic power return |

| Property | Value |
|---|---|
| Mating connector (Degson) | 15EDGK‑3.5‑02P‑14‑00A |
| Mating connector (Phoenix Contact) | 1840366 |
| Connector pitch | 3.5 mm |
| Wiring | 16–28 AWG, insulation rated for 160 V |

Important: Hot plugging is forbidden. Plug or unplug the power connector only when power is off. Plugging the power connector when power is on may cause power surges through connected devices and possibly damage them.

#### Interface X22: Motor

Connector X22 serves to supply power to two motors (Motor A, Motor B), which can be a 3‑phase brushless motor, a single‑phase brushed motor or voice coil motor, or a stepper motor. Two different types of motors can be connected to Motor A and Motor B. Be sure to follow the wiring specifications for each motor.

![Figure 9. Motor Connector|441](diagrams/conn-x22-motor.png)

| Pin # | Label | Brushless motors | Brushed or voice coil motors | 2 stepper motors |
|---|---|---|---|---|
| 1 | A | Motor A Phase A | Motor A Phase + | Motor A Phase 1 + |
| 2 | B | Motor A Phase B | Motor A Phase − | Motor A Phase 2 + |
| 3 | C | Motor A Phase C | Not connected | Motor A Phases 1− and 2− |
| 4 | PE | PE | PE | PE |
| 5 | PE | PE | PE | PE |
| 6 | A | Motor B Phase A | Motor B Phase + | Motor B Phase 1 + |
| 7 | B | Motor B Phase B | Motor B Phase − | Motor B Phase 2 + |
| 8 | C | Motor B Phase C | Not connected | Motor B Phases 1− and 2− |

| Property | Value |
|---|---|
| Mating connector (Degson) | 2EDGKF‑5.08‑08P‑14‑1000A |
| Mating connector (Phoenix Contact) | 1781043 |
| Connector pitch | 5.08 mm |
| Wiring | 14–18 AWG, insulation rated for 300 V |

Notes:

- Brushless/brushed/voice coil motors — PE: use for motor ground and cable shield.
- Stepper motors — pin 3 / pin 8: two motor wires are connected to a single pin of the connector.

Note: A bipolar stepper motor has two independent phases (a total of 4 wires). When using the AGD200, you need to connect the (−) wire of both phases together, into pin 3 of the connector (for motor A) or pin 8 (for motor B). This connection implies a limitation of the voltage that will be applied to the stepper. For example, if the power supply to the unit is 24 V, each phase of the stepper motor will be limited to 12 V. With suitable selection of the power supply this should impose no limitation on the stepper motor operation.

#### Interface X23: Safety

Connector X23 is used for the hardware safety function that disables power to the motor.

![Figure 10. Safety Connector|380](diagrams/conn-x23-safety.png)

| Pin # | Name | Description |
|---|---|---|
| 1 | Safety 1 − | Safety Input 1 negative input |
| 2 | Safety 1 + | Safety Input 1 positive input |
| 3 | Safety 2 − | Safety Input 2 negative input |
| 4 | Safety 2 + | Safety Input 2 positive input |
| 5 | Feedback − | Safety Feedback negative (emitter) output |
| 6 | Feedback + | Safety Feedback positive (collector) output |
| 7 | 5V | 5 V supply for safety circuits |
| 8 | GND | GND |

| Property | Value |
|---|---|
| Mating connector (Samtec) | ISDF‑04‑D‑M and CC03R‑2830‑01‑G |
| Wiring | 28/30 AWG, insulation rated for 100 V |

- The safety circuitry consists of two input channels, labeled Safety 1 and Safety 2. Both input channels support a voltage range of 5 VDC to 24 VDC. It is recommended to use 24 VDC for the input voltage as it provides better electromagnetic interference (EMI) immunity.
- Safety 1 and Safety 2 function independently, thus providing safety redundancy. Each one can disable the power to the motor.
- Both Safety 1 and Safety 2 disable the power to the motor through hardware circuitry, without any software intervention.
- Both Safety 1 and Safety 2 are defined with a positive pin (+) and a negative pin (−). However, the opto‑coupler at the Safety Input has two input diodes, which enable operation at "positive" or "negative" input voltage. The input is activated when current is sufficient at one of the input diodes, regardless of the current direction. This enables NPN or PNP connection to the safety inputs.
- The Safety Input protection logic is designed so that both Safety Inputs must be powered to enable motor operation. Leaving a Safety Input disconnected prevents motor operation. This logic is required to ensure that a disconnected safety cable is considered an unsafe condition by the control unit. When sufficient current is driven through a Safety Input, the state of this input is Safe. When insufficient current is driven through a Safety Input, the state of this input is Unsafe.
- The two Safety Inputs must be in the Safe state to enable motor operation.
- Both Safety 1 and Safety 2, although acting on the drive hardware directly, are also monitored by the controller software. The controller software generates a feedback signal to the user (Safety Feedback), which is also an isolated signal. This feedback is generated by the software and is activated if at least one of Safety 1 or Safety 2 signals is in the Unsafe state.
- The electrical characteristics of Safety 1 and Safety 2 are identical to those of all other isolated digital inputs of the controller.
- The safety inputs implemented in the product are currently pending certification for Functional Safety Standards.

Note: If the Safety function is not required in your application, you can disable it by using a jumper plug from Agito. Part number: C‑AGD200‑SFT.

**Safety inputs: opto-couplers and 24 V operation**

Each safety input drives an opto‑coupler through a 3 kΩ series resistor inside the controller, as the diagrams below show. The current limiting is built in, so an input can be wired straight to its supply through the E‑STOP contacts — no external resistor — anywhere in the 5 VDC to 24 VDC range.

- **24 VDC (recommended)** Supply the inputs from an external 24 VDC source, wired as in the *Safety with E‑STOP* diagram below: the supply + through the E‑STOP to Safety 1 + and Safety 2 +, and the supply − through the E‑STOP to Safety 1 − and Safety 2 −. 24 V is the usual level for E‑STOP circuits and safety relays, and gives better immunity to electrical noise.
- **5 VDC** The connector's 5V and GND pins provide 5 V from the controller itself. This is how the jumper plug enables the inputs.
- Keep an external 24 V supply off the 5V and GND pins. The safety inputs are isolated, so the E‑STOP circuit needs only the Safety + and Safety − pins. Never connect 24 V to the 5V pin.
- Because each opto‑coupler has two input diodes, the supply can be switched on either side of the input, for PNP or NPN wiring.

**Safety Connection Diagram Example**

![Figure 11. Safety Bypass|355](diagrams/safety-bypass.png)

![Figure 12. Safety with E-STOP|494](diagrams/safety-estop.png)

#### Interface X24: Brakes

Some motors may have a static brake, which is engaged when the motor is not enabled. Connector X24 is used for this functionality.

![Figure 13. Static Brake Connector|380](diagrams/conn-x24-brakes.png)

| Pin # | Name | Description |
|---|---|---|
| 1 | VBrake | 12 to 48 VDC — Brake Power Input;<br>Power supply for the brake isolated circuits in the controller. |
| 2 | A Brake − | Static brake output for motor A;<br>Open‑drain output with built‑in flyback diode to the Brake Power for direct connection into inductive load;<br>Up to 4 A operation. |
| 3 | B Brake − | Static brake output for motor B;<br>Open‑drain output with built‑in flyback diode to the Brake Power for direct connection into inductive load;<br>Up to 4 A operation. |
| 4 | VBrake Return | Ground — Brake Power Return. |

| Property | Value |
|---|---|
| Mating connector (Degson) | 15EDGK‑3.5‑04P‑14‑00A |
| Mating connector (Phoenix Contact) | 1840382 |
| Connector pitch | 3.5 mm |
| Wiring | 18–20 AWG, insulation rated for 160 V |

**Brakes Connection Diagram Example**

- An external 24–48 VDC power supply is required to provide power to the motor brake. Connect the Motor Brake + wire directly to the power supply positive terminal. Connect the Motor Brake − wire to X24 pin 2 for motor A brake −, or to pin 3 for motor B brake −.
- The AGD200 includes flyback diodes; therefore, an external diode is not required.
- Motor brake functionality can be configured in Agito PCSuite to automatic mode: brake released on motor on, and brake engaged on motor off.

![Figure 14. Static Brakes|430](diagrams/brakes-connection.png)

#### Interfaces X6/X7/X8: Encoders

X6, X7 and X8 are identical connectors. Each one serves as an interface to a single encoder.

Typically, X6 and X7 are used for the motor encoders. X8 is used for the secondary feedback device in a dual‑loop control system.

![Figure 15. Encoder Connectors|458](diagrams/conn-x6x7x8-encoders.png)

Note: Pin assignments are the same on all three connectors, except Sin/Cos is not available on connector X8 for encoder C.

| Pin # | Name | AqB | Sin/Cos | BiSS‑C | EnDat 2.2 * | Description |
|---|---|---|---|---|---|---|
| 1 | 5V |  |  |  |  | 5 V power supply (limited to 0.5 A per connector) |
| 2 | GND |  |  |  |  | 5 V return and reference for differential signals |
| 3 | Encoder_1+ |  |  | Clock+ | Clock+ | Clock+ pin for absolute encoders |
| 4 | Encoder_1− |  |  | Clock− | Clock− | Clock− pin for absolute encoders |
| 5 | Encoder_2+ | A+ | Sin+ |  |  | A+ (for AqB) or sin+ (for analog sin/cos) |
| 6 | Encoder_2− | A− | Sin− |  |  | A− (for AqB) or sin− (for analog sin/cos) |
| 7 | Encoder_3+ | B+ | Cos+ |  |  | B+ (for AqB) or cos+ (for analog sin/cos) |
| 8 | Encoder_3− | B− | Cos− |  |  | B− (for AqB) or cos− (for analog sin/cos) |
| 9 | Encoder_4+ | Z+ | Z+ | Data+ | Data+ | Data+ for absolute encoders, or Z+ for both AqB and analog sin/cos encoder |
| 10 | Encoder_4− | Z− | Z− | Data− | Data− | Data− for absolute encoders, or Z− for both AqB and analog sin/cos encoder |

Note: * EnDat 2.2 is not supported in the standard FPGA version due to space constraints. The default production FPGA supports BiSS‑C only. If you are interested in an FPGA version that supports EnDat 2.2, contact Technical Support.

| Property | Value |
|---|---|
| Mating connector (Samtec) | ISDF‑05‑D‑M and CC03R‑2830‑01‑G |
| Wiring | 28–30 AWG, insulation rated for 100 V |

Note: By default, the product does not support a single‑ended encoder. For use of a single‑ended encoder, contact Technical Support.

Note: The 5 V supply provided on each connector (X6, X7, and X8) is limited to 0.5 A per connector. The maximum current provided by all 5 V power supplies combined is 1.5 A.

#### Interface X25: Regeneration

Connector X25 is used to connect an external power resistor to dissipate energy generated by the motor, typically during deceleration. The motor‑generated energy will charge up the internal capacitor. When the internal capacitor is fully charged, the bus voltage will increase. When bus voltage is higher than the operating limit of the product, it will trigger over‑voltage protection and disable the motor. To prevent this from happening, users can connect an external power resistor to dissipate the unwanted energy.

Refer to the section *Regeneration* for more information.

![Figure 16. Regeneration Connector|380](diagrams/conn-x25-regen.png)

| Pin # | Name | Description |
|---|---|---|
| 1 | Internal DC Bus | The internal DC bus power. |
| 2 | Regeneration | Regeneration pin to be connected to an external regeneration resistor;<br>Limited to 16 A;<br>The external regeneration resistor must be connected between pins 1 and 2 of this connector. |
| 3 | Power GND | The return line for VIN;<br>Do not connect or use this pin for the regeneration function. |

| Property | Value |
|---|---|
| Mating connector (Degson) | 2EDGKF‑5.08‑03P‑14‑1000A |
| Mating connector (Phoenix Contact) | 1779990 |
| Connector pitch | 5.08 mm |
| Wiring | 14–18 AWG, insulation rated for 300 V |

#### Interface X2: Ethernet (LAN)

Connector X2 is an Ethernet communication port.

![Figure 17. Ethernet Connector|451](diagrams/conn-x2-ethernet.png)

| Pin # | Name | Description |
|---|---|---|
| 1 | TX+_D1 | Transmit data + |
| 2 | TX−_D1 | Transmit data − |
| 3 | RX+_D2 | Receive data + |
| 4 | BI+_D3 | Bi‑directional + |
| 5 | BI−_D3 | Bi‑directional − |
| 6 | RX−_D2 | Receive data − |
| 7 | BI+_D4 | Bi‑directional + |
| 8 | BI−_D4 | Bi‑directional − |

| Property | Value |
|---|---|
| Connector type | RJ45 LAN 10/100Base‑T connector |
| Mating connector | Any CAT5e‑compatible shielded connector |
| Cable | CAT5e or higher, standard Ethernet straight cable |
| Wiring | 28/30 AWG, insulation rated for 100 V |

#### Interfaces X3, X4: CAN, RS232, RS485

Connectors X3 and X4 are serial RJ45 communication ports.

![Figure 18. Serial Communication Connectors|446](diagrams/conn-x3x4-serial.png)

| Pin # | Name | Description |
|---|---|---|
| 1 | GND | Digital ground |
| 2 | RS232_RX | RS232 input (product receive) |
| 3 | RS232_TX | RS232 output (product transmit) |
| 4 | RS485_B | RS485 bus, inverted |
| 5 | RS485_A | RS485 bus, not inverted |
| 6 | Sync | Reserved for future use |
| 7 | CAN_L | CAN bus, low |
| 8 | CAN_H | CAN bus, high |

| Property | Value |
|---|---|
| Connector type | RJ45 LAN 10/100Base‑T connector |
| Mating connector | Any CAT5e‑compatible shielded connector |
| Cable | CAT5e or higher, standard Ethernet straight cable |
| Wiring | 28/30 AWG, insulation rated for 100 V |

Note: The serial port is a dual‑port RJ45 connector. The two ports have identical pinouts and are interchangeable. Two ports are provided to support daisy‑chain connection of a CAN bus or RS485. It can also be used to connect two types of communication channels at the same time, instead of splitting a cable from a single RJ45 connector.

Note: The CAN bus lines have an optional 120 Ω terminator that is connected/disconnected by DIP switch #1 in the DIP switch interface (on the top panel). Setting DIP switch #1 to the ON position connects a 120 Ω terminator between CAN_H and CAN_L. The terminator is required only in the last unit in the CAN bus chain. The RS485 lines have a built‑in (not optional) 120 Ω terminator. Communication performance may be degraded if too many units are placed on the RS485 chain.

#### Interface X5: Micro-USB

Connector X5 is a Micro‑USB communication port.

![Figure 19. USB Connector|451](diagrams/conn-x5-usb.png)

| Pin # | Name | Description |
|---|---|---|
| 1 | Vcc | 5 V |
| 2 | D− | Data − |
| 3 | D+ | Data + |
| 4 | ID | USB OTG ID |
| 5 | GND | GND |

| Property | Value |
|---|---|
| Connector type | Micro‑USB 2.0 B |
| Cable | Any Micro‑USB 2.0 B‑type cable |
| Wiring | 20–28 AWG, insulation rated for 100 V |

Note: The Micro‑USB connection is implemented using an internal converter/adapter from USB to RS232 (UART). Typically, the Windows OS contains a built‑in driver for the converter/adapter. If necessary, you can access drivers at the FTDI website.

#### Interface X9: General I/O–1

Connector X9 is used for connecting external I/O devices to the AGD200.

For schematics and more information about these interfaces, refer to the section *I/O Connection Diagram Example*.

![Figure 20. General I/O–1 Connector|458](diagrams/conn-x9-io1.png)

| Pin # | Function | Software representation | Description |
|---|---|---|---|
| 1 | Digital Output Common Power (1 to 4) |  | Common power pin for isolated digital outputs 1 to 4. |
| 2 | Digital Output Common Return (1 to 4) |  | Common power return pin for isolated digital outputs 1 to 4. |
| 3 | Digital Output 1 | `DOutPort.bit[0]` | Isolated digital output 1, programmable sink or source. |
| 4 | Digital Output 2 | `DOutPort.bit[1]` | Isolated digital output 2, programmable sink or source. |
| 5 | Digital Output 3 | `DOutPort.bit[2]` | Isolated digital output 3, programmable sink or source. |
| 6 | Digital Output 4 | `DOutPort.bit[3]` | Isolated digital output 4, programmable sink or source. |
| 7 | Digital Input Common (1 to 4) |  | Common pin (power or return, depending on external connection) for isolated digital inputs 1 to 4. |
| 8 | Digital Input Common (5 to 8) |  | Common pin (power or return, depending on external connection) for isolated digital inputs 5 to 8. |
| 9 | Digital Input 1 (e.g;<br>Hall A) | `DInPort.bit[0]` | Isolated digital input 1 (NPN or PNP, depending on the connection of the group's common pin);<br>To use as Hall input, go to the Agito PCSuite Digital Input page, and configure as Hall A;<br>The following inputs (2 and 3) will be set automatically as Hall B and Hall C. |
| 10 | Digital Input 2 (e.g;<br>Hall B) | `DInPort.bit[1]` | Isolated digital input 2 (NPN or PNP, depending on the connection of the group's common pin). |
| 11 | Digital Input 3 (e.g;<br>Hall C) | `DInPort.bit[2]` | Isolated digital input 3 (NPN or PNP, depending on the connection of the group's common pin). |
| 12 | Digital Input 4 | `DInPort.bit[3]` | Isolated digital input 4 (NPN or PNP, depending on the connection of the group's common pin). |
| 13 | Digital Input 5 | `DInPort.bit[4]` | Isolated digital input 5 (NPN or PNP, depending on the connection of the group's common pin). |
| 14 | Digital Input 6 (e.g;<br>Hall A) | `DInPort.bit[5]` | Isolated digital input 6 (NPN or PNP, depending on the connection of the group's common pin);<br>To use as Hall input, go to the Agito PCSuite Digital Input page, and configure as Hall A;<br>The following inputs (7 and 8) will be set automatically as Hall B and Hall C. |
| 15 | Digital Input 7 (e.g;<br>Hall B) | `DInPort.bit[6]` | Isolated digital input 7 (NPN or PNP, depending on the connection of the group's common pin). |
| 16 | Digital Input 8 (e.g;<br>Hall C) | `DInPort.bit[7]` | Isolated digital input 8 (NPN or PNP, depending on the connection of the group's common pin). |
| 17 | Digital Input 9 | `DInPort.bit[8]` | Isolated digital input 9 (NPN or PNP, depending on the connection of the group's common pin). |
| 18 | Digital Input Common (9 to 11) |  | Common pin (power or return, depending on external connection) for digital inputs 9 to 11. |
| 19 | Digital Input 11 | `DInPort.bit[10]` | Isolated digital input 11 (NPN or PNP, depending on the connection of the group's common pin). |
| 20 | Digital Input 10 | `DInPort.bit[9]` | Isolated digital input 10 (NPN or PNP, depending on the connection of the group's common pin). |
| 21 | 5V |  | 5 V supply for external I/O circuits;<br>Limited to 0.5 A. |
| 22 | GND |  | GND for 5 V and differential signals. |
| 23 | 5V |  | 5 V supply for external I/O circuits;<br>Limited to 0.5 A. |
| 24 | GND |  | GND for 5 V and differential signals. |
| 25 | +VA (15V) |  | Low‑current +15 V supply for external analog circuits. |
| 26 | −VA (−15V) |  | Low‑current −15 V supply for external analog circuits. |
| 27 | Analog Output 1 | `AOutPort[1]` | ±12 V, 16 bits. |
| 28 | Analog Output 1 Return |  | Analog output 1 return, internally connected to GND. |
| 29 | Analog Output 2 | `AOutPort[2]` | ±12 V, 16 bits. |
| 30 | Analog Output 2 Return |  | Analog output 2 return, internally connected to GND. |
| 31 | Analog Output 3 | `AOutPort[3]` | ±12 V, 16 bits. |
| 32 | Analog Output 3 Return |  | Analog output 3 return, internally connected to GND. |
| 33 | Analog Output 4 | `AOutPort[4]` | ±12 V, 16 bits. |
| 34 | Analog Output 4 Return |  | Analog output 4 return, internally connected to GND. |
| 35 | Analog Input 1 | `AInPort[1]` | ±12 V, 12 bits. |
| 36 | Analog Input 1 Return |  | Must connect to GND if analog input is single‑ended. |
| 37 | Analog Input 2 | `AInPort[2]` | ±12 V, 12 bits. |
| 38 | Analog Input 2 Return |  | Must connect to GND if analog input is single‑ended. |
| 39 | Analog Input 3 | `AInPort[3]` | ±12 V, 12 bits. |
| 40 | Analog Input 3 Return |  | Must connect to GND if analog input is single‑ended. |

| Property | Value |
|---|---|
| Mating connector (Samtec) | ISDF‑20‑D‑M and CC03R‑2830‑01‑G |
| Wiring | 28/30 AWG, insulation rated for 100 V |

**Hall Sensor Connection Diagram Example**

- A motor Hall sensor can be connected to the general‑purpose opto‑isolated digital inputs on connector X9 (General I/O‑1). The Hall sensor must be connected to three consecutive inputs (such as 1, 2 and 3). The first input mode must be configured to mode 23‑Hall A.
- It is recommended that Hall sensors be used with incremental encoders. Typically, Hall sensors are called Ha‑Hb‑Hc, or Hu‑Hv‑Hw, or H1‑H2‑H3, which correspond to the motor phases. A typical Hall sensor is an open‑collector (NPN) type and requires a 5 VDC power supply.
- Any three consecutive digital inputs can be used as Hall sensor inputs.
- Motor Hall sensors are wired as standard digital inputs.

![Figure 21. Motor Hall Sensor|355](diagrams/hall-sensor-connection.png)

#### Interface X10: General I/O–2

Connector X10 is used for connecting external I/O devices to the AGD200.

![Figure 22. General I/O–2 Connector|380](diagrams/conn-x10-io2.png)

| Pin # | Name | Software representation | Description |
|---|---|---|---|
| 1 | Analog Input 4 | `AInPort[4]` | ±12 V, 12 bits. |
| 2 | Analog Input 4 Return |  | Must connect to GND if analog input is single‑ended. |
| 3 | Digital Input 12 | `DInPort.bit[11]` | Isolated digital input 12 (NPN or PNP, depending on the connection of the group's common pin). |
| 4 | Digital Input Common (12) |  | Common pin (power or return, depending on external connection) for digital input 12. |
| 5 | Diff Input 1 + | `DInPort.bit[14]` | Differential input 1+;<br>Axis A pulse input+ |
| 6 | Diff Input 1 − |  | Differential input 1−;<br>Axis A pulse input− |
| 7 | Diff Input 2 + | `DInPort.bit[15]` | Differential input 2+;<br>Axis A direction input+ |
| 8 | Diff Input 2 − |  | Differential input 2−;<br>Axis A direction input− |
| 9 | Diff Input 3 + | `DInPort.bit[16]` | Differential input 3+;<br>Axis B pulse input+ |
| 10 | Diff Input 3 − |  | Differential input 3−;<br>Axis B pulse input− |
| 11 | Diff Input 4 + | `DInPort.bit[17]` | Differential input 4+;<br>Axis B direction input+ |
| 12 | Diff Input 4 − |  | Differential input 4−;<br>Axis B direction input− |
| 13 | Diff Input 5 + | `DInPort.bit[18]` | Differential input 5+ |
| 14 | Diff Input 5 − |  | Differential input 5− |
| 15 | Diff Input 6 + | `DInPort.bit[19]` | Differential input 6+ |
| 16 | Diff Input 6 − |  | Differential input 6− |
| 17 | Diff Input 7 + | `DInPort.bit[20]` | Differential input 7+ |
| 18 | Diff Input 7 − |  | Differential input 7− |
| 19 | Diff Input 8 + | `DInPort.bit[21]` | Differential input 8+ |
| 20 | Diff Input 8 − |  | Differential input 8− |
| 21 | Diff Output 1 + | `DOutPort.bit[4]` | Differential output 1+ |
| 22 | Diff Output 1 − |  | Differential output 1− |
| 23 | Diff Output 2 + | `DOutPort.bit[5]` | Differential output 2+ |
| 24 | Diff Output 2 − |  | Differential output 2− |
| 25 | Diff Output 3 + | `DOutPort.bit[6]` | Differential output 3+ |
| 26 | Diff Output 3 − |  | Differential output 3− |
| 27 | Diff Output 4 + | `DOutPort.bit[7]` | Differential output 4+ |
| 28 | Diff Output 4 − |  | Differential output 4− |
| 29 | GND |  | GND for differential I/Os. |
| 30 | GND |  | GND for differential I/Os. |

| Property | Value |
|---|---|
| Mating connector (Samtec) | ISDF‑15‑D‑M and CC03M‑2830‑01‑G |
| Wiring | 28/30 AWG, insulation rated for 100 V |

**I/O Connection Diagram Example**

**Isolated Digital Inputs 1 to 4, 5 to 8, 9 to 11 and 12**

- Isolated digital inputs are organized as groups with a dedicated common pin. This enables connection to different voltage supplies. Each group is fully isolated and independent of the other groups.
- The AGD200 has these groups of inputs: digital inputs 1 to 4, 5 to 8, 9 to 11 and 12.
- Each group can be connected as NPN or PNP interfaces, depending on the wiring of the group's common pin. If the common pin is connected to power (5 V to 28 V), then the inputs of this group can be used with external NPN devices (external current‑sinking devices). If the common is connected to the GND of some external power, then the inputs can be used with external PNP devices (external current‑sourcing devices).
- The input circuit of the opto‑couplers includes two diodes. This enables use as NPN or PNP.
- One group can be wired to interface external NPN devices and another group can be wired to interface PNP devices. However, within a group, all interfaces (NPN or PNP) must be the same, as they are based on the connection of the group's common pin.

![Figure 23. Digital Input 1 to 4, 5 to 8, 9 to 11 and 12 with NPN Sensor](diagrams/di-npn.png)

![Figure 24. Digital Input 1 to 4, 5 to 8, 9 to 11 and 12 with PNP Sensor](diagrams/di-pnp.png)

**Isolated Digital Outputs 1 to 4**

- The digital output interface circuit is identical for all 4 outputs.
- Each output can be programmed (by a software parameter) to act as a current‑sourcing output (up to 300 mA) or as a current‑sinking output (up to 500 mA).
- Digital Output Common Power is shared by all 4 outputs.
- The outputs are designed for resistive loads. For inductive loads, an external flyback diode is required.
- Digital output specifications:
  - Digital Output Common Power voltage range is between 5 V and 28 V.
  - Maximal load current, per each output: sink mode, any Digital Output Common Power voltage: 500 mA; source mode, at 24 V Digital Output Common Power: 300 mA; source mode, at 5 V Digital Output Common Power: 60 mA (see Note below).

Note: When using 5 V Digital Output Common Power, higher current (but less than the absolute maximum value of 250 mA) can be driven. However, the output high voltage will drop significantly. To maintain output high voltage at >4.5 V, limit the current to 60 mA.

![Figure 25. Digital Output (Sink Mode)|516](diagrams/do-sink.png)

![Figure 26. Digital Output (Source Mode)|515](diagrams/do-source.png)

**Analog Inputs 1 to 4**

- The electrical interfaces of analog inputs 1, 2, 3, and 4 are identical.
- The analog input range is −12 V to +12 V, and resolution is 12 bits (16‑bit analog input with extension board).
- The analog input is designed for standard differential analog input, with a simple input circuit, having an input resistance of ~60 kΩ.
- For single‑ended analog inputs, be sure to connect the return line to GND. Do not leave it unconnected.
- Input circuit bandwidth: 1 kHz, −40 dB/decade.
- The controller software provides the following parameters to control the analog input reading: filter, offset, deadband, gain.

![Figure 27. Analog Input](diagrams/analog-input.png)

**Analog Outputs 1 to 4**

- The electrical interfaces of all analog outputs are identical.
- The analog output range is from −12 V to +12 V, with resolution of 16 bits.
- Output resistance is 10 Ω.
- Output current is up to ±2 mA, without internal current limitation.
- Analog outputs are controlled by the controller software in a few operational modes: analog output controlled by the user program for a general purpose; or analog output reflects the internal value of a user‑selected parameter (position, position error, velocity, current, or any parameter/status of the controller), with a user‑defined scaling factor, for easy monitoring using an external oscilloscope.

![Figure 28. Analog Output|562](diagrams/analog-output.png)

**Differential Inputs 1 to 8**

- Differential inputs use two complementary signals (Diff Input + and Diff Input −) to receive information.
- The same electrical signal is sent as a differential pair, each in its own conductor. The pair is wired as a twisted pair.
- The differential inputs in the AGD200 are implemented according to the RS422 standard.
- Each differential input has a 120 Ω terminator.
- The default differential inputs are 3.3 V, with a maximum supported voltage of 5 V.

![Figure 29. Differential Input|430](diagrams/diff-input.png)

**Differential Outputs 1 to 4**

- Differential outputs use two complementary signals (Diff Output + and Diff Output −) to transmit information.
- The same electrical signal is sent as a differential pair, each in its own conductor. The pair is wired as a twisted pair.
- The differential outputs in the AGD200 are implemented according to the RS422 standard.
- The differential outputs are inactive during power on, until they are controlled by the drive firmware and the user parameters.

![Figure 30. Differential Output|340](diagrams/diff-output.png)

#### DIP Switches

The AGD200 includes 8 DIP switches to define the CAN or Ethernet address offset, to connect a 120 Ω CAN terminator resistor, to activate firmware download mode, and to set other functions. These are hardware configurations that are typically done only once, during product installation. The DIP switches are located inside the product housing and are not generally used.

The value of the DIP switches, as read by the controller during power on (or reset), can be queried using `ADebugData[4]` in the Agito PCSuite terminal.

![Figure 31. DIP Switches](diagrams/dip-switches.png)

| DIP switch # | Function | Description |
|---|---|---|
| 1 | CAN Bus Terminator | Set to ON to connect a 120 Ω terminator resistor;<br>Only the last unit in the CAN network needs to have this set to ON. |
| 2 | Force Download Firmware | Set to ON and power cycle to force the product into firmware download mode;<br>Otherwise, always keep in OFF state. |
| 3 | Force Communication to Default | Forces the controller to default communication parameters (bypassing other software parameters in the controller): Ethernet IP 172.1.1.101;<br>Ethernet port 50000;<br>CAN address 64;<br>CAN and RS232/USB baud rates are not affected by this DIP switch;<br>Requires power cycle or reset. |
| 4–6 | CAN/Ethernet Address Offset (DIP switch 4 — most significant bit;<br>DIP switch 6 — least significant bit) | DIP switches 4‑5‑6 create a three‑bit value;<br>For example, if DIP switch 4 is set to ON (value of 1), and 5 and 6 are set to OFF (value of 0), the result is 100 (binary), meaning a value of 4;<br>This value (referred to as offset) is used to define the drive's CAN bus address and Ethernet IP address as follows: Ethernet IP — the actual fourth number of the IP address is equal to EthernetIP[4] + offset;<br>CAN address — the actual CAN address of the unit is equal to CANAddr + offset × 16;<br>Note: requires power cycle or reset. |
| 7 | Reserved for Future Use | Always keep at OFF state. |
| 8 | Reserved for Future Use | Always keep at OFF state. |

#### Status LED

A bi‑colored LED marked STAT shows the status of the AGD200.

![Figure 32. STAT LED Indicator](diagrams/status-led.png)

| Color | LED | Meaning |
|---|---|---|
| — | Off | Powered off |
| Red | On steady | Fault |
| Green | On steady | Normal operation |
| Green | Blinking fast | In Boot mode |
| Green | Blinking slow | Firmware download in progress |

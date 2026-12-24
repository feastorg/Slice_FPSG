# Full-Bridge Programmable Strain Gauge Amplifier (FPSG)

FPSG is an eight-channel bridge amplifier card: one shielded, threaded M8
socket per channel, for any full-bridge sensor (load cells, pressure and
torque transducers; the six channels of a 1914A femur load cell are one
example). Each bridge is excited from a low-noise 10 V or 5 V supply (U8,
LT3045), amplified by an AD8426 and converted by an ADS131M08 24-bit,
8-channel simultaneous-sampling ADC. A NUCLEO-L432KC reads the ADC over SPI,
logs to microSD and talks to the bus over I²C. The
[architecture page](docs/architecture.md) has the signal chain, rails,
ground plan and gain table.

**Board:** 100 × 145 mm, 4 layers, Slice format L (`slice-L-v0`), core v1.
· **MCU:** STM32 Nucleo-32 (NUCLEO-L432KC) · **Generation:** G3 · details in
[`slice.yaml`](slice.yaml)

**Site:** [schematic, board renders and fab outputs](https://feastorg.github.io/hardware/Slice_FPSG/)

## Connections

The eight bridge sockets J2–J9 are Amphenol LTW M8S-04PFFR-SF8001: M8
A-coded, 4-pin female, right-angle, with a metal shield and ground strap.
binder 86 6618 1121 00004 (series 718) has the same hole layout; check its
shield legs against the footprint's slots before fitting it. The sockets sit
on the front edge at 15.0 mm pitch, channel 0 nearest the bottom edge, the one
with the status LED (D1), and
reach 9.7 mm past it through notches in the front panel. A sensor plugs in
with a shielded M8 A-coded 4-pin male cable; a multi-channel sensor such as
the 1914A uses a breakout harness, one plug per channel.

| Pin | Signal | Net |
| --- | --- | --- |
| 1 | EXC+ | VAA |
| 2 | SIG+ | LCn_SIG+ |
| 3 | EXC− | GNDPWR (the excitation return) |
| 4 | SIG− | LCn_SIG− |
| shell, both ground-strap legs | shield | GNDA |

| Ref | Channel (ADC input) | Distance from the bottom edge |
| --- | --- | --- |
| J2 | 0 | 20 mm |
| J3 | 1 | 35 mm |
| J4 | 2 | 50 mm |
| J5 | 3 | 65 mm |
| J6 | 4 | 80 mm |
| J7 | 5 | 95 mm |
| J8 | 6 | 110 mm |
| J9 | 7 | 125 mm |

The board marks them `J2 CH0` to `J9 CH7`.

**The sockets take a static discharge, not a wrong supply.** Never put an outside voltage on
EXC or SIG. Each SIG pin has an ESD part (D10-D17, ESD2CAN24) that starts to conduct at 25.5 V
and holds a surge at about 37 V, so it does not stop 24 V. On EXC+, 24 V raises VAA, and each amplifier
then drives about 20 mA into the ADC, over its 10 mA limit. On SIG, whether the AD8426 takes
24 V is not checked yet ([#7](https://github.com/feastorg/Slice_FPSG/issues/7)). The inputs
have no RF filter: keep the cables shielded and away from motors and radios.

**Take at most 400 mA from all EXC pins together at 10 V, and 200 mA at 5 V.** Eight 350 Ω
bridges take 229 mA at 10 V. A short on one socket's EXC pins stops all eight channels.

**The 10 V excitation needs about 10.4 V at the slice,** by my estimate of U8's dropout. A Loaf may run
from 10.8 V, less what cables and connectors drop, and a starting motor pulls it lower. The
excitation then sags. Firmware must read EXC_SENS (2.49 V at 10 V) and mark the readings when it
is low. With a weak or shared supply, use 5 V excitation.

J10 is a microSD socket on the Nucleo's SPI bus: Molex 47219-2001, with
Würth 693072010801 as the alternate, which fits the same footprint. Both
are hinge-type, so the card can only be changed with the slice pulled.

## Nucleo pin map

| Pin | Net | Purpose |
| --- | --- | --- |
| D2 (PA12) | ESTOP_MCU | E-stop input, LOW = stop. R31 (33k) and R34 (68k) divide the bus line for the 3.3 V MCU: 2.90 V at 4.3 V, 3.37 V at 5 V |
| D3 (PB0) | INT | Bus interrupt, through U12: drive it open-drain |
| D6 (PB1) | ADC_CS | ADC chip select |
| D0 (PA10) | RST_ADC | ADC SYNC/RESET |
| D1 (PA9) | DRDY | ADC data ready |
| D9 (PA8) | CLK_MCO | ADC clock (CLKIN), from the MCU clock output |
| D10 (PA11) | SD_CS | microSD chip select |
| D11, D12, D13 (PB5, PB4, PB3) | MOSI, MISO, SCK | SPI1: ADC and microSD |
| A0 (PA0) | VMID_SENS | VMID |
| A1 (PA1) | VADC_SENS | +3.3VADC, buffered by U3B |
| A2 (PA3) | EXC_SENS | VAA × 10k / 40.1k (2.49 V at 10 V) |
| A3 (PA4) | SYNC | Bus sync, through U12: an input |
| A4 (PA5) | I2C_DAT | Bus I²C data, through U11; the Nucleo's SB18 joins it to PB7 (I2C1_SDA), so keep PA5 a floating input |
| A5 (PA6) | I2C_CLK | Bus I²C clock, through U11; the Nucleo's SB16 joins it to PB6 (I2C1_SCL), so keep PA6 a floating input |
| A6 (PA7) | LED | WS2812B status LED (D1) data |

U11 and U12 (PCA9306) shift SDA, SCL, INT and SYNC between the 5 V bus and the Nucleo's 3.3 V.
PA4 and PA5 take 4.0 V at most (DS11451, table 18). R38, R39, R41 and R42 (10k) pull the 3.3 V
side up. The bus side has no pull-ups here.

## Status

- Built: not yet built. The silkscreen title reads "BREAD Slice /
  Full-Bridge / Strain Gauge / SLC_FPSG / G3 r3 12-2026".
- Assembly: solder by hand J1-J10, D1, the Nucleo (U2) and U3-U7. The
  AD8426s (U4-U7, AD8426BCPZ-R7) are bought separately: JLC had 20 in stock
  on 2026-12-23, and a board takes 4.
  Fit Rg1-Rg8 yourself for your bridges; they are not in the parts list.
  Snap the JLC panel's rails off and sand the edge before soldering the
  hand parts; a break-off tab sits in front of D1.
- Tested: no bench records. One channel is checked in simulation (see
  [Use](#use)).
- Known issues: [#7](https://github.com/feastorg/Slice_FPSG/issues/7) (the
  AD8426's output swing, its internal-node limits and its output with open
  inputs are not checked against its datasheet yet; do not order the board
  before that). The LT3045's datasheet (U8) is still to be read too: pinout, noise and drift.

## Use

- The Nucleo's USB socket faces the board's bottom edge, 0.45 mm inside it. The silkscreen
  marks that end (`USB`) and both pin 1s (`CN3-1`, `CN4-1`): the other way round, the supplies
  land on signal pins. The printed case has no opening for this socket yet, so use USB with the case open.
- The 5 V buck starts at about 7.6 V on the bus (8.1 V at most) and stops at about 6.7 V (7.4 V at
  most), so it stays off while only USB feeds the Slice. USB still puts about 4 V on the bus of an
  unpowered Loaf: do not plug USB into a Slice there. Unplug it before you switch the Loaf off: other
  Slices may lack this protection.
- Without USB the Nucleo stays in reset on the slice's 5 V until its solder bridge SB9 is
  removed (UM1956, 7.4.2). Remove it, and leave SB1 open as it is delivered.
- Fit Rg1–Rg8 for each bridge's sensitivity; the
  [architecture page](docs/architecture.md) has the table. For 1.8 mV/V:
  845 Ω at 10 V excitation, 422 Ω at 5 V. With no Rg the gain is 1.
- JP6 sets the excitation: 1–2 bridged (the default) gives 10 V; cut it
  and bridge 2–3 for 5 V. **Change it only with the power off:** with JP6 open, VAA rises to
  about 11.6 V.
- Leave the Nucleo's SB16 and SB18 on (the default): bus I²C reaches the
  STM32 through them.
- **After power-up, wait 1 s before a zero or a calibration.** The excitation rises slowly (C33
  with R21) and comes within 0.01 % after about 1 s.
- For absolute values, calibrate each channel with a known load, **through the cable it will use, and
  again after any change of cable.** There are no sense wires, so the cable's resistance lowers the
  voltage at the bridge. For example, the 9.1 m cable of a 1914A is about 3.9 Ω there and back if its wires
  are AWG 28 (assumed), 1.1 % of 350 Ω.
- The reading follows the excitation: a drift of VAA goes into it one for one. The resistor that sets
  VAA (R21 at 10 V, R24 at 5 V, both 25 ppm/°C) adds up to 0.06 % over 25 °C. The
  LT3045's own drift is not checked yet. Do not correct readings with EXC_SENS: its divider and the
  STM32's ADC drift more than VAA. Use it to see that the excitation is there.
- Fit Rg with 25 ppm/°C or better: a 100 ppm/°C part changes the gain by 0.25 % over 25 °C. The gain
  also follows Rg's tolerance, and the 100 MΩ resistors at the sockets shift the zero by about −17 µV at 10 V, or
  0.1 % of 18 mV.

### Is the sensor connected?

**A reading near zero does not prove that the sensor is connected.** An open EXC wire, or
signal wires shorted together, read as zero load. Check each channel with a known load or a
shunt resistor before use.

A pulled plug, or a socket left open, does show: 100 MΩ resistors (R43-R58) pull SIG− to VAA and
SIG+ to GNDA, so the amplifier goes to 0 V and the ADC reads its negative limit. By calculation
this holds for a bias current of up to 50 nA at 5 V excitation and 100 nA at 10 V. One broken
signal wire shows as well, but its limit is half of that: 25 nA at 5 V, 50 nA at 10 V. Above it
the output can go to the excitation voltage instead, which overstresses the ADC's pin. The
AD8426's bias current is not checked yet (#7).
Firmware must treat a reading beyond ±1.15 V at the ADC as "no valid signal", not as a load.

The SPICE check in `hardware/sim/` confirms, for channel 0 and a 350 Ω
bridge of 1.8 mV/V at ± full load:

| Excitation | Rg | Gain | Amplifier output | At the ADC (±1.2 V range) |
| --- | --- | --- | --- | --- |
| 10.0 V | 845 Ω | 59.5 | 0.58 to 2.72 V | +1.063 / −1.065 V |
| 4.99 V | 422 Ω | 118 | 0.59 to 2.71 V | +1.053 / −1.055 V |

The filter's corner is 8.0 kHz, and the ADC's 330 kΩ input lowers the gain
by 0.6 %. The amplifier model has ideal gain and does not cover the
AD8426's own output and internal-node limits. Run
`python3 hardware/sim/check.py` from the repo root with `kicad-cli` and
`ngspice` on PATH.

A broken or overloaded bridge can drive its amplifier's output to the
excitation voltage. The ADC's input diodes then feed current into its 3.3 V
supply. U10 keeps that supply at or below 3.6 V: by calculation 3.49 V with
all eight outputs at 10 V, and 3.58 V with every tolerance at its limit.
Each input's current stays under its 10 mA limit: 6 mA at 10 V excitation,
1.0 mA at 5 V. In that fault the input pin still sits about 0.7 V above the
supply, over the ADC's limit of 0.3 V (SBAS950B §6.1), so do not leave a
faulty bridge connected at either excitation.

A socket may stay open once the AD8426's bias current is known to stay under 50 nA at 5 V
excitation or 100 nA at 10 V (#7): the 100 MΩ resistors then hold the amplifier's output at
0 V, inside the ADC's limits. **Until then, plug a terminator into every unused socket.** The
terminator makes the channel read zero: join SIG+ (pin 2) and SIG− (pin 4), with
10 kΩ from them to EXC+ (pin 1) and 10 kΩ to EXC− (pin 3). The output then stays at VMID, 1.65 V, ignoring the
AD8426's bias current and offset.

Firmware: none yet (`firmware/` is a placeholder). It must read the e-stop
(PA12, the Nucleo's D2) with no internal pull-up, as
[Slice firmware](https://github.com/feastorg/bread-infra/blob/main/spec/slice/firmware.md#e-stop-input)
requires of a G3 board. It must also:

- wait 1 s after power-up before it takes a zero;
- set PA8 (CLK_MCO) to medium speed, OSPEEDR 01: low speed is specified for 5 MHz into 50 pF and
  10 MHz into 10 pF (DS11451, table 59), too little margin for an ADC clock near 8 MHz.

R59 to R61 (100k) hold ADC_CS, SD_CS and RST_ADC high while the Nucleo is in reset.

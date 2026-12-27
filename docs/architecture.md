---
title: "Architecture"
description: "Hardware and firmware architecture overview."
---

# Architecture

## Hardware

FPSG is an 8-channel bridge amplifier card, one M8 socket per channel, on a
4-layer Slice format L board (100 × 145 mm). It excites each bridge, amplifies it with an AD8426 instrumentation amplifier,
and converts all eight channels at once with an ADS131M08 24-bit ADC. A
NUCLEO-L432KC, in the slice's Nano-format socket, reads the ADC over SPI,
logs to a microSD card and talks to the bus over I²C.

### Signal chain, per channel

| Stage | Part | Notes |
|---|---|---|
| Bridge connector | J2–J9, Amphenol LTW M8S-04PFFR-SF8001 (M8 A-coded, 4-pin female, shielded) | 1 EXC+ (VAA), 2 SIG+, 3 EXC− (GNDPWR), 4 SIG−; shell and ground strap GNDA. J2 is channel 0, J9 channel 7 |
| Excitation | U8, LT3045 | VAA = 10.0 V (JP6 1–2, default, R21 0.1 %) or 4.99 V (JP6 2–3, R24 0.1 %); 500 mA. C33 (100 nF) sets the soft start: within 0.01 % after about 0.1 s |
| Input protection | D10–D17, ESD2CAN24, to GNDA | 24 V stand-off; 50 nA at most at 24 V, so at most 9 µV across a 350 Ω bridge's 175 Ω; 3 pF. No RF filter yet |
| Open-input bias | R43–R58, 47 MΩ | SIG− to VAA, SIG+ to GNDA |
| Amplifier | U4–U7, AD8426 (two per package) | G = 1 + 49.4 kΩ / Rg; REF = VMID |
| Anti-alias filter | R1–R16, C5–C12 | 1 kΩ per leg, 10 nF differential |
| ADC | IC1, ADS131M08 | ±1.2 V full scale at gain 1; AINxN returns to VMID |

VMID is 1.65 V: +3.3VADC halved by R17/R18 and buffered by U3A (MCP6022).
Each amplifier output sits at VMID ± 1.2 V, inside the ADC's input range,
and each ADC negative input returns to VMID through its filter resistor, so
the ADC reads the amplifier output relative to its reference.

#### VMID and VAA

The AD8426's REF pins may stand at most 0.3 V above its +VS pin, which is VAA (datasheet, "Reference
Terminal"; its absolute maximum ratings, Table 8, give ±VS with no margin at all). VAA and VMID come from
different supplies, so three things keep the order:

- **C33 is 100 nF.** VAA rises by 1.0 V/ms and passes 1.35 V after 1.5 ms (1.6 ms at 5 V excitation). VMID follows
  +3.3VADC, whose soft start (C37) lets it rise by 0.5 V/ms, and U3A has no supply before the bus passes
  7.6 V. With 1 µF VAA came 5 to 1 slower than VMID, which then stood
  up to 0.6 V above it, and more than 0.3 V for 12 ms. The LT3045 needs only
  10 nF there.
- **D18 (1N5819HW) ties VMID to VAA** for what C33 cannot cover: at power-down eight bridges empty VAA in a
  millisecond while +3.3VADC and +5VD still hold U3A up, and a short of the EXC pins holds VAA at 0 V. By
  simulation VMID then stands 0.25 V above VAA at most at 25 °C, and about 0.36 V at −40 °C with a lasting
  short; without D18 it would be 0.5 V and 0.66 V.
- **R64 (470 Ω) limits the current:** U3A's output goes to +5VD when VMID is held down, and at most
  10 mA flow, into D18 and not into the REF pins. U3A can give 22 mA, and R64 takes 48 mW. This may last.

R64 is inside U3A's loop, so the REF pins see 2 mΩ at DC and 1.6 Ω at 8 kHz, typical (the AD8426 asks for less than 2 Ω).
R65 and C47 give U3A its own output back above 3 MHz: the loop has 87° of phase margin by simulation, and at least 86° in
the corners of `hardware/sim/`. Without them it has 46°, and 18° in the worst corner. D18 leaks 2 mA at most at 85 °C with
8.35 V across it. U3A takes it through R64, 0.94 V, and VMID does not move.

Rg is left to the build. At 10 V excitation, about 1.08 V at full load:

| Bridge sensitivity | Full-scale signal | Gain | Rg (E96) |
|---|---|---|---|
| 1.2 mV/V | 12 mV | 88.9 | 562 Ω |
| 1.5 mV/V | 15 mV | 71.8 | 698 Ω |
| 1.8 mV/V | 18 mV | 59.5 | 845 Ω |
| 2.6 mV/V | 26 mV | 41.8 | 1.21 kΩ |

At 5 V excitation the signal halves; double the gain. The AD8426's internal nodes stay inside its limits
(datasheet, "Input Voltage Range", Equations 1–3 with the worst temperature of Table 12), with this to spare at full load:

| Equation | 10 V, 845 Ω | 5 V, 422 Ω |
|---|---|---|
| 1: V<sub>CM</sub> − V<sub>DIFF</sub> × G / 2 > −V<sub>S</sub> + V<sub>−LIMIT</sub> | 4.5 V | 2.0 V |
| 2: V<sub>CM</sub> + V<sub>DIFF</sub> × G / 2 < +V<sub>S</sub> − V<sub>+LIMIT</sub> | 3.7 V | 1.2 V |
| 3: (V<sub>DIFF</sub> × G / 2 + V<sub>CM</sub> + V<sub>REF</sub>) / 2 < +V<sub>S</sub> − V<sub>REF_LIMIT</sub> | 5.1 V | 1.4 V |

The output swings to 0.2 V from each rail with 10 kΩ, and needs 0.58 V to 2.72 V. `hardware/sim/` checks all of this.

### Power

| Rail | Source | Feeds |
|---|---|---|
| +12V | Bus J1 pins 2 and 9 | U1, U8, U9 |
| +5VD | U1, AP63205 buck | Nucleo +5V, U3, LED |
| +3V3 | Nucleo regulator | ADC DVDD, microSD, the 3.3 V side of U11 and U12 |
| +3.3VADC | U9, TPS7A4901, 3.30 V | ADC AVDD, VMID divider |
| VAA | U8, LT3045 | Bridges and amplifiers |

U10 (TL431B) with R35 and R36 clamps +3.3VADC at 3.48 V. An overloaded or
broken bridge drives its amplifier's output to VAA, and the ADC's input diode
passes (VAA − 4.2 V) / 1 kΩ, about 6 mA at 10 V, into +3.3VADC. The TPS7A4901
cannot sink it, so without U10 the rail would, by calculation, reach 6.0 V
with two such channels and 8.5 V with eight, over the ADC's 3.9 V absolute
maximum.

U10 is off in normal use: its reference pin sits at 2.37 V, below 2.495 V, and
near its threshold it draws about 0.4 mA. With U9, U10 and the 0.1 % resistors
at their limits the pin stays 17 mV below U10's lowest threshold at 25 °C, and
10 mV at 85 °C with the resistors' drift. With 1 % parts U9 and U10 could work
against each other.

The clamp keeps +3.3VADC at or below 3.6 V, and the 1 kΩ to each AINxP keeps
its current under the 10 mA limit: 6 mA at 10 V excitation, 1.0 mA at 5 V. It
does not hold the input pin's voltage: in the fault the pin sits about 0.7 V
above AVDD (0.65 V at 5 V), over the AVDD + 0.3 V absolute maximum
(SBAS950B §6.1).

At each socket 47 MΩ pulls SIG− to VAA and 47 MΩ pulls SIG+ to GNDA. With a bridge fitted
they carry 106 nA each at 10 V, which its 175 Ω per side turns into −37 µV: a constant zero
shift of 0.2 % of 18 mV, and the same share at 5 V. Leakage across the board or in the ESD
parts matters no more than that: it also sees 175 Ω, and 10 % more of these 106 nA is 3.7 µV. So
the inputs need no guard ring. The AD8426's bias current always flows into the part, 38 nA at most (Table 5, −40 °C):
it pulls SIG− down by 1.8 V and SIG+ towards 0 V. A broken SIG− wire therefore still reads as 0 V at the output, up to
53 nA at 5 V excitation (VAA / 2 / 47 MΩ) and 106 nA at 10 V; with 100 MΩ the limit was 25 nA at 5 V. With the plug
pulled both inputs are far apart and the output goes to 0 V,
and the ADC's pin stays inside its limits. The other way round the output would go to VAA and put the pin 0.7 V above AVDD, as in the overload above.

U8's output capacitor C35 must keep 10 µF at 10 V (LT3045 datasheet, "Stability and Output Capacitance"). It is 22 µF, 25 V, X7R
in 1210; I have no curve of its capacitance against voltage, and the sixteen 1 µF at the amplifiers stand on the same rail but
farther away. U8's OUT pins reach C35 through a pour, OUTS has its own track to it, and C33, R21 and R24 return to its ground.

The TL431B should be stable here, because +3.3VADC carries 11 µF (C39 and
C14): in SLVS543S Figure 6-18 the unstable region ends near 6 µF at 2.5 V
(curve A) and near 2 µF at 5 V (curve B).

### Grounds

Three grounds form a tree, so no return current has two paths
([#4](https://github.com/feastorg/Slice_FPSG/issues/4); ADS131M08
datasheet SBAS950B §11.1: split planes meet at the ADC, and only there):

| Ground | Carries | Joins |
|---|---|---|
| GNDPWR | the bus return (J1 pins 1, 5, 10) and the bridge excitation return: connector pin 3, the LT3045's GND, ILIM, SET resistors and output capacitor | GNDD at NT1, the core's net tie beside the buck |
| GNDD | the buck, the Nucleo, the microSD card, the ADC's DGND | GNDA at NT2, beside the ADC |
| GNDA | the amplifiers, the ADC's AGND and REFIN, VMID, the TPS7A4901, the connector shells | — |

The excitation current (up to 229 mA for eight 350 Ω bridges at 10 V)
leaves VAA, crosses the bridges and returns on GNDPWR to J1 without
touching GNDA or GNDD. The buck's return reaches J1 through NT1. Only the
small supply currents of the analog side (amplifier and ADC quiescent
current, the VMID divider) cross NT2.

#### Digital lines

The Nucleo's USB end is at the bottom edge, so its SPI pins lie next to the ADC. From the Nucleo
to the ADC, MISO is 38 mm, MOSI 40 mm, SCK 56 mm and the clock 47 mm long. The clock runs on the
front over GNDD (In1). At the ADC's pins MOSI comes within 0.6 mm of it,
for a few millimetres. Along its run the nearest line is the chip select, 2.0 mm away centre
to centre, about ten times the distance to the plane: by the usual 1 / (1 + (s/h)²) estimate the coupling is about 1 %, or
33 mV on a 3.3 V edge. SCK, MOSI and MISO run on the back over +3V3 (In2), with both inner planes
between them and the clock where they cross. C46 joins +3V3 and GNDD beside the point where they
change layer. None of these lines passes the ADC or enters the analog side.

#### Planes

On the board, In1.Cu is GNDA under the analog side and GNDD under the
Nucleo, the microSD card and the ADC's digital pins, split under the ADC;
NT2 joins them at the ADC. GNDPWR is a B.Cu band: a strip under the eight
sockets, along the top edge and down the bus edge to J1 pin 1.

### MCU pins (NUCLEO-L432KC)

| Pin | Net | Use |
|---|---|---|
| A4, A5 (PA5, PA6) | I2C_DAT, I2C_CLK | Bus I²C, shifted to 3.3 V by U11. SB18/SB16 (on by default) join them to PB7/PB6, the STM32's I2C1 pins; keep PA5/PA6 floating inputs |
| PA12 (D2) | ESTOP_MCU | Bus e-stop, LOW = stop. R31 (33 kΩ) and R34 (68 kΩ) divide the line: 2.90 V at 4.3 V, 3.37 V at 5 V |
| PB0 (D3) | INT | Bus interrupt, shifted by U12; open-drain |
| PA4 (A3) | SYNC | Bus sync, shifted by U12; input |
| PA7 (A6) | LED | WS2812B data |
| PB3, PB4, PB5 | SCK, MISO, MOSI | SPI1: ADC and microSD |
| PB1 (D6) | ADC_CS | ADC chip select |
| PA11 (D10) | SD_CS | microSD chip select |
| PA9 (D1) | DRDY | ADC data ready |
| PA10 (D0) | RST_ADC | ADC SYNC/RESET |
| PA8 (D9) | CLK_MCO | ADC CLKIN, from the MCU clock output |
| PA0 (A0) | VMID_SENS | VMID through R19 |
| PA1 (A1) | VADC_SENS | +3.3VADC, buffered by U3B |
| PA3 (A2) | EXC_SENS | VAA × 10 k / 40.1 k (2.49 V at 10 V), filtered by C41 |

The ADC's clock must stay within 0.3–8.4 MHz (ADS131M08 datasheet,
recommended operating conditions).

The WS2812B runs from +5VD and takes its data from PA7 at 3.3 V. Its
datasheet asks for at least 0.7 × VDD (3.5 V) on DIN, so the LED works
with less margin than specified; this is a known, accepted limit.

## Firmware

_Not yet developed._

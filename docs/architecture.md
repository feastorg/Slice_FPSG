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
| Excitation | U8, LT3045 | VAA = 10.0 V (JP6 1–2, default) or 4.99 V (JP6 2–3); 500 mA |
| Amplifier | U4–U7, AD8426 (two per package) | G = 1 + 49.4 kΩ / Rg; REF = VMID |
| Anti-alias filter | R1–R16, C5–C12 | 1 kΩ per leg, 10 nF differential |
| ADC | IC1, ADS131M08 | ±1.2 V full scale at gain 1; AINxN returns to VMID |

VMID is 1.65 V: +3.3VADC halved by R17/R18 and buffered by U3A (MCP6022).
Each amplifier output sits at VMID ± 1.2 V, inside the ADC's input range,
and each ADC negative input returns to VMID through its filter resistor, so
the ADC reads the amplifier output relative to its reference.

Rg is left to the build. At 10 V excitation, about 1.08 V at full load:

| Bridge sensitivity | Full-scale signal | Gain | Rg (E96) |
|---|---|---|---|
| 1.2 mV/V | 12 mV | 88.9 | 562 Ω |
| 1.5 mV/V | 15 mV | 71.8 | 698 Ω |
| 1.8 mV/V | 18 mV | 59.5 | 845 Ω |
| 2.6 mV/V | 26 mV | 41.8 | 1.21 kΩ |

At 5 V excitation the signal halves; double the gain. The first stage's
outputs then sit 4.5 V from either rail at 10 V, and 1.96 V at 5 V
(`hardware/sim/`). Checking them against the AD8426's internal-node limits
(datasheet Table 12, Equations 1–3) is still open
([#7](https://github.com/feastorg/Slice_FPSG/issues/7)).

### Power

| Rail | Source | Feeds |
|---|---|---|
| +12V | Bus J1 pins 2 and 9 | U1, U8, U9 |
| +5VD | U1, AP63205 buck | Nucleo +5V, U3, LED |
| +3V3 | Nucleo regulator | ADC DVDD, microSD |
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
against each other. U9's feedback pin current, at its 100 nA maximum on top of
all that, would take 13 mV more; U10 would then draw about 11 mA from U9, which
both can carry.

The clamp keeps +3.3VADC at or below 3.6 V, and the 1 kΩ to each AINxP keeps
its current under the 10 mA limit: 6 mA at 10 V excitation, 1.0 mA at 5 V. It
does not hold the input pin's voltage: in the fault the pin sits about 0.7 V
above AVDD (0.65 V at 5 V), over the AVDD + 0.3 V absolute maximum
(SBAS950B §6.1).

The amplifier's inputs have no bias resistors, so the output of a channel with
nothing plugged in is undefined and may sit at VAA. The README says how to
terminate an unused socket.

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

On the board, In1.Cu is GNDA under the analog side and GNDD under the
Nucleo, the microSD card and the ADC's digital pins, split under the ADC;
NT2 joins them at the ADC. GNDPWR is a B.Cu band: a strip under the eight
sockets, along the top edge and down the bus edge to J1 pin 1.

### MCU pins (NUCLEO-L432KC)

| Pin | Net | Use |
|---|---|---|
| A4, A5 (PA5, PA6) | I2C_DAT, I2C_CLK | Bus I²C. SB18/SB16 (on by default) join them to PB7/PB6, the STM32's I2C1 pins; keep PA5/PA6 floating inputs |
| PA12 (D2) | ESTOP_MCU | Bus e-stop, LOW = stop. R31 (33 kΩ) and R34 (68 kΩ) divide the line: 2.90 V at 4.3 V, 3.37 V at 5 V |
| PB0 (D3) | INT | Bus interrupt |
| PA4 (A3) | SYNC | Bus sync |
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

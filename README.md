# Full-Bridge Programmable Strain Gauge Amplifier (FPSG)

FPSG reads eight full-bridge strain gauges, such as the six channels of a
1914A femur load cell. Each bridge is excited from a low-noise 10 V or 5 V
supply (U8, LT3045), amplified by an AD8426 and converted by an ADS131M08
24-bit, 8-channel simultaneous-sampling ADC. A NUCLEO-L432KC reads the ADC
over SPI, logs to microSD and talks to the bus over I²C. The
[architecture page](docs/architecture.md) has the signal chain, rails and
gain table.

**Board:** 100.1 × 100.0 mm, 4 layers. It meets no Slice format (neither S
nor L) and has no case. · **MCU:** STM32 Nucleo-32 (NUCLEO-L432KC) ·
**Generation:** G3 · details in [`slice.yaml`](slice.yaml)

**Site:** [schematic, board renders and fab outputs](https://feastorg.github.io/Slice_FPSG/)

## Connections

The eight bridge connectors are Phoenix 1439890 M12 sockets that cross the
board's bottom, front and top edges. They share one pinout: 1 EXC+ (VAA),
2 SIG+, 3 EXC− (GNDA), 4 SIG−, 5 and the shell GNDA. In board order,
anticlockwise from J6 on the bottom (USB) edge, seen from the top:

| Ref | Edge | Channel (ADC input) |
| --- | --- | --- |
| J6 | bottom | 0 |
| J2 | bottom | 1 |
| J7 | front | 2 |
| J3 | front | 3 |
| J8 | front | 4 |
| J4 | top | 5 |
| J9 | top | 6 |
| J5 | top | 7 |

J10 is a microSD socket on the Nucleo's SPI bus: Molex 47219-2001, with
Würth 693072010801 as the alternate, which fits the same footprint. Both
are hinge-type, so the card can only be changed with the slice pulled.

## Nucleo pin map

| Pin | Net | Purpose |
| --- | --- | --- |
| D2 (PA12) | ESTOP_MCU | E-stop input, LOW = stop. R31 (33k) and R34 (68k) divide the bus line for the 3.3 V MCU: 2.90 V at 4.3 V, 3.37 V at 5 V |
| D3 (PB0) | INT | Bus interrupt |
| D6 (PB1) | ADC_CS | ADC chip select |
| D7 (PC14) | RST_ADC | ADC SYNC/RESET |
| D8 (PC15) | DRDY | ADC data ready |
| D9 (PA8) | CLK_MCO | ADC clock (CLKIN), from the MCU clock output |
| D10 (PA11) | SD_CS | microSD chip select |
| D11, D12, D13 (PB5, PB4, PB3) | MOSI, MISO, SCK | SPI1: ADC and microSD |
| A0 (PA0) | VMID_SENS | VMID |
| A1 (PA1) | VADC_SENS | +3.3VADC, buffered by U3B |
| A2 (PA3) | EXC_SENS | VAA × 10k / 40.1k (2.49 V at 10 V) |
| A3 (PA4) | SYNC | Bus sync |
| A4 (PA5) | I2C_DAT | Bus I²C data; the Nucleo's SB18 joins it to PB7 (I2C1_SDA), so keep PA5 a floating input |
| A5 (PA6) | I2C_CLK | Bus I²C clock; the Nucleo's SB16 joins it to PB6 (I2C1_SCL), so keep PA6 a floating input |
| A6 (PA7) | LED | WS2812B status LED (D1) data |

## Status

- Built: not yet built. The silkscreen title reads "BREAD Slice / Fast
  Precision / Strain Gauge / SLC_FPSG / R4 11-2026".
- Tested: no bench records.
- Known issues:
  [#4](https://github.com/feastorg/Slice_FPSG/issues/4) (tie the ADC
  grounds at the ADC),
  [#7](https://github.com/feastorg/Slice_FPSG/issues/7) (SPICE check of
  the front end).

## Use

- Fit Rg1–Rg8 for each bridge's sensitivity; the
  [architecture page](docs/architecture.md) has the table.
- JP6 sets the excitation: 1–2 bridged (the default) gives 10 V; cut it
  and bridge 2–3 for 5 V.
- Leave the Nucleo's SB16 and SB18 on (the default): bus I²C reaches the
  STM32 through them.
- The NUCLEO-L432KC ships with D7 and D8 on its 32.768 kHz crystal, not on
  the header (SB5 and SB7 on, SB6 and SB8 off; Nucleo-32 user manual
  UM1956, Table 6). RST_ADC and DRDY reach PC14 and PC15 only with SB5 and
  SB7 off and SB6 and SB8 on.

Firmware: none yet (`firmware/` is a placeholder). It must read the e-stop
(PA12, the Nucleo's D2) with no internal pull-up, as
[Slice firmware](https://github.com/feastorg/bread-infra/blob/main/spec/slice/firmware.md#e-stop-input)
requires of a G3 board.

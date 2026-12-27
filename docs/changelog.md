---
title: "Changelog"
description: "Hardware and firmware revision history."
---

# Changelog

## Hardware

### v0.3.0 (r3, in review)
- Slice format L (100 × 145 mm, `slice-L-v0`) with core v1: AP63205 on
  SOIC_05WU-7_DIO, WS2812B-4020 status LED with its 100 nF (C7).
- Eight Amphenol LTW M8S-04PFFR-SF8001 M8 sockets on the front edge, one
  per channel, at 15.0 mm pitch (J2 = channel 0 … J9 = channel 7); the
  M12 sockets are gone.
- Ground plan: GNDA and GNDD meet only at NT2 beside the ADC; the bridge
  excitation returns on GNDPWR (#4).
- RST_ADC on D0 (PA10) and DRDY on D1 (PA9): no Nucleo solder-bridge
  change (#12).
- U10 (TL431B) with R35 and R36 clamps +3.3VADC at 3.48 V, so overloaded
  channels cannot lift the ADC's supply past 3.6 V at 10 V excitation.
  R28-R30, R35 and R36 are 0.1 %, to keep U10 off in normal use.
- VMID stays within 0.3 V of VAA, as the AD8426 asks: C33 is 100 nF (it was 1 µF), R64 and D18 hold VMID when
  VAA is shorted or falls first, R65 and C47 keep U3A stable.
- R43-R58 are 47 MΩ (they were 100 MΩ), so a broken signal wire also shows at 5 V excitation with the AD8426's
  highest bias current.
- U8's output reaches C35 through a pour, and OUTS and the SET ground go to C35 on their own.
- C5, C6, C8-C12 and C42 (the ADC input filters) are C0G, as the ADS131M08
  datasheet asks. Every fitted part has a part number.

### v0.2.0
- The ADC inputs and supply are inside the ADS131M08's range: VMID is
  1.65 V from +3.3VADC, the ADC negative inputs return to VMID, and the
  ADC supply is 3.30 V (it was set to 5.6 V).
- Bridge excitation comes from an LT3045 (500 mA); JP6 selects 10 V or 5 V.
- LED and SYNC move off PB6/PB7, which carry I2C through SB16/SB18.
- All eight M12 connectors share one pinout.
- E-stop series resistor R31 and LED decoupling C40, from slice template r4.
- Excitation sense on PA3.
- All four mounting holes at the slice-standard corners; the edge M12
  connectors slide inward and the hinge-type microSD socket moves inside
  the board.
- The I2C short across the Nucleo's NRST pad is gone.

### v0.1.0 (initial)
- Initial schematic and PCB layout (4-layer)
- AD8426 PSG amplifier sub-circuit
- TPS7A4901 adjustable regulator sub-circuit
- Full-bridge load cell interface

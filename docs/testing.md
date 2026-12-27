---
title: "Testing"
description: "Test procedures and results."
---

# Testing

No board is built yet, so there are no bench results.

## First power-up

No step needs a sketch. Fit Rg1 to Rg8 first ([README](../README.md#use)): at a gain of 1 a broken wire need
not send the output to 0 V. GNDA is on the shells of J2 to J9 and joins the minus of the 12 V, so an earthed
oscilloscope earths that minus. Switch the 12 V off before you plug, unplug or solder anything; USB in step
3 is the exception.

1. Before power: D18's stripe points away from R64, and JP6 has one side bridged, the one marked `10V`. The
   Nucleo's USB socket faces the end marked `USB`, and pin 1 of U3 to U7 is at its mark. Red lead on the
   rail, black on GNDA: measure +12V (C32, the end nearer U8), +5V (C43, the end nearer the sockets),
   +3.3VADC (C39, the end away from C14) and VAA (C35, the end away from C33): over 100 Ω each once the
   reading settles. Near 0 is a short: find it first.
2. Off the Loaf, with no sensor plugged in, a terminator in every socket (README, Use), and USB out: a bench
   supply set to 12.0 V and limited to 0.2 A, output off. Minus to J1 pin 1 (marked `GND`), plus to J1 pin 2
   (marked `12V`), with 0.64 mm pins or jumper wires. Check both twice: the board has no protection against
   reversed polarity, and pin 3 beside the plus is SCL, which 12 V destroys. Switch on. It should take less
   than 0.1 A (about 0.05 A by my estimate). If the supply goes into its limit, switch off and look for the
   fault. Measure against GNDA: VAA at C35, the end away from C33, 9.8 to 10.2 V; +5V 4.9 to 5.2 V; +3.3VADC
   3.2 to 3.4 V; VMID at R19, the end nearer D18, 1.6 to 1.7 V. Anything else: switch off and look for the
   fault. Plug nothing in until these are right. Switch the supply off and take its wires off J1. From here
   on the Slice is on the Loaf.
3. With this Slice alone on the Loaf and the terminators still in: 12 V off, USB in, then switch the 12 V
   on, with an oscilloscope on +5V at C43, the end nearer the sockets. The peak stays under 5.5 V. This
   once: normally switch the Loaf on first. +5V is the net +5VD here. ST asks for the opposite order
   (UM1956, 7.4.2). Switch the 12 V off only after you have taken the USB plug out. Leave USB out for steps
   4 to 7.
4. VAA at C35 and VMID at R19, at the same ends as in step 2, together on the oscilloscope: both channels at
   0.5 V/div, ground clips on GNDA. On the sockets bridges, or on each socket a terminator plus 350 Ω, 0.5 W
   or more, from EXC+ (pin 1) to EXC− (pin 3). Switch the 12 V on, off, and off and on again within a
   second. VMID never stands more than 0.3 V above VAA. If it does, switch off, plug no sensor in, and look
   at D18, R64 and C33. Do all of it at 10 V first. Then switch the 12 V off, wait until VAA is below 0.5 V,
   cut the `10V` side of JP6 (1–2) and bridge the `5V` side (2–3), look that exactly one side is bridged,
   and repeat at 5 V. Switch off again before you set JP6 back to 10 V.
5. At R19 as in step 4, 12 V on: VMID on the oscilloscope at full bandwidth: 1.65 V without oscillation.
6. Channel 0 with J2 open, then with only SIG− or only SIG+ of a bridge disconnected, and a terminator in
   every other socket: the amplifier's output (OUT0) is below 0.3 V, not at VAA. Probe only OUT0, at the end
   of R1 nearer the sockets. Never touch SIG+ or SIG− with a probe or meter: its 10 MΩ outweighs the 47 MΩ
   and can send the output to VAA. Switch off before you change the wiring. If OUT0 stands at VAA, switch
   off at once. Do it at 10 V and at 5 V; 5 V has the smaller margin. Change JP6 as in step 4. Until OUT0
   has passed, keep a terminator in every unused socket.
7. VAA with the eight bridges fitted, or the resistors of step 4: at 10 V excitation (JP6 as in step 4) 9.8
   to 10.2 V, and no oscillation at C35. Then switch off and take the resistors off again. Set JP6 for the
   excitation you will use, and put a terminator back in every unused socket.

Write the values, the date and the board's number here.
